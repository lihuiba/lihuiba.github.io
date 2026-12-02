---
title: "重新思考 Linux 异步 I/O 栈"
date: 2026-12-01
slug: rethinking-linux-async-io
tags: ["内核", "异步 I/O", "linux", "io_uring", "freebsd", "windows"]
---

## 一、一份二十年的期货合约

2002 年，Linux 内核有了自己的异步 I/O。
Ben LaHaise 的[实现][1]进了 2.5 开发树
（[LWN 当时的报道][2]）：io_submit 提交，
io_getevents 收割，一个线程即可驱动
大量 I/O，看上去很像样。

<!--more-->

早期的官方状态页上，维护者列有一份清单，
一栏"什么能用"，一栏"什么不能用"。
不能用的一栏里写着：不带 O_DIRECT 的
文件读写，不报错，
["quietly default to synchronous"][3]——
静悄悄地退化成同步，io_submit 会一直
等到磁盘完成 I/O 才返回。
[Suparna 的 README][4] 也是同样说法。

quietly 这个词用得很准。没有错误码，
没有警告，[man page][5] 里也查不到这条
限制。一个以为自己在做异步 I/O 的
程序，其实每次提交都在原地等磁盘。
程序无从知晓，文档也只字未提。

至于 POSIX AIO，glibc 的[实现][7]是
用户态线程池，[aio(7)][6] 里写得明白。
线程模拟的异步，并非内核异步。

其中有个两难。高性能 I/O 通常想要
两样东西：异步，和缓存。内核两样都有，
却长期无法同时提供：native AIO 的前提是
O_DIRECT——要异步，先弃 page cache；
应用若还想缓存，往往只得自行实现。
鱼与熊掌，长期不可得兼。
异步接口许下的，本是一份期货合约：
提交即返回，完成另行收割。
这份合约一订就是二十年：
O_DIRECT 那一半早已交割，
buffered 这一半，拖了近二十年，
才由 io_uring 交割。

## 二、满栈修路，一处断桥

奇怪的是，Linux I/O 栈并不缺异步代码。
block 层的 [bio][8] 天然异步，
经 bi_end_io 回调交付；
fs 层早就铺了 kiocb、aio、direct-I/O
路径这套[异步基础设施][10]，
[OLS 2003 的论文][9]里就有完整描述。
路修了满栈，桥却断在少数几个同步点上：
page lock、块映射读取、journal 事务。

2013 年的 [LSFMM 峰会][11]上，David Howells
提议把 I/O 拆成状态机，把 "semi-async"
做成 "completely async"。
Dave Chinner 的反应是数锁：层层嵌套，
回滚事务本身也要拿锁。Zach Brown 说，
没有捷径，任何解法都极其痛苦。
第二年，Christoph Hellwig 在[邮件列表][12]里
一句话点破了根因："Requiring the block mappings
to be entirely async is why we never went for
full buffered aio."

这里要分清两件事：给用户一个异步的
buffered I/O 接口，与把 buffered I/O 的
内核路径本身做成异步。Hellwig 说的是
后者：要栈内全异步，先得块映射全异步，
而这正是内核从没做出 full buffered aio
的原因。会阻塞的地方实在太多，
无从一一处理——[LWN 2017 年如是总结][13]。

于是有了一份二十年的徒劳编年史：
[fibrils][14]、threadlets、syslets、acall，
还有 AIO 原作者 2016 年推倒重来的
[内核线程版][15]。五种方案，零进主线。
工程界则各寻出路：[ScyllaDB 在 XFS 上
碰壁][16]，QEMU 和 PostgreSQL 的开发者
[退回线程池][17]。

也是 2016 年，Linus Torvalds 在那个
内核线程版的[帖子][18]里痛斥：
"the aio interface really is horrible crap.
Really really. ... I think it's unfixable."

原作者自己承认，连 O_DIRECT 路径
也可能会阻塞。接口修不好，
栈里的同步点一个没少。

## 三、静水摆渡

再看 FreeBSD。

VFS 以同步加锁为主：[vn_read/vn_write][21]
先拿 vn_lock，再同步调 VOP_READ/WRITE，
在调用线程里持锁执行到完成才返回。
读有一条页缓存快路径，命中即返回；
未命中仍回到锁内的同步调用。写还要
多两道手续：vn_start_write 在文件系统
挂起写入时阻塞等待，bwillwrite 限流。

aio 接口覆盖 buffered I/O 与 socket，
由[内核进程池][22]实现："The aio facility uses
kernel processes (also known as AIO daemons)..."
aiod 负责文件，soaiod 负责 socket，
进程数随负载增减，上下限与空闲回收
都由 sysctl 可调。

worker 里跑的是什么？[vfs_aio.c 的注释][40]
说得直白：文件请求用的是通用的
fo_read/fo_write，"which can block"，
阻塞还会饿死其他请求。只有 raw disk
经 aio_qbio 绕开 VFS 直达设备层，
真异步，不用内核进程；socket 另用一池，
并强制非阻塞。注释末尾写道：
"Ideally none of these requests would
block while executing."

异步与 cache 兼得，不是纸面上的偏好。
[SIGCOMM'17 的一篇论文][19]记下了
Netflix 在 FreeBSD 上的这段经历：他们
用 nginx 分发视频，每台服务器 192GB
内存，视频目录却大得多，buffer cache
命中率常低于一成。nginx 靠 sendfile
零拷贝喂网络；页不在
内存，这次调用就阻塞在磁盘 I/O 上，
而命中率只有一成，意味着绝大多数
请求都会阻塞；nginx 是事件驱动的，
worker 一旦阻塞便会阻塞其负责的全部连接，
使得吞吐大幅下降。对一家
把视频分发当主业的公司来说，这就是成倍
的服务器成本增长。为什么会这样？sendfile
的同步语义把取页与发送绑定在一次调用里，
不允许"先返回，页到了再发"。他们的
解法是把一次调用拆成可以异步衔接的
三步：SF_NODISKIO 让 sendfile 遇到
未缓存页直接返回 EBUSY，把探测交还
应用；应用以 aio_read 交由 worker 补页；
页到位再重试 sendfile。2016 年初，
Gleb Smirnoff 把更彻底的一步合入
FreeBSD 11：非阻塞 sendfile，syscall
先返回，数据事后放进 socket
（[sendfile(2) 手册][20]有载）。两段改造
均告成功，都没有把 VFS 异步化。

Linux 铺了二十年的异步基础设施，
buffered 写至今要文件系统逐个举手；
FreeBSD 的同步栈却在注释里写：
理想情况下，这些请求都不该阻塞。
水面平静。船照样过河。

## 四、新渡船，旧河道

2019 年，Linux [5.1][23] 合入 io_uring。
Jens Axboe 的[设计][24]很简单：SQ/CQ 两个
共享内存环，批量提交，批量收割；
不要求 O_DIRECT。能非阻塞完成的
操作内联完成，可能阻塞的操作 punt 给
内核线程池 io-wq。
还有两条免 syscall 的路：
IORING_SETUP_SQPOLL 让内核线程轮询
提交环，应用提交不必陷入内核；
IORING_SETUP_IOPOLL 以轮询代替中断
收割完成，面向超低延迟设备。
性能有实测为证：[论文微基准][24] polling 下
单核 1.7M 4k IOPS，同负载约为
libaio 两倍。

buffered I/O 亦有进展。read 自 [5.9][26]
起有了真异步路径：页缓存命中即内联
完成；未命中则武装页等待队列回调，
页解锁时重试拷贝——同样要文件系统
声明 FOP_BUFFER_RASYNC，意外慢路径
才落 io-wq。write 则不然。今天的[主线源码][25]里，
io_write 先检查文件系统是否声明
FOP_BUFFER_WASYNC；未声明则 -EAGAIN，
转入 io-wq，在 worker 中同步写。
异步 buffered 原来是文件系统逐个
显式声明的能力，未声明的一律交由 io-wq。
换言之，io_uring 交付的是接口那一面：
提交不阻塞，完成异步通知。栈内路径
本身——写是 worker 里的同步执行，
读是页解锁后的同步重试——并没有
变成全异步栈。

零拷贝路径连快路径都没有。io_uring
没有 sendfile op；splice/tee 无条件
REQ_F_FORCE_ASYNC，一律在 worker 里
[同步执行][27]，且不绑定固定 worker，
由空闲的 worker 接手；[注释][41]说
splice "may wait for its input for ever"，
绑死了会堵住一个 worker 的队列。do_sendfile 里
O_NONBLOCK 的传递被 #if 0 禁用，
[注释][28]写道："We need to debate whether
we can enable this or not."

二十年过去，能否启用非阻塞，
还在等一场辩论。

## 五、为谁辛苦为谁甜

这一切异步化，换来了什么？

有人研究过给 Linux 配备纯异步 I/O 栈，
即 [AIOS][29]——2019 年成均馆大学与
首尔国立大学的研究原型。它把 I/O 路径
里的同步操作——页分配、DMA 映射、
cache 索引——改成异步，与设备 I/O
重叠。收益主要在于延迟。但内核时间只占主流 NVMe
SSD 读延迟的 6.17%（论文 Figure 1
实测），收益空间的上限不高；
若应用采用 busy polling 模式，异步 I/O
栈基本没有收益——[论文实测][29]，小 I/O
下仅换用 busy polling 的延迟降幅，
已与整套 AIOS 相当。
然而其代价却不小：AIOS 为此重做了
页分配、DMA 映射与 cache 索引——
异步栈的代表作，为证明异步的收益，
先放弃了块层的 I/O 调度器。
这还只是一个研究原型。
主线 Linux 为异步化付出的，是第二节
那二十年的基础设施与修不完的 bug，
复制到每个文件系统、每种设备上。

把异步做彻底就能好吗？Windows NT
[从设计之初][36]就把 I/O 栈全异步：IRP、
overlapped I/O、[IOCP][31]
（[Schmidt 1997 年的分析][32]）。
异步不是后来补的课，是设计之初的母语。
从这方面来看微软的工程执行力倒是比开源界技高一筹。
但全异步栈却确实制造出了许多的 bug。
微软 I/O manager 的负责人 Nar Ganapathy
在 WDF 一书[前言][37]里写道：尽管异步、
可取消的 I/O 从设计之初就在系统里，
"大多数驱动并没有正确处理异步 I/O
与 I/O 取消"。母语说了十几年，
大多数驱动仍未写对。WDM 权威 Walter Oney
[断言更重][38]：旧式取消方案下，
"几乎没有人能写出接近无懈可击的
排队与取消逻辑"，连最好的算法都有
残留缺陷。这里要划清一条线：驱动与设备之间
的异步，任何系统都有——中断与 DMA
完成本就如此，那部分 bug 归不到
异步栈头上。归得到的是 IRP 生命周期
这套异步接口契约：请求在任意线程
上下文里完成，pending、completion、
cancel 的状态机和同步规则强加给
每一个驱动。Ganapathy 的结论正是
驱动模型太复杂，把同步负担推给了
驱动开发者。微软的解法，是再造一层
框架把这份负担接过去：WDF 为此而生，
开发者只写简单回调，IRP 生命周期那台
状态机交由框架托管；而取消异步请求，
正是开发者[调查][37]里公认最难缠、
最需要框架代劳的部分。难缠在哪？
取消与入队之间是竞态窗口，全系统
共用一把 cancel 自旋锁；驱动写错一步，
IRP 便陷入最长五分钟的既死又活状态，
完成前忘摘 cancel 回调，free 版内核
直接 bugcheck（[上][33]、[下][34]）。
一个自称异步为母语的系统，最后要靠
专门造出一套框架，才能把这门母语说得
不出错——**复杂度并未消失，只是从每个
驱动开发者，搬进了一层必须长期维护的框架**。
而即便如此，也没能兜住：微软研究院的
Static Driver Verifier [实测][39]扫描了
20 个 KMDF（WDF 的内核一支）官方采样驱动
——出自 KMDF 团队之手、经独立专家评审
——仍查出 12 个真 bug，多为 IRP
pending/completion 误用。框架为此而生，连它自己的示范
驱动都未能免俗。

再看收益这一面，其本质是并发深度带来的
流水线与并行，而非"异步"这一属性本身。
异步只是实现"深度大于 1"的一种手段；而
维持深度大于 1 并非只有异步一条路——一组
线程各自做同步 I/O，同样能让多个请求
同时在途，同样凑得出流水线。异步是并发的
使能者之一，不是并发的本源，更不是收益的
本源。

**收益在一个角落，代价却复制到每个人身上。**
出力不讨好，正是如此。

## 结语

复杂度由异步栈承担，而 buffered aio 新接口却出自线程池+同步栈。
重新思考之后，我的结论是：I/O 栈应尽量以
同步模式实现，只在必要之处使用异步模式，
如底层驱动面向硬件设备的那一段；上层的异步接口则用线程池实现。
在这一原则之下，具备异步实现的简单操作仍可让异步接口
直通异步实现，避免绕道线程池。

[1]: https://www.kernel.org/doc/ols/2002/ols2002-pages-260-264.pdf
[2]: https://lwn.net/Articles/2965/
[3]: https://lse.sourceforge.net/io/aio.html
[4]: https://www.kernel.org/pub/linux/kernel/people/suparna/aio/README
[5]: https://man7.org/linux/man-pages/man2/io_submit.2.html
[6]: https://man7.org/linux/man-pages/man7/aio.7.html
[7]: https://sourceware.org/cgit/glibc/plain/rt/aio_misc.c
[8]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/block/blk-core.c
[9]: https://www.kernel.org/doc/ols/2003/ols2003-pages-351-366.pdf
[10]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/fs/aio.c
[11]: https://lwn.net/Articles/548352/
[12]: https://lore.kernel.org/linux-fsdevel/20140919112612.GC4639@infradead.org/
[13]: https://lwn.net/Articles/724198/
[14]: https://lwn.net/Articles/219954/
[15]: https://lwn.net/Articles/671649/
[16]: https://marc.info/?l=linux-xfs&m=144422752822667&w=2
[17]: http://blog.vmsplice.net/2015/08/asynchronous-file-io-on-linux-plus-ca.html
[18]: https://lore.kernel.org/all/20160112011128.GC6033@dastard/T/
[19]: https://www.repository.cam.ac.uk/bitstreams/51fcf9b7-c7d8-4a00-b7a4-844ae5de9719/download
[20]: https://man.freebsd.org/cgi/man.cgi?query=sendfile&sektion=2
[21]: https://cgit.freebsd.org/src/plain/sys/kern/vfs_vnops.c
[22]: https://man.freebsd.org/cgi/man.cgi?query=aio&sektion=4&manpath=FreeBSD+14.3-RELEASE
[23]: https://kernelnewbies.org/Linux_5.1
[24]: https://kernel.dk/io_uring.pdf
[25]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/io_uring/rw.c
[26]: https://kernelnewbies.org/Linux_5.9
[27]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/io_uring/splice.c
[28]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/fs/read_write.c
[29]: https://www.usenix.org/system/files/atc19-lee-gyusun.pdf
[30]: https://arxiv.org/abs/2411.16254
[31]: https://learn.microsoft.com/en-us/windows/win32/fileio/i-o-completion-ports
[32]: https://www.dre.vanderbilt.edu/~schmidt/PDF/globalinternet.pdf
[33]: https://web.archive.org/web/2019id_/http://www.osronline.com/article.cfm?article=78
[34]: https://web.archive.org/web/2019id_/http://www.osronline.com/article.cfm?article=72
[36]: https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/tr-97-34.pdf
[37]: https://ptgmedia.pearsoncmg.com/images/9780735623743/samplepages/9780735623743.pdf
[38]: https://empyreal96.github.io/nt-info-depot/Windows-DDK/Programming.the.Microsoft.Windows.Driver.Model.2nd.Edition.pdf
[39]: http://www0.cs.ucl.ac.uk/staff/b.cook/pdfs/thorough_static_analysis_of_device_drivers.pdf
[40]: https://cgit.freebsd.org/src/plain/sys/kern/vfs_aio.c
[41]: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/io_uring/io_uring.c
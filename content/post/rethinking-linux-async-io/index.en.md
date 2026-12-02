---
title: "Rethinking the Linux Async I/O Stack"
date: 2026-12-01
slug: rethinking-linux-async-io
tags: ["kernel", "async I/O", "linux", "io_uring", "freebsd", "windows"]
---

## 1. A Twenty-Year Futures Contract

In 2002 the Linux kernel got an async I/O of its own. Ben LaHaise's
[implementation][1] landed in the 2.5 development tree ([as LWN
reported at the time][2]): submit with io_submit, reap with
io_getevents, and a single thread could drive a great deal of I/O. It
looked the part.

<!--more-->

On the early official status page the maintainer kept a list, one
column for "what works" and one for "what does not." In the second
column: file reads and writes without O_DIRECT do not raise an error —
they ["quietly default to synchronous"][3], slipping back into
synchronous mode without a sound, so io_submit keeps waiting until the
disk has finished the I/O before it returns. [Suparna's README][4]
said the same.

"Quietly" is exactly the right word. No error code, no warning, and
nothing about this limit in the [man page][5]. A program that believes
it is doing async I/O is in fact waiting on the disk at every single
submission. The program has no way to know, and the documentation
never mentions it.

As for POSIX AIO, glibc's [implementation][7] is a user-space thread
pool, as [aio(7)][6] states plainly. Async simulated by threads is not
kernel async.

Here lies a dilemma. High-performance I/O usually wants two things:
async, and caching. The kernel has both, yet for a long time could not
offer them together: the precondition for native AIO is O_DIRECT — to
get async, first give up the page cache; an application that still
wants caching usually has to build its own. For years you simply could
not have both. What the async interface promised was, in effect, a
futures contract: submit and return at once, reap the completion
later. That contract stood for twenty years. The O_DIRECT half was
delivered long ago; the buffered half dragged on for nearly two
decades, until io_uring finally delivered it.

## 2. Paved the Whole Stack, One Broken Bridge

The odd thing is that the Linux I/O stack is not short of async code.
The block layer's [bio][8] is async by nature, delivered through the
bi_end_io callback; the fs layer had long since laid down this [async
infrastructure][10] of kiocb, aio, and the direct-I/O path, all fully
described in the [OLS 2003 paper][9]. The road was paved the length of
the stack, yet the bridge broke at a handful of synchronous points:
the page lock, reading block mappings, journal transactions.

At the [2013 LSFMM summit][11], David Howells proposed breaking I/O
into a state machine and turning "semi-async" into "completely
async." Dave Chinner's reaction was to count locks: nested layer upon
layer, and rolling back a transaction takes locks of its own. Zach
Brown said there was no shortcut, that any solution would be
excruciating. The next year Christoph Hellwig named the root cause in
one line [on the mailing list][12]: "Requiring the block mappings to
be entirely async is why we never went for full buffered aio."

Two things must be kept apart here: giving the user an async buffered
I/O interface, and making the kernel path of buffered I/O itself
async. Hellwig meant the latter: to make the stack fully async you
must first make block mappings fully async — and that is exactly why
the kernel never built a full buffered aio. There are simply too many
places that can block to deal with them one by one, [as LWN summed it
up in 2017][13].

And so there is a twenty-year chronicle of futility: [fibrils][14],
threadlets, syslets, acall, and the AIO original author's 2016
start-from-scratch [kernel-thread version][15]. Five proposals, none
merged into mainline. Engineering found its own ways out: [ScyllaDB
hit a wall on XFS][16], and the developers behind QEMU and PostgreSQL
[fell back to thread pools][17].

Also in 2016, Linus Torvalds railed [in that very thread][18] on the
kernel-thread version: "the aio interface really is horrible crap.
Really really. ... I think it's unfixable."

The original author himself admitted that even the O_DIRECT path can
block. The interface could not be fixed, and not one synchronous
point in the stack went away.

## 3. Still Water, Ferry Still Crossing

Now look at FreeBSD.

Its VFS is mostly synchronous and lock-based: [vn_read/vn_write][21]
take vn_lock, then call VOP_READ/WRITE synchronously, holding the lock
in the calling thread until the operation completes and only then
returning. Reads have a page-cache fast path that returns on a hit; on
a miss they fall back to the synchronous call under the lock. Writes
carry two more formalities: vn_start_write blocks and waits while the
filesystem has writes suspended, and bwillwrite throttles.

The aio interface covers buffered I/O and sockets, implemented by a
[kernel process pool][22]: "The aio facility uses kernel processes
(also known as AIO daemons)..." aiod handles files, soaiod handles
sockets, and the number of processes rises and falls with load, with
the upper and lower bounds and idle reclaim all tunable via sysctl.

What runs inside the workers? [The comment in vfs_aio.c][40] is blunt:
file requests use the generic fo_read/fo_write, "which can block," and
blocking can even starve other requests. Only raw disk goes truly
async, bypassing the VFS straight to the device layer via aio_qbio,
with no kernel process needed; sockets use a separate pool and are
forced non-blocking. The comment ends: "Ideally none of these requests
would block while executing."

Getting async and caching together is no mere preference on paper. A
[SIGCOMM'17 paper][19] records Netflix's experience on FreeBSD: they
served video with nginx on machines with 192 GB of memory each, yet the
video catalog was far larger, and the buffer-cache hit rate was often
below one in ten. nginx feeds the network through zero-copy sendfile;
when a page is not in memory the call blocks on disk I/O, and with a
hit rate of only one in ten that means the vast majority of requests
block. nginx is event-driven, so once a worker blocks it blocks every
connection it is responsible for, and throughput falls sharply. For a
company whose main business is video delivery, that means server costs
going up several-fold. Why does this happen? sendfile's synchronous
semantics bind fetching the page and sending it into a single call,
with no room to "return first and send once the page arrives." Their
fix was to split that one call into three steps that can be chained
asynchronously: SF_NODISKIO makes sendfile return EBUSY at once on an
uncached page, handing the probing back to the application; the
application issues aio_read to let a worker fetch the page; once the
page is in place it retries sendfile. In early 2016 Gleb Smirnoff
merged the more thorough step into FreeBSD 11: non-blocking sendfile,
where the syscall returns first and the data is placed into the socket
afterward (documented in the [sendfile(2) man page][20]). Both changes
succeeded, and neither made the VFS async.

Linux spent twenty years laying async infrastructure, and to this day a
buffered write still needs each filesystem to raise its hand one by
one; FreeBSD's synchronous stack instead writes in a comment that,
ideally, none of these requests should block. The water is still. The
ferry still crosses.

## 4. New Ferry, Old Channel

In 2019 io_uring was merged into Linux [5.1][23]. Jens Axboe's
[design][24] is simple: two shared-memory rings, SQ and CQ, batched
submission and batched reaping; no O_DIRECT required. Operations that
can complete without blocking are completed inline; operations that
might block are punted to the kernel thread pool io-wq. There are also
two syscall-free paths: IORING_SETUP_SQPOLL has a kernel thread poll
the submission ring, so the application need not trap into the kernel
to submit; IORING_SETUP_IOPOLL replaces interrupts with polling to
reap completions, aimed at ultra-low-latency devices. The performance
has measurement behind it: in the [paper's microbenchmark][24] a single
core under polling reaches 1.7M 4k IOPS, about twice libaio under the
same load.

Buffered I/O made progress too. Reads have had a truly async path since
[5.9][26]: on a page-cache hit they complete inline; on a miss they arm
a page wait-queue callback and retry the copy once the page is unlocked
— again the filesystem must declare FOP_BUFFER_RASYNC, and only an
unexpected slow path falls to io-wq. Writes are another matter. In
today's [mainline source][25], io_write first checks whether the
filesystem declares FOP_BUFFER_WASYNC; if it does not, it returns
-EAGAIN and moves to io-wq, writing synchronously in a worker. Async
buffered turns out to be a capability that each filesystem declares
explicitly, and anything undeclared is handed to io-wq across the
board. In other words, what io_uring delivers is the interface side:
submission does not block, and completion is notified asynchronously.
The path inside the stack itself — writes run synchronously in a
worker, reads retry synchronously once the page is unlocked — has not
become a fully async stack.

The zero-copy path does not even have a fast path. io_uring has no
sendfile op; splice/tee are unconditionally REQ_F_FORCE_ASYNC and are
always [executed synchronously][27] in a worker, and they are not bound
to a fixed worker — whichever worker is free picks them up; the
[comment][41] says splice "may wait for its input for ever," and
binding it would clog one worker's queue. In do_sendfile the
propagation of O_NONBLOCK is disabled with #if 0, and the [comment][28]
reads: "We need to debate whether we can enable this or not."

Twenty years on, whether non-blocking can be enabled is still waiting
on a debate.

## 5. For Whom the Toil, For Whom the Sweetness

What has all this asynchrony bought?

Some have studied giving Linux a purely async I/O stack: [AIOS][29], a
2019 research prototype from Sungkyunkwan University and Seoul National
University. It turns the synchronous operations in the I/O path — page
allocation, DMA mapping, cache indexing — async, overlapping them with
device I/O. The gain is mostly in latency. But kernel time is only
6.17% of read latency on a mainstream NVMe SSD (measured in the paper's
Figure 1), so the ceiling on the available gain is not high; and if the
application already runs in busy-polling mode, the async I/O stack buys
essentially nothing — [as the paper measures][29], for small I/O the
latency reduction from switching to busy polling alone already matches
the whole of AIOS. Its cost, however, is far from small: AIOS had to
redo page allocation, DMA mapping, and cache indexing for this — and
this flagship of the async stack, to prove the benefit of async, first
gave up the block layer's I/O scheduler. And that is only a research
prototype. What mainline Linux has paid for asynchrony is the twenty
years of infrastructure and endless bug-fixing of Section 2,
replicated across every filesystem and every kind of device.

Would making async thorough fix it? Windows NT made the I/O stack fully
async [from the very start][36]: IRP, overlapped I/O, [IOCP][31] (see
[Schmidt's 1997 analysis][32]). Async was not a remedial course added
later; it was the mother tongue from day one. On this count,
Microsoft's engineering execution was a step ahead of the open-source
world. But the fully async stack did manufacture a great many bugs. Nar
Ganapathy, who ran Microsoft's I/O manager, wrote in the [foreword][37]
to the WDF book that "most drivers have not properly handled
asynchronous I/O and I/O cancellation, even though asynchronous,
cancelable I/O was designed into the operating system from the start."
The mother tongue had been spoken for over a decade, and most drivers
still got it wrong. The WDM authority Walter Oney [states it more
strongly][38]: under the old cancellation scheme, "Hardly anyone was
able to craft queuing and cancel logic that approached being
bulletproof," and even the best algorithms have a residual flaw. A line
must be drawn here: async between a driver and a device exists in every
system — interrupts and DMA completion have always worked that way, and
those bugs cannot be laid at the async stack's door. What can be laid
there is the async interface contract of the IRP lifecycle: a request
completes in an arbitrary thread context, and the state machine and
synchronization rules of pending, completion, and cancel are imposed on
every single driver. Ganapathy's conclusion is
precisely that the driver model is too complex, pushing the
synchronization burden onto driver developers. Microsoft's remedy was
to build yet another layer of framework to take that burden over: WDF
was born for this — developers write only simple callbacks, and the
IRP-lifecycle state machine is handed to the framework to manage; and
canceling an async request is exactly the part that a developer
[survey][37] found most intractable and most in need of the framework
doing it for them. Intractable how? Between cancel and enqueue there is
a race window, and the entire system shares a single cancel spinlock;
get one step wrong in a driver and the IRP falls into a
neither-dead-nor-alive state for up to five minutes, and forget to
remove the cancel callback before completion and a free build of the
kernel bugchecks outright ([part one][33], [part two][34]). A system
that claims async as its mother tongue ended up having to build a
dedicated framework just to speak that mother tongue without error —
**the complexity did not disappear; it only moved, out of every driver
developer and into a layer of framework that must be maintained for the
long haul**. And even that did not hold it: Microsoft Research's Static
Driver Verifier [scanned][39] 20 official KMDF (the kernel branch of
WDF) sample drivers — written by the KMDF team, reviewed by independent
experts — and still found 12 real bugs, mostly misuse of IRP
pending/completion. The framework was born for this, and even its own
sample drivers were not exempt.

Now the benefit side: its essence is the pipelining and parallelism
that concurrency depth brings, not the property of "async" itself.
Async is only one means of achieving "depth greater than 1"; and
keeping depth greater than 1 is not async's alone to offer — a set of
threads each doing synchronous I/O can just as well keep multiple
requests in flight and just as well assemble a pipeline. Async is one
enabler of concurrency, not the source of concurrency, and still less
the source of the benefit.

**The benefit sits in one corner; the cost is replicated across everyone.**
A thankless endeavor — exactly so.

## Conclusion

The complexity was borne by the async stack, yet the new buffered-aio
interface came out of a thread pool over a synchronous stack. After
rethinking it, my conclusion is this: build the I/O stack in synchronous
mode wherever possible, and use async only where it is genuinely
necessary — such as the bottom stretch where drivers face the hardware;
and build the upper-layer async interface with a thread pool. Under this
principle, a simple operation that already has an async implementation
can still let the async interface go straight through to that async
implementation, avoiding the detour through a thread pool.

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

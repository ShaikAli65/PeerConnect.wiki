# Concurrency in PeerConnect

Python provides three ways to execute code in concurrent manner
1. threading
2. multiprocessing
3. asyncio

Asyncio is the heart of high performance networking applications in python, this
allows python to work with multiple network resources in single thread.

Threading can be used to truly use CPU, but python GIL limits the execution to single
thread (one which is running interpreter)

Multiprocessing uses OS-Process primitives and acheives parallel processing

asyncio is used across PeerConnect, cause most of the times we just doing networking

## Different ways asynchronous programming is done and principles maintained

### Tasks
We are using asyncio from python stdlib to perform concurrent network IO.

Asyncio provides flexibility to spawn tasks and launch a virtual thread any where in the code,
however this leads to unaccountable, unattended task tree/forest that can be harder to debug.

* Every task spawn spawned should be owned by the one that is starting it (not by event loop ;)).

* Always wait for completion of every task that is spawned by you, may be somewhere else in the code
but should be awaited/joined on or before cleanup.

* Execeptions should never go unnoticed.
    - If a task failing is not a problem, then always log them properly (include traceback if neccessary) 

* Use `Taskgroup` wherever applicable when spawning tasks, and take ownership of that taskgroup at cleanup or when
finalizing.

> [!Note]
> Taskgroup will cancel all the tasks if one of the them fails with an error, this dramatic effect may not be
> needed all the times, you can use`.wrap_with_tryexcept` and suppress exception at a task level and log them properly


refer to these posts for a different view on how concurrency can be done safely
1. [Some thoughts on asynchronous API design in a post-async/await world](https://vorpus.org/blog/some-thoughts-on-asynchronous-api-design-in-a-post-asyncawait-world/)
2. [Notes on structured concurrency, or: Go statement considered harmful](https://vorpus.org/blog/notes-on-structured-concurrency-or-go-statement-considered-harmful/)

These provide a view on Structured Concurrency and how [trio](https://github.com/python-trio/trio) enforces these concepts, a library like asyncio. As a library trio is very strict in its principles on using 
concurrency using async/await in python.

* But we are using asyncio, so we have to restrict the usage of asyncio primitives to perform better concurrency.

_Consider `Task` as an event loop resource and every resource has some cost associated with it._

### FileIO
Never perform file IO on the main thread, always use a different thread for file read/write/open or anything else,
as these are blocking syscalls and may effect event loop performance.

[refer](https://github.com/ShaikAli65/PeerConnect/blob/dev/src/transfers/files/_fileio.py) for how async file IO 
is done in PeerConnect. (please create an [issue](https://github.com/ShaikAli65/PeerConnect/issues/new?template=bug_report.md) if you find anything wrong with a POC to assist your thought)

### NetIO
There are lot of primitives available in [net]() package, that perform asynchronous networking in PeerConnect. Use as
much as possible.

### CPU
There isn't much CPU heavy code in PeerConnect but it is recommended to use a [ProcessPoolExecutor](https://docs.python.org/3/library/concurrent.futures.html#concurrent.futures.ProcessPoolExecutor) with `loop.run_in_executor`, and try to 
reuse the same ProcessPoolExecutor as much as possible, this to prevent spawning of random processes, as these
are expensive OS Resources.


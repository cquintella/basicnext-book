# Appendix M: BNDispatch

[← Previous: Appendix L: BNFfi — C Foreign Function Interface](appendix_l_bnffi.md) · [Contents](toc.md)

`BNDispatch` is the Basic Next module for doing several things at once. It provides bounded queues, tasks, and synchronization primitives. [Chapter 15](15_concurrency.md) teaches it with complete programs. This appendix is the reference you keep open beside your editor: its members, its bounds, and its error codes. The normative contract is [`bndispatch.md`](https://github.com/cquintella/bnstd/blob/65788d37594c15264e1c07fd48f88b0a341b5709/language/0.7/bndispatch.md), and the `ASYNC`/`AWAIT` rules are in [`0.7.md`](https://github.com/cquintella/BasicNext/blob/v0.7.6/language/0.7/0.7.md#bounded-asyncawait).

```basic
IMPORT BNDispatch AS Dispatch
```

## Bounds

| Bound | Value |
| --- | --- |
| Workers of a `Concurrent` queue | 1 through 64 |
| Pending tickets per queue | 1024 |
| Queue threads of a program | 256, the workers of all its live queues together |
| Barrier parties | 1 through 64 |
| Semaphore permits | 1 through 1024 |
| Every `timeoutMs` argument | 1 through 60,000 milliseconds |

Every resource in the module has a fixed upper limit, and every wait has a timeout. Why? Unbounded concurrency fails in the worst way: slowly and far from the cause. A queue that accepts work faster than it finishes it grows until memory runs out, hours later. A wait with no timeout turns a lost message into a program that hangs forever with no error at all. With bounds, the same problems become an ordinary `Error` at the line that caused them.

The largest timeout, one minute, is deliberately short. If you need to wait longer, wait in a loop, so your program gets a chance to notice that something is wrong.

A value outside its bound is an `Error` (`INVALID_ARGUMENT`) at run time. A queue that would pass the 256 threads is `UNAVAILABLE`; close a queue you no longer need, and its threads are free again. An `AWAIT` timeout written as a literal outside 1 through 60,000 is the compile-time error `AWAIT_TIMEOUT`: when the compiler can see the mistake, it tells you before the program runs.

## Queue and Ticket

A *queue* holds work waiting to be done, and a pool of *workers* that take work from it. A *serial* queue has one worker, so its work runs in order, one item at a time. A *concurrent* queue has several workers, so items run at the same time.

When you submit a function to a queue, you get back a *ticket*: a receipt for work that has not finished yet. Later you hand in the ticket (with `Wait` or `AWAIT`) to collect the result.


| Member | Result | Rule |
| --- | --- | --- |
| `Queue.Serial()` | `Queue OR Error` | one worker |
| `Queue.Concurrent(workers)` | `Queue OR Error` | `workers` within bounds |
| `Queue.Auto()` | `Queue OR Error` | one worker per available processor, at most 64 |
| `queue.Async(Fn, args…)`, `ASYNC queue Fn(args…)` | `Ticket OR Error` | `CLOSED` on a closed queue; `SATURATED` when 1024 tickets are pending |
| `queue.Join(timeoutMs)` | `VOID OR Error` | waits until every ticket is done |
| `queue.Close(timeoutMs)` | `VOID OR Error` | cancels pending tickets, then waits for running ones; running work is not killed. After a `TIMEOUT` the queue stays closed, and you can call `Close` again to keep waiting |
| `ticket.Wait(timeoutMs)`, `AWAIT ticket(timeoutMs)` | `VOID OR Error` / `T OR Error` | the worker's result, or the failure below |
| `ticket.Cancel()` | `BOOLEAN OR Error` | `TRUE` when the ticket was pending and is now cancelled; `FALSE` when it already ran |
| `ticket.Error()` | `Error OR NA` | the `Error` the worker returned, unchanged; `NA` otherwise, also when a run-time diagnostic ended the worker |
| `ticket.Status()` | `INTEGER` | 0 pending, 1 running, 2 completed, 3 failed, 4 cancelled |
| `ticket.IsDone()` | `BOOLEAN` | completed, failed, or cancelled |
| `ticket.Close()` | `VOID` | releases the ticket and leaves its task as it is; `Wait`, `Cancel`, and `AWAIT` on it are then `CLOSED`, while `Status`, `IsDone`, and `Error` still answer |

Some of these rules deserve a comment.

The queue owns the work, and the ticket is only your receipt. If you throw the receipt away, the work is still done: `queue.Async(Fn)` whose ticket you do not keep still runs `Fn`, and `Join` waits for it. Closing a ticket is the same as throwing it away. Only `ticket.Cancel()`, `queue.Close`, and the end of the queue itself cancel work that has not started.

Tasks *start* in the order in which you submit them. With one worker they also end in that order. With several, a short task may end before a long one that started earlier.

`Close` does not kill running work. Stopping a task in the middle could leave a file half written or a lock held forever. So `Close` cancels only what has not started, and waits for the rest to finish on its own. When your program lets go of the last reference to a queue, the same thing happens, but with no time limit. Call `Close` with a timeout when you want to bound that wait.

A worker may not `Join` or `Close` its own queue (`INVALID_STATE`): it would wait for itself, forever. This is the simplest form of *deadlock*, and the module refuses it instead of letting the program hang.

## Synchronization

When tasks run at the same time, they sometimes need to coordinate. The module offers four classic tools, each for a different question:

- A **group** answers "are all of these jobs finished?". It is a counter: each job enters, each job leaves, and you wait for zero.
- A **barrier** answers "has everyone reached this point?". No caller continues until a fixed number of callers have arrived.
- A **semaphore** answers "how many may do this at once?". It holds a number of permits, for example to allow at most 4 simultaneous downloads.
- A **mutex** (mutual exclusion) answers "may I be the only one doing this?". It is a semaphore with a single permit, and it protects a piece of shared state.

Semaphores were invented by Edsger Dijkstra in the 1960s, and every operating system textbook since then has explained them. Basic Next uses the classic names on purpose, so what you learn here transfers to other systems.


| Member | Result | Rule |
| --- | --- | --- |
| `Group.New()` | `Group OR Error` | a counter starting at 0 |
| `group.Enter()` | `VOID` | adds 1 |
| `group.Leave()` | `VOID OR Error` | subtracts 1; `INVALID_STATE` when the count is 0 |
| `group.Wait(timeoutMs)` | `VOID OR Error` | waits until the count is 0 |
| `Barrier.New(parties)` | `Barrier OR Error` | `parties` within bounds |
| `barrier.Wait(timeoutMs)` | `BOOLEAN OR Error` | returns when `parties` callers have arrived: `TRUE` for the last to arrive, `FALSE` for the others. A timeout breaks the round: every caller waiting in it gets `TIMEOUT`, and the next call starts a new round |
| `Semaphore.New(permits)` | `Semaphore OR Error` | `permits` within bounds, all available |
| `semaphore.Acquire(timeoutMs)` | `VOID OR Error` | takes one permit, waiting while none is available |
| `semaphore.Release()` | `VOID OR Error` | returns one permit; `INVALID_STATE` when all `permits` are already available |
| `Mutex.New()` | `Mutex OR Error` | unlocked |
| `mutex.Lock(timeoutMs)` | `VOID OR Error` | waits while it is locked, including by the caller (not re-entrant) |
| `mutex.Unlock()` | `VOID OR Error` | `INVALID_STATE` unless the calling task holds the lock |

The mutex is *not re-entrant*: a task that already holds the lock and calls `Lock` again will wait for itself until the timeout. Some languages allow re-entrant locks, but they hide a design problem: code that takes the same lock twice usually does not know which state it is protecting. Basic Next makes that mistake visible as a `TIMEOUT` instead.

When several tasks wait for the same mutex or semaphore, nothing promises who goes next. A task that arrives later may be served first, so never build an order on it.

## Sharing between Tasks

The hardest bugs in concurrent programs are *data races*: two tasks change the same variable at the same time, and the result depends on luck. Basic Next avoids them by design.

A task runs on its own copy of the module and shares nothing with the code that submitted it. The only exception is the values of the `BNDispatch` classes passed to it as arguments, which name the same queue, ticket, or primitive in the worker. Since ordinary variables are never shared, two tasks cannot race on them, and the only shared things are the tools built for sharing. A queue, ticket, or primitive lives while some copy holds it. A task that ends while holding a `Mutex` unlocks it, so a task that returns early, or fails, cannot leave the lock held forever. A barrier counts calls to `Wait`, not holders. A group's count and a semaphore's permits belong to no task.

## Errors

When `AWAIT` itself fails, the error has `Domain` `CORE.Task`, with one of the codes below, as [chapter 15](15_concurrency.md#when-a-task-fails) explains. Every other `BNDispatch` failure has its own codes. When something goes wrong, test the `Code` of the `Error`. It is one of these constants of the module (`Dispatch.TIMEOUT` under `IMPORT BNDispatch AS Dispatch`). `Operation` names the member (`BNDispatch.Semaphore.Release`).

| Constant | Value | When |
| --- | ---: | --- |
| `INVALID_ARGUMENT` | 1 | A worker count, barrier parties, semaphore permits, or timeout outside its bound; an `AWAIT` into a type that is not the task's |
| `TIMEOUT` | 2 | `AWAIT`, `Wait`, `Join`, `Close`, `Acquire`, or `Lock` ran past its timeout |
| `CLOSED` | 3 | Submitting to a closed queue; waiting on, cancelling, or awaiting a closed ticket |
| `SATURATED` | 4 | The queue already holds 1024 pending tickets |
| `CANCELLED` | 5 | Waiting on a ticket that was cancelled |
| `TASK_FAILED` | 6 | The worker returned an `Error`; `Cause` carries its code and message, and `ticket.Error()` returns it unchanged. Also a worker that a run-time diagnostic ended, such as a division by zero; `Cause` carries the diagnostic |
| `INVALID_STATE` | 7 | `Group.Leave` at 0, `Semaphore.Release` with every permit available, `Mutex.Unlock` by a task that does not hold it, a queue joined or closed from its own worker |
| `UNAVAILABLE` | 8 | The system cannot provide the operation: no processor count for `Queue.Auto()`, a queue past the 256 threads or refused a thread by the system, no memory to copy a result |
| `STOPPED` | 9 | `AWAIT` of a task that ran `STOP`; `Message` names the stop code |

## With BNWeb

A `BNWeb` server runs its handlers one after another, unless you give it a queue: after `server.UseQueue(queue)`, called before the server starts, each request runs as one task of that queue. The rules of this appendix then apply to handlers: at most as many requests at once as the queue has workers, and no variable shared between them.

---

[Next: Appendix N: BNCompress →](appendix_n_bncompress.md)

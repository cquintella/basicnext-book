# Concurrency

[← Previous: Networking](14_networking.md) · [Contents](toc.md)

Every program we have written so far does one thing at a time. It finishes one statement, then starts the next. That is easy to understand, but it can be wasteful. A web server that handles one client at a time makes everyone else wait in line. A program that downloads ten files one after another spends most of its time doing nothing, just waiting for the network. And a modern computer has several processors, most of which sit idle while our program uses only one.

This chapter shows how a program can do several things at once. In Basic Next, this does not come from the core language. There are no *threads* in the language. Instead, concurrency comes from the `BNDispatch` module. A program creates a *queue* with a limited number of workers, submits named functions to it with `ASYNC`, and waits for each result with `AWAIT`. Every wait has a timeout, every queue has a size limit, and every failure arrives as an `Error`.

```basic
IMPORT BNDispatch AS Dispatch
```

## Concurrency and Parallelism

Two words are often used as if they meant the same thing, but they do not.

**Concurrency** is about how a program is *structured*. A concurrent program consists of several activities, called *tasks*, whose lifetimes overlap: one may start before another has finished.

**Parallelism** is about how a program *runs*. A program runs in parallel when several of its tasks execute at the very same instant, on different processors.

An everyday example helps. A cook preparing a meal has to boil pasta, fry onions, and set the table. A single cook can do all three *concurrently*: put the water on, chop onions while it heats, set the table while the pasta cooks. Only one thing happens at any instant, but the jobs overlap, and the meal is ready much sooner than if the cook stood and watched the water boil. That is concurrency without parallelism. With *two* cooks, two jobs can happen at the same instant: that is parallelism.

The same is true of programs. On a single processor, a concurrent program takes turns between its tasks. It does not compute faster, but it becomes more *responsive*: one task can wait for the network while another computes. On several processors, the same program can also run in parallel, and finish sooner.

### The Danger: Shared Data

Concurrency brings a kind of bug that sequential programs never have. Imagine two tasks that both add 1 to the same counter. Each one reads the counter, adds 1, and writes it back. If they happen to run at the same time, both may read the value 5, both compute 6, and both write 6. Two additions, but the counter only went up by one.

This is called a **race condition**: the result depends on the exact order in which the steps of the two tasks interleave. And because that order is different on every run, the bug may appear once in a thousand runs, never on your machine, and always during the demo.

The classic remedy is **mutual exclusion**. A *lock* (also called a *mutex*, short for "mutual exclusion") ensures that only one task at a time runs the piece of code that touches the shared data, called the *critical section* (Dijkstra, 1965). Think of the key to a single restroom: whoever holds the key goes in, and everyone else waits.

Locks solve one problem but create another: **deadlock**. Task A holds lock 1 and waits for lock 2. Task B holds lock 2 and waits for lock 1. Each waits for the other, forever. Picture two cars meeting on a narrow bridge, each refusing to back up.

### Basic Next's Approach: Share Nothing

There is a better way to avoid these bugs than being very careful with locks: do not share changeable data at all. Let each task work on its own data, and have tasks communicate only by passing messages through well-defined channels. Tony Hoare described this approach in 1978 in a famous paper, *Communicating Sequential Processes* (Hoare, 1978), and it has influenced many languages since, most visibly Go.

Basic Next is designed on this principle:

* Each task works on **its own copy** of the program's state.
* Tasks exchange values **only as arguments and results**.
* The few synchronization objects tasks *do* share (locks, semaphores, and so on) come from the library, and **every wait on them has a timeout**. A task waiting for a lock that is never released gets an error instead of hanging the whole program.

> **Design note: why no threads in the language?**
>
> Most languages offer *threads*: several flows of execution that share all of the program's memory. Threads are powerful, but sharing everything by default means that *any* variable could be the site of a race condition, and the compiler cannot help you find which. Decades of experience have shown that even experts get this wrong.
>
> Basic Next takes the opposite default: tasks share *nothing* unless you pass them a synchronization object on purpose. This follows two of its principles at once. *Low cognitive load*: when you read a task, you only have to think about its own data. And *small core, broad reach*: concurrency lives in a module, `BNDispatch`, which can grow and improve without changing the language.

## Tasks, Queues, and Tickets

Here are the three key ideas.

* A **task** is a call of a function that runs on its own, while the rest of the program goes on. The function is an ordinary `FUNCTION`: nothing in its declaration changes, and submitting it is what makes the task. Collecting its result always gives `T OR Error`, because running work in the background can always fail.
* A **queue** is a group of *workers* that run tasks. You decide how many workers it has.
* A **ticket** is what you get back when you submit a task. Like the ticket you get when you leave your coat at a cloakroom, you later hand it back to collect the result.

`queue.Async(Fn, args)` submits a task to a queue and returns a `Dispatch.Ticket OR Error`. `AWAIT(ticket, timeoutMs)` waits for the task to finish, at most `timeoutMs` milliseconds, and gives back its `T OR Error`:

```basic
IMPORT BNDispatch AS Dispatch

FUNCTION SumTo(limit AS INTEGER) AS INTEGER OR Error
    LET total AS INTEGER = 0
    FOR n AS INTEGER = 1 TO limit
        total += n
    END FOR
    RETURN total
END FUNCTION

FUNCTION Start() AS INTEGER
    CONST TIMEOUT_MS = 5000
    LET queue AS Dispatch.Queue OR Error = Dispatch.Queue.Concurrent(2)
    IF queue IS Error THEN
        PRINT "queue:", queue.Message
        RETURN 1
    END IF

    LET small AS Dispatch.Ticket OR Error = queue.Async(SumTo, 100)
    LET large AS Dispatch.Ticket OR Error = queue.Async(SumTo, 10000)
    IF small IS Error OR large IS Error THEN
        PRINT "submission failed"
        RETURN 1
    END IF

    LET first AS INTEGER OR Error = AWAIT(small, TIMEOUT_MS)
    LET second AS INTEGER OR Error = AWAIT(large, TIMEOUT_MS)
    IF first IS Error OR second IS Error THEN
        PRINT "a task failed"
        RETURN 1
    END IF
    PRINT first, second          // 5050 50005000

    small.Close()
    large.Close()
    LET closed AS VOID OR Error = queue.Close(TIMEOUT_MS)
    IF closed IS Error THEN
        RETURN 1
    END IF
    RETURN 0
END FUNCTION
```

Let us follow what happens.

1. `Queue.Concurrent(2)` creates a queue with two workers. (`Queue.Serial()` creates one with a single worker, so its tasks run one after another; `Queue.Auto()` creates one worker per available processor, as reported by `HOST.NumProcs` in [chapter 12](12_host.md).)
2. Two tasks are submitted. `queue.Async` returns immediately, without waiting, so `Start` gets its two tickets right away while the workers start computing.
3. `AWAIT(small, TIMEOUT_MS)` waits until the first task is done and gives its result. `AWAIT(large, TIMEOUT_MS)` does the same for the second. The two tasks may well have run at the same time, one on each worker.
4. Finally, the tickets and the queue are closed. `queue.Close` cancels any work that has not started yet, and waits for running work to finish. Running work is never killed in the middle, because a task stopped halfway might leave things in a broken state.

### What a Task May Receive and Return

A task runs on its own copy of the program's state and shares nothing with the code that submitted it. That is why there are strict limits on what can cross the boundary:

* **Arguments** may be scalars, `STRING`, the temporal types, and the `BNDispatch` classes themselves.
* **Results** may be `VOID`, `INTEGER`, `FLOAT`, `STRING`, or `BOOLEAN`.

A parameter of any other type, such as an object or a vector, is a `TYPE_MISMATCH`. Why? An object is shared by reference ([chapter 9](09_classes_and_interfaces.md)). If you could pass one to a task, two tasks would be holding the same object, and we would be right back to shared data and race conditions. The type rules close that door at compile time.

A task must also be a *named* function. There are no closures to submit ([chapter 5](05_functions.md)), which means a task can never secretly capture a variable from the code that started it.

## Output of a Task

A task may print. But since it shares nothing with the code that submitted it, not even the output stream, what it writes with `PRINT` and `EPRINT` is held back and passed on to the program's real output when an `AWAIT` collects the task:

```basic
FUNCTION Count(limit AS INTEGER) AS INTEGER OR Error
    PRINT "counting to", limit
    EPRINT "task warning: nothing to count past", limit
    RETURN limit
END FUNCTION

FUNCTION Start() AS VOID
    LET task AS Task OR Error = ASYNC(Count, 3)
    IF task IS Error THEN
        EPRINT "submission failed:", task.Message
        RETURN
    END IF
    PRINT "submitted"
    LET result AS INTEGER OR Error = AWAIT(task, 5000)
    IF result IS Error THEN
        EPRINT "task failed:", result.Message
        RETURN
    END IF
    PRINT "result:", result
END FUNCTION
```

```
submitted
counting to 3
task warning: nothing to count past 3
result: 3
```

Notice that `ASYNC(Count, 3)` has no queue. Without a queue, the task goes to the runtime's own built-in pool of workers, with no import needed, and you get back the built-in `Task` handle instead of a `Dispatch.Ticket`. That is handy for simple cases.

The output appears in a sensible order: "submitted" first, then the task's lines when `AWAIT` collects it. The rules are:

* **Within one task**, output keeps the task's own order, for standard output and standard error alike.
* **Between different tasks**, or between a task and the code that submitted it, there is no guaranteed order. Tasks run concurrently, so asking which printed "first" has no fixed answer.
* **Nothing is lost.** Output of a finished task that no `AWAIT` ever collected is passed on when the program ends.
* **Held output is limited** to the task's last 256 KiB. If a task writes more, its oldest lines are dropped first, and a line on standard error, written before the kept output, says how many bytes were dropped.

That last rule keeps a task that prints inside a long loop from eating unlimited memory. A task that printed 300 lines of 1,024 characters, about 300 KiB, is passed on as this line on standard error, followed by its last 255 lines:

```
46125 earlier bytes of output were dropped; the last 262144 bytes were kept
```

The lesson: use printing in a task for *messages*. A task that must produce a large amount of data should write it to a file ([chapter 13](13_files.md)) or return it as its result.

## When a Task Fails

A task can go wrong in more ways than an ordinary function call. The task itself can fail and return an `Error`. It can run `STOP`. It can make a mistake that would end an ordinary program, such as a division by zero. It can take too long. And the code that waits for it must be able to tell these cases apart, because each one calls for a different response.

Basic Next keeps the rule of [chapter 7](07_alternatives_and_errors.md): failures are values, not exceptions. Whatever goes wrong, `AWAIT` returns an `Error` instead of a result, and the program carries on. When `AWAIT` itself reports the failure, the error's `Domain` is `CORE.Task`, and its `Code` says what happened:

| Code | Value | When |
| --- | ---: | --- |
| `INVALID_ARGUMENT` | 1 | The timeout is outside 1 through 60,000, or the result has another type than the variable that receives it. |
| `TIMEOUT` | 2 | The task did not finish within the timeout. |
| `CLOSED` | 3 | The handle was closed. |
| `CANCELLED` | 5 | The task was cancelled before it started. |
| `TASK_FAILED` | 6 | The task returned an `Error`, or a run-time diagnostic ended it. The `Cause` carries the code and message. |
| `UNAVAILABLE` | 8 | There is no memory left to copy the result. |
| `STOPPED` | 9 | The task ran `STOP`. The `Message` names the stop code. |

Here are the outcomes you will meet most often, in one program: a task that succeeds, one that returns its own `Error`, one that divides by zero, one that stops, and one that is too slow for its timeout.

```basic
FUNCTION Parse(text AS STRING) AS INTEGER OR Error
    IF LEN(text) = 0 THEN
        RETURN NEW Error("Jobs", 1, "Jobs.Parse", "empty input", "the text has no characters")
    END IF
    RETURN LEN(text)
END FUNCTION

FUNCTION LeftOver(sweets AS INTEGER, children AS INTEGER) AS INTEGER OR Error
    RETURN sweets % children
END FUNCTION

FUNCTION Halt() AS INTEGER OR Error
    STOP 3
END FUNCTION

FUNCTION Spin(limit AS INTEGER) AS INTEGER OR Error
    LET total AS INTEGER = 0
    FOR n AS INTEGER = 1 TO limit
        total = (total + n) % 7
    END FOR
    RETURN total
END FUNCTION

FUNCTION Start() AS VOID
    LET good AS Task OR Error = ASYNC(Parse, "abc")
    LET bad AS Task OR Error = ASYNC(Parse, "")
    LET broken AS Task OR Error = ASYNC(LeftOver, 10, 0)
    LET halted AS Task OR Error = ASYNC(Halt)
    LET slow AS Task OR Error = ASYNC(Spin, 500000000)
    IF good IS Error OR bad IS Error OR broken IS Error OR halted IS Error OR slow IS Error THEN
        EPRINT "submission failed"
        RETURN
    END IF

    LET a AS INTEGER OR Error = AWAIT(good, 5000)
    IF a IS INTEGER THEN
        PRINT "good:", a
    END IF

    LET b AS INTEGER OR Error = AWAIT(bad, 5000)
    IF b IS Error THEN
        PRINT "bad:", b.Domain, b.Code, b.Cause
    END IF

    LET c AS INTEGER OR Error = AWAIT(broken, 5000)
    IF c IS Error THEN
        PRINT "broken:", c.Domain, c.Code, c.Cause
    END IF

    LET d AS INTEGER OR Error = AWAIT(halted, 5000)
    IF d IS Error THEN
        PRINT "halted:", d.Domain, d.Code, d.Message
    END IF

    LET e AS INTEGER OR Error = AWAIT(slow, 10)
    IF e IS Error THEN
        PRINT "slow:", e.Domain, e.Code, e.Message
    END IF
END FUNCTION
```

```
good: 3
bad: CORE.Task 6 worker error 1: empty input
broken: CORE.Task 6 DIVISION_BY_ZERO: Division by zero: % cannot use zero as its divisor.
halted: CORE.Task 9 task stopped with STOP 3
slow: CORE.Task 2 AWAIT timed out
```

The diagnostic of the broken task also appears on standard error, just as if it had ended the program.

Four points deserve attention.

**A `STOP` in a task does not stop the program.** In a single-threaded program, `STOP` ends everything ([chapter 4](04_control_flow.md)). In a task, it ends only that task's copy of the program, and the code that submitted it receives `STOPPED`. One broken task cannot bring down a server that runs a thousand others.

**A run-time diagnostic in a task does not stop the program either.** In `Start`, a division by zero prints its diagnostic and ends the program. In a task, it ends only that task: the diagnostic names the file and line to fix, and `AWAIT` returns `TASK_FAILED`. As with `STOP`, no `DESTRUCTOR` runs, because the task's whole copy of the program is thrown away. This is a safety net, not a way to handle errors. A task that expects a bad value should test it and return an `Error` of its own.

**A timeout does not cancel the task.** `AWAIT(slow, 10)` gives up waiting after 10 milliseconds, but the task keeps running in the background, because killing work in the middle could leave things half done. If you no longer need its result, cancel it with `ticket.Cancel()` (which works only if it has not started) or close its queue, which cancels everything still pending. Since a ticket keeps its result until it is closed, you can also simply `AWAIT` it again later with a longer timeout.

**The original error is not lost.** When a task returns an `Error`, `AWAIT` wraps it as `TASK_FAILED`, so you can always tell "the task failed" from "the waiting failed". The task's own error is kept in the `Cause`, and with a `Dispatch.Ticket`, `ticket.Error()` returns it unchanged, with its own `Domain` and `Code`.

> **Design note: why wrap the task's error at all?**
>
> Imagine a task that reads a file and fails with `FS.NOT_FOUND`. If `AWAIT` passed that error through unchanged, the code that waits could not tell whether the *file* was missing or whether something went wrong with the *waiting*. Both answers matter, and they lead to different actions: retry the task, or give up on it. Giving `AWAIT`'s own failures a domain of their own (`CORE.Task`) keeps the two layers apart, while `Cause` and `ticket.Error()` keep the inner story available to anyone who needs it.

A common pattern follows from all this. When a program starts several tasks and needs all of their results, it should await every ticket, collect the errors, and only then decide. Awaiting the first one, failing, and returning at once would leave the other tickets unclosed and their work still running with nobody waiting for it. Close what you open, even on the error path.

## Coordinating Tasks

Tasks share no state, but sometimes they must coordinate: take turns using a printer, wait until all of them have reached a certain point, limit how many use a resource at once. For this, `BNDispatch` provides synchronization objects: `Mutex`, `Semaphore`, `Group`, `Barrier`, as well as `Queue` and `Ticket`. These objects are the one exception to "share nothing". When you pass one to a task as an argument, the task receives the *same* object, not a copy, because sharing is its whole purpose.

Here two tasks take turns with one mutex:

```basic
IMPORT BNDispatch AS Dispatch

FUNCTION Report(name AS STRING, lock AS Dispatch.Mutex) AS VOID OR Error
    CONST LOCK_TIMEOUT_MS = 1000
    LET locked AS VOID OR Error = lock.Lock(LOCK_TIMEOUT_MS)
    IF locked IS Error THEN
        RETURN locked
    END IF
    PRINT "task", name, "holds the lock"
    RETURN lock.Unlock()
END FUNCTION

FUNCTION Start() AS VOID
    CONST TIMEOUT_MS = 5000
    LET lock AS Dispatch.Mutex OR Error = Dispatch.Mutex.New()
    LET queue AS Dispatch.Queue OR Error = Dispatch.Queue.Concurrent(2)
    IF lock IS Error OR queue IS Error THEN
        PRINT "setup failed"
        RETURN
    END IF
    LET a AS Dispatch.Ticket OR Error = queue.Async(Report, "a", lock)
    LET b AS Dispatch.Ticket OR Error = queue.Async(Report, "b", lock)
    IF a IS Error OR b IS Error THEN
        PRINT "submission failed"
        RETURN
    END IF
    LET first AS VOID OR Error = AWAIT(a, TIMEOUT_MS)
    LET second AS VOID OR Error = AWAIT(b, TIMEOUT_MS)
    IF first IS Error OR second IS Error THEN
        PRINT "a task failed"
    END IF
    PRINT "both done"
END FUNCTION
```

Either task may get the lock first, because they run concurrently. What each one prints is held until its `AWAIT`, so the lines appear in the order of the two `AWAIT`s, and `both done` is always last. `queue.Join` would also wait for both tasks, but it does not show what they printed: without an `AWAIT`, those lines would appear only when the program ends.

Look at `lock.Lock(LOCK_TIMEOUT_MS)`. Even taking a lock has a timeout. If something goes wrong and the lock is never released, the task gets an `Error` after one second instead of waiting forever. That turns a deadlock, the hardest kind of concurrency bug to find, into an ordinary error with a message.

Two more rules make locks safer:

* A mutex is **not re-entrant**: a task that already holds it cannot lock it again. Trying would mean waiting for itself.
* A task that **ends while holding a mutex releases it** automatically. A task that fails halfway through cannot leave a lock stuck forever.

## Bounds

Every resource in `BNDispatch` has an explicit limit, so that no program can exhaust the machine or wait forever by accident:

* A concurrent queue has 1 to 64 workers.
* The queues of a program have at most 256 workers together. A queue that would pass this limit is not created: you get `Dispatch.UNAVAILABLE`.
* A queue holds at most 1024 pending tickets. Submitting more returns `Dispatch.SATURATED`.
* Every timeout is between 1 and 60,000 milliseconds (one minute). An `AWAIT` timeout written as a literal outside that range is the compile-time error `AWAIT_TIMEOUT`.
* A wait that runs past its timeout returns an `Error` with `Code` `Dispatch.TIMEOUT`.
* A task's held output keeps at most its last 256 KiB.

Why a limit on the queue? Imagine a server that submits a task for every incoming request. If requests arrive faster than workers can handle them, an unlimited queue would grow until the machine ran out of memory. A limited queue says "no" early, with `SATURATED`, and the program can decide what to do, such as asking the client to try again later. Engineers call this *back-pressure*, and it is one of the keys to building systems that stay up under heavy load.

The classes, their members, and the error codes are listed in [Appendix M](appendix_m_bndispatch.md).

## Diagnostics Introduced in This Chapter

| Diagnostic | Raised when |
| --- | --- |
| `AWAIT_TIMEOUT` | An `AWAIT` timeout literal is outside 1 through 60,000 milliseconds. |
| `TYPE_MISMATCH` | A task parameter or result has a type a task cannot carry. |

## Summary

* **Concurrency** is about structure (tasks that overlap); **parallelism** is about execution (tasks running at the same instant).
* Shared, changeable data leads to **race conditions**; locks prevent them but risk **deadlock**. The safest approach is to **share nothing**.
* Basic Next has no threads. Concurrency comes from the `BNDispatch` module.
* A **task** is an ordinary named `FUNCTION`, returning `T` or `T OR Error`, that you submit. `queue.Async(Fn, args)` submits it to a queue (returning a **ticket**) and `ASYNC(Fn, args)` submits it to the built-in worker pool (returning a `Task`); `AWAIT(handle, ms)` waits for its result, a `T OR Error`.
* Tasks run on **their own copy** of the program's state. Only simple values cross the boundary, plus the `BNDispatch` synchronization objects, which are shared on purpose.
* A task's output is held and passed on when it is collected.
* When a task fails, `AWAIT` returns an `Error` in the `CORE.Task` domain: `TIMEOUT`, `TASK_FAILED` (the task's own error is kept), or `STOPPED`, among others. A `STOP` or a run-time diagnostic in a task ends only that task.
* **Every limit is explicit and every wait has a timeout**, so a stuck task produces an error, not a stuck program.

The next chapter turns from writing programs to a skill every programmer needs: finding out why a program does not do what you expected.

## References

- Dijkstra, E. W. (1965). *Cooperating Sequential Processes* (EWD 123). Technological University, Eindhoven. https://www.cs.utexas.edu/~EWD/transcriptions/EWD01xx/EWD123.html
- Hoare, C. A. R. (1978). Communicating Sequential Processes. *Communications of the ACM*, 21(8), 666–677. https://doi.org/10.1145/359576.359585

---

[Next: Debugging and Profiling →](16_debugging_and_profiling.md)

# The HOST

[← Previous: The Standard Library](11_standard_library.md) · [Contents](toc.md)

The standard library is written in Basic Next. But some things cannot be written in any programming language alone: reading the clock, printing in colour, starting another program, opening a file. These are services of the *operating system*, and a program can only get them by asking.

In Basic Next, there is exactly one way to ask: `HOST`, the language's single built-in doorway to the operating system. Each service, such as arguments, the clock, the console, random numbers, files, other programs, the environment, or the network, is a separate *capability* of `HOST`. This chapter covers the small capabilities. Files ([chapter 13](13_files.md)) and the network ([chapter 14](14_networking.md)) get chapters of their own.

## Programs, Processes, and the Operating System

When you run a program, the operating system loads it into memory, gives it resources, and lets it run. A running program is called a *process*. If you start the same program twice, you get two processes, each with its own memory.

A process on its own can only compute. Everything else, such as reading a file, opening a network connection, learning the time, or starting another program, it does by asking the operating system, which decides whether to grant the request.

The operating system also gives every process a little information when it starts:

* the **command-line arguments**, the words typed after the program's name;
* the **environment**, a set of named text variables, such as `PATH` or `HOME`, inherited from the process that started it.

When the process ends, it hands back an **exit status**, a small number that tells its parent whether it succeeded. By convention, 0 means success.

### Least Privilege and Capabilities

Access to the operating system is also a matter of security. A program that can read files can read *your* files. A program that can open network connections can send them somewhere.

In 1975, Jerome Saltzer and Michael Schroeder wrote down a set of design principles for secure systems that are still taught today. One of them is the *principle of least privilege*: every part of a system should have only the rights it needs for its job, and no more (Saltzer and Schroeder, 1975). Then, if something goes wrong, through a bug or an attack, the damage is limited to what that job could do anyway.

One way to apply this principle is with *capabilities*, an idea that goes back to Dennis and Van Horn (1966). A capability is like a key: it both identifies a resource and gives you the right to use it. A program can only touch what it holds a key for.

Basic Next organizes its access to the operating system in this spirit. Each kind of access is a separate capability of `HOST`, always written by name: `HOST.FileSystem`, `HOST.Net`, and so on. Because every use names its capability, the toolchain knows exactly which capabilities a program uses, just by reading it. A host running under a strict security policy can refuse a capability *before the program even starts*.

## Capabilities

Every capability can be written out in full, with no import at all:

```basic
FUNCTION Start() AS VOID
    LET now AS TIMESTAMP = HOST.Clock.Now()
    PRINT "Positive:", now > 0
END FUNCTION
```

```
Positive: TRUE
```

An import just gives a capability a shorter name. After `IMPORT HOST.Clock AS Clock`, `Clock.Now()` and `HOST.Clock.Now()` are exactly the same call. Most examples in this book import the capabilities they use, so the first lines of each file show at a glance what it is able to touch.

What counts is the *use* of a capability, not its import. A capability is used when the program names it, either as `HOST.Clock` or through an alias. An import that nothing ever uses does not count. The capabilities a program uses are the ones its host must provide, the ones its security policy controls, and the ones `bnc` links into the executable. A restricted host refuses a capability before `Start` runs, with `HOST_CAPABILITY_UNAVAILABLE`.

The outside world is unreliable, so most host operations can fail, and return `T OR Error`. The examples below test `IS Error` first and then use the narrowed value, just as in [chapter 7](07_alternatives_and_errors.md).

Here is the full list of capabilities:

| Capability | Usual alias | Use it for |
| --- | --- | --- |
| `HOST.Args` | none; read only in `Start` | command-line arguments |
| `HOST.Clock` | `IMPORT HOST.Clock AS Clock` | wall-clock time and elapsed time |
| `HOST.NumProcs` | none | sizing a worker pool |
| `HOST.Console` | `IMPORT HOST.Console AS CON` | clearing the screen, positioned text, colours, cursor control, screen read-back, window size |
| `HOST.Random` | `IMPORT HOST.Random AS R` | reproducible pseudorandom numbers |
| `HOST.FileSystem` | `IMPORT HOST.FileSystem AS FS` | reading and writing files ([chapter 13](13_files.md)) |
| `HOST.Exec` | `IMPORT HOST.Exec AS Exec` | running another program |
| `HOST.Env` | `IMPORT HOST.Env AS Env`; read only in `Start` | reading environment variables |
| `HOST.Config` | `IMPORT HOST.Config AS Config` | reading and updating the string registry in the HOST configuration |
| `HOST.NativeHandle` | `IMPORT HOST.NativeHandle AS NativeHandle` | base class for opaque native handle types in native library modules ([chapter 18](18_native_libraries.md)) |
| `HOST.Net` | `IMPORT HOST.Net AS Net` | addresses, name resolution, TCP, UDP, ping ([chapter 14](14_networking.md)) |

### Arguments and Environment Are Read Only in `Start`

`HOST.Args` and the reads of `HOST.Env` describe *how the process was started*. Basic Next allows them to be read in one place only: the body of `FUNCTION Start`. Reading them in any other function, in the same module or another, is the compile-time error `HOST_START_SCOPE`. `Start` reads the values and passes them to other functions as ordinary parameters.

> **Design note: why only in `Start`?**
>
> Imagine a function deep inside a program that quietly reads `HOST.Args[2]` to decide what to do. To understand that function, you need to know how the program was launched. To test it, you have to launch the whole program with the right command line. And if someone changes the order of the arguments, a function in a completely different file breaks.
>
> Requiring these reads in `Start` turns hidden inputs into visible ones. Every other function receives what it needs as parameters, so its signature tells the whole story, and you can test it simply by calling it with values of your own. Experienced programmers call this style *dependency injection*, and they usually have to impose it by discipline. Basic Next makes it the rule.

The precise contracts are in the language specification: [`host.md`](https://github.com/cquintella/BasicNext/blob/v0.7.6/language/0.7/host.md), [`console.md`](https://github.com/cquintella/BasicNext/blob/v0.7.6/language/0.7/console.md), [`host-exec.md`](https://github.com/cquintella/BasicNext/blob/v0.7.6/language/0.7/host-exec.md), [`host-net.md`](https://github.com/cquintella/BasicNext/blob/v0.7.6/language/0.7/host-net.md), and [`host-env.md`](https://github.com/cquintella/BasicNext/blob/v0.7.6/language/0.7/host-env.md).

### `HOST.Args`

`HOST.Args` holds the command-line arguments, and only the body of `FUNCTION Start` may read it. `HOST.Args[0]` is the full path of the program itself; the arguments you type after `--` follow it. `LEN(HOST.Args)` counts them all, including entry 0.

```basic
FUNCTION Start() AS INTEGER
    IF LEN(HOST.Args) < 2 THEN
        EPRINT "usage: greet NAME..."
        RETURN 2
    END IF
    FOR i AS INTEGER = 1 TO LEN(HOST.Args) - 1
        PRINT "Hello, " + HOST.Args[i] + "!"
    END FOR
    RETURN 0
END FUNCTION
```

```
$ bni run greet.bn
usage: greet NAME...
$ bni run greet.bn -- Ana Bia
Hello, Ana!
Hello, Bia!
```

Since `Start` returns an `INTEGER`, the usage case exits with status 2, telling the shell that something went wrong.

A helper function may not read the arguments itself:

<!-- bn-check: expect-error -->
```basic
FUNCTION Greeting() AS STRING
    RETURN "Hello, " + HOST.Args[1]
END FUNCTION

FUNCTION Start() AS VOID
    PRINT Greeting()
END FUNCTION
```

```text
error[HOST_START_SCOPE]: HOST read outside Start: HOST.Args and the HOST.Env reads are valid only in the body of FUNCTION Start
 --> greeting.bn:2:24
  |
2 |     RETURN "Hello, " + HOST.Args[1]
  |                        ^
  = cause: HOST.Args and the HOST.Env reads are valid only in the body of FUNCTION Start
  = help: read the value in Start and pass it on as a parameter
```

Read the `help` line: it tells you exactly what to do. `Start` should read the argument and pass it to `Greeting(name AS STRING)`. This is a good example of another Basic Next principle: *compilers are lovely teachers*. An error message should not only stop you, it should show you the better way.

### `HOST.Clock`

The clock gives you two different kinds of time, for two different jobs.

* `Clock.Now()` returns a `TIMESTAMP`: milliseconds since 1970-01-01T00:00:00Z. Use it when you need to know *what time it is*.
* `Clock.Timer()` returns nanoseconds, as an `INT64`, from some unspecified starting point. It never goes backwards. Use it to measure *how long something took*.

Why two? Because the wall clock can jump. The computer may adjust it to match an internet time server, or a user may change it by hand. If you measure a duration with `Now` and the clock jumps backwards in the middle, you get a negative time. `Timer` is guaranteed never to decrease, so differences between two `Timer` values are always sensible. A `Timer` value on its own, however, means nothing: it is not a date.

```basic
IMPORT HOST.Clock AS Clock

FUNCTION Start() AS VOID
    LET now AS TIMESTAMP = Clock.Now()
    PRINT "Now:", now

    LET started AS INT64 = Clock.Timer()
    LET total AS INTEGER = 0
    FOR i AS INTEGER = 1 TO 100000
        total = total + i % 7
    END FOR
    LET elapsed AS INT64 = Clock.Timer() - started
    PRINT "Loop result:", total
    PRINT "Elapsed (ns) > 0:", elapsed > 0
END FUNCTION
```

```
Now: 1790534062927
Loop result: 300000
Elapsed (ns) > 0: TRUE
```

### `HOST.NumProcs`

`HOST.NumProcs()` returns the number of logical processors available to the process. Inside a container that limits the number of processors, it respects that limit when the host reports it. It is the right number to use when deciding how many workers to start ([chapter 15](15_concurrency.md)). It returns `INTEGER OR Error`, so a careful program keeps a fallback:

```basic
FUNCTION Start() AS VOID
    LET found AS INTEGER OR Error = HOST.NumProcs()
    LET workers AS INTEGER = 1
    IF found IS Error THEN
        PRINT "Processor count unavailable:", found.Message
    ELSE
        workers = found
    END IF
    PRINT "Workers:", workers
END FUNCTION
```

### `HOST.Console`

#### Standard Output and Standard Error

`PRINT`, `EPRINT`, and `INPUT()` are part of the language itself and need no capability. But to use them well, you need to know that every process has *two* output streams.

* **Standard output** carries the program's *results*.
* **Standard error** carries messages *about the run*: warnings, errors, and usage text.

Why two? Because results are often redirected to a file or piped into another program, as in `myprog > results.txt`. If error messages went to the same place, they would be mixed into the results, and the user would never see them. With a separate stream, the messages still reach the screen while the results go to the file. This convention comes from Unix (Kernighan and Pike, 1984) and is now used almost everywhere.

`PRINT` writes to standard output. `EPRINT` formats its values exactly the same way, but writes them to standard error:

```basic
FUNCTION Start() AS VOID
    PRINT "step 1"
    EPRINT "warning:", 42, "items skipped"
    PRINT "step 2"
END FUNCTION
```

In a terminal, where both streams appear together, the lines come out in the order the program wrote them:

```
step 1
warning: 42 items skipped
step 2
```

If you redirect standard error away (`2>/dev/null`), you see only `step 1` and `step 2`. If you redirect standard output away (`>/dev/null`), you see only the warning.

The order is preserved because of how the two streams are written. `PRINT` output is *buffered*: it is collected in memory and handed to the operating system in larger chunks, because one system call per line would be slow. `EPRINT` output is not buffered, and before `EPRINT` writes anything, it first flushes out everything `PRINT` has collected. So a message on standard error can never overtake the results printed before it. That is why the `HOST.Args` example uses `EPRINT` for its usage message.

Where `EPRINT` text ends up depends on what is running the program:

| Host | `EPRINT` text goes to |
| --- | --- |
| `bni run`, a program built by `bnc` | the process's standard error |
| `bnr` | its standard error, apart from the `PRINT` output |
| `bni eval --session` | the `"stderr"` field of the turn's answer; `PRINT` fills `"stdout"` |
| `bni dap` (the debugger) | an `output` event of category `stderr` ([chapter 16](16_debugging_and_profiling.md)) |
| Jupyter kernel | a `stderr` stream message |

In an interactive session (in `bnr`, `bni eval --session`, or a Jupyter cell), each turn holds what it prints until the turn ends. Each of the two streams keeps at most the last 256 KiB of a turn. If a turn prints more, the oldest lines are dropped first, and the output begins with a line saying how many bytes were dropped. Output written by a task follows the same limit ([chapter 15](15_concurrency.md)). A program run with `bni run` or built with `bnc` writes its output directly, with no such limit.

#### Screen Control

`HOST.Console` adds what `PRINT` cannot do: clearing the screen, writing at a position, colours, hiding the cursor, drawing a whole frame at once, and reading back what is on the screen. With these you can build text-mode games, dashboards, and progress displays.

| Method | Needs a terminal (TTY) |
| --- | --- |
| `Cls()` — clear the screen, reset colours, and move the cursor home | no |
| `Cls(color)` — set the background colour (`UINT32`), clear the screen with it, and move the cursor home | no |
| `Beep()` — flush buffered console output and ring the terminal bell | no |
| `HideCursor()` — hide the terminal cursor (restored on exit) | no |
| `ShowCursor()` — show the terminal cursor | no |
| `Flush()` — flush buffered `HOST.Console` output to standard output as one frame | no |
| `SetForeground(color)` — set the persistent foreground colour (`UINT32`) | no |
| `PrintAt(column, row, text)` — write at a 1-based position, no newline | yes |
| `PrintAt(column, row, text, color)` — write at a 1-based position with a one-call foreground colour (`UINT32`) | yes |
| `ReadAt(column, row)` — return the 1-character `STRING` at a 1-based cell from the shadow screen buffer | yes |
| `NumCols()`, `NumRows()` — current window size in cells | yes |
| `NumColors()` — supported terminal colour count (`0`, `16`, `256`, or `16777216`) | yes |

```basic
IMPORT BNPallet AS Color
IMPORT HOST.Console AS CON

FUNCTION Start() AS VOID
    CON.HideCursor()
    CON.Cls(Color.NAVY)
    CON.SetForeground(Color.WHITE)

    LET title AS STRING = "Basic Next"
    LET column AS INTEGER = (CON.NumCols() - LEN(title)) DIV 2 + 1
    CON.PrintAt(column, 1, title, Color.GOLD)
    CON.PrintAt(1, 3, "Window size:")
    CON.Flush()

    LET first AS STRING = CON.ReadAt(column, 1)
    CON.ShowCursor()
    PRINT
    PRINT CON.NumCols(), "x", CON.NumRows(), "colors:", CON.NumColors(), "first:", first
    CON.Beep()
END FUNCTION
```

In an 80×24 terminal with full colour, this program clears the screen to navy, centres `Basic Next` in gold on row 1 (at column `(80 - 10) DIV 2 + 1 = 36`), shows the frame, reads back `"B"` from cell (36, 1), brings back the cursor, and prints `80 x 24 colors: 16777216 first: B`.

What if standard output is not a terminal, because it has been redirected to a file or a pipe? Then there is no screen, no window size, and no position. `HideCursor`, `ShowCursor`, `Cls`, `SetForeground`, `Flush`, and `Beep` still run (their output simply goes to the file), but the first call to `NumCols`, `NumRows`, `NumColors`, `PrintAt`, or `ReadAt` stops the program:

```
error[HOST_CAPABILITY_UNAVAILABLE]: window size requires a TTY
```

Some details worth knowing:

* **No wrapping or clipping.** `PrintAt` at a position outside the window, or with text that would run past the right edge, is `INDEX_OUT_OF_BOUNDS`. Silently cutting the text would hide a bug in your layout.
* **`ReadAt` reads a memory copy.** Terminals cannot be asked what they display, so the runtime keeps a *shadow buffer*: an in-memory copy of everything `PrintAt` has written. `ReadAt` returns the character from that copy, or `" "` if the cell has not been written since the last `Cls`.
* **Screen positions start at 1.** Columns and rows count from 1, as terminals do, while string and vector indexes count from 0. The two conventions are deliberate and are not interchangeable: positions on a screen are cells you count, indexes are distances from a start.
* **Colours are `UINT32` values** of the form `0x00RRGGBB`, the same as the constants in `BNPallet` ([chapter 11](11_standard_library.md#bnpallet)). Any value above `0x00FFFFFF` stops the program with `OUT_OF_RANGE`. If the terminal supports fewer than 16,777,216 colours, the runtime picks the nearest of its 256 or 16 colours automatically. If it supports none (for example, when the `NO_COLOR` environment variable is set), colour is simply left out.
* **Output is drawn in frames.** Console output is collected in memory and written when you call `Flush()`, when the buffer reaches 64 KiB, or before any `PRINT`, `EPRINT`, `INPUT()`, or `Beep()`. Drawing a whole frame at once avoids flicker.
* **Cleanup is automatic.** When the program ends, normally or not, the runtime flushes pending output and restores the cursor and the terminal's default colours.

### `HOST.Random`

Computers are deterministic machines: given the same input, they do the same thing. So how can they produce random numbers? Usually, they do not. A *pseudorandom number generator* produces a sequence of numbers that *look* random but are computed by a formula from a starting value called the *seed*. The same seed always gives the same sequence.

That sounds like a weakness, and for security it is. But for simulations, games, and tests it is a great strength: a run can be repeated exactly, which makes bugs reproducible.

`R.Random()` returns a `FLOAT` from 0 up to, but not including, 1. `R.Seed(n)` sets the seed, and the same seed gives the same sequence under both `bni` and `bnc`. Without `Seed`, each run starts from a different state.

```basic
IMPORT HOST.Random AS R

FUNCTION RollDie() AS INTEGER
    RETURN (R.Random() * 6.0) AS INTEGER + 1
END FUNCTION

FUNCTION Start() AS VOID
    R.Seed(42)
    PRINT RollDie(), RollDie(), RollDie()
    R.Seed(42)
    PRINT RollDie(), RollDie(), RollDie()
END FUNCTION
```

```
3 6 6
3 6 6
```

Look at how `RollDie` works. `R.Random()` gives a number in [0, 1). Multiplying by 6 gives [0, 6). Converting to `INTEGER` cuts off the fraction, giving 0 to 5. Adding 1 gives a die roll from 1 to 6.

Because its numbers are predictable to anyone who knows the seed, `HOST.Random` must never be used for keys, tokens, or passwords. For anything related to security, use the `BNCrypto` module ([Appendix K](appendix_k_bncrypto.md)).

### `HOST.Exec`

`Exec.Run(program, args)` starts another program, waits for it to finish, and returns an `Exec.Result` with three fields: `ReturnCode`, `Stdout`, and `Stderr`. The program is found through the `PATH` environment variable, or given as a path. The child's standard input is closed.

There are two kinds of outcome, and it is important to tell them apart:

* **The program ran.** You get a `Result`, *even if the program reported failure* with a non-zero code. Only the program knows what its codes mean, so it is up to you to interpret them.
* **The program could not be run at all.** It does not exist, the host refused, it took longer than the time limit (60 seconds by default), or it printed more than 16 MiB on one stream. Then you get an `Error`.

```basic
IMPORT HOST.Exec AS Exec

FUNCTION Report(program AS STRING, argument AS STRING) AS VOID
    LET args AS STRING[1] = [argument]
    LET result AS Exec.Result OR Error = Exec.Run(program, args)
    IF result IS Error THEN
        PRINT program, "could not run:", result.Message
        RETURN
    END IF
    PRINT program, argument, "returned", result.ReturnCode
    PRINT "  stdout:", result.Stdout
    PRINT "  stderr:", result.Stderr
END FUNCTION

FUNCTION Start() AS VOID
    Report("uname", "-s")
    Report("ls", "/no/such/dir")
    Report("no-such-program", "x")
END FUNCTION
```

On macOS:

```
uname -s returned 0
  stdout: Darwin

  stderr:
ls /no/such/dir returned 1
  stdout:
  stderr: ls: /no/such/dir: No such file or directory

no-such-program could not run: No such file or directory (os error 2)
```

The three calls show the three cases: success, a program that ran and reported failure, and a program that could not run. The captured text includes the child's own final newline, which is why there is a blank line after `Darwin`. `Run` accepts a vector of `STRING` arguments of any length. Restricted security policies deny `HOST.Exec` entirely.

> **Design note: why no shell?**
>
> Many languages run other programs through a *shell*, the command interpreter you type into. That means the whole command is one string, which the shell then splits into words, expands wildcards in, and interprets special characters in. Now suppose part of the command comes from a user, such as a file name. If the user types `report.txt; rm -rf ~`, the shell sees *two* commands, and runs both. This attack is called *shell injection*, and it has caused countless security breaches.
>
> `HOST.Exec` never uses a shell. Each argument is passed to the program exactly as written, as a separate item. A file name containing `;` or `*` is just a strange file name, nothing more. There is no quoting to get right, so there is no quoting to get wrong.

### `HOST.Env`

`Env.Get(name)` and `Env.Has(name)` read the environment variables of the running process. The surface is strictly read-only: you cannot change or remove variables, and you cannot list them all. Like `HOST.Args`, these two reads are valid only in the body of `Start`, although the import itself may appear in any module.

The `host_start.bn` example reads a name from `HOST.Args` and checks `HOST.Env.Has("BN_GREETING")` in `Start`. It reads the greeting through the alias `Env.Get`; the full name `HOST.Env.Get` makes the same call. If the variable is absent, the example writes a warning with `EPRINT` and sends a default greeting to standard output. [Complete example](https://github.com/cquintella/BasicNext/blob/v0.7.6/examples/host_start.bn).

```basic
IMPORT HOST.Env AS Env

FUNCTION Start() AS VOID
    LET present AS BOOLEAN OR Error = Env.Has("USER")
    IF present IS Error THEN
        PRINT "environment unavailable:", present.Message
        RETURN
    END IF
    IF present THEN
        LET username AS STRING OR Error = Env.Get("USER")
        IF username IS STRING THEN
            PRINT "Current user:", username
        END IF
    END IF
END FUNCTION
```

Both calls return an alternative, because reading the environment is a host service that can fail. Notice the consequence for `Has`. It returns `BOOLEAN OR Error`, and a condition must be a plain `BOOLEAN` ([chapter 4](04_control_flow.md)), so `IF Env.Has("USER") THEN` is rejected with `TYPE_MISMATCH`. Testing `IS Error` first, and returning, narrows `present` to `BOOLEAN` for the rest of the function. That is what allows the second `IF`.

`Get` returns an `Error` in these cases:

* `Env.NOT_SET`: the variable does not exist.
* `Env.INVALID_NAME`: the name is empty, or contains `=` or a NUL byte.
* `Env.INVALID_UTF8`: the variable's value is not valid UTF-8 text.
* `Env.POLICY_DENIED`: the security policy forbids reading the environment (`host.env.mode = "deny"` in `bnconfig.toml`).

These error codes are just constant *values*, not reads, so any function may compare against them. That gives a clean way to split the work: `Start` reads the variable, and a helper interprets the result:

```basic
FUNCTION Describe(user AS STRING OR Error) AS STRING
    IF user IS Error THEN
        IF user.Code = HOST.Env.NOT_SET THEN
            RETURN "USER is not set"
        END IF
        RETURN "environment unavailable: " + user.Message
    END IF
    RETURN "Current user: " + user
END FUNCTION

FUNCTION Start() AS VOID
    PRINT Describe(HOST.Env.Get("USER"))
END FUNCTION
```

With `USER` set to `ana`, the program prints `Current user: ana`; without it, `USER is not set`. Moving the `Env.Get` call into `Describe` would be a `HOST_START_SCOPE` error. And notice the benefit: `Describe` can now be tested with any value you like, without touching the real environment.

### `HOST.Config`

Programs often need settings that an operator, not the programmer, decides: a project name, a server address, a feature switch. A *configuration registry* stores such named values outside the program. In Basic Next, they are strings in the `[registry]` table of the HOST configuration file.

Put the following in a file named `bnconfig.toml`, and set the environment variable `BN_HOST_CONFIG` to its path before running the program. With `bni run` you can also name it with `--config bnconfig.toml`. A file that is not named in one of these two ways is not read.

```toml
[registry]
"project.name" = "Basic Next"
```

```basic
IMPORT HOST.Config AS Config

FUNCTION Start() AS VOID
    LET name AS STRING OR Error = Config.Get("project.name")
    IF name IS Error THEN
        PRINT name.Message
        RETURN
    END IF
    PRINT name
END FUNCTION
```

The program prints `Basic Next`. The dot is part of the key `project.name`, which is why the key is in quotes in the TOML file. Keys are case-sensitive, and values are always strings, possibly empty.

Writing to the registry is more sensitive than reading, so it must be switched on explicitly. To use `Set`, add this table to the same file. The host's file-system policy must also permit the write.

```toml
[host.registry]
write = true
```

```basic
IMPORT HOST.Config AS Config

FUNCTION Start() AS VOID
    LET result AS VOID OR Error = Config.Set("project.name", "Basic Next CLI")
    IF result IS Error THEN
        PRINT result.Message
        RETURN
    END IF
    PRINT "Saved project name."
END FUNCTION
```

Notice the type `VOID OR Error`. `Set` has no result to give back when it succeeds, but it can still fail, and the type says exactly that.

A successful `Set` keeps the rest of the file intact: other settings, comments, and other keys, even when several processes write at the same time. Running the first example again now prints `Basic Next CLI`. If the configuration path is a symbolic link, `Set` updates the file it points to (when the policy allows), and the link itself stays in place.

| Error code | When it is returned |
| --- | --- |
| `Config.INVALID_KEY` | `Get` or `Set` receives an empty key. |
| `Config.NOT_FOUND` | `Get` looks up a key that is absent. |
| `Config.POLICY_DENIED` | `Set` lacks explicit file selection, write authorization, or filesystem permission. |
| `Config.IO_ERROR` | An I/O failure prevents the read or write. |

### Interpreter and Compiler Support

Both `bni` and `bnc` support every capability in this chapter. In both, `R.Random()` works with or without an earlier `R.Seed`.

## Diagnostics Introduced in This Chapter

| Diagnostic | Raised when |
| --- | --- |
| `HOST_CAPABILITY_UNAVAILABLE` | The host refuses a capability the program uses, or an operation needs a terminal and standard output is not one. |
| `HOST_START_SCOPE` | `HOST.Args`, `Env.Get`, or `Env.Has` is read outside the body of `FUNCTION Start`. |
| `INDEX_OUT_OF_BOUNDS` | `PrintAt` or `ReadAt` accesses a cell outside the window, or `PrintAt` text runs past the right edge. |
| `OUT_OF_RANGE` | `Cls(color)`, `SetForeground(color)`, or 4-argument `PrintAt` receives a colour value above `0x00FFFFFF`. |
| `TARGET_UNSUPPORTED_HOST` | `bnc` cannot compile a host operation for the target. |
| `CONFIG_INVALID` | The selected HOST configuration cannot be read or contains invalid TOML, `[host.libraries]` roots, or registry values. Execution stops before `Start`. |

## Summary

* `HOST` is the only path from a Basic Next program to the operating system. Each service is a separate **capability**, named wherever it is used, so the toolchain and the host always know what a program can touch. This follows the **principle of least privilege**.
* Host operations that can fail return `T OR Error`.
* Command-line arguments and environment variables are read **only in `Start`**, which passes them on as parameters. This keeps every other function testable.
* `PRINT` writes results to **standard output**; `EPRINT` writes messages to **standard error**. They stay in program order.
* `HOST.Clock` gives wall-clock time (`Now`) and a steady timer for durations (`Timer`).
* `HOST.Console` controls the screen, colours, and cursor; it needs a real terminal for positions and sizes.
* `HOST.Random` gives *reproducible* pseudorandom numbers. Never use it for security.
* `HOST.Exec` runs other programs **without a shell**, so arguments cannot be misinterpreted.
* `HOST.Env` reads environment variables; `HOST.Config` reads and writes a configuration registry.

The next chapter covers the capability that almost every program needs sooner or later: files.

## References

- Dennis, J. B., and Van Horn, E. C. (1966). Programming Semantics for Multiprogrammed Computations. *Communications of the ACM*, 9(3), 143–155. https://doi.org/10.1145/365230.365252
- Kernighan, B. W., and Pike, R. (1984). *The UNIX Programming Environment*. Prentice Hall.
- Saltzer, J. H., and Schroeder, M. D. (1975). The Protection of Information in Computer Systems. *Proceedings of the IEEE*, 63(9), 1278–1308. https://doi.org/10.1109/PROC.1975.9939

---

[Next: Files →](13_files.md)

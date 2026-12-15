# The HOST

[← Previous: The Standard Library](11_standard_library.md) · [Contents](toc.md)

A program reaches the operating system only through `HOST`, the one built-in interface of the language. Each part of the system — arguments, the clock, the console, random numbers, files, processes, the environment, the network — is a separate *capability*. This chapter covers the small capabilities; files ([chapter 13](13_files.md)) and the network ([chapter 14](14_networking.md)) have chapters of their own.

## Programs, Processes, and the Operating System

A running program is a *process*: an instance of the program that the operating system has loaded, given memory, and scheduled to run. Everything a process can do beyond computing — read a file, open a network connection, learn the time, start another program — it does by asking the operating system, which decides whether to grant the request. The operating system also hands every process a small amount of information when it starts: the *command-line arguments* typed after the program's name, and the *environment*, a set of named text variables such as `PATH` or `HOME` inherited from the process that started it. When the process ends, it returns an *exit status*, a small integer by which it tells its parent whether it succeeded; by convention `0` means success.

Access to the operating system is also a question of security. The *principle of least privilege* holds that every part of a system should operate with the smallest set of rights its task requires, so that an error or an attack can do no more damage than that task allows (Saltzer and Schroeder, 1975). One way to apply the principle is through *capabilities*: a capability is a reference that both designates a resource and conveys the right to use it, so that a program can affect only what it holds a capability for (Dennis and Van Horn, 1966). Basic Next organizes its access to the operating system in this spirit. Each kind of access is a separate capability of `HOST`, always written with its full name, `HOST.FileSystem` or `HOST.Net`, or through an alias that an `IMPORT` gives it. Because every use names the capability, the toolchain knows which capabilities a program uses, and the host can refuse one that its execution policy does not allow before the program starts.

## Capabilities

A program reaches the operating system only through `HOST`. Every capability can be written in full, with no import:

```basic
FUNCTION Start() AS VOID
    LET now AS TIMESTAMP = HOST.Clock.Now()
    PRINT "Positive:", now > 0
END FUNCTION
```

```
Positive: TRUE
```

An import gives a capability a short name: after `IMPORT HOST.Clock AS Clock`, `Clock.Now()` and `HOST.Clock.Now()` are the same call. The import only names the capability. Removing it and writing `HOST.Clock.` for every `Clock.` does not change what the program does. Most examples in this book import the capabilities they use, so that the first lines of a file list them.

What decides whether a program may run is the *use* of a capability, not its import. A capability is used when the program names it, through `HOST.` or through an alias; an import that nothing names is not a use. The capabilities a program uses are the ones its host must provide and its execution policy governs, and the ones `bnc` links into the executable. A restricted host refuses a used capability before `Start` runs (`HOST_CAPABILITY_UNAVAILABLE`).

Most operations can fail, so they return `T OR Error`. The examples below test `IS Error` and use the value in the `ELSE` branch, where it has been narrowed to `T`.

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

`HOST.Args` and the reads of `HOST.Env` describe how the process was started, so they are read in one place: the body of `FUNCTION Start`. Reading them in any other function, in the same module or another, is the static error `HOST_START_SCOPE`. `Start` reads the values and passes them on as parameters, which keeps every other function independent of how the program was launched and easy to test with values of its own.

The normative contracts are in the language specification: [`host.md`](https://github.com/cquintella/BasicNext/blob/v0.7.4/language/0.7/host.md), [`console.md`](https://github.com/cquintella/BasicNext/blob/v0.7.4/language/0.7/console.md), [`host-exec.md`](https://github.com/cquintella/BasicNext/blob/v0.7.4/language/0.7/host-exec.md), and [`host-net.md`](https://github.com/cquintella/BasicNext/blob/v0.7.4/language/0.7/host-net.md), and [`host-env.md`](https://github.com/cquintella/BasicNext/blob/v0.7.4/language/0.7/host-env.md).

### `HOST.Args`

`HOST.Args` holds the command-line arguments. Only the body of `FUNCTION Start` may read it. `HOST.Args[0]` is the absolute path of the program; the arguments given after `--` follow it. `LEN(HOST.Args)` counts them all, including entry `0`.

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

Returning an `INTEGER` from `Start` sets the exit status, so the usage case exits with `2`.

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

The correction follows the `help` line: `Start` reads the argument and passes it to `Greeting(name AS STRING)` as a parameter.

### `HOST.Clock`

`Clock.Now()` returns a `TIMESTAMP`: milliseconds since 1970-01-01T00:00:00Z. `Clock.Timer()` returns nanoseconds from an unspecified origin as an `INT64` that never decreases. Use `Now` for calendar time and `Timer` for measuring a duration; a `Timer` value is not a date.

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

`HOST.NumProcs()` returns the number of logical processors available to the process, respecting container limits where the host reports them. It is the right input for choosing how many workers to start. It returns `INTEGER OR Error`, so a program keeps a fallback:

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

`PRINT`, `EPRINT`, and `INPUT()` are statements of the language and name no capability. A process has two output streams. *Standard output* carries the program's results; *standard error* carries messages about the run, such as warnings, errors, and usage text, so that they still reach the user when the results are redirected to a file or a pipe (Kernighan and Pike, 1984). `PRINT` writes to standard output; `EPRINT` renders its values exactly as `PRINT` does and writes them to standard error:

```basic
FUNCTION Start() AS VOID
    PRINT "step 1"
    EPRINT "warning:", 42, "items skipped"
    PRINT "step 2"
END FUNCTION
```

In a terminal, where both streams appear together, the lines keep the order of the program:

```
step 1
warning: 42 items skipped
step 2
```

Redirecting standard error away (`2>/dev/null`) leaves `step 1` and `step 2`; redirecting standard output away (`>/dev/null`) leaves only the warning.

The order holds because of how the two streams are written. `PRINT` output is *buffered*: it is collected in memory and handed to the operating system in larger pieces, which is much cheaper than one system call per line. `EPRINT` output is not buffered, and before `EPRINT` writes, everything `PRINT` has buffered is written out first. A message on standard error therefore never overtakes the results printed before it. This is why the `HOST.Args` example uses `EPRINT` for its usage message.

Where `EPRINT` text goes depends on the host that runs the program:

| Host | `EPRINT` text goes to |
| --- | --- |
| `bni run`, a program built by `bnc` | the process's standard error |
| `bnr` | its standard error, apart from the `PRINT` output |
| `bni eval --session` | the `"stderr"` field of the turn's answer; `PRINT` fills `"stdout"` |
| `bni dap` (the debugger) | an `output` event of category `stderr` ([chapter 16](16_debugging_and_profiling.md)) |
| Jupyter kernel | a `stderr` stream message |

A session turn (in `bnr`, `bni eval --session`, or a Jupyter cell) holds what it prints until the turn ends. Each of the two fields keeps at most the turn's last 256 KiB: when a turn prints more, the oldest lines are dropped first, and the field begins with one line that says how many bytes were dropped. Output written by a task follows the same bound ([chapter 15](15_concurrency.md)). A program run by `bni run` or built by `bnc` writes its own `PRINT` and `EPRINT` output directly, with no such bound.

`HOST.Console` adds screen control, colour output, cursor visibility, buffered frame flushes, and cell read-back:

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

In an 80×24 true-colour terminal this clears the screen with a navy background, centres `Basic Next` in gold on row 1 (column `(80 - 10) DIV 2 + 1 = 36`), flushes the frame at once, reads back `"B"` from `(36, 1)`, restores the cursor, and prints `80 x 24 colors: 16777216 first: B`. When standard output is redirected to a file or a pipe, `HideCursor`, `ShowCursor`, `Cls`, `SetForeground`, `Flush`, and `Beep` still run, but the first call to `NumCols`, `NumRows`, `NumColors`, `PrintAt`, or `ReadAt` stops the program:

```
error[HOST_CAPABILITY_UNAVAILABLE]: window size requires a TTY
```

`PrintAt` does not wrap or clip: a position outside the window, or text that would run past the right edge, is `INDEX_OUT_OF_BOUNDS`. `ReadAt` applies the same 1-based coordinate check and returns the character last written by `PrintAt` at `(column, row)` from the process's in-memory shadow buffer (or `" "` if the cell has not been written since the last `Cls`). `PrintAt` and `ReadAt` coordinates are one-based terminal cells, in contrast to the zero-based indices used for strings and vectors; the two conventions are deliberate and not interchangeable.

Colours are 24-bit sRGB `UINT32` values encoded as `0x00RRGGBB`, matching the constants in `BNPallet` ([chapter 11](11_standard_library.md#bnpallet)). Any value above `0x00FFFFFF` stops the program with `OUT_OF_RANGE`. When `NumColors()` is less than `16777216`, the runtime quantizes colours automatically to 256-colour or 16-colour ANSI sequences, or omits colour sequences when `NumColors()` is `0` (for example when `NO_COLOR` is set). Buffered `HOST.Console` output flushes when `Flush()` is called, automatically if the buffer reaches 64 KiB, and before `PRINT`, `EPRINT`, `INPUT()`, or `Beep()`. On exit or runtime stop, the runtime flushes pending output and restores cursor visibility and default terminal attributes if they were changed.

### `HOST.Random`

A *pseudorandom number generator* produces a sequence of numbers that appear random but are computed deterministically from an initial value, the *seed*. The same seed always yields the same sequence, which makes a simulation or a test reproducible. For the same reason such a generator is unsuitable wherever unpredictability is required, as in cryptography.

`R.Random()` returns a `FLOAT` in `[0, 1)`. `R.Seed(n)` makes the following sequence deterministic, and the same seed gives the same sequence under `bni` and `bnc`. Without `Seed`, each run starts from a different state.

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

`HOST.Random` is not suitable for keys, tokens, or passwords; use the `BNCrypto` module for anything security-related.

### `HOST.Exec`

`Exec.Run(program, args)` starts another program, waits for it, and returns an `Exec.Result` with `ReturnCode`, `Stdout`, and `Stderr`. The program is found through `PATH` or given as a path; no shell is involved, so there is no quoting or globbing, and each argument is passed exactly as written. The child's standard input is closed.

There are two kinds of outcome, and they are handled differently. A program that ran and exited with a non-zero code is still a `Result`: the program decides what the code means. An `Error` means the program could not be run at all, or the host refused, timed out (60 s by default), or captured more than 16 MiB on a stream.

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

The captured text includes the child's own final newline. `Run` takes the argument list as a vector of `STRING`s of any length; a wrapper such as `Report` builds it where it knows the arguments. Restricted execution policies deny `HOST.Exec` entirely.

### `HOST.Env`

`Env.Get(name)` and `Env.Has(name)` read environment variables of the running process. The surface is strictly read-only: no modifying or removing variables and no enumeration is provided. Like `HOST.Args`, the two reads are valid only in the body of `Start`; the import itself may appear in any module.

The `host_start.bn` example reads the name from `HOST.Args` and checks `HOST.Env.Has("BN_GREETING")` in `Start`. It reads the greeting through the alias `Env.Get`. The full name `HOST.Env.Get` makes the same call. If the variable is absent, the example writes a warning with `EPRINT` and sends the default greeting to standard output. [Complete example](https://github.com/cquintella/BasicNext/blob/v0.7.4/examples/host_start.bn).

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

Both calls return an alternative, because reading the environment is a host capability that can fail. `Has` yields `BOOLEAN OR Error`, and a condition accepts only `BOOLEAN`, so `IF Env.Has("USER") THEN` is rejected with `TYPE_MISMATCH`. Testing `IS Error` first and returning narrows `present` to `BOOLEAN` for the rest of the function, which is what lets the following `IF` typecheck.

`Get` returns an `Error` with `Code = Env.NOT_SET` if the variable does not exist. If the variable name is empty, contains `=`, or contains NUL bytes, `Env.INVALID_NAME` is returned. If the environment variable contains invalid UTF-8 bytes, `Env.INVALID_UTF8` is returned. If restricted by policy (`host.env.mode = "deny"` in `bnconfig.toml`), `Env.POLICY_DENIED` is returned.

These error codes are values, not reads, so any function may compare against them. `Start` reads the variable and a helper interprets the result:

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

With `USER` set to `ana`, the program prints `Current user: ana`; without it, `USER is not set`. Moving the `Env.Get` call into `Describe` would be `HOST_START_SCOPE`.

### `HOST.Config`

A configuration registry stores named values that an operator can provide
when a program starts. Basic Next reads strings from the `[registry]`
table of the selected HOST configuration file.

Put the following in `bnconfig.toml` in the working directory. To select a
different file, export `BN_HOST_CONFIG` with its path before running the
program.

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

The program prints `Basic Next`. The dot is part of the key
`project.name`, so the TOML key is quoted. Keys are case-sensitive and
values are strings, including the empty string.

Use `Set` to store a string in the registry. Export `BN_HOST_CONFIG`
with the explicit path, and add this table to that configuration file.
The host's filesystem policy must permit the write.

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

A successful `Set` preserves the HOST settings, comments, and updates to
other keys, even when processes write at the same time. Running the first
example again with the same file prints `Basic Next CLI`. If the selected
path is a symbolic link, `Set` updates its resolved target when the
filesystem policy allows the write. The link stays in place.

| Error code | When it is returned |
| --- | --- |
| `Config.INVALID_KEY` | `Get` or `Set` receives an empty key. |
| `Config.NOT_FOUND` | `Get` looks up a key that is absent. |
| `Config.POLICY_DENIED` | `Set` lacks explicit file selection, write authorization, or filesystem permission. |
| `Config.IO_ERROR` | An I/O failure prevents the read or write. |

### Interpreter and Compiler Support

Both `bni` and `bnc` support the capabilities shown in this chapter. In both, `R.Random()` works with or without an earlier `R.Seed` call.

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

`HOST` is the only path from a Basic Next program to the operating system. Every capability is named where it is used, as `HOST.<capability>` or through the alias an `IMPORT` gives it, and the capabilities a program uses are the ones its host must provide and may refuse. The command line and the environment are read only in `Start`, which passes the values on. `PRINT` writes results to standard output and `EPRINT` writes messages to standard error, in program order. Host operations that can fail return `T OR Error`, and the program tests `IS Error` before using the value. The capabilities of this chapter supply the command line (`HOST.Args`), the time (`HOST.Clock`), the processor count (`HOST.NumProcs`), screen control (`HOST.Console`), reproducible pseudorandom numbers (`HOST.Random`), other programs (`HOST.Exec`), the environment (`HOST.Env`), and the configuration registry (`HOST.Config`).

The next chapter covers the capability most programs need sooner or later: files.

## References

- Dennis, J. B., and Van Horn, E. C. (1966). Programming Semantics for Multiprogrammed Computations. *Communications of the ACM*, 9(3), 143–155. https://doi.org/10.1145/365230.365252
- Kernighan, B. W., and Pike, R. (1984). *The UNIX Programming Environment*. Prentice Hall.
- Saltzer, J. H., and Schroeder, M. D. (1975). The Protection of Information in Computer Systems. *Proceedings of the IEEE*, 63(9), 1278–1308. https://doi.org/10.1109/PROC.1975.9939

---

[Next: Files →](13_files.md)

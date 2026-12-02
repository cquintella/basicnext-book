# The HOST

[← Previous: The Standard Library](11_standard_library.md) · [Contents](toc.md)

A program reaches the operating system only through `HOST`, the one built-in interface of the language. Each part of the system — arguments, the clock, the console, random numbers, files, processes, the environment, the network — is a separate *capability*. This chapter covers the small capabilities; files ([chapter 13](13_files.md)) and the network ([chapter 14](14_networking.md)) have chapters of their own.

## Programs, Processes, and the Operating System

A running program is a *process*: an instance of the program that the operating system has loaded, given memory, and scheduled to run. Everything a process can do beyond computing — read a file, open a network connection, learn the time, start another program — it does by asking the operating system, which decides whether to grant the request. The operating system also hands every process a small amount of information when it starts: the *command-line arguments* typed after the program's name, and the *environment*, a set of named text variables such as `PATH` or `HOME` inherited from the process that started it. When the process ends, it returns an *exit status*, a small integer by which it tells its parent whether it succeeded; by convention `0` means success.

Access to the operating system is also a question of security. The *principle of least privilege* holds that every part of a system should operate with the smallest set of rights its task requires, so that an error or an attack can do no more damage than that task allows (Saltzer and Schroeder, 1975). One way to apply the principle is through *capabilities*: a capability is a reference that both designates a resource and conveys the right to use it, so that a program can affect only what it holds a capability for (Dennis and Van Horn, 1966). Basic Next organizes its access to the operating system in this spirit. Each kind of access is a separate capability of `HOST`, and a program must name in its imports the capabilities it intends to use. A reader can tell from the first lines of a file whether it touches the file system or the network, and the host can refuse a capability that its execution policy does not allow.

## Capabilities

A program reaches the operating system only through `HOST`. Each capability is imported explicitly (`IMPORT HOST.Clock AS Clock`), except `HOST.Args` and `HOST.NumProcs`, which need no import, and `HOST.Console`, whose import is optional. Nothing reaches the network, the file system, or other processes unless the program says so in its imports, and a restricted host can refuse an import before `Start` runs (`HOST_CAPABILITY_UNAVAILABLE`).

Most operations can fail, so they return `T OR Error`. The examples below test `IS Error` and use the value in the `ELSE` branch, where it has been narrowed to `T`.

| Capability | Import | Use it for |
| --- | --- | --- |
| `HOST.Args` | none | command-line arguments |
| `HOST.Clock` | `IMPORT HOST.Clock AS Clock` | wall-clock time and elapsed time |
| `HOST.NumProcs` | none | sizing a worker pool |
| `HOST.Console` | optional: `IMPORT HOST.Console AS CON` | clearing the screen, positioned text, window size |
| `HOST.Random` | `IMPORT HOST.Random AS R` | reproducible pseudorandom numbers |
| `HOST.FileSystem` | `IMPORT HOST.FileSystem AS FS` | reading and writing files ([chapter 13](13_files.md)) |
| `HOST.Exec` | `IMPORT HOST.Exec AS Exec` | running another program |
| `HOST.Env` | `IMPORT HOST.Env AS Env` | reading environment variables |
| `HOST.Config` | `IMPORT HOST.Config AS Config` | reading and updating the string registry in the HOST configuration |
| `HOST.NativeHandle` | `IMPORT HOST.NativeHandle AS NativeHandle` | base class for opaque native handle types in native library modules ([chapter 18](18_native_libraries.md)) |
| `HOST.Net` | `IMPORT HOST.Net AS Net` | addresses, name resolution, TCP, UDP, ping ([chapter 14](14_networking.md)) |

The normative contracts are in the language specification: [`host.md`](https://github.com/cquintella/BasicNext/blob/v0.6.10/language/0.6/host.md), [`console.md`](https://github.com/cquintella/BasicNext/blob/v0.6.10/language/0.6/console.md), [`host-exec.md`](https://github.com/cquintella/BasicNext/blob/v0.6.10/language/0.6/host-exec.md), and [`host-net.md`](https://github.com/cquintella/BasicNext/blob/v0.6.10/language/0.6/host-net.md), and [`host-env.md`](https://github.com/cquintella/BasicNext/blob/v0.6.10/language/0.6/host-env.md).

### `HOST.Args`

`HOST.Args` holds the command-line arguments. Only the executable module (the one with `Start`) may use it. `HOST.Args[0]` is the absolute path of the program; the arguments given after `--` follow it. `LEN(HOST.Args)` counts them all, including entry `0`.

```basic
FUNCTION Start() AS INTEGER
    IF LEN(HOST.Args) < 2 THEN
        PRINT "usage: greet NAME..."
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

`PRINT` and `INPUT()` need no import. `HOST.Console` adds screen control:

| Method | Needs a terminal (TTY) |
| --- | --- |
| `Cls()` — clear the screen and move the cursor home | no |
| `Beep()` — ring the terminal bell | no |
| `PrintAt(column, row, text)` — write at a 1-based position, no newline | yes |
| `NumCols()`, `NumRows()` — current window size | yes |

```basic
IMPORT HOST.Console AS CON

FUNCTION Start() AS VOID
    CON.Cls()
    LET title AS STRING = "Basic Next"
    LET column AS INTEGER = (CON.NumCols() - LEN(title)) DIV 2 + 1
    CON.PrintAt(column, 1, title)
    CON.PrintAt(1, 3, "Window size:")
    PRINT
    PRINT CON.NumCols(), "x", CON.NumRows()
    CON.Beep()
END FUNCTION
```

In an 80×24 terminal this centres the title on row 1 (column `(80 - 10) DIV 2 + 1 = 36`) and prints `80 x 24`. When standard output is redirected to a file or a pipe, `Cls` and `Beep` still run, but the first call to `NumCols` stops the program:

```
error[HOST_CAPABILITY_UNAVAILABLE]: window size requires a TTY
```

`PrintAt` does not wrap or clip: a position outside the window, or text that would run past the right edge, is `INDEX_OUT_OF_BOUNDS`.
`PrintAt` coordinates are one-based terminal cells, in contrast to the zero-based indices used for strings and vectors; the two conventions are deliberate and not interchangeable. Setting foreground and background colours is not available in this version.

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

`Env.Get(name)` and `Env.Has(name)` read environment variables of the running process. The surface is strictly read-only: no modifying or removing variables and no enumeration is provided.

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

Every example in this chapter runs under `bni run`. `bnc` compiles the
`Args`, `Clock`, `NumProcs`, `Console`, `Exec`, `Env`, and `Config`
examples. It compiles `R.Random()` when `R.Seed` is called in the same
function. Use `bni` if `bnc` reports `TARGET_UNSUPPORTED_HOST` for
an operation.

## Diagnostics Introduced in This Chapter

| Diagnostic | Raised when |
| --- | --- |
| `HOST_CAPABILITY_UNAVAILABLE` | The host refuses a capability, or an operation needs a terminal and standard output is not one. |
| `INDEX_OUT_OF_BOUNDS` | `PrintAt` writes outside the window. |
| `TARGET_UNSUPPORTED_HOST` | `bnc` cannot compile a host operation for the target. |
| `CONFIG_INVALID` | The selected HOST configuration cannot be read or contains invalid TOML, `[host.libraries]` roots, or registry values. Execution stops before `Start`. |

## Summary

`HOST` is the only path from a Basic Next program to the operating system, and each of its capabilities appears in the program's imports, apart from `Args`, `NumProcs`, and the optional `Console`. A reader can therefore tell from the first lines of a file what it may do to the system it runs on. Host operations that can fail return `T OR Error`, and the program tests `IS Error` before using the value. The capabilities of this chapter supply the command line (`HOST.Args`), the time (`HOST.Clock`), the processor count (`HOST.NumProcs`), screen control (`HOST.Console`), reproducible pseudorandom numbers (`HOST.Random`), other programs (`HOST.Exec`), the environment (`HOST.Env`), and the configuration registry (`HOST.Config`).

The next chapter covers the capability most programs need sooner or later: files.

## References

- Dennis, J. B., and Van Horn, E. C. (1966). Programming Semantics for Multiprogrammed Computations. *Communications of the ACM*, 9(3), 143–155. https://doi.org/10.1145/365230.365252
- Saltzer, J. H., and Schroeder, M. D. (1975). The Protection of Information in Computer Systems. *Proceedings of the IEEE*, 63(9), 1278–1308. https://doi.org/10.1109/PROC.1975.9939

---

[Next: Files →](13_files.md)

# Files

[← Previous: The HOST](12_host.md) · [Contents](toc.md)

When a program ends, everything in its memory disappears. To keep data from one run to the next, such as a document, a saved game, or a log of what happened, a program must write it to a *file*. This chapter shows how.

Files are reached through the `HOST.FileSystem` capability. Like every host operation, file access is *synchronous*: each call waits until it has finished or failed, and then returns either the data or an `Error` ([chapter 7](07_alternatives_and_errors.md#errors)). Tabular files, such as CSV spreadsheets, have a module of their own, `BNData` ([Appendix I](appendix_i_bndata.md)).

```basic
IMPORT HOST.FileSystem AS FS
```

## Files, Paths, and Streams

A *file* is a named sequence of bytes that the operating system keeps on permanent storage, such as a disk, so that it survives after the program that wrote it has ended.

You find a file by its *path*: the chain of directory names that leads to it, such as `data/readings.txt`. A path is *absolute* when it starts at the root of the file system (`/home/ana/data/readings.txt`), and *relative* when it starts from the process's current directory (`data/readings.txt`).

### Open, Use, Close

A program does not work on a file directly. Working with a file always follows the same three steps, a pattern you will find in almost every programming language:

1. **Open.** The program asks the operating system for access to the file in a given *mode*: to read, to write, or to append. If the request is granted, it gets back a *handle*, an object through which all further operations go.
2. **Read or write.** These operations work as a *stream*: each one continues where the previous one stopped, like reading a book page by page.
3. **Close.** The program tells the operating system it has finished.

Closing is more important than it looks. Writing to a disk one small piece at a time would be very slow, so the system collects small writes in memory, in a *buffer*, and sends them to the disk in larger blocks. When you close a file, whatever is left in the buffer is finally written out; this is called *flushing*. If something goes wrong at that moment, for example the disk is full, closing is the only place the problem can be reported. A program that never closes its files, or that ignores the result of closing, may believe it saved data that never reached the disk.

### Text and Binary

Every file is just a sequence of bytes, but programs read them in two different ways.

* A **text** file is read as *characters*, usually divided into lines. The bytes are turned into characters by a *character encoding*. In Basic Next the encoding is always UTF-8, the most widely used encoding of Unicode: plain ASCII characters take one byte each, and every other character takes two to four (Unicode Consortium, 2024).
* A **binary** file is read as raw bytes. What the bytes mean is defined by a *format*: an image, a ZIP archive, a database.

The difference is in how the program *interprets* the bytes, not in how they are stored. A program must choose one interpretation for each file it opens.

## Text Files

`FS.Open(path, mode)` opens a file and returns an `FS.File OR Error`. There are three modes:

* `FS.READ`: read from the beginning.
* `FS.WRITE`: create the file, or empty it if it already exists, and write from the beginning.
* `FS.APPEND`: write at the end, creating the file if needed.

Close every file you open. `Close()` flushes the data and returns `VOID OR Error`, and it is the only place a failed flush is reported.

The program below writes a file, adds a line to it, reads it back line by line, checks that it exists, and deletes it:

```basic
IMPORT HOST.FileSystem AS FS

FUNCTION WriteLines(path AS STRING) AS VOID OR Error
    LET file AS FS.File OR Error = FS.Open(path, FS.WRITE)
    IF file IS Error THEN
        RETURN file
    END IF
    LET first AS VOID OR Error = file.WriteLine("apples 3")
    IF first IS Error THEN
        RETURN first
    END IF
    LET second AS VOID OR Error = file.WriteLine("pears 5")
    IF second IS Error THEN
        RETURN second
    END IF
    RETURN file.Close()
END FUNCTION

FUNCTION AppendLine(path AS STRING, text AS STRING) AS VOID OR Error
    LET file AS FS.File OR Error = FS.Open(path, FS.APPEND)
    IF file IS Error THEN
        RETURN file
    END IF
    LET written AS VOID OR Error = file.WriteLine(text)
    IF written IS Error THEN
        RETURN written
    END IF
    RETURN file.Close()
END FUNCTION

FUNCTION PrintLines(path AS STRING) AS VOID OR Error
    LET file AS FS.File OR Error = FS.Open(path, FS.READ)
    IF file IS Error THEN
        RETURN file
    END IF
    LET number AS INTEGER = 0
    WHILE TRUE
        LET line AS STRING OR EOF OR Error = file.ReadLine()
        IF line IS Error THEN
            RETURN line
        END IF
        IF line IS EOF THEN
            EXIT WHILE
        END IF
        number = number + 1
        PRINT number, line
    END WHILE
    RETURN file.Close()
END FUNCTION

FUNCTION Start() AS INTEGER
    LET path AS STRING = "stock.txt"
    LET written AS VOID OR Error = WriteLines(path)
    IF written IS Error THEN
        PRINT "write failed:", written.Message
        RETURN 1
    END IF
    LET appended AS VOID OR Error = AppendLine(path, "plums 8")
    IF appended IS Error THEN
        PRINT "append failed:", appended.Message
        RETURN 1
    END IF
    LET listed AS VOID OR Error = PrintLines(path)
    IF listed IS Error THEN
        PRINT "read failed:", listed.Message
        RETURN 1
    END IF
    PRINT "exists before delete:", FS.Exists(path)
    LET removed AS VOID OR Error = FS.DeleteFile(path)
    IF removed IS Error THEN
        PRINT "delete failed:", removed.Message
        RETURN 1
    END IF
    PRINT "exists after delete:", FS.Exists(path)
    RETURN 0
END FUNCTION
```

```
1 apples 3
2 pears 5
3 plums 8
exists before delete: TRUE
exists after delete: FALSE
```

This program is long, and you may feel that much of it is error checking. That is true, and it is deliberate. Every one of those checks is a place where something in the real world can go wrong: the disk is full, the folder is read-only, another program deleted the file. In a language with exceptions, the code would look shorter, but the failures would still be there, just invisible. Here, each function either succeeds or hands its error up to `Start`, which decides what to tell the user. Notice how each helper ends with `RETURN file.Close()`: the result of closing becomes the result of the function, so a failed flush is never lost.

Look at the type of `ReadLine()`: `STRING OR EOF OR Error`. Three possibilities, each handled separately. `EOF` is the normal end of the file, so the loop simply stops. `Error` is a real failure, so the function returns it. Only a `STRING` reaches the line that prints it. If you only want the whole file at once, `ReadAll()` returns the rest of it as one `STRING`.

`FS.Exists(path)` returns `BOOLEAN OR Error`, and `FS.DeleteFile(path)` returns `VOID OR Error`. Neither needs an open file. Because `Exists` returns an alternative, you cannot use its result directly as a condition; test `IS Error` first.

## Binary Files

A file is used *either* for text (`ReadLine`, `ReadAll`, `Write`, `WriteLine`) *or* for bytes (`ReadBytes`, `WriteBytes`), never both. The first successful call decides, and mixing the two on one open file returns an `Error`. This prevents a classic bug: reading a binary file as text, which turns its bytes into garbage characters and corrupts it if you write it back.

Bytes are held in a `POINTER TO BYTE[]` region ([chapter 10](10_memory.md#regions-and-pointers)):

```basic
IMPORT HOST.FileSystem AS FS

FUNCTION Start() AS INTEGER
    LET path AS STRING = "header.bin"
    LET header AS POINTER TO BYTE[] = NEW BYTE[4]
    header[0] = 0x42
    header[1] = 0x4E
    header[2] = 0x00
    header[3] = 0x06

    LET output AS FS.File OR Error = FS.Open(path, FS.WRITE)
    IF output IS Error THEN
        PRINT "open failed:", output.Message
        RETURN 1
    END IF
    LET written AS VOID OR Error = output.WriteBytes(header, LEN(header))
    LET closed AS VOID OR Error = output.Close()
    IF written IS Error OR closed IS Error THEN
        PRINT "write failed"
        RETURN 1
    END IF

    LET source AS FS.File OR Error = FS.Open(path, FS.READ)
    IF source IS Error THEN
        PRINT "open failed:", source.Message
        RETURN 1
    END IF
    LET buffer AS POINTER TO BYTE[] = NEW BYTE[16]
    LET count AS INTEGER OR EOF OR Error = source.ReadBytes(buffer)
    source.Close()
    IF count IS INTEGER THEN
        PRINT "read", count, "bytes:", buffer[0], buffer[1], buffer[2], buffer[3]
    END IF
    RELEASE header
    RELEASE buffer
    FS.DeleteFile(path)
    RETURN 0
END FUNCTION
```

```
read 4 bytes: 66 78 0 6
```

The first two bytes, `0x42` and `0x4E`, are the ASCII codes for "B" and "N". Many binary formats begin with a few fixed bytes like these, called a *magic number*, so that a program can recognize the format; PNG files, for example, always begin with eight fixed bytes that include the letters "PNG".

`ReadBytes` fills the buffer as far as it can and returns how many bytes it actually read, `EOF` at the end of the file, or an `Error`. The buffer here holds 16 bytes but the file has only 4, so `count` is 4. Always use the returned count, never the size of the buffer.

## Directories, Private Files, Copying and Moving

So far we have worked with single files. This section covers the structure around them.

A *directory* (also called a *folder*) is an entry in the file system that holds other entries, files or directories, under names. Every process has a *working directory*: the directory that relative paths start from.

Two more ideas are needed to understand the rules that follow.

A **symbolic link** is an entry whose content is another path. The operating system usually follows it automatically, so opening the link opens whatever it points to. This is convenient, but it is also a well-known security trap. Suppose a program writes into a folder it trusts. If an attacker can place a link in that folder, named like a file the program will write, the program may end up overwriting a file somewhere else entirely, perhaps a system file (IEEE and The Open Group, 2024).

**Permissions** say who may read or change each entry. On Unix systems they are the read, write, and execute rights for three groups: the owner, the owner's group, and everyone else.

`HOST.FileSystem` works on directories and whole files with eight methods:

| Method | Meaning |
| --- | --- |
| `GetCurrentDirectory()` | The absolute path of the working directory, `STRING OR Error`. |
| `SetCurrentDirectory(path)` | Makes the directory `path` the working directory. |
| `CreateDirectory(path)` | Creates one directory; its parent must exist. |
| `RemoveDirectory(path)` | Removes one empty directory. |
| `IsDirectory(path)` | `TRUE` for a directory, `FALSE` for a file or a link, `BOOLEAN OR Error`. |
| `OpenNew(path)` | Creates a new file and returns it open for writing, `FS.File OR Error`. |
| `Copy(source, destination)` | Copies the bytes of one file into a new file. |
| `Move(source, destination)` | Renames one entry on the same file system. |

Three safety rules apply to all of them:

1. **No symbolic link is followed** at the end of a path, so nothing is ever written *through* a link. A link is not a directory, and an existing link counts as an existing name.
2. **Nothing existing is ever changed** when something is created. `CreateDirectory`, `OpenNew`, and `Copy` return an `Error` with `Code` `FS.ALREADY_EXISTS` instead of overwriting.
3. **What is created is private.** On Unix, a new directory gets mode `0700` and a new file `0600`, meaning only the owner can read or change it, whatever the process's default settings say.

> **Design note: why so cautious?**
>
> Most file APIs make the convenient thing easy and the safe thing possible. Basic Next tries to make the safe thing the default. Overwriting an existing file, following a link to an unexpected place, or creating a file that every user on the machine can read: each of these has been the root of real security holes, and each happens silently in most languages. Here, each one either cannot happen or must be asked for explicitly. If you really do want to replace a file, `FS.Open` with `FS.WRITE` is still there, and its name tells the reader what it does.

A few more details:

* `Copy` copies only the *bytes*, never the permissions or the owner of the source. This means a copy can never carry along special rights that the original had, such as permission to run with another user's privileges.
* `Move` keeps the entry itself, permissions included, but it does not copy between different disks. Across two file systems, it returns `FS.IO_FAILED`.
* On Windows, a new entry takes the permissions of the folder that contains it, so it is only private where that folder is, as in the user's own profile.

`OpenNew` is the right way to create a file that must stay private, such as a key or a downloaded secret. `FS.Open` with `FS.WRITE`, by contrast, creates a file with the process's default permissions, and empties an existing one.

The program below creates a directory and a private file, copies and moves the file, and shows two refusals:

```basic
IMPORT HOST.FileSystem AS FS

FUNCTION Report(label AS STRING, result AS VOID OR Error) AS VOID
    IF result IS Error THEN
        PRINT label, "failed:", result.Message
        PRINT "  ", result.Cause
    ELSE
        PRINT label, "done"
    END IF
END FUNCTION

FUNCTION Start() AS VOID
    Report("create reports", FS.CreateDirectory("reports"))
    LET draft AS FS.File OR Error = FS.OpenNew("reports/draft.txt")
    IF draft IS Error THEN
        PRINT "cannot create the draft:", draft.Message
        RETURN
    END IF
    draft.WriteLine("first line")
    Report("close draft", draft.Close())
    Report("copy", FS.Copy("reports/draft.txt", "reports/backup.txt"))
    Report("move", FS.Move("reports/draft.txt", "reports/final.txt"))
    Report("create final again", FS.Copy("reports/backup.txt", "reports/final.txt"))
    Report("remove reports", FS.RemoveDirectory("reports"))
    FS.DeleteFile("reports/final.txt")
    FS.DeleteFile("reports/backup.txt")
    Report("remove reports", FS.RemoveDirectory("reports"))
END FUNCTION
```

Run in an empty directory, it prints:

```
create reports done
close draft done
copy done
move done
create final again failed: cannot copy "reports/backup.txt" to "reports/final.txt"
   the path already exists, and an existing entry is never replaced or changed
remove reports failed: cannot remove the directory "reports"
   the directory has entries
remove reports done
```

Notice how helpful the messages are. `Message` says *what* failed and `Cause` says *why*, exactly as [chapter 7](07_alternatives_and_errors.md) described.

### The Working Directory

The working directory belongs to the whole process, not to one function. `SetCurrentDirectory` changes it for every task in the program at once, so a program that runs tasks ([chapter 15](15_concurrency.md)) should not change directory while they are running. Every relative path is resolved against the working directory before anything else is checked:

```basic
IMPORT HOST.FileSystem AS FS

FUNCTION Start() AS VOID
    FS.CreateDirectory("work")
    LET isDirectory AS BOOLEAN OR Error = FS.IsDirectory("work")
    PRINT "work is a directory:", isDirectory
    LET entered AS VOID OR Error = FS.SetCurrentDirectory("work")
    PRINT "entered:", NOT (entered IS Error)
    LET note AS FS.File OR Error = FS.OpenNew("note.txt")
    IF note IS FS.File THEN
        note.Write("relative to work")
        note.Close()
    END IF
    FS.SetCurrentDirectory("..")
    LET exists AS BOOLEAN OR Error = FS.Exists("work/note.txt")
    PRINT "work/note.txt exists:", exists
    FS.DeleteFile("work/note.txt")
    FS.RemoveDirectory("work")
END FUNCTION
```

```
work is a directory: TRUE
entered: TRUE
work/note.txt exists: TRUE
```

After entering `work`, the relative path `note.txt` means `work/note.txt`. After going back up with `..`, we must spell out the full relative path again.

The common error codes are: `FS.NOT_FOUND` for a missing path; `FS.DIRECTORY_NOT_EMPTY` when `RemoveDirectory` meets a directory that still has entries; and `FS.IS_NOT_DIRECTORY` when `SetCurrentDirectory` or `RemoveDirectory` is given a file or a link. Listing the entries of a directory is not part of `HOST.FileSystem` yet.

## Restricting File Access: the Sandbox

A *sandbox* is an environment where a program runs with *less* power than it would otherwise have. It is the principle of least privilege ([chapter 12](12_host.md#programs-processes-and-the-operating-system)) applied to a single program. Think of a tool that only needs to read its input folder and write its output folder. Why should it be able to touch anything else? If a bug, or a cleverly crafted input file, tricks it into trying, the sandbox stops it.

By default, a program has the same file permissions as the process that runs it. The operating system, the user account, the container, or the service manager decide what it may touch, and Basic Next adds no limits of its own. This is the *unrestricted* profile. It does not mean "administrator access"; it only means Basic Next does not narrow things further.

The *sandboxed* profile limits `HOST.FileSystem` to directories you declare. You choose it when you run or compile the program:

```text
bni run app.bn --sandbox --read-root ./input --write-root ./output
bnc app.bn -o app --sandbox --read-root ./input --write-root ./output
```

* A **read root** allows reading files below that directory, entering it, and checking whether an entry is a directory.
* A **write root** allows creating, emptying, appending to, renaming, copying to, and deleting files below it, and creating or removing directories.
* A root itself can be read, but it is never a write target: it cannot be removed or renamed.

Read and write roots are separate, so a program can read its input without being able to change it. Any other path is refused with an `Error` whose `Code` is `FS.POLICY_DENIED`:

```basic
IMPORT HOST.FileSystem AS FS

FUNCTION TryOpen(path AS STRING, mode AS INTEGER) AS VOID
    LET file AS FS.File OR Error = FS.Open(path, mode)
    IF file IS Error THEN
        PRINT path, "denied:", file.Code = FS.POLICY_DENIED
        RETURN
    END IF
    PRINT path, "opened"
    file.Close()
END FUNCTION

FUNCTION Start() AS VOID
    TryOpen("input/data.txt", FS.READ)
    TryOpen("output/result.txt", FS.WRITE)
    TryOpen("input/new.txt", FS.WRITE)
    TryOpen("../outside.txt", FS.READ)
END FUNCTION
```

Run with the two roots above, it prints:

```
input/data.txt opened
output/result.txt opened
input/new.txt denied: TRUE
../outside.txt denied: TRUE
```

Paths are compared part by part, not as text. So `/data2/file` is *not* inside `/data`, even though the text starts the same way, and `..` cannot be used to climb out of a root. Both are classic tricks for escaping naive sandboxes. If a platform cannot enforce the sandbox, it rejects `--sandbox` rather than quietly producing an unrestricted program. A sandbox that silently did nothing would be worse than none.

### Narrowing at Run Time

When you compile with `bnc`, the sandbox is recorded inside the program as an upper limit on its authority. Whoever runs the program, the *operator*, can narrow its access further, but never widen it, by writing a policy in a file, by convention `bnconfig.toml`, and setting the environment variable `BN_HOST_CONFIG` to its path:

```toml
[host.filesystem]
mode = "read-only"
```

| Program | `host.filesystem.mode` | Result |
| --- | --- | --- |
| unrestricted | not set | ordinary operating-system permissions |
| unrestricted | `deny` | no file access |
| unrestricted | `read-only` | reads allowed, writes denied |
| sandboxed | not set | only the declared roots |
| sandboxed | `deny` | no file access |

The same file applies to `bni run`, which also accepts `--config <file>`. A policy file that nobody names is not read, even in the working directory, so check that the variable is set where the program runs. A malformed file, or a mode the runtime does not recognise, stops the program before `Start` with `CONFIG_INVALID` and exit status 2. It never falls back to "no restrictions".

Closing a file that is already open always remains possible, even after the policy has been narrowed. A denied operation should never prevent a program from cleaning up.

## Diagnostics Introduced in This Chapter

| Diagnostic | Raised when |
| --- | --- |
| `CONFIG_INVALID` | The HOST configuration cannot be read or contains an invalid policy. |

File operations report failures as `Error` values, not diagnostics. Their codes (`FS.NOT_FOUND`, `FS.POLICY_DENIED`, and the others) are listed in [`host.md`](https://github.com/cquintella/BasicNext/blob/v0.7.6/language/0.7/host.md).

## Summary

* Working with a file means **open, use, close**. `FS.Open` returns `FS.File OR Error`, and every opened file must be closed, because `Close` is where a failed write is finally reported.
* A file is used either for **text** (UTF-8 lines) or for **bytes** (through a `POINTER TO BYTE[]`), never both.
* `ReadLine` returns `STRING OR EOF OR Error`, so the normal end of a file and a real failure are handled separately.
* `CreateDirectory`, `RemoveDirectory`, `OpenNew`, `Copy`, and `Move` work on directories and whole files. None of them follows a symbolic link, none overwrites an existing entry, and what they create is private to its owner on Unix.
* By default a program has the file permissions of the process that runs it. `--sandbox`, with `--read-root` and `--write-root`, confines it to declared directories, and `host.filesystem.mode` in `bnconfig.toml` can narrow that further.

The next chapter moves from the local file system to other machines, across the network.

## References

- IEEE and The Open Group (2024). *The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024* (POSIX.1). https://pubs.opengroup.org/onlinepubs/9799919799/
- Unicode Consortium (2024). *The Unicode Standard, Version 16.0*. https://www.unicode.org/versions/Unicode16.0.0/

---

[Next: Networking →](14_networking.md)

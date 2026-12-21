# Appendix N: BNCompress

[← Previous: Appendix M: BNDispatch](appendix_m_bndispatch.md) · [Contents](toc.md)

Compression makes data smaller by finding repetition. When a pattern appears a second time, the compressor writes a short reference ("copy 20 bytes from 300 bytes back") instead of the pattern itself. Text, logs and documents repeat themselves a lot, so they shrink well, and take less space on disk and less time on the network.

One algorithm is behind most of the compression you meet every day: DEFLATE (RFC 1951), designed by Phil Katz in the early 1990s. Two formats are built on top of it:

- **Gzip** (RFC 1952) wraps one DEFLATE stream with a header and a checksum. It compresses one thing, such as a file or an HTTP response.
- **ZIP** stores many named entries in one archive. Each entry is compressed with DEFLATE or kept as it is (STORED).

EPUB books, Office documents and Java archives are all ZIP archives with a fixed layout inside.

`BNCompress` is an external module. It is not part of the Basic Next core, and every program that uses it must import it explicitly:

```basic
IMPORT BNCompress AS Compress
```

The normative contract is [`language/0.7/bncompress.md`](https://github.com/cquintella/bnstd/blob/65788d37594c15264e1c07fd48f88b0a341b5709/language/0.7/bncompress.md). The algorithms live in one Rust library that both `bni` and `bnc` call, so an interpreted and a compiled program produce exactly the same bytes.

## Compressing in memory

`DeflateText` compresses the UTF-8 bytes of a `STRING`, and `InflateText` turns them back into text. (*Inflate* is the traditional name for decompressing a DEFLATE stream.) Text that repeats itself shrinks the most:

```basic
IMPORT BNCompress AS Compress

FUNCTION Start() AS VOID
    LET text AS STRING = ""
    FOR i = 1 TO 100
        text += "the same line again; "
    END FOR
    LET packed AS Compress.Bytes OR Error = Compress.DeflateText(text)
    IF packed IS Error THEN
        PRINT packed.Message
        RETURN
    END IF
    PRINT LEN(text), packed.Length()
    LET unpacked AS STRING OR Error = Compress.InflateText(packed)
    IF unpacked IS STRING THEN
        PRINT unpacked = text
    END IF
END FUNCTION
```

```
2100 44
TRUE
```

2 100 characters became 44 bytes, because after the first copy of the line every repetition is just a reference.

The compressed form is a `Compress.Bytes`, an opaque buffer. It has a `Length()`, a `ToHex()` and a `ToText()`, but it never converts to `STRING` by itself, because compressed data is not text. If it did, a program could print it, or concatenate it with real text, and get nonsense without any warning. The rest of the API:

- `FromText` and `FromHex` build a buffer from text or from hexadecimal.
- `Deflate`, `Inflate`, `Gzip` and `Gunzip` work on buffers.
- `GzipText` and `GunzipText` are the Gzip counterparts of the text functions.

## When the data is not what it claims to be

Every function that reads compressed data returns `T OR Error`. Data that is not a valid stream is reported as an error, never decoded into something that merely looks plausible:

```basic
IMPORT BNCompress AS Compress

FUNCTION Start() AS VOID
    LET data AS Compress.Bytes = Compress.FromText("not a deflate stream")
    LET result AS Compress.Bytes OR Error = Compress.Inflate(data)
    IF result IS Error THEN
        PRINT result.Code = Compress.CORRUPT_DATA, result.Operation
    END IF
    LET zipped AS Compress.Bytes OR Error = Compress.GzipText("abc")
    IF zipped IS Compress.Bytes THEN
        LET hex AS STRING = zipped.ToHex()
        PRINT hex[0] + hex[1] + hex[2] + hex[3]
    END IF
END FUNCTION
```

```
TRUE Inflate
1f8b
```

The `Error` carries a `Code` from the module's constants (`Compress.CORRUPT_DATA` here) and the `Operation` that failed. The second line shows the two bytes every Gzip stream starts with.

Decompression is also bounded. Because a reference can repeat data many times, a tiny file can be built to expand into gigabytes. This is called a *decompression bomb*, and a famous one, `42.zip`, is 42 kilobytes that expand to several petabytes. `BNCompress` stops at 256 MiB of output in one call, or in one `ExtractAll`, and returns an `Error` with `Code` `Compress.LIMIT_EXCEEDED` before allocating or writing the rest. Your program sees an ordinary error instead of running out of memory.

## Writing and reading a ZIP archive

`Compress.ZipArchive.Create` opens a new archive for writing, and `Compress.ZipArchive.Open` opens an existing one for reading. Entries are added by name. A name may contain `/` to place the entry in a folder inside the archive:

```basic
IMPORT BNCompress AS Compress

FUNCTION Write(path AS STRING) AS VOID OR Error
    LET created AS Compress.ZipArchive OR Error = Compress.ZipArchive.Create(path)
    IF created IS Error THEN
        RETURN created
    END IF
    LET archive AS Compress.ZipArchive = created
    LET first AS VOID OR Error = archive.AddStoredText("mimetype", "application/epub+zip")
    IF first IS Error THEN
        RETURN first
    END IF
    LET second AS VOID OR Error = archive.AddText("notes/readme.txt", "Compressed with DEFLATE.")
    IF second IS Error THEN
        RETURN second
    END IF
    RETURN archive.Close()
END FUNCTION

FUNCTION Start() AS VOID
    LET written AS VOID OR Error = Write("notes.zip")
    IF written IS Error THEN
        PRINT written.Message
        RETURN
    END IF
    LET opened AS Compress.ZipArchive OR Error = Compress.ZipArchive.Open("notes.zip")
    IF opened IS Error THEN
        PRINT opened.Message
        RETURN
    END IF
    FOR index = 0 TO opened.EntryCount() - 1
        LET name AS STRING OR Error = opened.EntryName(index)
        IF name IS STRING THEN
            PRINT index, name
        END IF
    END FOR
    LET readme AS STRING OR Error = opened.ExtractText("notes/readme.txt")
    IF readme IS STRING THEN
        PRINT readme
    END IF
    LET missing AS STRING OR Error = opened.ExtractText("absent.txt")
    IF missing IS Error THEN
        PRINT missing.Code = Compress.NOT_FOUND
    END IF
    opened.Close()
END FUNCTION
```

```
0 mimetype
1 notes/readme.txt
Compressed with DEFLATE.
TRUE
```

There are two ways to add an entry:

- `AddText`, `AddBytes` and `AddFile` compress the entry with DEFLATE.
- `AddStoredText` and `AddStoredBytes` keep it uncompressed. Some formats require this. An EPUB must begin with an uncompressed `mimetype` entry, so that a reader can identify the file just by looking at its first bytes.

`ExtractText`, `ExtractBytes`, `ExtractFile` and `ExtractAll` read entries back. A name the archive does not hold gives `Compress.NOT_FOUND`.

`Close()` writes the archive's *central directory*, the index at the end of the file. Until it is written, the file is not a valid ZIP. An archive is also closed when its last reference ends, but only `Close()` can report that finishing it failed (because the disk is full, for example). So a program that writes an archive calls `Close()` and checks the result, as `Write` does above.

## Archives and the file system

An archive names files, and those names come from whoever made the archive. You should treat them like any other input from a stranger. An entry named `../../etc/passwd` would, if extracted naively, climb out of the destination folder and overwrite a system file. This attack is known as *Zip Slip*, and it has affected thousands of projects. `ExtractAll` refuses such an entry with `Compress.ZIP_SLIP`.

Every file `BNCompress` reads or writes passes through the same execution policy as `HOST.FileSystem` ([Chapter 13](13_files.md)). If the sandbox or the `host.filesystem.mode` setting denies access to a path, the library returns an `Error` with `Code` `Compress.POLICY_DENIED` before reading or writing the file.

A symbolic link is a file that points to another path, and a link left inside a writable folder could redirect a write somewhere else. Under a root, `BNCompress` opens files the way `FS.Open` does. A path that reaches a link is `Compress.POLICY_DENIED`, and nothing is written through it. That covers the file itself, a link to a file that does not exist yet, and a linked folder on the way.

An archive also records a Unix mode (permission bits) for each entry, and `BNCompress` never applies it. An extracted file gets the same permissions as a file the program creates with `FS.Open`. So an archive cannot install a program that runs with its owner's privileges.

The common thread in this section is a rule worth remembering: an archive is data, not instructions. It may say what it likes about names, links and permissions, and the program decides what actually happens on disk.

---

[Contents](toc.md)

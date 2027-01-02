# Appendix L: BNFfi — C Foreign Function Interface

[← Previous: Appendix K: BNCrypto](appendix_k_bncrypto.md) · [Contents](toc.md)

An enormous amount of useful code is already written in C: compression, image formats, databases, operating system services. No new language can rewrite all of it, and none should try. Instead, a language offers a *foreign function interface* (FFI): a way to call a function in a compiled C library as if it were one of its own.

The `BNFfi` standard module is that interface for Basic Next. It is dynamic: you name the library and the function at run time, and you describe the arguments with ordinary objects. No language extensions and no special compiler keywords are needed. Both the interpreter (`bni run`) and the native compiler (`bnc`) run `BNFfi` calls with exactly the same observable behaviour. Chapter 18 tells the longer story of native libraries; this appendix is the reference.

## The Confinement and Safety Warning

Everything else in this book has lived inside a safe world. Basic Next checks array bounds, tracks memory with automatic reference counting, and never lets you read memory you do not own. A C library lives outside that world. The moment you call into it, those guarantees stop at the border.

* **Calling C code escapes the sandbox.** A C function can write to any memory, make any system call, or crash the whole process.
* **Basic Next cannot check the signature.** A compiled C library does not record the types of its parameters, so Basic Next has no way to know what the function expects. If the arguments you pass to `C.Call` do not match the real C function, the result is *undefined behaviour*: anything can happen, including a program that seems to work until the day it does not.
* **Use the wrapper pattern.** Never let raw `BNFfi` types spread through your program. Put every foreign call inside one dedicated, strongly typed Basic Next class.

Why is the wrapper so important? Because it keeps the danger in one small place. If the C signature is wrong, there is exactly one file to check. The rest of the program sees an ordinary Basic Next class with ordinary types, and keeps all the guarantees of the language.

## Module Import and Types

To use the foreign function interface, import the standard module:

```basicnext
IMPORT BNFfi AS C
```

C and Basic Next do not describe types the same way. A Basic Next `INTEGER` is always exactly 32 bits, on every platform. C only promises minimums: a C `int` is usually 32 bits, but a C `long` is 32 bits on Windows and 64 on Linux. So you cannot just pass an `INTEGER` and hope. `BNFfi` gives you one class for each C type, and you say exactly which one the C function expects:

* Fixed-width signed integers: `C.Int8`, `C.Int16`, `C.Int32`, `C.Int64`
* Fixed-width unsigned integers: `C.UInt8`, `C.UInt16`, `C.UInt32`, `C.UInt64`
* Platform-dependent C integers: `C.Int`, `C.UInt`, `C.Long`, `C.ULong`, `C.SizeT`. Their size follows the platform, just as in C.
* Floating-point numbers: `C.Float32` (32-bit `float`), `C.Double` (64-bit `double`)
* Booleans and text: `C.Bool`, `C.String`
* Return and handle types: `C.Void`, `C.Handle`, `C.HandleResult`. A handle is an opaque C pointer.
* Contiguous arrays: `C.ByteArray`, `C.Int8Array`, `C.Int16Array`, `C.Int32Array`, `C.Int64Array`, `C.UInt16Array`, `C.UInt32Array`, `C.UInt64Array`, `C.FloatArray`, `C.DoubleArray`

## Calling a C Function

A C call takes three steps:

1. Create an argument list (`C.Args`) and append one typed argument object for each parameter with `.Add(...)`.
2. Create an object of the C type the function returns. The call will store the result in it.
3. Call `C.Call(library, symbol, args, result)`. The *symbol* is the function's name inside the library.

Here we call `strlen` from the C library on macOS:

```basicnext
IMPORT BNFfi AS C

FUNCTION Start() AS INTEGER
    LET args AS C.Args = NEW C.Args()
    args.Add(NEW C.String("hello foreign function interface"))

    LET result AS C.SizeT = NEW C.SizeT(0)
    LET status AS VOID OR Error = C.Call("libSystem.B.dylib", "strlen", args, result)

    IF status IS Error THEN
        PRINT "Call failed: ", status.Message
        RETURN 1
    END IF

    PRINT "Length: ", result.Value()
    RETURN 0
END FUNCTION
```

`C.Call` returns `VOID OR Error`. It reports the failures it *can* detect: the library was not found, or it has no function with that name. It cannot detect a wrong signature, as we saw above.

## Reading Strings from Pointers

Many C functions return text as a pointer to characters (`const char *`). To receive one, use a `C.HandleResult`. Its value is a `C.Handle`, or `NULL` if the C function returned a null pointer. Call `ReadString()` on the handle to copy the characters into a Basic Next `STRING`:

```basicnext
IMPORT BNFfi AS C

FUNCTION ReadGreeting() AS STRING OR Error
    LET empty_args AS C.Args = NEW C.Args()
    LET result AS C.HandleResult = NEW C.HandleResult()

    LET status AS VOID OR Error = C.Call("mylib", "get_greeting", empty_args, result)
    IF status IS Error THEN
        RETURN status
    END IF

    LET handle AS C.Handle OR NULL = result.Value()
    IF handle IS NULL THEN
        RETURN ""
    END IF

    RETURN handle.ReadString()
END FUNCTION
```

Notice that the type `C.Handle OR NULL` forces you to handle the null pointer before you read. In C, forgetting that check is one of the most common crashes. Here the compiler will not let you forget it.

## Passing Arrays In-Place

Sometimes a C function works on a whole buffer of numbers at once, for example to scale a signal or sort an array. Copying the data back and forth would be slow, so you can pass a Basic Next dynamic region (`POINTER TO T[]`) directly. The C function reads or changes the elements in place:

```basicnext
IMPORT BNFfi AS C

FUNCTION ScaleBuffer() AS VOID
    LET buffer AS POINTER TO FLOAT[] = NEW FLOAT[4]
    buffer[0] = 1.0
    buffer[1] = 2.0
    buffer[2] = 3.0
    buffer[3] = 4.0

    LET args AS C.Args = NEW C.Args()
    args.Add(NEW C.DoubleArray(buffer))
    args.Add(NEW C.Int32(4))
    args.Add(NEW C.Double(2.5))

    LET res AS C.Void = NEW C.Void()
    LET status AS VOID OR Error = C.Call("mylib", "scale_floats", args, res)

    RELEASE buffer
END FUNCTION
```

Be careful with the length. A C function has no way to know how long the buffer is, so you pass the count yourself (here, `4`). If you pass a larger number, the C code will write past the end, and Basic Next's bounds checks cannot stop it, because they do not run inside C.

## The Wrapper Pattern

Never scatter `C.Call` invocations through your business logic. Wrap each foreign library in a domain class, as here for the zlib compression library:

```basicnext
IMPORT BNFfi AS C

EXPORT CLASS Compression
    PRIVATE lib_name AS STRING

    PUBLIC FUNCTION CONSTRUCTOR()
        THIS.lib_name = "z"
    END FUNCTION

    PUBLIC FUNCTION Version() AS STRING OR Error
        LET args AS C.Args = NEW C.Args()
        LET res AS C.HandleResult = NEW C.HandleResult()
        LET status AS VOID OR Error = C.Call(THIS.lib_name, "zlibVersion", args, res)
        IF status IS Error THEN
            RETURN status
        END IF
        LET h AS C.Handle OR NULL = res.Value()
        IF h IS NULL THEN
            RETURN ""
        END IF
        RETURN h.ReadString()
    END FUNCTION
END CLASS
```

Code that uses `Compression` calls `Version()` and gets a `STRING OR Error`. It never sees a handle, a library name, or a C type. If tomorrow you replace zlib with another library, or with a standard module such as `BNCompress` (Appendix N), only this class changes.

## Library Resolution and CLI Options

When you name a library such as `"z"` or `"mylib"`, `BNFfi` must find the actual file on disk. It looks in these places, in order:

* Directories passed with `--ffi-path <dir>`. The option can be repeated, and earlier options win.
* The directories listed in `host.libraries.ffi_paths`, in the `bnconfig.toml` that goes with the program. A compiled program reads this list too, so it finds the same library that `bni` found.
* The standard operating system loader paths (`/usr/lib`, `/usr/local/lib`, and the standard Windows system search).

For example, this file tells `BNFfi` to look in a `clibs` folder next to it:

```toml
[host.libraries]
ffi_paths = ["clibs"]
```

A relative directory starts from the folder that holds `bnconfig.toml`, not from the folder where you run the program. Do not confuse this list with `native_roots`, the directories of the native modules of [Chapter 18](18_native_libraries.md). The two lists are kept apart on purpose: a folder full of C libraries should not become a place from which native modules are loaded.

The explicit options come first so that you, not the machine's configuration, decide which library a program loads. That matters both for reproducibility and for security: a program should not pick up a different library just because someone changed a system directory.

Compilation with `--sandbox` restricts access to unverified external foreign code.

### BNFfi Versus Native Modules

Do not confuse `BNFfi` with the native modules of [Chapter 18](18_native_libraries.md). They solve different problems, and they make different promises:

| | Native module (Chapter 18) | `BNFfi` |
| --- | --- | --- |
| Interface | declared in a `.bn` file, checked against the library by an interface hash | described at run time by `C.Args` and a result object; nothing is checked |
| Loading | only from the native home and `host.libraries.native_roots`; `BN_LIBRARY_PATH` is refused | `--ffi-path`, then `host.libraries.ffi_paths`, then the system paths |
| Failures | a status that is never data, an `Error` or a stop at the call | whatever the C function does |
| Access to the system | through the host table, held to the program's capability ceiling | direct: the C code does not go through the host table, so `HOST` policies do not confine it |

In short, a native module is a contract checked by the toolchain, and `BNFfi` is a direct call with no contract at all. Use `BNFfi` to experiment with a C library, or for a quick one-off call. When the code will live for a long time or run on other people's machines, write a native module instead: the binding descriptor, the interface hash, and the capability ceiling exist precisely to make that safe.

---

[Next: Appendix M: BNDispatch →](appendix_m_bndispatch.md)

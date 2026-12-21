# Native Libraries

[← Previous: Architecture](17_architecture.md) · [Contents](toc.md)

Some of the most valuable software in the world is written in C or Rust: database engines, cryptography libraries, image decoders, scientific packages. Decades of work have gone into them. Rewriting them in Basic Next would be slow, expensive, and likely to introduce bugs. A practical language must be able to *use* them.

This chapter explains how. You will see how a Basic Next module declares a native interface, how native resources take part in reference counting through `HOST.NativeHandle`, how the build information lives in a separate *binding descriptor*, and how both `bni` and `bnc` check and load native code without weakening the security of the host.

Most programmers only ever *use* native libraries, through ordinary `IMPORT`s, and never notice the difference. This chapter is for the moment you want to understand what happens underneath, or to write such a library yourself.

## The Native Boundary

When two pieces of code are compiled separately, perhaps even in different languages, they still have to agree on very low-level details before one can call the other. Where are the arguments placed? How is the result returned? Who frees which memory? How are errors reported? This set of rules is called an **Application Binary Interface**, or *ABI* (Levine, 1999). If an API is the agreement between two pieces of code at the level of *names and types*, an ABI is the agreement at the level of *bits and bytes*.

Many languages put these details right into their source code: calling conventions, symbol names, link flags. Every library author must then repeat them in every program file, and every reader must wade through them.

Basic Next separates the two concerns. A native library comes as two files side by side:

* A **module file** (`<Module>.bn`), written in ordinary Basic Next, that declares the types, functions, methods, and constructors that callers see. This is the *what*.
* A **binding descriptor** (`<Module>.binding`) that records the build information: the format version, the ABI version, the name of the native library, and any `HOST` capabilities the native code uses. This is the *how*.

The language itself adds no keywords for native libraries. That follows the principle of keeping the core small ([chapter 11](11_standard_library.md)): the module file reads exactly like any other module.

There is one more important rule. Native code never gets a private copy of the Basic Next runtime. Whenever a native library needs to print to the console, create a `STRING`, manage a reference count, or open a file, it calls a function in a *host table* that is handed to it. So every service a native library uses goes through the same doorway as everything else, and both `bni` and a `bnc` executable apply the same security policy to it.

## Bodyless Native Declarations

First, two terms. A *declaration* states the name and signature of an operation: what it is called, what it takes, what it returns. A *definition* also supplies its implementation, the code that does the work.

In every module so far ([chapter 5](05_functions.md) and [chapter 9](09_classes_and_interfaces.md)), each function, method, and `CONSTRUCTOR` has been a definition that ends with `END FUNCTION`, even when its body is empty:

```basic
FUNCTION NoOp() AS VOID
END FUNCTION
```

A **bodyless declaration** is just the header line, with no body and no `END FUNCTION`. In Basic Next, it means: "this operation exists, but its implementation lives in native code".

```basic
EXPORT FUNCTION NativeAdd(a AS INTEGER, b AS INTEGER) AS INTEGER
```

This is a clever use of something the language already had. No new keyword is needed: the *absence* of a body says "native". But because an accidentally missing body could otherwise slip through, the compiler is strict about where bodyless declarations may appear:

* Inside a `CLASS` that extends `HOST.NativeHandle`, bodyless instance methods, `STATIC` methods, and `CONSTRUCTOR`s are native. Ordinary methods *with* a body are also allowed in the same class, so a module can wrap low-level native operations in friendlier Basic Next helpers.
* Inside a module whose binding descriptor names a native library, bodyless class methods, `STATIC` methods, `CONSTRUCTOR`s, and module-level functions are native.
* An `ASYNC FUNCTION` or a `DESTRUCTOR` can never be bodyless.

Anywhere else, a bodyless declaration is almost certainly a mistake, a function whose body you forgot to write, and the compiler says so:

<!-- bn-check: expect-error -->
```basic
FUNCTION Helper(x AS INTEGER) AS INTEGER

FUNCTION Start() AS VOID
    PRINT Helper(1)
END FUNCTION
```

Running `bni check` on that file reports:

```text
error[INVALID_NATIVE_DECLARATION]: Invalid native declaration: bodyless declaration 'Helper' is valid only in a class extending HOST.NativeHandle or a module with a native archive
  |
1 | FUNCTION Helper(x AS INTEGER) AS INTEGER
  | ^ invalid native declaration
  = cause: bodyless declarations belong to a class extending HOST.NativeHandle or a module with a native archive, and native handle classes cannot declare fields, STATIC variables, or a BN DESTRUCTOR
  = help: add a body and END FUNCTION, or follow the HOST.NativeHandle rules
```

## Opaque Handles with `HOST.NativeHandle`

Native libraries usually manage *resources*: a database connection, the state of an encryption, an open image. The caller needs to hold on to such a resource and pass it back to the library, but must not poke at its insides, which may change between versions of the library.

The standard solution is an **opaque handle**: a value that stands for the resource, which callers can store, copy, and pass around, but whose internal layout is hidden. It is information hiding ([chapter 8](08_modules.md)) applied to a single value (Parnas, 1972). You have used opaque handles all your programming life: an open file in [chapter 13](13_files.md) is one. Operating systems represent open files as *file descriptors* for exactly this reason.

In Basic Next, an opaque native handle is a class that extends `HOST.NativeHandle`. Like every capability ([chapter 12](12_host.md)), it needs no import:

```basic
EXPORT CLASS Counter EXTENDS HOST.NativeHandle
    PUBLIC FUNCTION Value() AS INT64
END CLASS

FUNCTION Start() AS VOID
END FUNCTION
```

With `IMPORT HOST.NativeHandle AS NativeHandle`, you can write `EXTENDS NativeHandle` instead; both name the same base class.

Since the state of a native handle belongs to the native library, not to Basic Next, a few rules apply. Each one prevents the Basic Next side and the native side from both trying to own the same thing:

* `HOST.NativeHandle` itself has no members.
* A class extending it declares no instance fields, no `STATIC` variables (`CONST`s are fine), and no Basic Next `DESTRUCTOR`. Where would a field live, when the object's memory is managed by native code? Breaking any of these rules is `INVALID_NATIVE_DECLARATION`.
* A bodyless `CONSTRUCTOR` acts as a native *factory* that creates and registers the handle. Methods with bodies are still allowed in the same class.
* A class cannot extend another class that extends `HOST.NativeHandle`. Implementing an `INTERFACE` is still allowed.

Trying to add a field fails when the program is checked:

<!-- bn-check: expect-error -->
```basic
IMPORT HOST.NativeHandle AS NativeHandle

EXPORT CLASS Counter EXTENDS NativeHandle
    PRIVATE count AS INT64
    PUBLIC FUNCTION Value() AS INT64
END CLASS

FUNCTION Start() AS VOID
END FUNCTION
```

```text
error[INVALID_NATIVE_DECLARATION]: Invalid native declaration: native handle class 'Counter' cannot declare instance field 'count'
  |
4 |     PRIVATE count AS INT64
  |     ^ invalid native declaration
```

While the program runs, a native handle behaves exactly like any other object under ARC ([chapter 10](10_memory.md)):

* Assigning a handle copies a strong reference. `RELEASE` drops one, and the library's *destroy* function runs exactly once, when the last strong reference ends.
* `IS` and `IS NULL` test handle identity, just as with ordinary classes ([chapter 7](07_alternatives_and_errors.md) and [chapter 9](09_classes_and_interfaces.md)).
* A native handle never crosses into an `ASYNC` task ([chapter 15](15_concurrency.md)). Many native libraries are not safe to use from several threads at once, and this rule guarantees they never are.
* Whether a library also offers an explicit `Close` method is up to its designer. Either way, ARC guarantees the resource is destroyed when nothing refers to it any more.

> **Design note: why reuse ARC for native resources?**
>
> In many languages, resources from C libraries live outside the language's memory management. The programmer must remember to call a `free` or `close` function by hand, and forgetting leaks the resource, while calling it twice crashes the program. These are exactly the C bugs that [chapter 10](10_memory.md) described.
>
> By making native handles ordinary ARC objects, Basic Next gives them the same guarantees as everything else: destroyed exactly once, at a predictable moment, never used after release. The library author writes one destroy function; every user of the library gets correct cleanup for free.

### A Complete Native Module

Here is a complete native module, `DemoCounter.bn`. It has a module constant, a native handle class with two native methods and one Basic Next helper method, and a native module-level function:

<!-- bn-check: see examples/ch18-native-counter -->
```basic
IMPORT HOST.NativeHandle AS NativeHandle

EXPORT CONST DEFAULT_STEP AS INT64 = 1

EXPORT CLASS Counter EXTENDS NativeHandle
    PUBLIC FUNCTION CONSTRUCTOR(start AS INT64)
    PUBLIC FUNCTION Value() AS INT64
    PUBLIC FUNCTION Doubled() AS INT64
        RETURN SELF.Value() * 2
    END FUNCTION
END CLASS

EXPORT FUNCTION NativeAdd(a AS INTEGER, b AS INTEGER) AS INTEGER
```

A program imports and uses `DemoCounter` like any other module. Nothing at the call site reveals that native code is involved:

<!-- bn-check: see examples/ch18-native-counter -->
```basic
IMPORT DemoCounter AS Demo

FUNCTION Start() AS VOID
    LET counter AS Demo.Counter = NEW Demo.Counter(21)
    PRINT counter.Doubled()
    PRINT Demo.NativeAdd(2, 3)
    RELEASE counter
END FUNCTION
```

When `counter.Doubled()` runs, Basic Next executes the method body from `DemoCounter.bn`, which calls the native `SELF.Value()` and doubles the result. When `RELEASE counter` drops the last strong reference, the runtime calls the library's destroy function, before `Start` returns.

## The Binding Descriptor

Next to `DemoCounter.bn` sits `DemoCounter.binding`, a small text file, with fields separated by tabs, that tells the toolchain how to connect the module to its native code:

```text
binding	2
abi	0
archive	bn_demo_counter
```

Each line states one fact:

* `binding` is the version of the descriptor format (`2`).
* `abi` is the version of the Basic Next native ABI that the library implements (`0`).
* `archive` is the name of the native library (`bn_demo_counter`), without the prefixes or extensions that differ between platforms.
* Optional `uses` lines (such as `uses	Console` or `uses	FileSystem`) declare which `HOST` capabilities the native code may request through the host table. The program must still name any such capability itself ([chapter 12](12_host.md)), so a program's own source always shows every kind of effect it can have on the system.

### The Interface Hash

What if someone updates `DemoCounter.bn`, adding a parameter to a function, but forgets to rebuild the native library? The two would no longer match. In C, such a mismatch often goes unnoticed until the program crashes in a strange place, because the native code reads an argument that was never passed.

Basic Next guards against this with a fingerprint. From the module's native declarations and its descriptor, the toolchain computes a 32-byte SHA-256 *interface hash* (`bn-interface-1`). It covers the ABI version, the native handle types, and, for every native member, its symbol name, receiver, parameter types, and how its result is returned. Change any of these and the hash changes.

Every conforming native library exports a small structure, `bn_<lib>_library_info`, that carries its `abi_version` and the interface hash it was built against. Both static verification and dynamic loading compare the descriptor, the library's exported symbols, the ABI version, and the interface hash. A stale or mismatched library is refused *before* any user code runs.

## Static Linking and Dynamic Loading

There are two moments when a program can be joined to a native library (Levine, 1999):

* **Static linking** copies the library's code into the executable when it is built. The result is one self-contained file.
* **Dynamic loading** keeps the library as a separate file (a *shared object*) and joins it to the program when the program starts. Several programs can share one copy, and the library can be updated without rebuilding them.

Basic Next supports both, from the same `.bn` file and the same `.binding` descriptor:

* **Static compilation (`bnc`, the default):** `bnc` finds the library's static archive (`lib<archive>.a` on Unix, `<archive>.lib` on Windows), checks its symbols and its `bn_<lib>_library_info`, and links it together with the runtime `libbn_rt.a` into one native executable.
* **Dynamic compilation (`bnc --dynamic-libraries`):** `bnc` does not link the archives. Instead, it records in the executable each library's name, ABI version, interface hash, and the symbols it needs. When the program starts, before `Start` runs, the runtime loads the matching shared object, looks up every required symbol, and keeps the library loaded until the process ends.
* **Interpretation (`bni run`):** when a program uses a native module that is not built into `bni`, the interpreter finds, checks, and loads its shared object before `Start` runs, using exactly the same loader and the same refusal rules.
* **Static analysis (`bni check`, `bni lsp`, `bni dap`):** tools that only analyze a program never load or even inspect a shared object. `bni check` on the `DemoCounter` example succeeds with only `DemoCounter.bn` and `DemoCounter.binding` present, even if no native library is installed. This means your editor can check a program safely without ever running anyone's native code.

An `IMPORT` of a native module that the program never actually uses requires neither a static archive nor a shared object.

## Native Library Roots and Refusals

Loading native code while a program runs is a serious security boundary. Native code runs with all the privileges of the process, and it runs *before* `Start`, before the program has any chance to check anything. If an attacker can steer the loader to an untrusted directory, a symbolic link, or a file they are able to change, their code runs instead of the library you meant (Saltzer and Schroeder, 1975). Attacks of this kind, often called *DLL hijacking* on Windows, are a well-known and recurring problem.

Basic Next therefore refuses the usual "search everywhere" approach. It loads native code only from a few explicit, verified directories called *roots*.

### Search Order and `bnconfig.toml`

For each library `<name>`, the loader looks for the platform's shared-object file (`lib<name>.dylib` on macOS, `lib<name>.so` on Linux, `<name>.dll` on Windows) in the subdirectory `<root>/<os>-<arch>/`. Here `<os>-<arch>` names the platform, such as `macos-aarch64`, `linux-x86_64`, or `windows-x86_64`. The search order is fixed, and the first match wins:

1. First, the backend's **native home**. It is worked out from the real location of the running executable, and never from environment variables. For `bni`, it is `<prefix>/lib/` when `bni` is in `<prefix>/bin/` (otherwise `<executable directory>/lib/`). For a `bnc --dynamic-libraries` executable, it is `<executable directory>/lib/`.
2. Then, each directory listed in `host.libraries.native_roots` in the deployment's `bnconfig.toml`, in the order listed.

`BN_HOME` only locates `.bn` modules, and never selects a shared object.

To allow more directories besides the native home, add a `[host.libraries]` table to `bnconfig.toml` (found in the working directory, or through `BN_HOST_CONFIG`, as in [chapter 12](12_host.md)):

```toml
[host.libraries]
native_roots = ["providers", "/opt/example/bn-providers"]
```

Relative entries are resolved from the directory that contains the `bnconfig.toml` file. If `[host.libraries]` is not a table, or any entry of `native_roots` is not a nonempty string, does not exist, is not a directory, or is a symbolic link (or a Windows reparse point), the program stops before `Start` with `CONFIG_INVALID` and exit status 2, on both backends:

```text
error[CONFIG_INVALID]: invalid HOST configuration "/path/to/bnconfig.toml": invalid value for host.libraries.native_roots
```

### Refusals Before Any Code Runs

Here is the most important safety property of the loader. Both `bni run` and a `bnc --dynamic-libraries` executable inspect the file's path, its permissions, and its `bn_<lib>_library_info` bytes *before* asking the operating system to load it (with `dlopen` or `LoadLibraryExW`). This matters because the operating system's loader runs some of the library's code, its initializers, as part of loading. Checking first means a refused library never gets to run a single instruction.

On any refusal, both backends print the same `LIBRARY_LOAD_REFUSED` diagnostic to standard error and exit with status 2, before `Start`:

```text
error[LIBRARY_LOAD_REFUSED]: native provider `bn_demo_counter` was not found in any authorized root
```

Loading is refused in each of these cases:

* **`BN_LIBRARY_PATH` is set (to anything nonempty).** It is never accepted as a search path. Setting it causes an immediate refusal, so nobody can come to rely on an environment variable that an attacker might also control.
* **Missing file.** No matching shared object exists under the native home or any listed root.
* **Symbolic link or reparse point.** The `<os>-<arch>` directory or the shared-object file is a link. A link could point anywhere.
* **Not a regular file.** The entry is, for example, a directory or a named pipe.
* **Unsafe ownership or permissions.** The root, the `<os>-<arch>` directory, or the file is writable by anyone other than its owner. On Unix, the owner must be the current user or root, with no group or other write permission, and the directories above the root must not be writable by group or others unless the sticky bit is set. On Windows, the file is held open with `FILE_FLAG_OPEN_REPARSE_POINT` and without write or delete sharing while it is loaded; its owner must be the current user, Administrators, SYSTEM, or TrustedInstaller; and any null DACL, or any permission entry granting write, append, delete, `WRITE_DAC`, or `WRITE_OWNER` (or the right to modify a directory's children) to anyone else, is refused.
* **Unsupported ABI version.** `bn_<lib>_library_info` is missing, or reports an `abi_version` that the host does not support or that disagrees with the descriptor.
* **Interface hash mismatch or missing symbol.** The library's interface hash disagrees with the one computed from the module, or a required native function or destroy function is missing.

The rule about write permissions deserves a moment's thought. Why refuse a file just because someone *else* could write to it? Because if another user can change the library, that user can put their own code into your program. The library is only as trustworthy as the least trustworthy person who can modify it.

> **Design note: why so strict?**
>
> Every one of these refusals closes a door that attackers have used against real software. Many loaders search the current directory, or a path from an environment variable, or follow links without checking; each habit has led to attacks where a planted file was loaded instead of the real library. Basic Next takes the view that loading native code is too dangerous to be convenient by default. The program may stop with a clear error that tells you exactly what is wrong. It will never silently run code from a place you did not authorize.

## Diagnostics Introduced in This Chapter

| Diagnostic | Raised when |
| --- | --- |
| `INVALID_NATIVE_DECLARATION` | A bodyless declaration appears outside a native handle class or a native module, or a class extending `HOST.NativeHandle` declares a field, a `STATIC` variable, a Basic Next `DESTRUCTOR`, or subclasses another native handle class. |
| `CONFIG_INVALID` | `[host.libraries]` or `host.libraries.native_roots` in `bnconfig.toml` is malformed, missing, not a directory, or a symbolic link / reparse point. Execution stops before `Start` with exit status `2`. |
| `LIBRARY_LOAD_REFUSED` | A required native provider shared object cannot be resolved or fails any security, ownership, ABI, interface-hash, or symbol check. Execution stops before `Start` with exit status `2` on both backends without running shared-object initializers. |

## Summary

* An **ABI** is the low-level agreement that lets separately compiled code call each other.
* A native library is a normal **module file** plus a **binding descriptor**. The language adds no keywords for it.
* A **bodyless declaration** marks an operation implemented in native code. It is only allowed in native handle classes and native modules.
* Native resources are **opaque handles**: classes extending `HOST.NativeHandle`, with no fields of their own, managed by ARC like any other object.
* An **interface hash** fingerprints the native interface, so a stale or mismatched library is refused before any code runs.
* The same module works with **static linking** (`bnc`) and **dynamic loading** (`bni run`, `bnc --dynamic-libraries`). Analysis tools never load native code.
* Dynamic loading uses only the **native home** and the roots in `host.libraries.native_roots`, and checks ownership, permissions, ABI version, and interface hash *before* the operating system loads anything.

This is the end of the main text. You have learned a complete language, from its first `PRINT` to its memory model, its concurrency, and the way it reaches safely into the world outside. The appendices that follow are reference material: consult them when you need the details of a particular module.

## References

* Levine, J. R. (1999). *Linkers and Loaders*. Morgan Kaufmann.
* Parnas, D. L. (1972). On the criteria to be used in decomposing systems into modules. *Communications of the ACM*, 15(12), 1053–1058. https://doi.org/10.1145/361598.361623
* Saltzer, J. H., and Schroeder, M. D. (1975). The protection of information in computer systems. *Proceedings of the IEEE*, 63(9), 1278–1308. https://doi.org/10.1109/PROC.1975.9939

---

[Next: Appendices →](appendices.md)

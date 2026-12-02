# Native Libraries

[← Previous: Architecture](17_architecture.md) · [Contents](toc.md)

The previous chapter showed how a Basic Next program travels through one front end into two backends, with each host capability backed by a single shared core. Programs also rely on libraries implemented in C or Rust — database engines, cryptographic primitives, parsers, or domain-specific native modules — that sit outside the language core. This chapter explains how a Basic Next module declares a native interface, how opaque native resources participate in reference counting through `HOST.NativeHandle`, how build metadata lives in a binding descriptor, and how both `bni` and `bnc` verify and load native providers without weakening host security.

## The Native Boundary

An *Application Binary Interface* (ABI) defines the low-level calling rules by which code compiled separately — possibly in different languages — exchanges arguments, return values, memory ownership, and errors across a binary boundary (Levine, 1999). When a language embeds foreign-interface details directly in its source syntax, every library author has to repeat calling conventions, symbol prefixes, and link flags inside program files.

Basic Next separates the two concerns. A native library ships two paired files:

* A **module file** (`<Module>.bn`), written in Basic Next, that declares the exported types, functions, methods, and constructors callers see.
* A **binding descriptor** (`<Module>.binding`), placed beside the module file, that records the build metadata: the descriptor version, the ABI version, the provider archive name, and any `HOST` capabilities the native code uses.

The language adds no reserved words for native libraries. Every native call crosses through one host runtime context: when a native provider prints to the console, allocates a `STRING`, manages an ARC handle, or opens a file, it invokes a function pointer in the host table passed to it rather than carrying a second copy of the Basic Next runtime. Both `bni` and a `bnc` executable enforce the same execution policy on every host service a provider invokes.

## Bodyless Native Declarations

A *declaration* states the name and signature of an operation; a *definition* supplies its implementation. In ordinary Basic Next modules (chapter 5 and chapter 9), every function, method, and `CONSTRUCTOR` is a definition that closes with `END FUNCTION`, even when its body contains no statements:

```basic
FUNCTION NoOp() AS VOID
END FUNCTION
```

A *bodyless declaration* writes the header on a single line with neither a statement block nor an `END FUNCTION`. In Basic Next, a bodyless declaration marks a native operation whose implementation lives in the module's native provider:

```basic
EXPORT FUNCTION NativeAdd(a AS INTEGER, b AS INTEGER) AS INTEGER
```

The compiler enforces strict boundaries on where a bodyless declaration may appear:

* Inside a `CLASS` that extends `HOST.NativeHandle`, bodyless instance methods, `STATIC` methods, and `CONSTRUCTOR` declarations are native. Ordinary Basic Next methods with a body and `END FUNCTION` are allowed in the same class, so a module can wrap low-level native operations in higher-level helpers.
* Inside a module whose binding descriptor names a native archive, a bodyless class method, `STATIC` method, `CONSTRUCTOR`, or module-level free function is native.
* `ASYNC FUNCTION` and `DESTRUCTOR` cannot be bodyless.

Writing a bodyless declaration in an ordinary module without a native archive and outside a native handle class is rejected during semantic analysis:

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

In modular design, an *opaque handle* hides the internal representation of a resource behind an abstract type so callers can hold references to it and invoke its operations without depending on its memory layout (Parnas, 1972). Operating systems use file descriptors for the same reason, and native libraries use opaque handles for database connections, cipher states, or native counters.

Basic Next expresses an opaque native handle class by extending `HOST.NativeHandle`. Like `HOST.Config` and `HOST.FileSystem` (chapter 12), `HOST.NativeHandle` must be imported explicitly before a module names it:

```basic
IMPORT HOST.NativeHandle AS NativeHandle
```

Once imported, a class may write either the import alias (`EXTENDS NativeHandle`) or the qualified name (`EXTENDS HOST.NativeHandle`). Writing `EXTENDS HOST.NativeHandle` without the `IMPORT` is a static error:

<!-- bn-check: expect-error -->
```basic
EXPORT CLASS Counter EXTENDS HOST.NativeHandle
    PUBLIC FUNCTION Value() AS INT64
END CLASS

FUNCTION Start() AS VOID
END FUNCTION
```

```text
error[NAME_NOT_FOUND]: Undefined name: Name 'HOST.NativeHandle' was not found in the imports of this module (add IMPORT HOST.NativeHandle AS NativeHandle).
  |
1 | EXPORT CLASS Counter EXTENDS HOST.NativeHandle
  |                              ^ unknown name
```

Because the state of a native handle belongs to the native provider rather than to Basic Next's object layout, `HOST.NativeHandle` imposes a small set of structural rules:

* `HOST.NativeHandle` declares no members of its own.
* A class extending `HOST.NativeHandle` declares no instance fields, no `STATIC` variables (`CONST` declarations are allowed), and no Basic Next `DESTRUCTOR`. Violating any of these is rejected with `INVALID_NATIVE_DECLARATION`.
* A bodyless `CONSTRUCTOR` in a native handle class acts as a native factory that allocates and registers the handle; Basic Next methods with bodies remain allowed in the same class.
* A class cannot `EXTENDS` another class that extends `HOST.NativeHandle`; implementing an `INTERFACE` with `IMPLEMENTS` remains allowed.

Trying to store a Basic Next field on a native handle class fails at check time:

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

At run time, a native handle participates in Automatic Reference Counting just like an ordinary class instance (chapter 10):

* Assigning a handle copies a strong reference; `RELEASE` drops one strong reference, and the provider's destroy function runs once when the last strong reference ends.
* `IS` and `IS NULL` test handle identity, just as with Basic Next classes (chapter 7 and chapter 9).
* A native handle never crosses an `ASYNC` task boundary (chapter 15), so thread-confined native state cannot be aliased unsafely across worker threads.
* Explicit resource closing (such as a `Close` method) stays a design choice of each library; ARC still guarantees destruction when the handle becomes unreachable.

Here is a complete native module, `DemoCounter.bn`, combining a module constant, a native handle class with bodyless native methods and a Basic Next helper method, and a free native function:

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

A program imports and calls `DemoCounter` with no special syntax at the call site:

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

When `counter.Doubled()` runs, Basic Next executes the method body in `DemoCounter.bn`, which calls the native `SELF.Value()` and doubles the result. When `RELEASE counter` drops the final strong reference, the runtime invokes the provider's destroy function before `Start` returns.

## The Binding Descriptor

Beside `DemoCounter.bn` sits `DemoCounter.binding`, a tab-separated descriptor file that tells the toolchain how to bind the module to its native binary:

```text
binding	2
abi	0
archive	bn_demo_counter
```

Each line states one fact:

* `binding` selects the descriptor format version (`2`).
* `abi` names the Basic Next native ABI version the provider implements (`0`).
* `archive` names the native library (`bn_demo_counter`), without platform prefixes or extensions.
* Optional `uses` lines (such as `uses	Console` or `uses	FileSystem`) declare the `HOST` capabilities the native provider may request through the host table. Any capability a provider uses must still be imported by the executable module (chapter 12), preserving the rule that a program's imports declare every system effect it can cause.

From the module's native declarations and its descriptor, the toolchain computes a 32-byte SHA-256 *interface hash* (`bn-interface-1`) covering the ABI version, native handle types, and every native member's symbol name, receiver, parameter types, and result convention. Every conforming provider binary exports a small `bn_<lib>_library_info` structure carrying its `abi_version` and that same 32-byte interface hash. Both static verification and dynamic loading cross-check the descriptor, the binary's exported symbols, the ABI version, and the interface hash so a stale or mismatched binary is refused before user code runs.

## Static Linking and Dynamic Loading

Binding a program to a native library can happen at link time (*static linking*) or at process startup (*dynamic loading*) (Levine, 1999). Basic Next supports both modes from the same `.bn` source and `.binding` descriptor:

* **Static compilation (`bnc`, default):** `bnc` resolves the provider's static archive (`lib<archive>.a` on Unix, `<archive>.lib` on Windows), verifies its symbols and `bn_<lib>_library_info`, and links it together with `libbn_rt.a` into one self-contained native executable.
* **Dynamic compilation (`bnc --dynamic-libraries`):** `bnc` skips linking static provider archives. Instead, it embeds each used provider's archive name, ABI version, interface hash, and required symbol names into the executable. At startup, before `Start` runs, the runtime loads the matching shared object, resolves every required symbol into internal function-pointer slots, and keeps the library loaded for the lifetime of the process.
* **Interpretation (`bni run`):** when a program uses a native module that is not statically built into `bni`, the interpreter resolves, verifies, and loads its shared object before `Start` runs using the exact same loader and refusal rules.
* **Static analysis (`bni check`, `bni lsp`, `bni dap`):** static tools never load or inspect a shared object. Running `bni check` on `main.bn` in the `DemoCounter` example succeeds with only `DemoCounter.bn` and `DemoCounter.binding` present, even when no shared object is installed.

An unused `IMPORT` of a native module requires neither a static archive nor a shared object.

## Native Library Roots and Refusals

Loading executable code at run time is a security boundary: if an attacker can steer the loader toward an untrusted directory, a symbolic link, or a writable file, arbitrary native code runs with the process's privileges before the program even starts (Saltzer and Schroeder, 1975). Basic Next therefore refuses ambient search paths and restricts dynamic loading to explicit, verified roots.

### Search Order and `bnconfig.toml`

For each required archive `<name>`, the loader looks for the platform shared object (`lib<name>.dylib` on macOS, `lib<name>.so` on Linux, `<name>.dll` on Windows) under `<root>/<os>-<arch>/`, where `<os>-<arch>` is the host target pair such as `macos-aarch64`, `linux-x86_64`, or `windows-x86_64`. The search order is fixed, and the first match wins:

* First, the backend's **native home**, derived strictly from the canonical path of the running executable and never from environment variables: for `bni`, `<prefix>/lib/` when `bni` sits in `<prefix>/bin/` (otherwise `<executable directory>/lib/`); for a `bnc --dynamic-libraries` executable, `<executable directory>/lib/`.
* Second, each directory listed in `host.libraries.native_roots` in the deployment's `bnconfig.toml`, in declared order.

`BN_HOME` locates `.bn` modules only and never selects a shared object.

To authorize additional directories beside the native home, add a `[host.libraries]` table to `bnconfig.toml` (selected from the working directory or through `BN_HOST_CONFIG`, as in chapter 12):

```toml
[host.libraries]
native_roots = ["providers", "/opt/example/bn-providers"]
```

Relative entries are resolved against the directory of that `bnconfig.toml` file. If `[host.libraries]` is not a table, or any entry of `native_roots` is not a nonempty string, does not exist, is not a directory, or is a symbolic link (or Windows reparse point), startup stops before `Start` with `CONFIG_INVALID` and exit status `2` on both backends:

```text
error[CONFIG_INVALID]: invalid HOST configuration "/path/to/bnconfig.toml": invalid value for host.libraries.native_roots
```

### Refusals Before Any Code Executes

Both `bni run` and a `bnc --dynamic-libraries` executable inspect the target path, permissions, and the binary's `bn_<lib>_library_info` bytes *before* invoking the operating system's dynamic loader (`dlopen` or `LoadLibraryExW`). A refused shared object therefore never runs a C constructor or `DllMain`. On any refusal, both backends print the same `LIBRARY_LOAD_REFUSED` diagnostic to standard error and exit with status `2` before `Start`:

```text
error[LIBRARY_LOAD_REFUSED]: native provider `bn_demo_counter` was not found in any authorized root
```

Loading is refused under every one of these conditions:

* **`BN_LIBRARY_PATH` is set (nonempty):** `BN_LIBRARY_PATH` is never accepted as a native search path and triggers immediate refusal so operators cannot accidentally rely on an untrusted environment override.
* **Missing object or root outside the key:** no matching shared object exists under the native home or any directory listed in `host.libraries.native_roots`.
* **Symbolic link or reparse point:** the `<os>-<arch>` directory or the shared-object file itself is a symbolic link or a Windows reparse point.
* **Non-regular file:** the resolved entry is not a regular file (for example, a directory or FIFO).
* **Unsafe ownership or permissions:** the root, `<os>-<arch>` directory, or shared-object file is writable by anyone other than its owner. On Unix, the owner must be the current effective user or root, with no group or other write bits, and ancestor directories above the root must not be group- or world-writable without the sticky bit. On Windows, the file handle is held open with `FILE_FLAG_OPEN_REPARSE_POINT` and without write or delete sharing across the load, the owner must be the current user, Administrators, SYSTEM, or TrustedInstaller, and any null DACL or allow ACE granting write, append, delete, `WRITE_DAC`, or `WRITE_OWNER` (or directory child-modification rights) to another SID is refused.
* **Unserved ABI version:** `bn_<lib>_library_info` is missing or reports an `abi_version` that the host does not serve or that disagrees with the descriptor.
* **Interface hash mismatch or missing symbol:** the 32-byte `bn-interface-1` SHA-256 hash disagrees with the module's computed interface hash, or any required native member or handle destructor symbol is absent.

## Diagnostics Introduced in This Chapter

| Diagnostic | Raised when |
| --- | --- |
| `INVALID_NATIVE_DECLARATION` | A bodyless declaration appears outside a native handle class or a native module, or a class extending `HOST.NativeHandle` declares a field, a `STATIC` variable, a Basic Next `DESTRUCTOR`, or subclasses another native handle class. |
| `CONFIG_INVALID` | `[host.libraries]` or `host.libraries.native_roots` in `bnconfig.toml` is malformed, missing, not a directory, or a symbolic link / reparse point. Execution stops before `Start` with exit status `2`. |
| `LIBRARY_LOAD_REFUSED` | A required native provider shared object cannot be resolved or fails any security, ownership, ABI, interface-hash, or symbol check. Execution stops before `Start` with exit status `2` on both backends without running shared-object initializers. |

## Summary

Native libraries extend Basic Next without changing its core grammar. A library module declares its native operations as bodyless headers, marks opaque native resources by extending `HOST.NativeHandle` so Automatic Reference Counting manages their destruction, and keeps its ABI version, archive name, and capability requirements in a companion `.binding` descriptor. The toolchain computes a 32-byte interface hash from that contract and cross-checks every provider binary against it. The same module and descriptor work both statically with `bnc` and dynamically with `bni run` or `bnc --dynamic-libraries`, where both backends search only the executable's native home and the roots declared in `host.libraries.native_roots`, verify ownership, permissions, ABI version, and interface hash before loading, and refuse any untrusted or mismatched shared object before `Start` executes.

## References

* Levine, J. R. (1999). *Linkers and Loaders*. Morgan Kaufmann.
* Parnas, D. L. (1972). On the criteria to be used in decomposing systems into modules. *Communications of the ACM*, 15(12), 1053–1058. https://doi.org/10.1145/361598.361623
* Saltzer, J. H., and Schroeder, M. D. (1975). The protection of information in computer systems. *Proceedings of the IEEE*, 63(9), 1278–1308. https://doi.org/10.1109/PROC.1975.9939

---

[Next: Appendices →](appendices.md)

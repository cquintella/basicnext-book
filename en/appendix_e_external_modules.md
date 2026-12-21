# Appendix E: External Module Conventions

[← Previous: Appendix A: Keywords](21_keywords.md) · [Contents](toc.md)

The standard library contains many modules: mathematics, strings, JSON, web servers, databases, cryptography, compression. They were written at different times, for different jobs. Yet they all behave the same way in a few important respects, because they all follow the same small set of rules. Once you know these rules, every new module will feel familiar.

## The Rules

Every `BN*` module is an *external module*: it lives outside the core language and is backed by a host capability or a native provider. Every external module:

1. **Is never available automatically.** You must `IMPORT` it explicitly, with an alias. Nothing appears in your program that you did not ask for ([chapter 8](08_modules.md)).
2. **Reports problems as bounded, predictable errors.** If its native provider is missing or fails, the module returns an `Error` or stops with a named diagnostic. It never crashes or hangs in some unexplained way.
3. **Keeps its contract separate from the core grammar.** Each module has its own specification and its own tests. Changing a library never changes the language.
4. **May be implemented natively, without new syntax.** A module can be backed by Rust or C code, and its users cannot tell from the call site.

`HOST` is the only built-in interface in the language specification. Everything else, from `BNMath` and `BNString` to `BNCrypto`, `BNCompress`, `BNFfi`, and the constant-only `BNPallet`, follows these rules.

Why insist on this? Because a standard library that obeys one set of conventions is far easier to learn than a collection of modules that each invent their own. It is the principle of *low cognitive load* applied to the library as a whole.

## Module Search Path

When the toolchain meets an `IMPORT`, it looks for the module in one ordered list of directories. The first directory that contains the file wins:

1. the directory of the entry file;
2. the `modules/` subdirectory of that directory, if present;
3. the standard library (`modules/bn` in the installation, or the one named by the `BN_HOME` environment variable);
4. the directories in the `module_path` array of `config.toml`;
5. the directories given with `--module-path`, in command-line order.

The same list is used by `bni check`, `bni run`, `bni eval`, and `bnc`. [Chapter 8](08_modules.md#where-the-toolchain-looks-the-module-search-path) explains it with examples.

### Where the Standard Library Lives

The standard library is shipped as `.bn` source files. An installed toolchain finds it by starting from the location of its own executable, walking upward, and using the first of these locations that exists:

- `<prefix>/share/bn/modules/bn`, the standard Unix location used by the install scripts, next to the diagnostics catalogue;
- `<prefix>/lib/bn/modules/bn`;
- a portable `modules/bn` next to the executable, or in the working directory.

So a system-wide installation places the modules at, for example, `/usr/local/share/bn/modules/bn`, and needs no further setup. A bare release binary downloaded on its own finds none of these locations; in that case, you must name the standard library explicitly with `--module-path`, as the book's own example-checking script does.

## Native Members and `HOST.NativeHandle`

A library module backed by native code declares its native operations as *bodyless* functions, methods, or constructors: a single header line with no body and no `END FUNCTION`. Its opaque native resource types are classes that extend `HOST.NativeHandle`:

```basic
IMPORT HOST.NativeHandle AS NativeHandle

EXPORT CLASS Counter EXTENDS NativeHandle
    PUBLIC FUNCTION CONSTRUCTOR(start AS INT64)
    PUBLIC FUNCTION Value() AS INT64
    PUBLIC FUNCTION Doubled() AS INT64
        RETURN SELF.Value() * 2
    END FUNCTION
END CLASS

EXPORT FUNCTION NativeAdd(a AS INTEGER, b AS INTEGER) AS INTEGER
```

Here `CONSTRUCTOR`, `Value`, and `NativeAdd` are implemented in native code, while `Doubled` is ordinary Basic Next built on top of them.

A class extending `HOST.NativeHandle` declares no instance fields, no `STATIC` variables (`CONST`s are allowed), and no Basic Next `DESTRUCTOR`, because its state belongs to the native side. Its lifetime is still managed by ARC: the provider's destroy function runs when the last strong reference ends. Bodyless declarations are rejected anywhere other than a native handle class or a module whose binding descriptor names a native library, so a forgotten function body is never mistaken for native code.

Dynamic loading of native libraries (in `bni run` and in executables built with `bnc --dynamic-libraries`), the `[host.libraries].native_roots` setting in `bnconfig.toml`, and the `LIBRARY_LOAD_REFUSED` safety checks are explained in full in [Chapter 18](18_native_libraries.md).

---

[Next: Appendix F: BNJson →](appendix_f_bnjson.md)

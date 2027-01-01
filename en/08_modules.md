# Modules

[← Previous: Absence, Alternatives and Errors](07_alternatives_and_errors.md) · [Contents](toc.md)

Every program we have written so far fits in one file. Real programs do not. A text editor, a web server, or a game can easily run to tens of thousands of lines, and no one wants to scroll through all of them in a single file. Real programs also use code that someone else wrote: the standard library, and the services of the operating system.

Basic Next handles both needs with one simple mechanism. Every `.bn` file is a *module*. A module marks with `EXPORT` the things other files may use, and a file brings in another module with `IMPORT`. That is almost all there is to it. The rest of this chapter explains the details, and, more importantly, why dividing a program this way is such a good idea.

## Modules and Information Hiding

Splitting a program into files is easy. Splitting it *well* is not. Where should the lines go?

In 1972, David Parnas published a short paper that still guides programmers today. He asked how to divide a system into modules, and gave a surprising answer. The obvious approach is to follow the steps of the program: one module reads the input, the next processes it, the next prints the result. Parnas showed that this often leads to programs that are hard to change. His better rule was this: *each module should hide one design decision that is likely to change* (Parnas, 1972). The format of a data file, the choice of algorithm, the details of a particular device: each of these belongs inside one module, behind an *interface* that will not change when the decision does.

This idea is called *information hiding*, and it rests on a simple observation. Whatever other code *can* use, other code *will* come to depend on. Every dependency is a wire between two parts of the program, and when you change one end, the other end may break. A module therefore has two parts:

* Its **interface**: the things it makes available to the rest of the program. Other code depends on these, so they should change rarely.
* Its **implementation**: everything else. Because no other code can see it, you can rewrite it freely.

The smaller the interface, the more freedom you keep.

In Basic Next, the unit of modularity is the file. A declaration is part of a module's interface only if it is marked `EXPORT`; everything else is hidden. Another module gets access to the interface by importing it under an *alias*, a short name that keeps the imported names separate from its own. In [chapter 9](09_classes_and_interfaces.md), we will see the same idea again at a smaller scale: a class hides its private members from the rest of the program, just as a module hides its unexported declarations.

## Two Files

The smallest program with more than one file has an entry file and one library next to it. (Both files are in [`examples/ch08-two-files/`](../examples/ch08-two-files/).) In `MathUtils.bn`:

```basic
EXPORT FUNCTION Square(n AS INTEGER) AS INTEGER
    RETURN n * n
END FUNCTION
```

And in `main.bn`, in the same directory:

<!-- bn-check: see examples/ch08-two-files -->
```basic
IMPORT MathUtils AS Math

FUNCTION Start() AS VOID
    PRINT Math.Square(5)    // 25
END FUNCTION
```

`IMPORT MathUtils AS Math` loads the file `MathUtils.bn` and makes its exports available through the alias `Math`. So `Math.Square(5)` means "the `Square` function from the module I call `Math`".

The *entry file* is the one that defines `Start`; it is where the program begins. The other files are *libraries*. They declare things for other modules to use, and they are never run on their own.

## A Program in Three Files

As a program grows, you split its work by subject. Here, three files sit in one directory. (They are reproduced in [`examples/ch08-three-files/`](../examples/ch08-three-files/).)

```basic
// shapes.bn
EXPORT CONST Sides = 4

EXPORT FUNCTION Square(x AS INTEGER) AS INTEGER
    RETURN x * x
END FUNCTION

FUNCTION Helper() AS INTEGER
    // Not exported: only shapes.bn can call it.
    RETURN 1
END FUNCTION
```

```basic
// report.bn
IMPORT shapes AS Shapes

EXPORT FUNCTION Describe(x AS INTEGER) AS STRING
    RETURN "a square of side " + (x AS STRING) + " has area " + (Shapes.Square(x) AS STRING)
END FUNCTION
```

<!-- bn-check: see examples/ch08-three-files -->
```basic
// main.bn
IMPORT report AS Report
IMPORT shapes AS Shapes

FUNCTION Start() AS VOID
    PRINT Report.Describe(3)
    PRINT Shapes.Sides
END FUNCTION
```

Notice the structure. `shapes.bn` knows about geometry. `report.bn` knows how to describe things in words, and uses `shapes.bn` to do the math. `main.bn` ties them together. Each file has one job.

You can run the entry file with either the interpreter or the compiler. Both load exactly the same files:

```sh
bni run main.bn
bnc main.bn -o main && ./main
```

```text
a square of side 3 has area 9
4
```

## What Crosses the Boundary: `EXPORT`

Everything in a file is private to that file unless it is marked `EXPORT`. A module can export:

* functions: `EXPORT FUNCTION`;
* types: `EXPORT STRUCT`, `EXPORT CLASS`, and `EXPORT INTERFACE` ([chapter 9](09_classes_and_interfaces.md));
* constants: `EXPORT CONST`.

Using something a module does not export is an error, even if the name exists in the file. `Helper` is right there in `shapes.bn`, but calling `Shapes.Helper()` from `main.bn` gives:

```
error[NAME_NOT_FOUND]: Undefined name: Name 'Helper' was not found in the exports of the imported module.
```

> **Design note: why is everything private by default?**
>
> Some languages make everything public unless you say otherwise. Basic Next does the opposite, and it follows directly from Parnas's idea. If a name is public by accident, someone will eventually use it, and now you can no longer change it without breaking their code. If a name is private by accident, the worst that can happen is that a colleague asks you to export it, and you think about whether that is a good idea. Private-by-default makes the safe choice the easy one. And every `EXPORT` in a file is a deliberate decision you can see: a list of promises the module makes to the world.

### Module Constants

A constant shared by several files is declared at the top level of a module with `EXPORT CONST`, after the module's imports. It follows the rules for constants from [chapter 2](02_values_types_and_variables.md#constants), with one more restriction: its value must be a single literal, possibly negative. An expression is a compile-time error, even with `AS`. The importing file reads it through the alias. (Both files are in [`examples/ch08-module-constants/`](../examples/ch08-module-constants/).)

```basic
// Limits.bn
EXPORT CONST PI = 3.141592653589793
EXPORT CONST MIN_LEVEL = -3
```

<!-- bn-check: see examples/ch08-module-constants -->
```basic
IMPORT Limits AS L

FUNCTION Start() AS VOID
    PRINT L.PI, L.MIN_LEVEL    // 3.141592653589793 -3
END FUNCTION
```

Why only literals? Because a module constant is part of an interface, and the value of an interface constant should be visible at a glance, in the source, without running anything. A constant computed from other constants, possibly in other modules, would turn a simple lookup into a puzzle.

A constant at the top level of a module must be exported. A module has no private top-level constants. If a value is only needed inside one function, declare it there.

## Writing an `IMPORT`

`IMPORT` makes the exports of another module available in the current file, under an alias:

```basic
IMPORT path AS Alias
```

The rules are few, and each has a reason.

* **Imports come first** in the file, before any other declaration. A reader can see at the top of a file everything it depends on.
* **The alias is required.** Everything the module exports is reached through it: `Shapes.Square`, `Math.SQRT`. An import never dumps names into your file. So two modules can both export a function called `Square` without any conflict, and when you read `Shapes.Square`, you know exactly where it comes from.
* **The path names a file.** Leave out the `.bn`. Each dot goes down one directory, so `IMPORT geo.shapes AS Shapes` loads `geo/shapes.bn`.
* **Letter case must match exactly**, in directory and file names alike. `IMPORT Shapes AS S` does *not* load `shapes.bn`. This is true on every platform, including macOS and Windows, whose file systems normally ignore case.
* **Keywords are uppercase.** `IMPORT x As Y` is a syntax error.

> **Design note: why insist on exact case?**
>
> Imagine you write `IMPORT Shapes AS S` on your Mac, where the file system ignores case, and it happily loads `shapes.bn`. You send the program to a colleague who uses Linux, where case matters, and it fails with "module not found". This is a real and common problem in many languages. Basic Next avoids it by applying the strictest rule everywhere. A program that loads on one machine loads on all of them. This is part of a broader principle: programs should be *cross-platform* without the programmer having to think about it.

A path with two or more parts can also name **a single exported type** from a module: `IMPORT BNString.String AS Str` gives you just the `String` class, as `Str`. The last part of the path is first tried as an export, and then as a file in a subdirectory. If it is neither, you get `IMPORT_EXPORT_NOT_FOUND`. Exported functions and constants still require importing the whole module.

## The Standard Library and the Host

Two other kinds of path use the same `IMPORT` syntax. They are how a program reaches beyond the core language.

**Standard-library modules** have names that begin with `BN`: `BNMath`, `BNString`, `BNJson`, `BNWeb`, and others. They are ordinary `.bn` modules that come with the toolchain. Nothing from them is available until you import it:

```basic
IMPORT BNMath AS Math

FUNCTION Start() AS VOID
    PRINT Math.SQRT(16.0)    // 4.0
END FUNCTION
```

You may wonder why even the square root needs an import. Many languages load a large standard library automatically, a so-called *prelude*. Basic Next deliberately does not. The core language stays small, and the import list at the top of each file tells the reader exactly which libraries the file depends on. Nothing appears from nowhere.

**Host capabilities** are reached through `HOST`, the language's single, built-in doorway to the operating system. `IMPORT HOST.FileSystem AS FS` names a *capability* (a service the host provides), not a file. Three capabilities are so basic that they need no import: `HOST.Console`, `HOST.Args`, and `HOST.NumProcs`. All the others do.

Why a separate `HOST` instead of ordinary library modules? Because a program that can read files or open network connections can also do damage. By funneling every contact with the outside world through named capabilities, Basic Next makes it easy to see, at the top of each file, what that file is able to touch. It also keeps programs portable: you write to `HOST.FileSystem`, not to Windows or Linux, and the toolchain takes care of the difference.

Part IV of the book covers both in detail: the standard library in [chapter 11](11_standard_library.md), host capabilities in [chapter 12](12_host.md), and files, networking, and concurrency in the chapters after that. The appendices give the full contract of each `BN*` module.

## Where the Toolchain Looks: the Module Search Path

When the toolchain meets an `IMPORT`, it must find the file. It looks through an ordered list of directories, and the first directory that holds the file wins. The list is the same for every `IMPORT` in the program, no matter which file the import is written in:

1. the directory of the entry file;
2. the `modules/` subdirectory of that directory, if it exists;
3. the standard library (`modules/bn` in the installation, or the one named by the `BN_HOME` environment variable);
4. the directories listed in the `module_path` array of `bnconfig.toml`, when you select that file;
5. the directories given with `--module-path`, in the order they appear on the command line.

Because the list starts at the entry file, not at the importing file, an import inside `geo/area.bn` that wants its neighbour `geo/util.bn` must write `IMPORT geo.util AS Util`, not `IMPORT util AS Util`. This may feel odd at first, but it means every path in a program is spelled the same way everywhere, so you can copy an import from one file to another and it still works.

Libraries kept outside the program's directory can be added to the list for a single command:

```sh
bni run --module-path ../shared --module-path vendor/bn main.bn
bnc --module-path ../shared main.bn -o main
```

or once for the whole project, in `bnconfig.toml`. A relative path there is taken from the directory that contains the file:

```toml
module_path = ["../shared", "vendor/bn"]
```

The toolchain does not look for this file by itself. Name it with `--config <file>`, or set the environment variable `BN_HOST_CONFIG` to its path once for the whole session:

```sh
bni run --config bnconfig.toml main.bn
```

Since the list is searched in order, a file in the entry directory *shadows* (hides) a file with the same name further down the list. If you name your own module `BNMath.bn`, you will get yours instead of the standard one. Keep library names distinct.

Both `bni` and `bnc` use exactly the same search path. A program therefore can never load one set of modules when interpreted and a different set when compiled.

## Cycles

A module may not import itself, either directly or through a chain of other modules. If `a.bn` imports `b.bn` and `b.bn` imports `a.bn`, that is a cycle, and the toolchain reports `IMPORT_CYCLE`. A cycle usually means two modules are really one, or that something they share should move to a third module that both can import.

A module is loaded only once, however many files import it.

## Diagnostics Introduced in This Chapter

| Diagnostic | Raised when |
| --- | --- |
| `MODULE_NOT_FOUND` | No directory of the search path holds the file, letter for letter. The message names the path looked for. |
| `NAME_NOT_FOUND` | The module exists but does not export that name. |
| `IMPORT_EXPORT_NOT_FOUND` | A dotted path whose last segment is neither an exported type nor a nested module. |
| `IMPORT_CYCLE` | The imports form a cycle. |

## Summary

* Every `.bn` file is a module. The file that defines `Start` is the entry point.
* Good modules follow **information hiding**: each one hides a design decision behind a small, stable interface.
* Everything is private unless marked `EXPORT`. Functions, types, and constants can be exported.
* `IMPORT path AS Alias` loads a module by its file path, matched letter for letter on every platform. Its exports are reached only through the alias, so names never collide.
* Standard-library modules (`BN*`) and host capabilities (`HOST.*`) are imported the same way. Nothing is loaded automatically except three basic host capabilities.
* All imports are resolved against one ordered search path, the same for `bni` and `bnc`.
* Import cycles are not allowed.

With functions, data, and modules in place, Part II is complete. You can now write well-organized procedural programs of any size. Part III introduces *objects*, and with them a question we have so far avoided: how does a program manage its memory?

## References

- Parnas, D. L. (1972). On the Criteria to Be Used in Decomposing Systems into Modules. *Communications of the ACM*, 15(12), 1053–1058. https://doi.org/10.1145/361598.361623

---

[Next: Classes and Interfaces →](09_classes_and_interfaces.md)

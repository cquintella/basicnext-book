# Getting Started

[← Previous: Preface](00_preface.md) · [Contents](toc.md)

**Author:** Carlos Alvaro Quintella  
**License:** Mozilla Public License 2.0 (MPL-2.0)

![Basic Next Book Cover](../cover.jpg)

> **Note:** This tutorial covers the **0.7 line** of Basic Next, checked against the 0.7.6 toolchain. The normative specification lives in [`language/0.7/0.7.md`](https://github.com/cquintella/BasicNext/blob/v0.7.6/language/0.7/0.7.md), with the grammar in [`0.7.ebnf`](https://github.com/cquintella/BasicNext/blob/v0.7.6/language/0.7/0.7.ebnf) and the reserved word list in [`keywords.md`](https://github.com/cquintella/BasicNext/blob/v0.7.6/language/0.7/keywords.md). Official releases, documentation, and news are published at [http://basicnext.org](http://basicnext.org).

Every programmer's first job with a new language is the same: get the tools working and make the computer say something. That is what this chapter does. We will install the toolchain, write a first program, check it, run it with the interpreter, and compile it into a native executable. Then we will break the program on purpose and read the message the compiler gives back. Everything else in the book builds on these steps, so it is worth doing them once by hand.

## Installing the Toolchain

The toolchain is three programs:

- `bni` checks programs and runs them in an interpreter.
- `bnc` compiles programs into native executables.
- `bnr` is an interactive read-eval-print loop (REPL): you type a line, it runs it at once and shows the result.

Prebuilt releases for Linux, macOS, and Windows are published on [GitHub Releases](https://github.com/cquintella/BasicNext/releases) and at [http://basicnext.org](http://basicnext.org).

On Linux and macOS, download the install script, check its SHA-256 checksum against the hash published in `README.md`, and run it. The installer downloads the latest release and checks the SHA-256 hash of every package it downloads (`bni`, `bnc`, `bnr`, and `libbn_rt.a`) against `SHA256SUMS`. Then it installs the programs, the standard-library modules, the diagnostics catalog, and the manual pages:

```sh
curl -fsSL -o install.sh https://raw.githubusercontent.com/cquintella/BasicNext/main/scripts/install.sh
echo "<sha256-from-README>  install.sh" | shasum -a 256 -c -   # or sha256sum -c -
bash install.sh
```

Why all the checksum business? A script downloaded from the internet and run on your machine can do anything you can do. The checksum proves that the file you got is the file the author published, byte for byte, and not one that was changed on the way. It takes ten seconds, and it is a good habit for any install script, not just this one.

On Windows, in PowerShell, download `install.ps1`, compare its SHA-256 hash with `README.md`, and run it:

```powershell
Invoke-WebRequest -UseBasicParsing -Uri https://raw.githubusercontent.com/cquintella/BasicNext/main/scripts/install.ps1 -OutFile install.ps1
(Get-FileHash .\install.ps1 -Algorithm SHA256).Hash.ToLowerInvariant()
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

### Building from Source

If you prefer to build the toolchain yourself, you need Rust. Then:

```sh
git clone https://github.com/cquintella/BasicNext.git
cd BasicNext
cargo build --release -p bni -p bnc -p bn_rt
```

Copy or link the resulting binaries (`target/release/bni` and `target/release/bnc`) to a directory on your `PATH`, such as `~/.local/bin` or `/usr/local/bin`.

### Verifying the Installation

Ask each tool for its version. If both answer, you are ready:

```sh
$ bni --version
bni 0.7.6
$ bnc --version
bnc 0.7.6
```

## A First Program

By a tradition that goes back to Brian Kernighan's tutorials for the B and C languages in the 1970s, the first program in a new language prints "Hello, World!". It is small on purpose: if it works, the whole chain (editor, compiler, operating system) works.

Basic Next source files use the `.bn` extension and are UTF-8 text. Create a file named `hello.bn`:

```basic
// A minimal Basic Next program
FUNCTION Start() AS VOID
    PRINT "Hello, World!"
END FUNCTION
```

### Checking the Code

`bni check` reads the program and checks its syntax and types, without running it:

```sh
$ bni check hello.bn
hello.bn: lexical, syntax, and semantic checks passed
```

Checking without running is more useful than it sounds. It finds a whole class of mistakes (a misspelled name, a wrong type) in a fraction of a second, before the program has a chance to do anything. Your editor runs this same check every time you save.

### Running with the Interpreter

`bni run` checks the program and then executes it:

```sh
$ bni run hello.bn
Hello, World!
```

### Compiling to a Native Executable

`bnc` checks the same program and compiles it to a native binary, a file the operating system can run by itself:

```sh
$ bnc hello.bn -o hello
$ ./hello
Hello, World!
```

By default, the binary runs on any processor of the same architecture. `--cpu native` tunes it for the exact machine that compiles it:

```sh
$ bnc --cpu native hello.bn -o hello
```

Such a binary may use processor instructions that older machines lack, so it may not start on another computer. Keep the default for anything you give to other people. The output does not change: `--cpu native` never alters a result, and floating-point arithmetic stays exactly as `bni` computes it.

### Understanding the Structure

Let us read the program line by line.

* `// A minimal ...` is a comment. It runs to the end of the line, and the compiler ignores it.
* `FUNCTION Start() AS VOID` declares the *entry point*. Every executable program has a function named `Start` with no parameters, and the program begins there. `VOID` says the function returns no value. Functions are the subject of [chapter 5](05_functions.md).
* `PRINT` writes its arguments to standard output, followed by a newline. Its twin `EPRINT` writes the same text to standard error, the stream meant for warnings and error messages ([chapter 12](12_host.md)).
* `END FUNCTION` closes the function.

Code always lives inside a function. A statement written outside one, at the top of the file, is a syntax error (`E0100`, "Expected IMPORT or a top-level declaration").

> **Design note: why must code live in a function?**
> Many scripting languages run whatever is written at the top of a file, in order. It is convenient for a ten-line script and confusing for a large program: importing a module may silently run code, and the order of files starts to matter. Basic Next has one rule instead. A file contains only declarations, and execution always starts at `Start`. When you open any program, you know where to begin reading.

## Syntax Conventions

Two conventions are visible in this first program, and they hold everywhere in the language.

**Keywords are uppercase.** `FUNCTION`, `PRINT`, `END`, and the names of the built-in types (`INTEGER`, `FLOAT`, `BOOLEAN`, `STRING`, `VOID`) are written in capitals. Only the uppercase spelling is a keyword. `let` is an ordinary name, so a statement written in lowercase does not parse:

```text
error[E0101]: Syntax error: unexpected token after expression.
```

The names you create (variables, functions, classes) are case-sensitive. They are usually written in camelCase or PascalCase. The effect is that the language's words and your program's words look different on the page: `LET total AS INTEGER` is easy to scan even without colours. [Chapter 2](02_values_types_and_variables.md) gives the rules for names.

**Every block ends with an explicit `END`.** A function closes with `END FUNCTION`, a condition with `END IF`, a loop with `END WHILE` or `END FOR`. Indentation means nothing to the compiler; the `END` does. So a line moved to the wrong place gives a syntax error, not a silently different program. (In Python, where indentation *is* the structure, one wrong indent can move a line out of a loop without any warning.) You should still indent your code, of course: for the human reader.

## Interpreter and Compiler

A processor cannot run a program written in a programming language. It only understands its own *machine code*: long sequences of simple numeric instructions. There are two classic ways to bridge that gap.

- An **interpreter** reads the program and carries out its instructions directly, without producing a separate file. It starts at once, and it makes the program easy to inspect while it runs. The price is speed.
- A **compiler** translates the whole program ahead of time into machine code for a particular processor. The result is an executable file that runs without the compiler, usually much faster.

Both start with the same work: reading the text and checking its syntax and types. That part is called the *frontend*. They differ in the *backend*, the part that either executes the result or translates it. Basic Next provides both, and they share everything up to the backend.

A program is read, checked, and lowered to a validated *intermediate representation* (BN IR), a simpler internal form of the program. The interpreter executes that representation, and the compiler translates the same representation into machine code through LLVM, the compiler toolkit also used by Clang, Rust, and Swift:

```
[ Source .bn ]
      │
      ▼
[ Frontend: Lexer + Parser + Semantic Analysis ]
      │
      ▼
[ Validated BN IR ]
      ├──► bni (Reference Interpreter / LSP / DAP)
      └──► bnc (LLVM Compiler ──► Native Binary)
```

* `bni` is the executable reference of the language specification. It needs no external compiler, starts immediately, and also powers the editor tooling (`bni lsp`, `bni dap`).
* `bnc` produces a native executable that needs no interpreter at run time. If a feature cannot be represented faithfully on the target, `bnc` rejects the program with a support diagnostic, instead of emitting code that behaves differently from `bni`. This edition publishes no benchmarks; measure the speed of either backend on your own workload.

> **Design note: why one frontend for two backends?**
> Many languages have an interpreter and a compiler written by different people at different times, and they slowly drift apart: a program works in one and fails in the other. Basic Next avoids that by construction. Both tools read the same validated IR, so a program the checker accepts means the same thing to both. And when `bnc` cannot match `bni` exactly, it refuses, because a compiler that silently changes the meaning of your program is worse than one that says no.

## Toolchain Commands

| Command | Description |
| --- | --- |
| `bni check <file.bn>` | Runs the lexer, parser, and semantic analysis without executing code. |
| `bni run <file.bn> [-- args]` | Validates the program and executes `Start` in the interpreter. |
| `bnc <file.bn> [-o output]` | Compiles the program into a native binary. |
| `bni eval '<source>'` | Evaluates a short fragment of source. |
| `bni lex <file.bn>` | Prints the tokens produced by the lexer. |
| `bni lsp` | Serves the Language Server Protocol on standard input and output. |
| `bni dap` | Serves the Debug Adapter Protocol on standard input and output. |
| `bnr` | Opens the interactive read-eval-print loop. |

The exit codes follow a common convention: `0` means success, `1` means a compilation or language diagnostic error, and `2` means invalid command-line flags or missing external tooling. Scripts and build tools can test these codes to know what happened.

## Reading a Diagnostic

Sooner or later, every program is wrong. What matters is how quickly you find out why. A *diagnostic* is the compiler's report of a broken rule. In Basic Next it names the rule, the place, and what was expected.

Here an `INTEGER` is assigned to a `FLOAT` variable, which Basic Next does not do implicitly:

<!-- bn-check: expect-error -->
```basic
FUNCTION Start() AS VOID
    LET a AS INTEGER = 10
    LET b AS FLOAT = a
    PRINT b
END FUNCTION
```

`bni check program.bn` reports:

```
error[TYPE_MISMATCH]: Type mismatch: Expected FLOAT64, but found INT32 in binding initializer.
 --> program.bn:3:22
  |
  3 |     LET b AS FLOAT = a
  |                      ^ incompatible value
  = cause: the value does not satisfy the operation's type contract
  = help: convert the value or change the receiving declaration to the expected type
```

Every diagnostic contains the same parts:

* **Severity:** `error` or `warning`.
* **Code:** a stable identifier, such as `TYPE_MISMATCH`, that the book and the specification use to name the rule. You can search for it.
* **Message:** what was expected and what was found. `INTEGER` and `FLOAT` appear as `INT32` and `FLOAT64`, the widths they stand for ([chapter 2](02_values_types_and_variables.md)).
* **Location:** the file, line, and column, with a `^` under the offending text.
* **Cause and help:** why the rule applies, and what usually fixes it.

The fix here is an explicit conversion, which [chapter 3](03_operators_and_conversions.md) covers:

```basic
LET b AS FLOAT = a AS FLOAT
```

Read diagnostics as a conversation, not as a scolding. One of the principles of Basic Next is that *compilers are lovely teachers*: a good error message tells you not just that you are wrong, but which rule you broke and how to fix it. That is why each chapter ends with a table of the diagnostics it introduced, and [Appendix B](appendices.md#appendix-b-language-diagnostics) collects them all.

## Configuring Your Editor

Official plugins provide syntax highlighting, indentation, automatic uppercase conversion of keywords, and diagnostics from `bni check` as you edit. Automatic uppercase is more helpful than it sounds: you can type `function` and the editor writes `FUNCTION`.

### Vim and Neovim (`basicnext-vim`)

For Vim:

```sh
mkdir -p ~/.vim/pack/plugins/start
git clone https://github.com/cquintella/basicnext-vim.git ~/.vim/pack/plugins/start/basicnext-vim
```

For Neovim:

```sh
mkdir -p ~/.local/share/nvim/site/pack/plugins/start
git clone https://github.com/cquintella/basicnext-vim.git ~/.local/share/nvim/site/pack/plugins/start/basicnext-vim
```

The plugin:

* detects `*.bn` files as `filetype=basicnext`;
* capitalizes keywords when you type a space or delimiter (turn it off with `let g:basicnext_auto_caps = 0`);
* runs `bni check` on `:make` and fills the quickfix list;
* connects to `bni lsp` through `vim-lsp` or `coc.nvim`.

### Visual Studio Code (`basicnext-vscode`)

The extension provides syntax highlighting, diagnostics on save, snippets, and debugging through `bni dap`. Install it from a clone of its repository:

```sh
git clone https://github.com/cquintella/basicnext-vscode.git
cd basicnext-vscode
npx --yes @vscode/vsce package --allow-missing-repository
code --install-extension basicnext-*.vsix
```

The main settings are:

* `basicnext.executable`: path to the `bni` binary (found on `PATH` by default);
* `basicnext.compilerExecutable`: path to the `bnc` binary;
* `basicnext.checkOnSave`: runs `bni check` on save and shows the result in the Problems view (on by default);
* `basicnext.autoUppercaseKeywords`: uppercases keywords as you type (on by default).

`Cmd+F5` (or `Ctrl+F5`) runs the active `.bn` file with `bni run` in the integrated terminal. Debugging is covered in [chapter 16](16_debugging_and_profiling.md).

## Diagnostics Introduced in This Chapter

| Diagnostic | Raised when |
| --- | --- |
| `E0100` | A statement appears outside a function, at the top of the file. |
| `E0101` | The source does not follow the grammar, for example a keyword written in lowercase. |
| `TYPE_MISMATCH` | A value of one type is used where another is required. |

## Summary

- The toolchain gives three views of the same program: `bni check` verifies it without running it, `bni run` executes it in the reference interpreter, and `bnc` compiles it to a native executable.
- All three start from one validated representation, so a program the checker accepts means the same thing to both backends.
- Every program begins at `FUNCTION Start`, and every statement lives inside a function.
- Keywords are uppercase, and every block closes with an explicit `END`. The structure of a program is visible without relying on indentation.
- When a program breaks a rule, the diagnostic names the rule with a stable code, points to the place, and says what was expected. The rest of the book uses these codes to explain each rule as it is introduced.

The next chapter begins the language proper, with the values a program computes and the variables that hold them.

---

[Next: Values, Types and Variables →](02_values_types_and_variables.md)

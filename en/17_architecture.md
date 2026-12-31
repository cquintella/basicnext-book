# Architecture

[← Previous: Debugging and Profiling](16_debugging_and_profiling.md) · [Contents](toc.md)

The earlier chapters taught the language. This chapter lifts the hood and looks at the engine. How does a Basic Next program become running code? Which part of the toolchain does which job? What does the toolchain do to keep a program from harming the machine it runs on? And what did all of this cost?

You do not need any of this to write Basic Next programs. But understanding how your tools work makes you a better programmer, in the same way that a driver who understands engines drives more wisely. And many of the language rules you have learned in this book will make more sense once you see what happens behind them.

One note before we start. This chapter describes how the toolchain is *built*. What a program *means* is defined by the language specification. If the two ever seem to disagree, the specification wins, and the toolchain is fixed.

## Following One Program

Let us follow a small program on its whole journey:

```basic
FUNCTION Double(n AS INTEGER) AS INTEGER
    RETURN n * 2
END FUNCTION

FUNCTION Start() AS VOID
    PRINT Double(21)
END FUNCTION
```

The interpreter runs it directly:

```shell
bni run double.bn
```

```text
42
```

The compiler turns the same file into a native executable, which prints the same line:

```shell
bnc double.bn -o double
./double
```

```text
42
```

Two very different ways of running a program, with the same result. How?

### Step 1: Tokens

Both paths start the same way. First, the source text is cut into *tokens*: the words and symbols of the language, each one labelled with its line and columns. This step is called *lexical analysis*, and the part of the toolchain that does it is the *lexer*. It is much like what you do when you read a sentence: before you can understand it, you have to see where each word starts and ends. `bni lex` shows the tokens; here are those of line 2:

```shell
bni lex double.bn
```

```text
2:5:11 Keyword("RETURN")
2:12:13 Identifier("n")
2:14:15 Symbol(Star)
2:16:17 Integer("2")
2:17:18 Newline
```

### Step 2: Tree, Checks, and IR

Next, the *parser* arranges the tokens into a tree of declarations and statements, according to the grammar of the language. This is called a *syntax tree*. The tree is then checked against the rules of the language: are the types right, are the names declared, are the ownership rules respected? Every compile-time error you have seen in this book comes from these two stages.

Finally, the checked program is *lowered* into the **BN IR**, an *intermediate representation*. The IR is a simpler form of the program: a list of functions, each made of *basic blocks* of simple instructions. Every instruction has an explicit type and remembers the source position it came from, so that error messages can always point back to your code. `bnc --emit ir double.bn` prints it.

Why an intermediate step? Because a syntax tree is close to what humans write, full of convenient shortcuts. The IR is close to what machines do: small, uniform steps. Translating between the two in one go is hard; doing it in stages is manageable. This idea of splitting a compiler into phases is one of the oldest and most successful in computer science (Aho et al., 2006).

### Step 3: Two Ways to Execute

From the IR, the two paths part.

* The **interpreter** executes the IR instructions itself, one by one.
* The **compiler** translates them into the textual form of **LLVM**, a widely used compiler infrastructure (Lattner and Adve, 2004), and then links the result with the Basic Next runtime into a native executable.

Here is the start of the LLVM text for `Double`, printed by `bnc --emit llvm double.bn`:

```text
define i32 @bn_Double(i32 %p0) "disable-tail-calls"="true" {
b0:
  %s0 = alloca i32
  store i32 %p0, ptr %s0
  %v1 = load i32, ptr %s0
  %v2 = add i64 0, 2
  %coer2_1_i64_i32 = trunc i64 %v2 to i32
  %ov0 = call { i32, i1 } @llvm.smul.with.overflow.i32(i32 %v1, i32 %coer2_1_i64_i32)
```

You do not need to understand every line. But look at the last one. The multiplication is not a plain `mul` instruction. In LLVM, if a signed multiplication overflows, the result is *undefined*: it could be anything. In Basic Next, overflow is an error. So the compiler asks LLVM for the product *and* a flag that says whether it overflowed, and if the flag is set, the program stops with the language's diagnostic.

Try calling `Double(2000000000)` instead of `Double(21)`. Two billion times two is four billion, which does not fit in a 32-bit `INTEGER`. Both the interpreter and the compiled program print the same message, and exit with status 1:

```text
error[NUMERIC_OVERFLOW]: Numeric overflow: Numeric overflow while converting 4000000000 to INT32.
  |
2 |     RETURN n * 2
  |            ^ overflow
  = cause: the exact result lies outside the range of the destination type
  = help: use a wider numeric type or reduce the value
```

(Between the first line and the excerpt, a `-->` line names the full path of the file, line 2, column 12.)

That small example contains the shape of the whole toolchain: one front end, one intermediate representation, two ways to execute it, and the same visible behaviour from both.

## The Pipeline

Here are all the stages in one picture:

```text
 source (.bn)
     │  bn_frontend: lexer → parser → semantic analysis → lowering
     ▼
 BN IR ──► bn_ir validator (types, ownership, control flow)
     │
     ├──► bn_interp: executes the IR            ──► bni, bnr
     │
     └──► bn_llvm: LLVM text ─► clang + libbn_rt.a ─► native executable (bnc)
```

Notice the *validator*. Nothing reaches either backend until the validator has accepted the IR. It checks the IR again, independently of the checks the front end made while building it: every value has a type, every reference is retained and released as the ownership rules require, every block ends with a jump or a return.

Why check twice? Because the front end is a large and complex piece of software, and it will have bugs. Without the validator, a front-end bug might produce IR that crashes one backend, or, worse, silently computes a wrong result in only one of them. With the validator, such a bug shows up as a rejected IR with a clear message. It is the same idea as double-entry bookkeeping: two independent records that must agree.

## The Programs

The toolchain consists of a few programs you run from the command line:

| Program | What it does |
| --- | --- |
| `bni` | The interpreter. `bni run` executes a program, `bni check` reports its diagnostics without running it, `bni eval` evaluates a fragment, `bni lex` prints its tokens. |
| `bni lsp` | The language server: editors ask it for diagnostics, completion and navigation while you type (Language Server Protocol). |
| `bni dap` | The debug adapter: editors drive breakpoints and stepping through it (Debug Adapter Protocol, chapter 16). |
| `bnc` | The compiler: builds a native executable, or prints the IR or the LLVM text. |
| `bnr` | The interactive REPL: type a declaration or a statement and see its result at once. |

`bni lsp` and `bni dap` talk to the editor through the standard input and output of the process, not through a network port. That means no other program on the machine can connect to them, which closes a door that attackers have used against other development tools.

## The Crates

The toolchain is written in Rust, and split into *crates*, Rust's units of compilation. Each crate has one job. You do not need to memorize this table; it is here so that you can find your way around if you ever read the toolchain's source.

| Crate | Job |
| --- | --- |
| `bn_source` | Source files and spans: the line and column every diagnostic points at. |
| `bn_types` | The identities of the language's types, shared by every stage. |
| `bn_diag` | Diagnostics: the registry of diagnostic codes with the facts each one carries, and their rendering. |
| `bn_catalog` | The texts the user sees, kept in data files rather than in the code. |
| `bn_frontend` | Lexer, parser, semantic analysis and lowering to IR. |
| `bn_ir` | The IR model and its validator. |
| `bn_interp`, `bn_value` | The interpreter and its runtime values. |
| `bn_runtime`, `bn_runtime_instrumentation` | Execution limits and boundaries; tracing, profiling and debugger support. |
| `bn_llvm` | The LLVM text backend. |
| `bn_compile_driver` | Runs the compilation: finds `clang` and the runtime library, links the executable. |
| `bn_rt` | The native runtime: the C-ABI functions a compiled program calls (strings, reference counts, files, the execution policy, dynamic provider startup). |
| `bn_abi`, `bn_native_loader` | The C ABI header and host table shared with native providers, and the verified shared-object loader used by `bni` and `bn_rt` ([chapter 18](18_native_libraries.md)). |
| `bn_core_*`, `bn_host_exec`, `bn_host_env` | *Cores*: one implementation of a capability or library, used by both backends. |
| `bn_os_process` | The operating-system side of `HOST.Exec`: process groups, job objects, signals. |
| `bn_host_fs`, `bn_host_net`, `bn_lib_*` | *Providers*: how the interpreter reaches a capability or library. |
| `bn_stdlib`, `bn_web` | The standard libraries' native code and shared logic (`BNCrypto`, `BNData`, `BNWeb`, …). |
| `bn_lsp`, `bn_dap`, `bn_cli` | The editor protocols and the shared command-line services. |
| `bn_limits` | The registry of resource ceilings (queue sizes, timeouts, body sizes). |

## One Implementation, Two Backends

Having two backends carries a real danger: the toolchain could slowly turn into two languages. If the interpreter and the compiler each had their own version of `HOST.Exec.Run` or `BNJson`, the two versions would drift apart over time, one bug fix at a time, until the same program behaved differently depending on how you ran it.

Basic Next prevents this with a simple rule: each capability has exactly one **core**, written once, and a thin **adapter** on each side:

```text
                    core (bn_host_exec)
             the timeout, the capture, the exit status
                    ▲                 ▲
   interpreter provider            bn_rt (native runtime)
   (turns the result into          (turns the result into
    BN values for bni)              a C-ABI handle for bnc)
```

So `HOST.Exec.Run` has exactly one implementation of its timeout and of its output capture. Whether the interpreter or a compiled program runs a command, the same code decides what happens. If the two backends ever disagree, the bug must be in an adapter, which is small and easy to search, rather than in a difference between two implementations of the same rule.

To keep cores honest, they follow strict rules. A core does not know the interpreter's value type, exports no C functions, and reads no security policy of its own (the caller hands it the policy). An automated check fails the build if a core breaks these rules, or if a second copy of a capability appears anywhere outside its core. Where a core needs the operating system's *unsafe* facilities, as `HOST.Exec` needs process groups and signals, those live in a separate crate (`bn_os_process`) that the adapters hand to the core, so the core itself stays in safe Rust.

The rule is also checked by *behaviour*. The test suite runs the same programs through `bni` and through `bnc`, and requires the same output, the same exit status, and the same diagnostics. This is why, throughout this book, every example could promise the same result from both.

## Security Characteristics

Basic Next programs often handle input they did not write: files, network data, command output, text a user typed. The toolchain is designed on the assumption that such input, and even the program text itself, may be *hostile*. You met the general principles in [chapter 12](12_host.md) (Saltzer and Schroeder, 1975). Here is how they show up in the toolchain:

- **Capabilities are explicit.** A program reaches the file system, the network, the environment, or other programs only through a `HOST` capability that it names. A program that never names `HOST.Exec` cannot start a process.
- **A policy can narrow what a program may do.** `bni run --sandbox` with `--read-root` and `--write-root` confines file access to named directories, and policy settings narrow the same capabilities for a compiled executable. A policy can only narrow, never widen, what the program was given.
- **Failures are values, not crashes.** An operation that can fail returns `T OR Error`, and the program decides what to do. Numeric overflow, an index outside a vector, or the use of a released value stop the program with a diagnostic, on both backends, instead of producing an undefined result.
- **Stale handles are refused.** Native handles for sockets, process results, and address lists carry a *generation number*. Using one after its resource was released returns an error or stops the program; it can never reach a *different* resource that happens to reuse the same slot.
- **Memory is reclaimed deterministically.** Values are reference counted ([chapter 10](10_memory.md)): a value is freed when its last reference ends, at a known point, so a file or socket is closed promptly and no collector pauses the program.
- **Network limits belong to the operating system.** The HTTP client connects to any address its URL names, private networks included. A program that fetches URLs supplied by others needs a firewall that keeps it away from the services inside your network; otherwise an attacker can reach them through it (an attack called *server-side request forgery*). What the client does by itself is limit redirects and total time, and refuse a redirect from HTTPS to HTTP. HTTPS verifies certificates against the operating system's trust store, plus at most one extra CA file you add ([Appendix H](appendix_h_bnweb.md)).
- **Processes do not outlive their control.** A command run with `HOST.Exec` that exceeds its timeout is ended together with every process it started, and a Ctrl-C that ends the program ends them too.
- **Resources are bounded.** Queues, request bodies, captured output, address lists, and lookups in flight all have ceilings. Past a ceiling, an operation fails with a limit error instead of exhausting memory.
- **Unsafe code is confined.** The few places that must call the operating system or C directly (the runtime's C interface, the foreign-function library, process control) are kept in named crates, and each unsafe operation comes with a written explanation of why it is sound.

These are properties the toolchain is *built* to have. Like any property of software, each is only as strong as its tests, and the project keeps track of the gaps it finds. Honesty about limits is itself a security property.

## Architectural Characteristics

A few principles run through the whole design:

- **The specification governs.** The grammar, the meaning of each construct, and the library contracts are written first. When the toolchain and the specification disagree, the toolchain is fixed, not the specification.
- **One intermediate representation.** Every check and every backend works from the same validated IR.
- **Deterministic output.** The same source always produces the same IR and the same LLVM text. Nothing depends on, say, the order in which a hash table happens to store its entries. This makes builds reproducible and bugs repeatable.
- **No text in the code.** Error messages and other texts the user sees live in *catalogs*, separate data files, so they can be reviewed in one place and translated without touching the code.
- **Standard protocols for tools.** Editors connect through the Language Server and Debug Adapter protocols, not through plug-ins written separately for each editor.

## Implementation Trade-offs

In engineering, there is no free lunch. Every design decision in this chapter has a price, and a good engineer knows what it is. Here are the main ones.

**Two backends.** The interpreter starts instantly, needs no C toolchain, and gives the debugger and the language server direct access to a running program. The compiler gives native speed and a single executable to ship. Keeping both costs work: every feature exists twice at its edges, and every change must be tested on both. Shared cores and parity tests keep that cost under control.

**LLVM text instead of a library binding.** The backend writes LLVM's *textual* form and hands it to `clang`, instead of calling LLVM's programming interface directly. Text is simple to generate, to read, and to test (`bnc --emit llvm`), and it does not tie the toolchain to one particular version of LLVM's API, which changes often. The price is that compiling requires an installed `clang`, and an extra parsing step that a direct binding would avoid.

**Reference counting instead of a tracing collector.** ARC frees resources at a predictable point and never pauses, which suits programs that hold files, sockets, and processes. Its costs are a count update on every copy of a reference, and cycles: two objects that refer to each other are never freed unless one reference is `WEAK` ([chapter 10](10_memory.md)).

**Checked arithmetic.** Every integer operation that could overflow is checked, on both backends, as the `Double` example showed. Programs pay a few extra instructions per operation. In return, overflow is an error with a position instead of a silently wrong number.

**Generation-checked handles.** Each use of a handle looks it up in a table and compares its generation. That is slower than following a raw pointer, and it is exactly what turns a use-after-release into a reported error instead of memory corruption.

**Bounds everywhere.** Ceilings on queues, bodies, and lookups protect the host, and once in a while they refuse a legitimate large request. The limits are configurable, and documented with each library.

**Process groups for `HOST.Exec`.** Starting each command in its own process group lets a timeout end the whole tree of processes it started. The cost is that the terminal's Ctrl-C no longer reaches the command directly, so the runtime installs a signal handler that ends the groups it started before the program itself ends.

Notice a pattern in this list. Almost every trade-off gives up a little speed or convenience in exchange for *predictability*: the same behaviour on both backends, errors instead of silent corruption, resources freed at a known moment. That is not an accident. It is the same choice the language makes everywhere, from explicit types to explicit timeouts.

## Summary

* A Basic Next program passes through **one front end** (lexer, parser, checks, lowering) into a **validated intermediate representation**.
* The **interpreter** (`bni`, `bnr`) executes the IR directly; the **compiler** (`bnc`) translates it into LLVM and links it with the native runtime.
* Each capability and library has **one core**, used by both backends through thin adapters, and the test suite requires the two backends to agree.
* The toolchain treats input and program text as **potentially hostile**: capabilities are named, policies can narrow them, failures are values, handles are generation-checked, memory is reference counted, network access is narrow, resources are bounded, and unsafe code is confined.
* Each of these choices trades some speed or convenience for **predictability**, and the trade-offs are written down so they can be weighed, not discovered by surprise.

The last chapter shows how Basic Next programs can use libraries written in other languages, and how such libraries are loaded safely.

## References

- Aho, A. V., Lam, M. S., Sethi, R., & Ullman, J. D. (2006). *Compilers: Principles, Techniques, and Tools* (2nd ed.). Addison-Wesley.
- Lattner, C., & Adve, V. (2004). LLVM: A compilation framework for lifelong program analysis & transformation. *Proceedings of the International Symposium on Code Generation and Optimization (CGO 2004)*, 75–86.
- Martin, R. C. (2017). *Clean Architecture: A Craftsman's Guide to Software Structure and Design*. Prentice Hall.
- Saltzer, J. H., & Schroeder, M. D. (1975). The protection of information in computer systems. *Proceedings of the IEEE*, 63(9), 1278–1308.

---

[Next: Native Libraries →](18_native_libraries.md)

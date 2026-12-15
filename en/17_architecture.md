# Architecture

[← Previous: Debugging and Profiling](16_debugging_and_profiling.md) · [Contents](toc.md)

The earlier chapters taught the language. This chapter looks underneath: how a Basic Next program becomes running code, which parts of the toolchain do which work, what the toolchain does to keep a program from harming its host, and which costs were accepted to get there. It describes how the toolchain is built; what a program means is defined by the language specification, and where the two seem to differ, the specification wins.

## Following One Program

Take a small program:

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

Both programs start the same way. First the source text is cut into *tokens*, the words and symbols of the language, each with its line and columns. `bni lex` shows them; these are the tokens of line 2:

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

The tokens are parsed into a tree of declarations and statements, the tree is checked against the rules of the language (types, names, ownership), and the checked program is lowered into the *BN IR*, an intermediate representation: a list of functions made of basic blocks of simple instructions, each instruction with an explicit type and the source position it came from. `bnc --emit ir double.bn` prints it.

From the IR the two paths part. The interpreter executes the IR instructions itself. The compiler translates them into the textual form of LLVM, a widely used compiler infrastructure (Lattner & Adve, 2004), and links the result with the Basic Next runtime into an executable. This is the start of the LLVM text for `Double`, printed by `bnc --emit llvm double.bn`:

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

The multiplication is not a plain `mul`. In LLVM an overflowing signed multiplication may produce an undefined value; in Basic Next it is an error. So the compiler asks LLVM for the product *and* an overflow flag, and when the flag is set, the program stops with the language's diagnostic. Call `Double(2000000000)` instead of `Double(21)`, and both the interpreter and the compiled program print the same message, then exit with status 1:

```text
error[NUMERIC_OVERFLOW]: Numeric overflow: Numeric overflow while converting 4000000000 to INT32.
  |
2 |     RETURN n * 2
  |            ^ overflow
  = cause: the exact result lies outside the range of the destination type
  = help: use a wider numeric type or reduce the value
```

(Between the first line and the excerpt, a `-->` line names the full path of the file, line 2, column 12.)

That one example holds the shape of the whole toolchain: one front end, one intermediate representation, two ways to execute it, and the same observable behaviour from both.

## The Pipeline

The stages, in order:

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

Nothing reaches a backend before the validator has accepted it. The validator checks the IR again, independently of the checks the front end made while building it: every value has a type, every reference is retained and released as the ownership rules say, every block ends in a jump or a return. A defect in the front end then shows up as a rejected IR, with a message, instead of as a crash or a wrong result in one backend only.

## The Programs

| Program | What it does |
| --- | --- |
| `bni` | The interpreter. `bni run` executes a program, `bni check` reports its diagnostics without running it, `bni eval` evaluates a fragment, `bni lex` prints its tokens. |
| `bni lsp` | The language server: editors ask it for diagnostics, completion and navigation while you type (Language Server Protocol). |
| `bni dap` | The debug adapter: editors drive breakpoints and stepping through it (Debug Adapter Protocol, chapter 16). |
| `bnc` | The compiler: builds a native executable, or prints the IR or the LLVM text. |
| `bnr` | The interactive REPL: type a declaration or a statement and see its result at once. |

`bni lsp` and `bni dap` talk to the editor over the standard input and output of the process, not over a network port, so no other program on the machine can connect to them.

## The Crates

The toolchain is written in Rust and split into *crates*, Rust's units of compilation. Each has one job.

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

A toolchain with two backends risks becoming two languages: each backend would grow its own version of `HOST.Exec.Run` or `BNJson`, and the versions would drift apart. Basic Next avoids that by giving each capability one *core*, written once, and a thin *adapter* on each side:

```text
                    core (bn_host_exec)
             the timeout, the capture, the exit status
                    ▲                 ▲
   interpreter provider            bn_rt (native runtime)
   (turns the result into          (turns the result into
    BN values for bni)              a C-ABI handle for bnc)
```

`HOST.Exec.Run` has exactly one implementation of its timeout and of its output capture. When the interpreter runs a command and when a compiled program runs the same command, the same code decides what happens. A difference between the backends is then a defect in an adapter, where it is easy to find, and not a difference between two implementations of the rule.

A core is kept free of either adapter's concerns: it does not know the interpreter's value type, it exports no C-ABI functions, and it reads no policy of its own (the caller hands it the policy). A repository check fails the build when a core breaks these rules, or when a second copy of a capability appears outside its core. Where a core needs the operating system's unsafe facilities, as `HOST.Exec` needs process groups and signals, they live in a separate crate (`bn_os_process`) that both adapters hand to the core, so the core itself stays safe Rust.

The rule is checked by behaviour as well as by structure. The test suite runs the same programs through `bni` and through `bnc` and requires the same output, the same exit status, and the same diagnostics.

## Security Characteristics

Basic Next programs often handle input they did not write: files, network data, command output, text a user typed. The toolchain is designed on the assumption that such input, and the program text itself, may be hostile. Several principles of protection apply (Saltzer & Schroeder, 1975):

- **Capabilities are explicit.** A program reaches the file system, the network, the process environment, or other programs only through an `IMPORT HOST.…` it declares. A program that does not import `HOST.Exec` cannot start a process.
- **An execution policy can narrow what a program may do.** `bni run --sandbox` with `--read-root` and `--write-root` confines file access to named directories, and the policy environment variables narrow the same capabilities for a compiled executable. A policy can only narrow, never widen, what the program was given.
- **Failures are values, not crashes.** An operation that can fail returns `T OR Error`; the program decides what to do. Numeric overflow, an index outside a vector, or the use of a released value stop the program with a diagnostic, on both backends, instead of producing an undefined result.
- **Stale handles are refused.** The native handles of sockets, process results and resolved address lists carry a generation number in their ids. Using one after its resource was released returns an error or stops the program; it never reaches another resource that happens to reuse the same slot.
- **Memory is reclaimed deterministically.** Values are reference counted (ARC): a value is freed when its last reference ends, at a known point in the program, so a file or socket is closed promptly and no collector pauses the program.
- **Network access is narrow by default.** The HTTP client refuses loopback and private-network addresses, so a URL supplied by an attacker cannot reach services inside the network. An egress policy narrows it further to named schemes, networks and ports. HTTPS verifies certificates against the operating system's trust store, plus at most one CA file you add (appendix H).
- **Processes do not outlive their control.** A command run with `HOST.Exec` that exceeds its timeout is ended together with every process it started; a Ctrl-C that ends the program ends them too.
- **Resources are bounded.** Queues, request bodies, captured output, resolved addresses and lookups in flight have ceilings; past a ceiling an operation fails with a limit error instead of exhausting memory.
- **Unsafe code is confined.** The few places that must call the operating system or C directly (the runtime's C interface, the foreign-function library, process control) are kept in named crates, each unsafe operation with a written justification of why it is sound.

These are properties the toolchain is built to have; like any property of software, each is only as strong as its tests, and the project tracks the gaps it finds.

## Architectural Characteristics

- **The specification governs.** The grammar, the semantics and the library contracts are written first; when the toolchain and the specification disagree, the toolchain is fixed.
- **One intermediate representation.** Every check and every backend works from the same validated IR.
- **Deterministic output.** The same source produces the same IR and the same LLVM text every time; nothing depends on the iteration order of a hash table.
- **No text in the code.** Diagnostic messages and user-visible texts live in catalogs, so they can be reviewed in one place and translated without touching the code.
- **Standard protocols for tools.** Editors integrate through the Language Server and Debug Adapter protocols, not through plug-ins written for each editor.

## Implementation Trade-offs

Every design above has a price. The main ones:

**Two backends.** The interpreter starts instantly, needs no C toolchain, and gives the debugger and the language server direct access to a running program. The compiler gives native speed and a single executable to ship. Keeping both costs work: every feature exists twice at its edges, and every change is tested on both. The shared cores and the parity tests are what keep that cost bounded.

**LLVM text instead of a library binding.** The backend writes LLVM's textual form and hands it to `clang`. Text is simple to generate, to read and to test (`bnc --emit llvm`), and it does not tie the toolchain to one version of LLVM's programming interface. The price is a dependency on an installed `clang` for compilation, and a parse step that a direct binding would avoid.

**Reference counting instead of a tracing collector.** ARC frees resources at a predictable point and needs no pauses, which suits programs that hold files, sockets and processes. Its costs are a count update on every copy of a reference, and cycles: two objects that refer to each other are never freed unless one reference is weak (`WEAK`).

**Checked arithmetic.** Every integer operation that can overflow is checked, on both backends, as the `Double` example showed. Programs pay a few instructions per operation; in return, overflow is an error with a position instead of a silently wrong number.

**Generation-checked handles.** Each use of a handle looks it up in a table and compares its generation. That lookup is slower than following a raw pointer, and it is what makes a use after release a reported error instead of a corruption.

**Bounds everywhere.** Ceilings on queues, bodies and lookups protect the host, and occasionally refuse a legitimate large request; the limits are configuration, documented with each library.

**Process groups for `HOST.Exec`.** Starting each command in a process group of its own lets a timeout end the whole tree of processes it started. The cost is that the terminal's Ctrl-C no longer reaches the command directly, so the runtime installs a signal handler that ends the groups it started before the program itself ends.

## Summary

A Basic Next program goes through one front end into a validated intermediate representation, which the interpreter (`bni`, `bnr`) executes and the compiler (`bnc`) translates into LLVM and links with the native runtime. Each capability and library has one core used by both backends, with thin adapters around it, and the test suite requires the two backends to agree. The toolchain treats input and program text as hostile: capabilities are named where they are used, an execution policy can narrow them, failures are values, handles are generation-checked, memory is reference counted, network access is narrow, resources are bounded, and unsafe code is confined and justified. Each of these choices trades some speed or convenience for predictability, and the trade-offs are listed so that they can be weighed rather than discovered.

## References

- Aho, A. V., Lam, M. S., Sethi, R., & Ullman, J. D. (2006). *Compilers: Principles, Techniques, and Tools* (2nd ed.). Addison-Wesley.
- Lattner, C., & Adve, V. (2004). LLVM: A compilation framework for lifelong program analysis & transformation. *Proceedings of the International Symposium on Code Generation and Optimization (CGO 2004)*, 75–86.
- Martin, R. C. (2017). *Clean Architecture: A Craftsman's Guide to Software Structure and Design*. Prentice Hall.
- Saltzer, J. H., & Schroeder, M. D. (1975). The protection of information in computer systems. *Proceedings of the IEEE*, 63(9), 1278–1308.

---

[Next: Native Libraries →](18_native_libraries.md)

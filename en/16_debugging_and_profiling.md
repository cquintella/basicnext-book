# Debugging and Profiling

[← Previous: Concurrency](15_concurrency.md) · [Contents](toc.md)

Every programmer writes bugs. The difference between a beginner and an expert is not that the expert writes fewer of them (although they do), but that the expert finds them faster. This chapter is about the tools and habits that help.

## Failures, Defects, and Debuggers

*Debugging* means finding and fixing the cause of a program's wrong behaviour. What makes it hard is the distance between two things:

* the **failure**: the wrong result you can *see*, such as a wrong number on the screen;
* the **defect**: the mistake in the code that *caused* it.

By the time a wrong value is printed, the line that computed it may have run long before, in a different function, in a different file. Debugging is the work of tracing your way back from the failure to the defect.

The worst way to do this is by guessing: change something, run again, see whether it helped. The best way is to treat it like a scientist (Zeller, 2009):

1. **Observe** the failure carefully. What exactly is wrong?
2. **Form a hypothesis** about the cause. "I think `total` is already wrong before the loop ends."
3. **Test it** with an experiment that could prove it false: look at `total` at that point.
4. **Refine** the hypothesis based on what you see, and repeat until you have found the defect.

The tool that makes step 3 easy is a *debugger*. It lets you watch the program while it runs, and its basic ideas are few:

* A **breakpoint** marks a line where the program will pause.
* **Stepping** then runs the program one statement at a time. *Step into* follows a call into the function being called; *step over* treats the whole call as a single step; *step out* runs until the current function returns.
* While the program is paused, the debugger shows the **call stack**: the chain of function calls that led to the current line, each with its own parameters and local variables. You can look at the value of any variable in any of them.

*Profiling* answers a different question. Not "why is my program wrong?" but "where does my program spend its time?" A *profiler* measures how often each function is called and how long it runs. That matters because programmers are famously bad at guessing where their programs are slow. Measure first, then optimize what the measurements show.

## The Debug Adapter Protocol

Basic Next does not come with a debugger window of its own. Instead, it speaks a standard language that most modern editors already understand: the **Debug Adapter Protocol** (DAP). The interpreter contains a DAP server, started with:

```shell
bni dap
```

Through `bni dap`, editors such as Visual Studio Code, Neovim, Vim, and Helix connect to the running program and give you breakpoints, stepping, the call stack, and variable inspection, all inside the editor you already use.

> **Design note: why a standard protocol instead of our own debugger?**
>
> Years ago, every language needed its own debugger, and every editor needed its own plugin for every debugger. With *M* languages and *N* editors, that is *M × N* pieces of work, and most combinations never got done. DAP, first designed by Microsoft and now an open standard, breaks this problem in two: each language writes one *adapter*, each editor writes one *client*, and any client works with any adapter. That is *M + N* pieces of work.
>
> For Basic Next, it means one small, well-tested piece of code gives debugging in every editor that speaks DAP, now and in the future. It is the same idea as `HOST` capabilities: target a standard interface, not a particular vendor.

In everyday work, the interpreter (`bni`) is the main place to develop and debug. Compiled programs can be debugged too, as shown later in this chapter.

## How `bni dap` Works

You do not need to know this to use a debugger, but it helps to understand what is happening. DAP messages are JSON, sent over the adapter's standard input and output, each preceded by a `Content-Length` header that says how long it is.

When you start a debugging session in your editor:

* The editor starts `bni dap` as a child process.
* It sends an `initialize` request and learns what the adapter can do.
* It sends a `launch` request naming the entry file (for example, `program.bn`). The adapter checks the program and answers with an `initialized` event; nothing runs yet.
* It sends your breakpoints with `setBreakpoints`, and then `configurationDone`. Only now does the program start, so a breakpoint on its first line works.
* The interpreter pauses whenever it reaches a line with a breakpoint, or after each single step (`next`, `stepIn`, `stepOut`).
* While the program is paused, the editor asks for the call stack (`stackTrace`), the scopes of each frame (`scopes`), and the variables in each scope (`variables`), and shows them to you.

---

## Visual Studio Code Integration

Visual Studio Code supports `bni dap` either through the official extension or through a launch configuration in your project.

### Extension Setup

The official extension is at [cquintella/basicnext-vscode](https://github.com/cquintella/basicnext-vscode). Once installed, it adds Basic Next syntax highlighting, shows the results of `bni check` in the Problems pane, and sets up debugging automatically. For most people, this is all that is needed.

### Manual Launch Configuration (`launch.json`)

To set up debugging in a VS Code workspace by hand, create `.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug Basic Next Program",
      "type": "basicnext",
      "request": "launch",
      "program": "${file}",
      "stopOnEntry": false
    }
  ]
}
```

If you use a generic DAP launcher (such as Mock Debug, or an executable adapter configuration), point it at `bni dap` directly:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug Basic Next (Custom Adapter)",
      "type": "node",
      "request": "launch",
      "adapterExecutable": {
        "command": "bni",
        "args": ["dap"]
      },
      "program": "${file}"
    }
  ]
}
```

### What You Can Do in VS Code

* **Breakpoints:** Click in the margin (gutter) next to any executable line of code, or press `F9`. A red dot indicates an active breakpoint.
* **Conditional Breakpoints:** In a loop of a thousand turns, you want only the turn that goes wrong. Right-click the margin and choose **Add Conditional Breakpoint**. With the condition `total < 0`, the program stops there only when `total` is negative. A hit count of `% 100` stops at every hundredth hit. A **logpoint** does not stop at all: it writes a message such as `i is {i}` to the Debug Console and lets the program go on.
* **Session Control:** Press `F5` to start debugging the active file. Execution proceeds until the first breakpoint is encountered.
* **Stepping Controls:**
  * **Step Over (`F10`):** Advances execution to the next line in the current function without descending into called functions.
  * **Step Into (`F11`):** Steps into the function invoked on the current line.
  * **Step Out (`Shift+F11`):** Resumes execution until the current function returns to its caller.
  * **Continue (`F5`):** Resumes free execution until the next breakpoint or program completion.
  * **Restart (`Ctrl+Shift+F5` / `Cmd+Shift+F5`):** Terminates and re-launches the program cleanly.
* **Variable Inspection:** The **Variables** panel shows every local variable in the current stack frame, with its declared type (`INTEGER`, `STRING`, `FLOAT`, alternative types, and so on) and its current value.
* **Expressions:** While the program is paused, type an expression in the Debug Console or in the **Watch** panel: `grid[1][0]`, `i % 100 = 0`, `node.value > limit`. The debugger can read names, fields, and elements, calculate with numbers, and compare. It refuses anything that could change the program, such as a function call, `NEW`, or `++`, so looking at a value never alters it. Expressions work in the function where the program is paused, not in its callers.
* **Call Stack:** The **Call Stack** panel shows the chain of active calls, with function names and line numbers. Click any frame to see that frame's local variables.
* **Program Output:** What the program writes appears in the **Debug Console**, in the order it was written, before the editor shows the next stop. `PRINT` output arrives as standard output and `EPRINT` output as standard error, which the editor usually shows in another colour. When the editor runs the program in its integrated terminal, `PRINT` and `INPUT()` use that terminal, while `EPRINT` still goes to the Debug Console, so messages stay apart from the program's own text ([chapter 12](12_host.md#hostconsole)).

A program with tasks ([chapter 15](15_concurrency.md)) has more than one line of execution, and the debugger follows them all. Put a breakpoint inside an `ASYNC` function and the program stops there. The **Call Stack** panel then shows `Start` and each running task as a separate thread, with the name of its function and a number, such as `Worker #2`. When one stops, all stop, so you can click another thread and see where it was and what its variables held. A thread that is waiting, in an `AWAIT` for instance, shows its variables but does not evaluate expressions until the wait ends. A step moves only the thread you chose: the others run while it does, and stop again when it ends.

---

## Neovim Integration (`nvim-dap`)

In Neovim, debugging is provided by [`mfussenegger/nvim-dap`](https://github.com/mfussenegger/nvim-dap), the standard DAP client for Neovim.

### Configuration (`init.lua`)

Tell `nvim-dap` how to start the adapter, and how to launch a Basic Next file:

```lua
local dap = require('dap')

-- Define the Basic Next DAP adapter using bni
dap.adapters.basicnext = {
  type = 'executable',
  command = 'bni',
  args = { 'dap' },
}

-- Configure launch settings for Basic Next files
dap.configurations.basicnext = {
  {
    type = 'basicnext',
    request = 'launch',
    name = 'Launch file',
    program = '${file}',
  },
}
```

### Recommended Keymaps

```lua
local dap = require('dap')

vim.keymap.set('n', '<F5>', dap.continue, { desc = 'Debug: Continue / Start' })
vim.keymap.set('n', '<F10>', dap.step_over, { desc = 'Debug: Step Over' })
vim.keymap.set('n', '<F11>', dap.step_into, { desc = 'Debug: Step Into' })
vim.keymap.set('n', '<F12>', dap.step_out, { desc = 'Debug: Step Out' })
vim.keymap.set('n', '<leader>b', dap.toggle_breakpoint, { desc = 'Debug: Toggle Breakpoint' })
vim.keymap.set('n', '<leader>B', function()
  dap.set_breakpoint(vim.fn.input('Breakpoint condition: '))
end, { desc = 'Debug: Set Conditional Breakpoint' })
```

### Visual UI with `nvim-dap-ui`

For a layout with separate windows for watches, scopes, the stack, and the console, like a graphical IDE, add [`rcarriga/nvim-dap-ui`](https://github.com/rcarriga/nvim-dap-ui):

```lua
local dap, dapui = require('dap'), require('dapui')

dapui.setup()

dap.listeners.after.event_initialized['dapui_config'] = function()
  dapui.open()
end
dap.listeners.before.event_terminated['dapui_config'] = function()
  dapui.close()
end
dap.listeners.before.event_exited['dapui_config'] = function()
  dapui.close()
end
```

---

## Classic Vim Integration (`vimspector`)

In classic Vim 8 or later, or Neovim without Lua, the usual debugging plugin is [`puremourning/vimspector`](https://github.com/puremourning/vimspector).

Create a `.vimspector.json` file in your workspace root:

```json
{
  "configurations": {
    "BasicNext - Launch": {
      "adapter": {
        "command": [
          "bni",
          "dap"
        ]
      },
      "configuration": {
        "request": "launch",
        "program": "${file}"
      }
    }
  }
}
```

In Vim, pressing `<F5>` starts `bni dap` and opens windows for variables, watches, and the stack trace. The usual Vimspector shortcuts control execution.

---

## Helix Integration

The [Helix editor](https://helix-editor.com/) has DAP support built in, with no plugins needed.

Add the following to your `~/.config/helix/languages.toml`:

```toml
[[language]]
name = "basicnext"
scope = "source.bn"
injection-regex = "basicnext|bn"
file-types = ["bn"]
comment-token = "//"
indent = { tab-width = 4, unit = "    " }

[language.debugger]
name = "bni-dap"
transport = "stdio"
command = "bni"
args = ["dap"]

[[language.debugger.templates]]
name = "Launch"
request = "launch"
completion = [ { name = "entry", completion = "filename" } ]
args = { program = "{0}" }
```

In Helix, you can use:
* `:debug-start` to initiate the session.
* `F9` / `:breakpoint-toggle` to manage breakpoints.
* `F5` / `:debug-continue` to advance.
* `F10` / `:debug-step-over` to step through statements.

---

## Debugging Compiled Native Binaries (`bnc`)

`bni dap` covers almost all everyday development and testing. Sometimes, though, you need to look at the compiled program itself, for example when a bug only appears in the native executable, or when you want to measure its real performance.

Programs compiled with `bnc -o <output>` are ordinary native executables for the platform (Mach-O on macOS, ELF on Linux, PE on Windows), linked with the Basic Next runtime library, `bn_rt`. Because they are ordinary executables, the platform's own tools work on them: **Instruments** on macOS, **perf** on Linux, **Valgrind**, and **AddressSanitizer** can all analyze their execution and memory use.

To use a native debugger such as `lldb` or `gdb`, compile with `bnc -g`. This adds *debug information*: a record that connects each machine instruction back to a line and column of your `.bn` file, and each function back to its Basic Next name. On Linux and macOS the format is DWARF (on macOS, `clang` also writes a `.dSYM` bundle next to the executable); on Windows, the linker writes a PDB file. With it, a debugger can stop at a line of a `.bn` file:

```sh
$ bnc -g --opt none app.bn -o app
$ lldb ./app
(lldb) breakpoint set -f app.bn -l 12
(lldb) run
```

Use `--opt none` while debugging. An *optimizing* compiler rearranges your code to make it faster: it may merge lines, move them, or remove them entirely if their result is never used. That is great for speed but confusing for debugging, because a breakpoint on a line that was optimized away may never stop. Without `-g`, the executable carries no Basic Next debug information at all.

---

## Inspecting Reference Counts (ARC)

In [chapter 10](10_memory.md) we learned that objects are freed when their reference count reaches zero. When a destructor runs too early, too late, or never, you want to *see* the counts. Both toolchains count references in the same part of the runtime, so every view below shows the same objects and counts, whether you run with `bni` or a `bnc` executable.

* **Variables panel (`bni dap`):** an object shows its class, its id, and its strong count, for example `Tag#0 (strong 2)`. Expanding it lists its fields and an `[arc]` entry with the id, the strong count, and the generation of its slot. A weak reference shows `→ Tag#0 (alive)` while its object lives, and `→ dead (NULL)` afterwards.
* **ARC scope (`bni dap`):** next to **Locals**, the **ARC** scope lists every live object, one per line (`#0  Tag (strong 2)`).
* **Debug console (`bni dap`):** `:arc` lists the live objects; `:arc <variable>` shows the record of the object a variable holds.
* **Trace (both toolchains):** with the environment variable `BN_ARC_TRACE=1`, every retain (count goes up), release (count goes down), and destruction is written to standard error, with its source line and column. For this program:

  ```basic
  FUNCTION Start() AS VOID
      LET a AS Tag = NEW Tag("a")
      LET b AS Tag = a
      a = NEW Tag("c")
      PRINT b.name, a.name
  END FUNCTION
  ```

  the trace is (lines 10 to 13 of the file, after the `Tag` class):

  ```text
  arc new Tag#0 strong=1 at 10:20
  arc retain Tag#0 strong=2 at 11:5
  arc new Tag#1 strong=1 at 12:9
  arc release Tag#0 strong=1 at 12:5
  arc release Tag#0 strong=0 at 11:5
  arc destroy Tag#0 strong=0 at 11:5
  arc release Tag#1 strong=0 at 10:5
  arc destroy Tag#1 strong=0 at 10:5
  ```

  Read it line by line and you can see every rule from chapter 10 at work. The first tag is created with a count of 1, then `b` makes it 2. Assigning a new tag to `a` releases the old one back to 1, because `b` still holds it. At the end of `Start`, `b` is released before `a`, in reverse order of declaration, and each object is destroyed as its count reaches zero. The trace goes to standard error, so it never mixes with the program's own output.
* **Native debuggers (`bnc -g`):** the runtime exports two functions that a debugger can call. `bn_rt_arc_dump()` prints all live objects to standard error, and `bn_rt_arc_info(id)` prints one:

  ```sh
  $ bnc -g --opt none app.bn -o app
  $ lldb ./app
  (lldb) breakpoint set -n bn_rt_arc_release
  (lldb) run
  (lldb) expr (void)bn_rt_arc_dump()
  arc: 1 live object(s)
    Tag#0 strong=1
  ```

  With `gdb`, the same call is `call (void)bn_rt_arc_dump()`.

---

## Execution Tracing and Profiling (`bni run`)

A debugger pauses the program so you can look around. Sometimes you would rather let it run at full speed and examine a record afterwards. The interpreter offers two ways to do that.

### Structured Event Tracing (`--trace-events`)

`--trace-events` writes a detailed log of what the program did, one event per line, in NDJSON format (*newline-delimited JSON*: each line is a complete JSON object):

```shell
bni run --trace-events app.trace.ndjson app.bn
```

The first line is a `Metadata` header with the toolchain version, the program, and the start time. Each following line is one event, with its source location, call depth, and details:

* **FunctionEntry / FunctionReturn:** a function was called or returned, with its name, argument values, and return value.
* **LineChange / Statement:** execution moved to a new line or statement.
* **VariableWrite / VariableRead:** a local variable was set, changed, or read.
* **ErrorThrown:** the program ended with an error it did not handle, with its code and message.

Because the format is plain JSON lines, the log can be fed to visualization tools, log collectors, or scripts that check a program's behaviour automatically. It is especially useful for a bug you cannot reproduce under a debugger: record a run once, then study it at leisure.

### Function Profiling (`--profile`)

To find out where a program spends its time, `bni run` has a built-in profiler:

```shell
bni run --profile table app.bn
```

When the program ends, a table is printed to standard error, showing for each function how many times it was called, its *self* time (time spent in the function itself, not counting functions it called), and its *total* time (including them):

```text
Function             Calls       Self (ms)      Total (ms)
----------------------------------------------------------
ComputeFibonacci     10946           12.45           12.45
ProcessDataset           1            1.20           13.65
Start                    1            0.05           13.70
```

Read this table from the top. `ComputeFibonacci` was called 10,946 times and accounts for almost all of the time. That is where to look: perhaps it computes the same values over and over, and could remember them instead. Making `Start` faster, on the other hand, would gain almost nothing. This is the whole point of profiling: it tells you where effort pays off.

For automated tools, or to check performance in a continuous-integration pipeline, the profile can also be written as JSON:

```shell
bni run --profile json app.bn
```

---

## Best Practices for Debugging

* **Start with zero diagnostics.** Make sure `bni check <file.bn>` reports nothing before you start a debugging session. The debugger assumes the program is valid, and a compiler message is the cheapest bug report you will ever get.
* **Let the checks help you.** Basic Next checks arithmetic for overflow, indexes for bounds, and alternatives for narrowing. When one of these checks stops the program, it stops at the exact line where things went wrong. Set a breakpoint just before that line and look at the values in the Variables panel. The defect is usually close by.
* **Watch alternative types.** For a function that returns `T OR Error`, step to just after the call and look at the value. Then step past `IF result IS Error` and watch how the debugger shows the narrowed type.
* **Think before you step.** Before each step, predict what you expect to see. When reality differs from your prediction, you have learned something. That is the scientific method from the start of this chapter, applied one line at a time.

## Summary

* Debugging is tracing a **failure** back to its **defect**. Treat it like an experiment: observe, form a hypothesis, test, refine.
* A **debugger** pauses at **breakpoints**, **steps** through the code, and shows the **call stack** and variables. A **profiler** shows where time is spent.
* Basic Next speaks the standard **Debug Adapter Protocol** through `bni dap`, so VS Code, Neovim, Vim, and Helix can all debug Basic Next programs, including their reference counts.
* Native executables built with `bnc -g` carry debug information for platform debuggers. Use `--opt none` while debugging.
* `bni run --trace-events` records runtime events as NDJSON, and `--profile` shows how often each function was called and where the time went.

The next chapter looks inside the toolchain itself, at how a Basic Next program travels from source text to running code.

## References

- Zeller, A. (2009). *Why Programs Fail: A Guide to Systematic Debugging* (2nd ed.). Morgan Kaufmann.

---

[Next: Architecture →](17_architecture.md)

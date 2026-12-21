# Control Flow

[← Previous: Operators and Conversions](03_operators_and_conversions.md) · [Contents](toc.md)

So far, every program we have written runs its statements once, from top to bottom, and then stops. That is fine for a calculator, but not for much else. Real programs must make decisions ("if the file is missing, print an error") and repeat work ("for every line in the file, count the words"). The order in which a program runs its statements is called its *control flow*, and this chapter is about controlling it.

## A Little History: Why There Is No `GOTO`

Early programming languages, including the original BASIC, controlled the flow of a program mainly with `GOTO`, a statement that jumps to any line. `GOTO` is simple and powerful. It is also a very good way to write programs that nobody can understand. When any line may jump to any other line, you cannot read a program from top to bottom. To know what happens at line 200 you must find every line that might jump there, and every line that might jump to those. Programs written this way were called *spaghetti code*, and the name was not a compliment.

In 1966, Böhm and Jacopini proved a surprising result: you never actually need `GOTO`. Any computation can be written using only three ways of combining statements:

* **Sequence**: do one thing, then the next.
* **Selection**: use a condition to choose between two things.
* **Iteration**: repeat something while a condition holds.

Two years later, Edsger Dijkstra wrote a famous letter titled "Go To Statement Considered Harmful". His point was practical. If a program is built only from these three forms, and each form has one way in and one way out, then you *can* read it from top to bottom and understand what it does. This style is called *structured programming*, and today almost every language follows it.

Basic Next follows it strictly. It has selection (`IF`), several kinds of iteration (`WHILE`, `REPEAT`, `FOR`), and no `GOTO` at all.

On top of that, Basic Next adds three rules of its own:

1. Every construct opens with a keyword and closes with a matching `END`, such as `END IF` or `END WHILE`.
2. Every condition must be a `BOOLEAN`.
3. Every statement that leaves or skips part of a loop must name the kind of loop it affects.

These rules mean you can see the structure of a program from its words, without depending on indentation, and they turn several common mistakes into compile-time errors. We will look at each rule as we go.

> **Design note: why `END IF` instead of braces or indentation?**
>
> C-style languages close blocks with `}`. Python closes them by reducing indentation. Both work, but both have a weakness. A lone `}` does not say what it closes, so in deeply nested code you end up counting braces, or adding comments like `} // end while`. Indentation is invisible: a tab that should have been spaces, or a line pasted at the wrong depth, silently changes the meaning of the program.
>
> `END IF`, `END WHILE`, and `END FOR` say what they close. The compiler checks that they match, so a missing or mismatched `END` is reported at the exact block where it happens, instead of somewhere far below. The cost is a few extra characters per block. Basic Next considers that a good trade, because code is read many more times than it is written. As the language's philosophy puts it, source code is communication between people, not only instructions to a machine.

## Conditions Are Boolean

A *condition* is an expression that decides which way the program goes. In Basic Next, a condition must have the type `BOOLEAN`: it must be `TRUE` or `FALSE`, and nothing else.

That sounds obvious, but many languages are more relaxed. In C, Python, and JavaScript you may write `if (count)` and the language quietly treats `0` as false and any other number as true. Empty strings, empty lists, and null pointers often count as false too. This idea is called *truthiness*.

Basic Next has no truthiness. If you use an integer as a condition, the compiler stops you:

```basic
LET pending AS INTEGER = 0

IF pending THEN
    PRINT "work remains"
END IF
```

```
error[TYPE_MISMATCH]: Type mismatch: Expected BOOLEAN, but found INT32 in condition.
```

To fix it, write the comparison you actually mean:

```basic
IF pending > 0 THEN
    PRINT "work remains"
END IF
```

Why insist on this? Because `IF pending` hides a decision. Did the author mean "more than zero"? "Not zero"? What if `pending` can be negative? With `pending > 0` there is nothing to guess: the test is written down, in the code, for everyone to see.

When a condition expresses a rule of the problem rather than a simple comparison, give it a name. Store it in a `BOOLEAN` variable whose name says what the rule means:

```basic
LET reading AS INTEGER = 105
LET upperLimit AS INTEGER = 100

LET isOutOfRange AS BOOLEAN = (reading < 0) OR (reading > upperLimit)
IF isOutOfRange THEN
    PRINT "measurement invalid"
END IF
```

Now the `IF` reads almost like English: "if the reading is out of range".

## The Block `IF`

`IF` is the basic tool for making a decision. It checks a condition and runs a block of statements only when the condition is `TRUE`. The block ends with `END IF`.

Often there are more than two possibilities. You can add extra tests with `ELSE IF` (two words), and a final fallback with `ELSE`:

```basic
LET score AS INTEGER = 85

IF score >= 90 THEN
    PRINT "Grade: A"
ELSE IF score >= 80 THEN
    PRINT "Grade: B"
ELSE
    PRINT "Grade: C"
END IF
```

The conditions are checked in order, from top to bottom. The first one that is `TRUE` wins: its block runs, and all the others are skipped. That means the order matters. With a score of 95, both `score >= 90` and `score >= 80` are true, but only "Grade: A" is printed, because that test comes first. If you swapped the two tests, every A student would get a B. So put the most specific test first and the most general one last.

The `ELSE` branch is optional. If there is nothing to do when every test fails, just leave it out. An empty `ELSE` block adds lines and says nothing.

## The Single-Line `IF`

Sometimes a decision is so small that a full block feels heavy. For these cases there is a single-line form, with no `END IF`:

```basic
IF retries > 3 THEN PRINT "giving up" ELSE PRINT "retrying"
```

This form is deliberately limited:

* Each branch may hold only one simple statement, such as an assignment, `PRINT`, `RETURN`, `STOP`, `EXIT`, or `CONTINUE`.
* Loops and nested `IF` statements are not allowed.
* The whole thing must fit on one line.

The limits are the point. The single-line `IF` is for quick checks, not for logic. Once a branch needs two statements, switch to the block form.

Because the single-line form ends at the end of the line, adding `END IF` is an error. The statement is already closed, and the compiler does not know what the extra `END IF` belongs to:

```basic
IF active THEN PRINT "running" END IF
```

```
error[E0101]: Syntax error: unexpected token after expression.
```

## Loops

A *loop* repeats a block of statements. Each pass through the block is called an *iteration*. Every loop needs some way of knowing when to stop, and the three kinds of loop in Basic Next differ mainly in how they make that decision:

| Loop | When it checks | Best for |
| --- | --- | --- |
| `WHILE` | before each iteration | "keep going as long as..." |
| `REPEAT ... UNTIL` | after each iteration | "do it once, then repeat until..." |
| `FOR` | counts a fixed range | "do it for each number from A to B" |

## Pre-Condition Loops: `WHILE`

A `WHILE` loop checks its condition *before* each iteration, including the very first one. As long as the condition is `TRUE`, the body runs again. If the condition is `FALSE` from the start, the body never runs at all.

```basic
LET remaining AS INTEGER = 5
LET sum AS INTEGER = 0

WHILE remaining > 0
    sum += remaining
    remaining--
END WHILE

PRINT sum    // 15
```

Trace it by hand once. `remaining` starts at 5, so the body runs and `sum` becomes 5. Then `remaining` is 4, and `sum` becomes 9, then 12, 14, and 15. When `remaining` reaches 0, the condition is `FALSE` and the loop ends.

Notice that something inside the body must eventually make the condition `FALSE`. Here it is `remaining--`. Forget that line and the loop never ends. This is called an *infinite loop*, and every programmer writes one sooner or later.

## Post-Condition Loops: `REPEAT ... UNTIL`

A `REPEAT` loop works the other way around. It runs the body *first*, and only then checks the condition after `UNTIL`. It stops when the condition becomes `TRUE`. The block closes with `END REPEAT`.

```basic
LET count AS INTEGER = 0

REPEAT
    count++
    PRINT "iteration:", count
UNTIL count >= 3
END REPEAT
```

Because the test comes at the end, the body always runs at least once. That is exactly what you want when you cannot check the condition until you have done the work. Think of rolling a die until you get a six: you have to roll before you can look. The example below uses a simple formula instead of real randomness, so that it gives the same output every time:

```basic
FUNCTION Start() AS VOID
    LET attempt AS INTEGER = 0
    LET roll AS INTEGER = 0

    REPEAT
        attempt++
        roll = (attempt * 7) % 6 + 1
        PRINT "attempt", attempt, "rolled", roll
    UNTIL roll = 6
    END REPEAT
END FUNCTION
```

```
attempt 1 rolled 2
attempt 2 rolled 3
attempt 3 rolled 4
attempt 4 rolled 5
attempt 5 rolled 6
```

Pay attention to the meaning of the condition. `WHILE` states when to *keep going*. `UNTIL` states when to *stop*. Mixing them up is a common beginner mistake, so read `UNTIL roll = 6` aloud: "repeat until the roll is six".

## Counted Loops: `FOR`

Very often you know in advance how many times a loop should run: once for each number from 1 to 10, or once for every second day of the month. You could write this with `WHILE` and a counter, but you would have to declare the counter, set it, test it, and remember to increase it. Forget any one of these steps and you have a bug. The `FOR` loop does all four for you, in one line:

```basic
FOR i AS INTEGER = 0 TO 8 STEP 2
    PRINT i    // 0 2 4 6 8
END FOR
```

The header says: declare a counter `i` of type `INTEGER`, start it at 0, add 2 after each iteration, and stop after the iteration where it reaches 8. Both ends are *inclusive*: the loop runs for 0 and for 8.

A few details:

* If you leave out `STEP`, it is `1`.
* `STEP 0` would loop forever, so it is rejected at compile time with `TYPE_MISMATCH`.
* A negative step counts down. `FOR i AS INTEGER = 5 TO 1 STEP -2` visits 5, 3, and 1.
* If the start is already past the end, in the direction of the step, the body does not run at all.

Do not change the loop counter inside the body. The whole value of a `FOR` loop is that you can read its header and know exactly which values it will visit. If the number of iterations depends on what happens inside the loop, use `WHILE` instead, so the reader is not misled.

To go through the elements of a vector one by one, there is a `FOR EACH` loop. We will meet it together with vectors in [chapter 6](06_vectors_strings_and_structs.md).

### Loop Scope

The *scope* of a name is the part of the program where that name can be used. In Basic Next, a loop is a block, and a block has its own scope. The `FOR` counter, and every variable declared inside a loop body, exist only inside that loop. After `END FOR`, `END WHILE`, or `END REPEAT` they are gone.

This is a good thing. It keeps temporary variables from leaking into the rest of the program, and it lets a later loop reuse the same short names, such as `i`. The `UNTIL` condition of a `REPEAT` counts as part of the loop, so it can still see the variables declared in the body:

```basic
FUNCTION Start() AS VOID
    LET total AS INTEGER = 0
    FOR i AS INTEGER = 1 TO 3
        LET doubled AS INTEGER = i * 2
        total += doubled
    END FOR
    FOR i AS INTEGER = 10 TO 20 STEP 10
        LET doubled AS INTEGER = i * 2
        total += doubled
    END FOR
    PRINT total    // 72

    LET count AS INTEGER = 0
    REPEAT
        LET done AS BOOLEAN = count >= 2
        count += 1
    UNTIL done
    END REPEAT
    PRINT count    // 3
END FUNCTION
```

Using a body variable after the loop is an error, because the name no longer exists:

```
error[NAME_NOT_FOUND]: Undefined name: Name 'doubled' was not found in expression lookup.
```

There is one more rule. A new name may not *shadow* (hide) a name that is still visible. A `FOR i` inside another `FOR i`, or a `FOR i` after a `LET i` in the same block, is a `DUPLICATE_NAME` error. Otherwise, inside the inner loop, `i` would mean one thing and outside it something else, and sooner or later someone would read the wrong one.

## Loop Control: `EXIT` and `CONTINUE`

Sometimes you need to leave a loop early, or skip the rest of one iteration. Basic Next has two statements for this:

* `EXIT` leaves the loop immediately.
* `CONTINUE` skips the rest of the current iteration and starts the next one.

Here comes the third rule. In C and its descendants these are called `break` and `continue`, and they apply to whatever loop happens to surround them. That is easy to get wrong in nested code, especially after someone moves a block during editing. In Basic Next you must name the kind of loop:

* `EXIT FOR`, `EXIT WHILE`, `EXIT REPEAT`
* `CONTINUE FOR`, `CONTINUE WHILE`, `CONTINUE REPEAT`


Naming the loop costs one word. In return, the statement says where control goes next, and if someone later wraps the code in a different kind of loop, the compiler notices instead of letting the jump silently change its target.

If the name does not match a surrounding loop, the compiler tells you:

```
error[INVALID_LOOP_CONTROL]: Invalid loop control: EXIT FOR requires an enclosing FOR loop
```

A common use of `CONTINUE` is to throw out the cases you do not care about at the top of the loop. The rest of the body can then deal with the interesting cases without an extra level of indentation. This program adds up the even numbers from 1 to 10:

```basic
FUNCTION Start() AS VOID
    LET evens AS INTEGER = 0
    FOR n AS INTEGER = 1 TO 10
        IF n % 2 <> 0 THEN
            CONTINUE FOR
        END IF
        evens += n
    END FOR
    PRINT evens    // 30
END FUNCTION
```

### Breaking Out of Nested Loops

`EXIT` leaves only the *innermost* loop of the kind it names. So what do you do when you are two loops deep and want to leave both? The usual answer is a *flag*: a `BOOLEAN` variable that the inner loop sets and the outer loop checks.

```basic
FUNCTION Start() AS VOID
    CONST TARGET = 6
    LET found AS BOOLEAN = FALSE

    FOR row AS INTEGER = 1 TO 3
        FOR col AS INTEGER = 1 TO 3
            IF row * col = TARGET THEN
                PRINT "found at", row, col    // found at 2 3
                found = TRUE
                EXIT FOR
            END IF
        END FOR
        IF found THEN
            EXIT FOR
        END IF
    END FOR
END FUNCTION
```

This works, but it is a bit clumsy. A search like this is usually clearer as a function that simply returns as soon as it finds the answer. [Chapter 5](05_functions.md) shows how.

> **Design note: why no labelled `EXIT`?**
>
> Some languages, such as Java, let you put a label on a loop and write `break outer;` to leave several loops at once. Basic Next does not. Labels are a step back toward `GOTO`: the jump target is a name somewhere else in the code, and the reader must go and find it. More importantly, the need usually disappears when the nested loops move into their own function, where `RETURN` leaves all of them at once and the function name explains what the loops were doing. The language prefers to keep the core small and let that better structure be the natural solution.

## Terminating Execution: `STOP`

Sometimes a program discovers that it cannot go on at all. A required configuration file is missing, for example, and there is nothing sensible left to do. The `STOP` statement ends the whole program immediately and hands an *exit code*, a number from 0 to 255, back to the operating system:

```basic
FUNCTION Start() AS VOID
    LET isConfigured AS BOOLEAN = FALSE
    IF NOT isConfigured THEN
        PRINT "configuration missing"
        STOP 2
    END IF
    PRINT "running"
END FUNCTION
```

This program prints `configuration missing` and exits with code 2. The line `running` is never reached.

Exit codes are how a program tells the shell, a script, or another program whether it succeeded. By convention, 0 means success and anything else means some kind of failure. For a normal exit, it is better to return a code from `Start` ([chapter 5](05_functions.md)). Keep `STOP` for situations the program truly cannot recover from.

## Worked Example

Let us put everything together in one program. The *Collatz rule* is a famous puzzle: take a positive number; if it is even, halve it; if it is odd, triple it and add one. Repeat. Mathematicians believe that every starting number eventually reaches 1, but nobody has ever proved it.

The program below tries each starting value from 1 to 10. For each one it counts how many steps it takes to reach 1. As a safety measure, it gives up on any value that takes more than 100 steps. At the end it reports which starting value took the longest.

```basic
FUNCTION Start() AS VOID
    CONST STEP_LIMIT = 100
    LET longestStart AS INTEGER = 0
    LET longestSteps AS INTEGER = 0

    FOR start AS INTEGER = 1 TO 10
        LET value AS INTEGER = start
        LET steps AS INTEGER = 0
        WHILE value <> 1
            IF value % 2 = 0 THEN
                value = value DIV 2
            ELSE
                value = 3 * value + 1
            END IF
            steps++
            IF steps > STEP_LIMIT THEN
                PRINT "gave up on", start
                EXIT WHILE
            END IF
        END WHILE
        IF steps > longestSteps THEN
            longestStart = start
            longestSteps = steps
        END IF
    END FOR

    PRINT "longest:", longestStart, "with", longestSteps, "steps"
END FUNCTION
```

Running it with `bni run collatz.bn` prints:

```
longest: 9 with 19 steps
```

Look at how the pieces fit:

* The outer `FOR` loop visits each starting value. We know in advance how many there are, so `FOR` is the right choice.
* The inner `WHILE` loop applies the rule. We do *not* know how many steps it will take, so `WHILE` is the right choice here.
* `value` and `steps` are declared inside the `FOR` body, so each starting value begins with fresh variables. There is no need to reset them by hand.
* Halving uses `DIV`, not `/`. Remember from [chapter 3](03_operators_and_conversions.md) that `/` always produces a `FLOAT`, and we want to stay with integers.
* The limit has a name, `STEP_LIMIT`, instead of a bare `100` hidden in a condition. A reader immediately knows what the number is for, and changing it means changing one line.

## Diagnostics Introduced in This Chapter

| Diagnostic | Cause |
| --- | --- |
| `TYPE_MISMATCH` | A condition expression is not `BOOLEAN`; `STEP` is `0`. |
| `NAME_NOT_FOUND` | A binding declared in a loop body is read after the loop. |
| `DUPLICATE_NAME` | A loop variable shadows a name visible where it is declared. |
| `INVALID_LOOP_CONTROL` | `EXIT` or `CONTINUE` names a loop kind that does not enclose the statement. |
| `E0101` | Syntax error: compound statement in single-line `IF`, or trailing `END IF` on a single-line statement. |

## Summary

* Structured programming builds every program from sequence, selection, and iteration. Basic Next has no `GOTO`.
* Every condition must be a `BOOLEAN`. There is no truthiness, so the test is always written down.
* `IF ... ELSE IF ... ELSE ... END IF` chooses between alternatives. The first true condition wins. The single-line `IF` is for one simple statement.
* `WHILE` tests before each iteration, `REPEAT ... UNTIL` tests after, and `FOR` counts through a fixed range.
* A loop is a scope: its variables disappear at its `END`.
* `EXIT` and `CONTINUE` must name the kind of loop they affect.
* `STOP` ends the whole program with an exit code.

All the examples in this chapter lived inside `Start`. As programs grow, that stops working: one long function is as hard to read as spaghetti code. The next chapter shows how to split a program into *functions*, each with its own name, inputs, and result.

## References

- Böhm, C., and Jacopini, G. (1966). Flow Diagrams, Turing Machines and Languages with Only Two Formation Rules. *Communications of the ACM*, 9(5), 366–371. https://doi.org/10.1145/355592.365646
- Dijkstra, E. W. (1968). Go To Statement Considered Harmful. *Communications of the ACM*, 11(3), 147–148. https://doi.org/10.1145/362929.362947

---

[Next: Functions →](05_functions.md)

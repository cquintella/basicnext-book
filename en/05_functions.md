# Functions

[← Previous: Control Flow](04_control_flow.md) · [Contents](toc.md)

Every program we have written so far lives inside one function, `Start`. For a twenty-line program that is fine. For a two-thousand-line program it is a disaster: nobody can hold that much code in their head at once. This chapter shows how to break a program into smaller pieces called *functions*. We will write functions that take inputs, return results, stop early when something is wrong, and even get passed around like ordinary values.

## Functions as Abstraction

Imagine you are writing a program that needs the average of a list of numbers in five different places. You could copy the same ten lines into all five places. It would work. But when you find a bug in those ten lines, you must now fix it five times, and you will probably forget one.

A *function* solves this. It is a named piece of code that does one job. You write it once, and then *call* it by name wherever you need it. You give it the values it needs, it does its work, and it hands back a result. Functions are also called *subroutines* or *procedures*. They are the oldest idea in programming for managing complexity, and still the most important one.

The real power of a function is not that it saves typing. It is that it lets you stop thinking about details. Once you have a function called `Average`, the rest of the program can use it without knowing, or caring, how it works inside. This is called *abstraction*: hiding the "how" behind a name that says "what" (Abelson and Sussman, 1996). A program built from small, well-named functions reads almost like a description of what it does, and each function can be understood, tested, and fixed on its own.

A few words describe the parts of a function:

* The **signature** is the function's name, the types of its inputs, and the type of its result. It is everything a caller needs to know.
* The **parameters** are the names the function uses for its inputs. The **arguments** are the actual values passed in at a particular call. In `Add(2, 3)`, the arguments are `2` and `3`; inside `Add`, they might be called `a` and `b`.
* The **body** is the code that does the work. Variables declared in the body are **local**: they exist only while the function is running.
* The **return value** is the result the function hands back.

Basic Next asks you to write the complete signature for every function. As a result, a caller never has to read the body to find out how to call a function or what it gives back.

> **Design note: why not infer the types?**
>
> Many modern languages can work out a function's result type from its body, so you may leave it out. That saves typing for the writer, but it moves work to the reader. To learn what `Average` returns, the reader must now open the body and work it out, possibly following several other functions along the way.
>
> Basic Next takes the reader's side. One of its principles is *explicit contracts*: types and boundaries should never surprise anyone. A signature is a contract between the function and everyone who calls it. Writing it down in full means the contract is visible at a glance, the compiler can check both sides of it, and changing the body cannot quietly change the contract.

## Function Declarations

A function starts with `FUNCTION`, then its name, its list of parameters in parentheses, `AS`, and the type of its result. It ends with `END FUNCTION`. Each parameter is written just like a variable: a name, `AS`, and a type.

```basic
FUNCTION Add(a AS INTEGER, b AS INTEGER) AS INTEGER
    RETURN a + b
END FUNCTION

FUNCTION LogMessage(message AS STRING) AS VOID
    IF message = "" THEN
        RETURN
    END IF
    PRINT message
END FUNCTION

FUNCTION Start() AS VOID
    LET sum AS INTEGER = Add(2, 3)
    LogMessage("sum is " + (sum AS STRING))    // sum is 5
    LogMessage("")                              // prints nothing
END FUNCTION
```

`RETURN` followed by a value ends the function and sends that value back to the caller. When `Start` runs `Add(2, 3)`, control jumps into `Add`, which computes 5 and returns it. Control then comes back to `Start`, and 5 is stored in `sum`.

Some functions do a job but have nothing to give back. `LogMessage` prints a message, and that is all. Such a function declares its result type as `VOID`, meaning "nothing". It can simply run to `END FUNCTION`, or it can use a bare `RETURN` (with no value) to leave early, as `LogMessage` does when the message is empty.

A call must match the declaration exactly: the same number of arguments, each of the declared type. As you would expect by now, there is no automatic conversion. A call is treated just like an assignment:

```
error[TYPE_MISMATCH]: Type mismatch: Expected INT32, but found STRING in function parameter.
error[TYPE_MISMATCH]: Type mismatch: Expected 1 argument(s), but found 2 argument(s) in function call.
```

Functions are declared at the top level of a file, next to `Start`, and their order does not matter. `Start` can call a function written below it.

### Recursion

A function may also call itself. Such a function is called *recursive*. Recursion sounds like a trick, but it is a natural way to solve a problem that contains a smaller copy of itself.

Take the *factorial* of a number, written n!. It is the product of all whole numbers from 1 to n, so 5! = 5 × 4 × 3 × 2 × 1 = 120. Notice that 5! is just 5 × 4!. And 4! is 4 × 3!. In general, n! = n × (n − 1)!. That is a recursive definition: the factorial is defined in terms of a smaller factorial.

A recursive definition needs a place to stop, or it goes on forever. This stopping point is called the *base case*. For factorial, the base case is 1! = 1. Here is the function:

```basic
FUNCTION Factorial(n AS INT64) AS INT64
    IF n <= 1 THEN
        RETURN 1
    END IF
    RETURN n * Factorial(n - 1)
END FUNCTION

FUNCTION Start() AS VOID
    PRINT Factorial(20)    // 2432902008176640000
END FUNCTION
```

When you call `Factorial(3)`, it calls `Factorial(2)`, which calls `Factorial(1)`. That one hits the base case and returns 1. Then `Factorial(2)` returns 2 × 1 = 2, and `Factorial(3)` returns 3 × 2 = 6. Each call waits for the one below it to finish.

Notice the type `INT64`. Factorials grow very fast. 20! is about 2.4 × 10^18, far too large for an ordinary `INTEGER`, so we use the 64-bit integer type.

## Parameters Are Constant

Inside a function, a parameter behaves like a constant. The function can read it, but cannot change it. If the function needs a value that changes as it works, it declares a local variable:

```basic
FUNCTION Twice(n AS INTEGER) AS INTEGER
    LET doubled AS INTEGER = n * 2    // a local for the changing value
    RETURN doubled
END FUNCTION
```

Writing `n = n * 2` inside `Twice` is an error:

```
error[TYPE_MISMATCH]: Type mismatch: Expected mutable binding, but found parameter 'n' (parameters are constant) in assignment target.
  = help: copy the parameter into a local and change the copy: LET copy AS INT32 = n
```

Why this rule? Consider a long function with a parameter called `limit`. Halfway down you see `IF count > limit`. With this rule you know, without reading anything else, that `limit` still holds exactly what the caller passed in. In languages without the rule, you would have to scan every line above to make sure nobody changed it. The rule also matters for objects and memory, as [chapter 10](10_memory.md) explains.

> **Design note: constant parameters and *local reasoning***
>
> The idea behind this rule appears again and again in Basic Next. It is called *local reasoning*: you should be able to understand a piece of code by reading that piece, without hunting through the rest of the program. A parameter that may be reassigned breaks local reasoning, because its meaning at line 40 depends on everything between line 1 and line 39. A constant parameter keeps it: its meaning is fixed at the first line and stays fixed. Declaring a separate local for the changing value costs one line and gives the changing value its own, honest name.

What about a function that has to change something of its caller? Objects make that possible, and [chapter 9](09_classes_and_interfaces.md#passing-a-value-and-passing-an-object) shows how, next to the passing by value and by reference of other languages.

## Guard Clauses Instead of Nesting

Functions often need to check their inputs before doing any real work. A natural first attempt is to nest the checks, one `IF` inside another:

```basic
LET total AS FLOAT = 100.0
LET isMember AS BOOLEAN = TRUE
LET coupon AS STRING = "SAVE10"
LET discount AS FLOAT = 0.0

IF total > 0.0 THEN
    IF isMember THEN
        IF coupon <> "" THEN
            discount = total * 0.15
        ELSE
            discount = total * 0.05
        END IF
    END IF
END IF
```

This works, but look at its shape. Every check pushes the real work further to the right, and the reader must keep track of which `END IF` closes which `IF`. With five or six checks, the important line ends up buried deep in the middle of the screen. Programmers call this shape the *arrow anti-pattern*, because the code forms an arrow pointing right.

The fix is to turn the logic inside out. Instead of asking "is everything fine?" and nesting deeper, ask "is something wrong?" and leave immediately if it is. Each early check is called a *guard clause*:

```basic
FUNCTION CalculateDiscount(total AS FLOAT, isMember AS BOOLEAN, coupon AS STRING) AS FLOAT
    IF total <= 0.0 THEN
        RETURN 0.0
    END IF
    IF NOT isMember THEN
        RETURN 0.0
    END IF
    IF coupon = "" THEN
        RETURN total * 0.05
    END IF

    RETURN total * 0.15
END FUNCTION
```

Now the function reads like a checklist. Each special case is handled and then forgotten. When you reach the last line, you know every check has passed, and the main result sits at the left margin where it belongs.

Here is the function called with different arguments:

<!-- bn-check: skip continues the CalculateDiscount function above -->
```basic
FUNCTION Start() AS VOID
    PRINT CalculateDiscount(100.0, TRUE, "SAVE10")    // 15.0
    PRINT CalculateDiscount(100.0, TRUE, "")          // 5.0
    PRINT CalculateDiscount(100.0, FALSE, "SAVE10")   // 0.0
END FUNCTION
```

## Return Analysis

A function that promises to return an `INTEGER` must always return an `INTEGER`. What should happen if, on some path through the code, it reaches `END FUNCTION` without a `RETURN`? Some languages return a garbage value. Others return a special "nothing" value, which then causes a crash somewhere far away.

Basic Next refuses to compile such a function. For every function whose result type is not `VOID`, the compiler checks that *every possible path* ends with a `RETURN` of a value (or a `STOP`). If even one path could fall off the end, you get:

```
error[MISSING_RETURN]: Missing return: non-VOID FUNCTION can complete without RETURN expression
```

The compiler is careful here. It never assumes that a loop body will run, not even once. So a `RETURN` inside a loop is not enough on its own:

```basic
FUNCTION FirstMultiple(n AS INTEGER, limit AS INTEGER) AS INTEGER
    FOR candidate AS INTEGER = 1 TO limit
        IF candidate % n = 0 THEN
            RETURN candidate
        END IF
    END FOR
END FUNCTION
```

This function is rejected with `MISSING_RETURN`, and rightly so. What should it return when no multiple is found? If `limit` is 0, the loop never runs at all. The compiler is forcing you to answer a question you had not thought about. The answer goes in a `RETURN` after the loop.

This pattern, returning from inside a loop the moment you find the answer, is also the clean way to escape from nested loops that we promised in [chapter 4](04_control_flow.md). No flags are needed:

```basic
FUNCTION SmallestDivisor(n AS INTEGER) AS INTEGER
    FOR candidate AS INTEGER = 2 TO n - 1
        IF n % candidate = 0 THEN
            RETURN candidate
        END IF
    END FOR
    RETURN n
END FUNCTION

FUNCTION Start() AS VOID
    PRINT SmallestDivisor(91), SmallestDivisor(13)    // 7 13
END FUNCTION
```

The final `RETURN n` states what happens when the search fails: a number with no smaller divisor is its own smallest divisor. (Such a number is, of course, prime.)

The rule works in the other direction too. A `VOID` function promised to return nothing, so `RETURN 1` inside one is a `TYPE_MISMATCH`.

## The Exit Status of `Start`

`Start` is a function like any other, and it may return one of two types:

* `VOID`: the program always exits with status 0, meaning success.
* `INTEGER`: the value it returns, from 0 to 255, becomes the program's exit status.

```basic
FUNCTION Start() AS INTEGER
    CONST EXIT_USAGE = 64
    LET argumentsValid AS BOOLEAN = FALSE
    IF NOT argumentsValid THEN
        PRINT "usage: tool FILE"
        RETURN EXIT_USAGE
    END IF
    RETURN 0
END FUNCTION
```

This program prints the usage line and exits with status 64. (On Unix systems, 64 is the traditional code for "the command was used incorrectly".) Shell scripts and other programs can check this number to find out whether your program succeeded.

Returning a status from `Start` is the normal way to report failure. Save `STOP` ([chapter 4](04_control_flow.md)) for the rare case where you must end the program from deep inside some other function.

## Function Values

So far a function has been something you call. In many languages a function is also a *value*, just like a number or a string. You can store it in a variable, pass it to another function, or return it as a result. Functions used this way are called *first-class functions*. A function that takes another function as a parameter is called a *higher-order function*.

Why would you want that? Because it lets you separate two concerns: *how* to do something with values, and *what* to do to each one. In the example below, `ApplyTwice` knows how to apply some transformation twice. It does not know or care which transformation. The caller decides.

In Basic Next, the type of a function value is written `FUNCTION(parameter-types) AS result-type`. So a function that takes one `INTEGER` and returns an `INTEGER` has the type `FUNCTION(INTEGER) AS INTEGER`:

```basic
FUNCTION Double(value AS INTEGER) AS INTEGER
    RETURN value * 2
END FUNCTION

FUNCTION Square(value AS INTEGER) AS INTEGER
    RETURN value * value
END FUNCTION

FUNCTION ApplyTwice(transform AS FUNCTION(INTEGER) AS INTEGER, value AS INTEGER) AS INTEGER
    RETURN transform(transform(value))
END FUNCTION

FUNCTION Start() AS VOID
    LET transform AS FUNCTION(INTEGER) AS INTEGER = Double
    PRINT transform(21)                 // 42
    PRINT ApplyTwice(Square, 3)         // 81
    PRINT ApplyTwice(Double, 3)         // 12
END FUNCTION
```

Notice that we write `Double`, not `Double()`. With the parentheses, we would be *calling* the function and passing its result. Without them, we are passing the function itself.

There is one important limit. Only functions declared at the top level of a file can be used as values (plus the `STATIC` methods of classes, which we will meet in [chapter 9](09_classes_and_interfaces.md)). Basic Next has no *lambdas* (functions written inline, without a name) and no *closures* (functions that remember local variables from the place where they were created). A function value is always just a reference to a named function, and it carries no hidden state.

> **Design note: why no closures?**
>
> Closures are powerful, and many languages have them. They also bring hidden costs. A closure keeps the local variables it captured alive after their function has returned, so the language needs a rule for how long those variables live and who is allowed to change them. That is invisible state: two calls of the "same" function value can behave differently because of something captured long ago, somewhere else.
>
> Basic Next has a precise, explicit memory model ([chapter 10](10_memory.md)), and closures would cut a hole in it. They would also complicate concurrency: when a task runs in the background ([chapter 15](15_concurrency.md)), its target must be a named function, so it cannot secretly share captured variables with the code that started it. So the language keeps function values simple: a function value is a name, nothing more. When you do need behaviour that carries state, the language gives you a visible way to do it: an object, whose fields are declared and whose lifetime follows the normal rules ([chapter 9](09_classes_and_interfaces.md)).

## Diagnostics Introduced in This Chapter

| Diagnostic | Raised when |
| --- | --- |
| `TYPE_MISMATCH` | An argument has the wrong type or the call has the wrong number of arguments; a parameter is assigned; a `VOID` function returns a value. |
| `MISSING_RETURN` | A non-`VOID` function has a path that reaches `END FUNCTION` without `RETURN`. |
| `NAME_NOT_FOUND` | A call names a function that is not declared. |

## Summary

* A function gives a name to a piece of work. Its first line, the signature, states the type of every parameter and the type of the result (`VOID` for none).
* A function may call itself. A recursive function needs a base case.
* Parameters are constant. A value that changes during the call lives in a local variable.
* Guard clauses handle special cases at the top and keep the main path unindented.
* The compiler checks that every path of a non-`VOID` function returns a value, and it never assumes a loop runs.
* `Start` may return an `INTEGER`, which becomes the program's exit status.
* Top-level functions are values, with types like `FUNCTION(INTEGER) AS INTEGER`. There are no lambdas or closures.

Until now, every value we have used has been a single thing: one number, one boolean, one string. Real data rarely comes alone. The next chapter shows how to group values together into vectors and structures.

## References

- Abelson, H., and Sussman, G. J. (1996). *Structure and Interpretation of Computer Programs* (2nd ed.). MIT Press.

---

[Next: Vectors, Strings and Structs →](06_vectors_strings_and_structs.md)

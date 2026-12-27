# Absence, Alternatives and Errors

[← Previous: Vectors, Strings and Structs](06_vectors_strings_and_structs.md) · [Contents](toc.md)

Some operations cannot promise to give you a value. Reading a line of input may hit the end of the input. Searching a list may find nothing. A sensor may fail to take a reading. Opening a file may fail because the file is not there. Every program must deal with these situations, and how a language lets you deal with them says a lot about it.

Most languages use one of two tricks. The first is to return a value that *pretends* to be ordinary: `null`, `-1`, or an empty string, and hope the caller remembers to check for it. The second is to throw an *exception* that jumps out of the code to some handler far away. Basic Next does neither. Instead, it writes the possibility into the *type*. A variable that may hold "a string, or the end of input" has the type `STRING OR EOF`, and the program is not allowed to use it as a `STRING` until it has checked which one it holds.

This chapter introduces these *alternative types*, the three markers of absence, the `IS` test that tells the possibilities apart, and `Error`, the value an operation returns when it fails.

## Alternative Types

Types can be combined in two basic ways. You already know the first one from the previous chapter. A structure with an `INTEGER` field and a `STRING` field holds an integer *and* a string, both at the same time. Type theorists call this a *product type*.

The second way is *or* instead of *and*. A value of type "integer or nothing" holds either an integer or nothing, never both, and it always knows which. This is called a *sum type* (Pierce, 2002), and also a *tagged union* or a *variant*. Sum types are the natural way to describe a result that can take different shapes.

Basic Next calls its sum types *alternative types*. You write one by joining the possible types, called its *members*, with `OR`:

```basic
FUNCTION Start() AS VOID
    LET answer AS STRING OR EOF = ""
    LET found AS INTEGER OR NULL = NULL
    PRINT answer, found
END FUNCTION
```

A variable of alternative type has no default value. You must always give it a starting value, because the compiler will not guess which member you meant it to start as:

```
error[TYPE_MISMATCH]: Type mismatch: Expected initializer, but found missing initializer in INT32 OR NULL binding.
```

The order of the members does not matter. `INTEGER OR NULL` and `NULL OR INTEGER` are exactly the same type.

## `NULL`, `NA`, and `EOF`

In 1965, the computer scientist Tony Hoare was designing a language called ALGOL W. He added a special value, `null`, that any reference could hold to mean "nothing here". It was easy to implement, and it seemed harmless. Decades later, Hoare called it his "billion-dollar mistake" (Hoare, 2009). The problem is that in most languages *any* reference may be `null`, so *every* use of a reference might fail at run time, and the type system gives you no warning. Null-pointer crashes are still among the most common bugs in software today.

Basic Next keeps the idea of absence, because it is genuinely useful, but makes it visible. A value can be absent *only if its type says so*. An `INTEGER` is always an integer. An `INTEGER OR NULL` may be nothing, and the compiler will make sure you check.

There are three markers of absence, each with its own meaning:

* `NULL` means *no value*: a search that found nothing, an object reference not yet set.
* `NA` means *not available*: a missing observation in a data set, such as a sensor reading that was never taken or an empty cell in a spreadsheet. (The name comes from statistics, and from the R language, where it is widely used.)
* `EOF` means *end of file*: the input has run out.

Each one can only be used where the declared type includes it:

```basic
FUNCTION Start() AS VOID
    LET found AS INTEGER OR NULL = NULL
    LET reading AS FLOAT OR NA = NA
    LET line AS STRING OR EOF = EOF
    LET ok AS BOOLEAN = TRUE

    PRINT found IS NULL, reading IS NA, line IS EOF, ok    // TRUE TRUE TRUE TRUE
    PRINT found, reading, line                              // NULL NA EOF
END FUNCTION
```

> **Design note: why three kinds of nothing?**
>
> Why not a single `NULL` for everything? Because the three situations mean different things, and a program usually handles them differently. When input reaches `EOF`, you stop reading. When a search returns `NULL`, you report "not found". When a data point is `NA`, you usually skip it and carry on, perhaps counting how many were missing. With a single marker, the reader has to work out from context which kind of nothing was meant. With three, the type tells them. Choosing the right marker is a small act of documentation.

The markers are not numbers, so a `CONST` that holds one must state its type.

### Numeric Literals in Alternative Types

When you store a number literal in a variable of alternative type, the literal must become exactly one of the members. The rules are:

1. If the literal's default type (`INT32` for whole numbers, `FLOAT64` for decimals) is a member, it uses that.
2. Otherwise, if exactly one member is of the right kind (integer or floating point), it uses that one.
3. If neither rule picks a single member, it is a `TYPE_MISMATCH`, and you must say which width you want with `AS`.

```basic
FUNCTION Start() AS VOID
    LET a AS FLOAT32 OR FLOAT64 = 1.5
    LET c AS INT64 OR Error = 9
    LET d AS FLOAT32 OR INT32 = 1.5
    PRINT a IS FLOAT64, c IS INT64, d IS FLOAT32    // TRUE TRUE TRUE
END FUNCTION
```

So `LET e AS INT8 OR INT16 = 1` is rejected, because both members are integers and neither is the default. `LET e AS INT8 OR INT16 = 1 AS INT16` is fine. As always, when there is a real choice to make, Basic Next asks you to make it instead of making it for you.

### Comparing Alternatives

Equality checks the active member and the value it holds. A numeric literal in a comparison takes the member it would take if stored in that alternative type.

```basic
FUNCTION Start() AS VOID
    LET position AS INT64 OR NULL = 5
    LET last AS STRING OR EOF = EOF
    LET line AS STRING OR EOF = "EOF"
    PRINT position = 5      // TRUE
    PRINT last = line       // FALSE
    PRINT last = EOF        // TRUE
END FUNCTION
```

The literal `5` takes the `INT64` member. The string `"EOF"` and the marker `EOF` belong to different members, so they compare as unequal.

### A Function Result That May Be Absent

In a function type, an `OR` after `AS` belongs to the result. To make the function itself optional, put its type in parentheses before `OR NULL`.

```basic
FUNCTION Pick(number AS INTEGER) AS INTEGER OR NULL
    IF number = 0 THEN
        RETURN NULL
    END IF
    RETURN number
END FUNCTION

FUNCTION Start() AS VOID
    LET choose AS FUNCTION(INTEGER) AS INTEGER OR NULL = Pick
    LET handler AS (FUNCTION(INTEGER) AS INTEGER) OR NULL = NULL
    PRINT choose(0) IS NULL, handler IS NULL    // TRUE TRUE
END FUNCTION
```

The call to `choose` returns a value that may be absent. The binding `handler` can itself be absent, so check it before calling it.

## Testing and Narrowing with `IS`

A value of alternative type cannot be used where a specific member is needed. You cannot add 1 to an `INTEGER OR NULL`, because it might be `NULL`:

```
error[TYPE_MISMATCH]: Type mismatch: Expected operands accepted by Plus, but found INT32 OR NULL and INT32 in binary operator Plus.
```

So how do you ever get at the integer? You ask. The expression `value IS T` is a `BOOLEAN` test: does the value currently hold a `T`?

The clever part is what the compiler does with the answer. Inside an `IF` whose condition is an `IS` test, the compiler *narrows* the variable. In the branch where the test is `TRUE`, the variable has type `T`. In the `ELSE` branch, it has whatever members are left. This technique is called *flow-sensitive typing*, because the type of the same name depends on where you are in the flow of the program.

```basic
FUNCTION IndexOf(values AS INTEGER[5], target AS INTEGER) AS INTEGER OR NULL
    FOR index AS INTEGER = 0 TO LEN(values) - 1
        IF values[index] = target THEN
            RETURN index
        END IF
    END FOR
    RETURN NULL
END FUNCTION

FUNCTION Start() AS VOID
    LET primes AS INTEGER[5] = [2, 3, 5, 7, 11]
    LET position AS INTEGER OR NULL = IndexOf(primes, 7)
    IF position IS NULL THEN
        PRINT "not found"
    ELSE
        PRINT "found at", position + 1    // found at 4
    END IF
    PRINT IndexOf(primes, 4)              // NULL
END FUNCTION
```

In the `ELSE` branch, `position` cannot be `NULL`, so the compiler knows it is an `INTEGER`, and `position + 1` is accepted.

Compare this with `FindValue` from the previous chapter, which returned `-1` when it found nothing. That works, but only if every caller remembers that `-1` is special. Nothing stops a caller from writing `values[FindValue(v, 4)]` and crashing. `IndexOf` says in its signature that it may find nothing, and the compiler makes every caller deal with that possibility. The honest version is also the safe version.

### Narrowing After a Guard

Narrowing works with guard clauses too ([chapter 5](05_functions.md)). If an `IF` without an `ELSE` always ends with `RETURN` or `STOP`, then the code after it can only be reached when the test was false. The compiler understands this and narrows the variable for the rest of the block:

```basic
FUNCTION ProcessInput(line AS STRING OR EOF) AS VOID
    IF line IS EOF THEN
        PRINT "end of input reached"
        RETURN
    END IF

    // In the lines below, line is narrowed to STRING:
    PRINT "received characters:", LEN(line)
END FUNCTION
```

If the guard did not leave the function, `line` could still be `EOF` below it, and `LEN(line)` would be rejected.

This is the most common pattern in Basic Next code: check for the unusual case first, get rid of it, and then work with the narrowed value in peace.

### Testing for "Not"

Often the interesting case is the one where a value *is* there. `value IS NOT T` is the opposite of `value IS T`, and it narrows as well: where it is true, `T` is no longer one of the members.

```basic
FUNCTION Start() AS VOID
    LET position AS INTEGER OR NULL = 3
    IF position IS NOT NULL THEN
        PRINT position + 1    // 4
    END IF
END FUNCTION
```

### Naming the Tested Value

Narrowing works on a local variable, because the compiler can see everything that happens to it. A field, an element of a vector, or the result of a call is different: between the test and the use, some other code could change it. So testing `node.next` tells the compiler nothing about the *next* time you read `node.next`.

The solution is to give the tested value a name. `value IS T AS name` reads the value once, tests it, and calls it `name` wherever the test is known to be true:

```basic
CLASS Node
    PUBLIC value AS INTEGER
    PUBLIC next AS Node OR NULL = NULL

    PUBLIC FUNCTION CONSTRUCTOR(value AS INTEGER)
        SELF.value = value
    END FUNCTION
END CLASS

FUNCTION Start() AS VOID
    LET first AS Node = NEW Node(1)
    first.next = NEW Node(2)
    IF first.next IS Node AS following THEN
        PRINT "next holds", following.value    // next holds 2
    END IF
END FUNCTION
```

(The `CLASS` in this example is the subject of [chapter 9](09_classes_and_interfaces.md). Here it only provides a field to test.)

Inside the `IF`, `following` is a `Node`, and it cannot be assigned. After `END IF` the name no longer exists.

### What Does Not Narrow

Only an `IS` test narrows. (If you know Swift, this is like `if let` or `guard let` unwrapping an optional.) A starting value does *not* narrow: after `LET score AS INTEGER OR NULL = 5`, the variable is still an `INTEGER OR NULL`, and arithmetic on it is still rejected. You might think the compiler should be able to see that `score` is obviously 5. But the declared type is a promise about what the variable *may* hold, and the compiler respects that promise everywhere, not just on the first line.

Inside a narrowed branch, an assignment uses the narrowed value, but from that point on the narrowing ends, because the variable might now hold any member again. The same is true when the assignment is in a nested block, such as a loop body, whether or not that block actually runs:

```basic
FUNCTION Start() AS VOID
    LET score AS INTEGER OR NULL = 5
    IF score IS INTEGER THEN
        score = score + 1    // reads the narrowed INTEGER, stores into INTEGER OR NULL
        PRINT score          // 6
    END IF
END FUNCTION
```

`IS` also tests special floating-point values: `x IS NAN`, `x IS INF`, and `x IS -INF` ([chapter 2](02_values_types_and_variables.md#numeric-types)).

## Reading Input

Reading from the keyboard, or from another program piped into yours, is the first place most programs meet an alternative type. The input can end at any moment: the user may press Ctrl-D, or the piped file may run out. So reading a line gives you a `STRING OR EOF`, not a `STRING`. The expression `INPUT()` reads one line:

```basic
FUNCTION Start() AS VOID
    LET line AS STRING OR EOF = INPUT()
    IF line IS EOF THEN
        PRINT "End of input stream."
        RETURN
    END IF
    PRINT "got:", line
END FUNCTION
```

Run with `echo hello | bni run program.bn`, it prints `got: hello`. With no input at all, it prints `End of input stream.`

There is also a statement form of `INPUT` that prints a prompt first and stores the answer in an existing variable. That variable must already be declared, with a starting value, because its type is an alternative:

```basic
FUNCTION Start() AS VOID
    LET x AS STRING OR EOF = ""

    INPUT "Enter value for X: ", x
    IF x IS EOF THEN
        RETURN
    END IF
    PRINT "x =", x
END FUNCTION
```

When you must keep asking until the user gives a valid answer, a `REPEAT` loop is a natural fit: you have to ask at least once before you can check. The function below returns `"n"` if the input ends, so its caller always gets a plain `STRING` and never has to think about `EOF`:

```basic
FUNCTION PromptChoice() AS STRING
    LET answer AS STRING OR EOF = ""
    LET valid AS BOOLEAN = FALSE

    REPEAT
        INPUT "Continue? (y/n): ", answer
        IF answer IS EOF THEN
            RETURN "n"
        END IF
        valid = (answer = "y") OR (answer = "n")
        IF NOT valid THEN
            PRINT "Please answer y or n."
        END IF
    UNTIL valid
    END REPEAT

    RETURN answer
END FUNCTION
```

This is a useful technique in general: handle the alternative close to where it appears, and give the rest of the program a simpler type to work with.

## Errors

Now for the hardest case: operations that can *fail*. Over the years, programming languages have tried three main approaches.

**1. Error codes.** The operation returns a special value, such as `-1`, or sets a global variable like C's `errno`. The caller is supposed to check it. The trouble is that "supposed to" is doing a lot of work. Checking is easy to forget, and when you forget, nothing complains. The program just carries on with a bad value.

**2. Exceptions.** A failing operation abandons the normal flow and jumps to a *handler* somewhere further up the chain of calls. Java, Python, and C# work this way. The normal path stays clean, which is nice. But you cannot see, by looking at a line of code, whether it might fail or where control will go if it does. Any call might throw, and the possible failures are invisible.

**3. Errors as values.** The operation returns *either* its result *or* an error, and its type says so. The compiler requires the caller to tell the two apart before using the result. Rust, Swift, and Go (in a looser form) take this approach.

Basic Next uses the third approach and has no exceptions. A function that can fail says so in its return type: `INTEGER OR Error`, `STRING OR Error`. Since `Error` is just another member of an alternative type, everything you have learned about `IS` and narrowing applies. The caller cannot get at the result without first dealing with the possibility of an error. Forgetting to handle a failure becomes a compile-time error, not a mystery crash at 3 a.m.

> **Design note: why no exceptions?**
>
> Exceptions make the common path look clean, and that is their appeal. Their cost is hidden control flow. When you read `total = Parse(a) + Parse(b)`, an exception-based language gives you no hint that either call might jump straight out of your function, skipping everything that follows. To write correct code, you must remember which calls can throw, and that knowledge lives in documentation, not in the code.
>
> Basic Next's principle of *explicit contracts* says that effects should not surprise. A return type of `INTEGER OR Error` is a contract you can see, and the compiler enforces it on both sides. The price is a few extra lines at each call that can fail. In return, every place where a failure is handled, or passed along, is written in the source, and every place where it is *not* handled is caught by the compiler.

`ASC(text)` from [chapter 2](02_values_types_and_variables.md#string) is an operation that can fail: an empty string has no first character, so it has no character code. A function that calls `ASC` has two choices. It can handle the error itself, or it can pass it on to its own caller by returning it:

```basic
FUNCTION DigitValue(text AS STRING) AS INTEGER OR Error
    LET code AS INTEGER OR Error = ASC(text)
    IF code IS Error THEN
        RETURN code
    END IF
    RETURN code - 48
END FUNCTION

FUNCTION Start() AS VOID
    LET seven AS INTEGER OR Error = DigitValue("7")
    LET nothing AS INTEGER OR Error = DigitValue("")
    IF seven IS INTEGER THEN
        PRINT seven * 2                         // 14
    END IF
    IF nothing IS Error THEN
        PRINT nothing.Code, nothing.Message     // 1 ASC requires a non-empty STRING
    END IF
END FUNCTION
```

Follow the types. After the guard, `code` is narrowed to `INTEGER`, so `code - 48` is accepted. (48 is the character code of `"0"`, so subtracting it turns `"7"` into 7.) In the error branch, `RETURN code` hands the very same `Error` to the caller. That is allowed because `DigitValue` declared that it, too, may return an `Error`. Passing an error upward like this is called *propagating* it.

An `Error` carries five read-only fields, so the code that finally handles it knows exactly what went wrong:

| Field | Type | Contents |
| --- | --- | --- |
| `Domain` | `STRING` | The owner of the code table, such as `CORE.String` or `HOST.FileSystem`. |
| `Code` | `INTEGER` | A constant published by the module or capability that owns the operation, such as `FS.NOT_FOUND`. |
| `Operation` | `STRING` | The name of the operation that failed. |
| `Message` | `STRING` | What failed. |
| `Cause` | `STRING` | Why it failed: the rule, the policy, or the operating-system error. |

`Code` is for programs: compare it with a named constant to decide what to do. `Message` and `Cause` are for people: print them or write them to a log. `Domain` tells you whose list of codes `Code` belongs to, which matters because two different modules may both use the code 1 for completely different failures.

### Constructing an Error

The first `DigitValue` accepted any character, so `DigitValue("A")` would happily return 17. A better version should reject anything that is not a digit. To report a failure of its own, a function creates an error with `NEW Error`. This version still passes along the original error when the string is empty:

```basic
FUNCTION DigitValue(text AS STRING) AS INTEGER OR Error
    LET code AS INTEGER OR Error = ASC(text)
    IF code IS Error THEN
        RETURN code
    END IF
    IF code < 48 OR code > 57 THEN
        RETURN NEW Error("Digits", 1, "Digits.DigitValue", "Invalid digit", "Expected 0 through 9")
    END IF
    RETURN code - 48
END FUNCTION

FUNCTION Start() AS VOID
    LET result AS INTEGER OR Error = DigitValue("A")
    IF result IS Error THEN
        PRINT result.Domain, result.Code, result.Message
    END IF
END FUNCTION
```

The program prints `Digits 1 Invalid digit`. With an empty string, the caller would instead receive the error from `ASC`, whose domain is `CORE.String`, and whose code is also 1. This is exactly why `Domain` exists: the *pair* of `Domain` and `Code` tells the two failures apart.

The arguments to `NEW Error` follow the order of the fields in the table above. A few rules:

* The code must be positive, and none of the strings may be empty. Breaking this rule stops the program with `INVALID_ERROR_ARGUMENT`. An error with no message would be worse than useless when you are trying to find out what went wrong.
* An `Error` has no default value. Every variable of type `Error` must start with an error you created or received.
* A class cannot extend `Error`. Every error has the same five fields, so any code that handles errors can handle all of them.

### Errors Versus Stops

Not every problem becomes an `Error` value. Basic Next distinguishes two kinds of failure.

Some failures are a normal part of a program's life: a file is missing, a network is down, a user typed letters where a number was expected. A well-written program expects these and handles them. They are returned as `Error` values.

Other failures mean the program itself is wrong: an index out of bounds, a division by zero, an object used after it was released. No sensible caller could "handle" these; the right response is to fix the code. For these, the program *stops* immediately with a diagnostic, such as `INDEX_OUT_OF_BOUNDS`, that points to the exact line.

One tool from the second group is worth mentioning here. Some classes hand their contents over to someone else, after which the original object must not be used again. Such a class can keep a `BOOLEAN` field, shared by every reference to the object, that says whether the object is still usable. Each of its operations calls `RequireLive` with that field. If the field is `TRUE`, the call continues normally. If it is `FALSE`, the program stops with `USE_AFTER_RELEASE`. Using an object after giving it away is a bug in the program, not a situation to recover from, so it is a stop and not an `Error`. [Chapter 10](10_memory.md) explains object lifetimes in detail.

### Producing Control Characters

`CHAR(code)`, which turns a character code into a one-character string, also returns `STRING OR Error`, because not every number is a valid character code. Its error has `Domain` `CORE.String` and `Code` 2, while the `ASC` error for an empty string has `Code` 1. (Earlier versions used code 1 for both, so older code that checks a failed `CHAR` for code 1 should now check for 2.) This matters more than you might expect. Basic Next string literals have no escape sequences like `\n` or `\t`, so to get a newline or a tab, you use `CHAR` and narrow the result:

```basic
FUNCTION Start() AS VOID
    LET nl AS STRING OR Error = CHAR(10)
    LET tab AS STRING OR Error = CHAR(9)
    IF nl IS Error THEN
        RETURN
    END IF
    IF tab IS Error THEN
        RETURN
    END IF
    PRINT "first" + nl + "second"
    PRINT "a" + tab + "b"
END FUNCTION
```

```
first
second
a	b
```

If all you want is to end a line, just use another `PRINT`, which already writes a newline. When you do need control characters, create them once, in named variables, as above. Calling `CHAR` in the middle of a long expression would mean handling the possible error in the middle of that expression too.

## Diagnostics Introduced in This Chapter

| Diagnostic | Raised when |
| --- | --- |
| `TYPE_MISMATCH` | A binding of alternative type has no initializer; a value of alternative type is used where one member is required; a numeric literal matches no single member of an alternative. |

## Summary

* An **alternative type**, such as `STRING OR EOF` or `INTEGER OR Error`, says that a value may be one of several things. The compiler will not let you use it as any one of them until you have checked.
* There are three markers of absence: `NULL` (no value), `NA` (missing data), and `EOF` (end of input). A value can be absent only if its type says so.
* `value IS T` tests which member a value holds, and **narrows** the variable inside the branch where the test is true, or after a guard that leaves. Only `IS` narrows. `IS NOT` is the opposite test, and `value IS T AS name` names the tested value of a field, an element, or a call.
* `INPUT` returns `STRING OR EOF`, because input can always run out.
* Basic Next has no exceptions. An operation that can fail returns `T OR Error`. The caller either handles the error or propagates it by returning it.
* An `Error` has five fields: `Domain`, `Code`, `Operation`, `Message`, and `Cause`. Create your own with `NEW Error`.
* Expected failures are `Error` values. Bugs in the program, such as a bad index, stop the program instead.

So far, every program has lived in a single file. The next chapter shows how to split a program into several files, called *modules*, and how to use code that other people have written.

## References

- Hoare, C. A. R. (2009). *Null References: The Billion Dollar Mistake*. Talk at QCon London 2009; recording published by InfoQ. https://www.infoq.com/presentations/Null-References-The-Billion-Dollar-Mistake-Tony-Hoare/
- Pierce, B. C. (2002). *Types and Programming Languages*. MIT Press.

---

[Next: Modules →](08_modules.md)

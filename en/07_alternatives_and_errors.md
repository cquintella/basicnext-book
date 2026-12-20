# Absence, Alternatives and Errors

[← Previous: Vectors, Strings and Structs](06_vectors_strings_and_structs.md) · [Contents](toc.md)

Some operations cannot promise a value. Reading a line may find the end of the input, a search may find nothing, a measurement may be missing, and a call may fail. Many languages represent these cases with a value that pretends to be ordinary — `null`, `-1`, an empty string — or with an exception that jumps out of the code. Basic Next writes them into the type instead. A binding that may hold "a string or the end of input" has the type `STRING OR EOF`, and the program cannot use it as a `STRING` until it has checked which one it holds.

This chapter introduces these *alternative types*, the three markers of absence, the `IS` test that tells the members apart, and `Error`, the value a failing operation returns.

## Alternative Types

Type theory distinguishes two ways of combining types. A *product* type holds one value of each of its component types at once: a structure with an `INTEGER` field and a `STRING` field holds both an integer and a string. A *sum* type holds one value of exactly one of its component types, together with the knowledge of which: a value of type "integer or nothing" is either an integer or nothing, never both (Pierce, 2002). Sum types are also called *tagged unions* or *variants*, and they are the natural way to describe a result that can take different forms.

Basic Next calls its sum types *alternative types*. An alternative type lists its possible members joined with `OR`:

```basic
FUNCTION Start() AS VOID
    LET answer AS STRING OR EOF = ""
    LET found AS INTEGER OR NULL = NULL
    PRINT answer, found
END FUNCTION
```

A binding of alternative type has no default value: it must always be initialized in the source, because the compiler will not choose on the programmer's behalf which member the binding starts as.

```
error[TYPE_MISMATCH]: Type mismatch: Expected initializer, but found missing initializer in INT32 OR NULL binding.
```

The order of the members does not matter: `INTEGER OR NULL` and `NULL OR INTEGER` are the same type.

## `NULL`, `NA`, and `EOF`

In many languages any reference may hold a special value, usually called `null`, that refers to nothing, and every use of a reference may therefore fail at run time. Hoare, who introduced the null reference in 1965, later called it his "billion-dollar mistake", for the defects it has caused since (Hoare, 2009). Basic Next keeps the notion of absence but makes it visible: a value can be absent only if its type says so, through an alternative that includes a marker of absence.

`NULL`, `NA`, and `EOF` are literals for the three kinds of absence: no value, a missing data point, and the end of an input stream. Each is valid only where the declared type includes it as an alternative:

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

Each marker has its own meaning, and choosing the right one documents the program:

* `NULL` is the absence of a value: a search that found nothing, an object reference not yet set.
* `NA` is a missing observation in data: a sensor reading that was not taken, an empty cell in a table.
* `EOF` is the end of an input stream.

They are not numbers, and a `CONST` that holds one must state its type.

### Numeric Literals in Alternative Types

When a numeric literal is stored in a binding whose type is an alternative, it takes exactly one member: its default type (`INT32` or `FLOAT64`) when that is a member, otherwise the only member of its kind (integer or floating point). If neither rule picks one member, the store is a `TYPE_MISMATCH`, and the width must be written with `AS`:

```basic
FUNCTION Start() AS VOID
    LET a AS FLOAT32 OR FLOAT64 = 1.5
    LET c AS INT64 OR Error = 9
    LET d AS FLOAT32 OR INT32 = 1.5
    PRINT a IS FLOAT64, c IS INT64, d IS FLOAT32    // TRUE TRUE TRUE
END FUNCTION
```

`LET e AS INT8 OR INT16 = 1` is rejected; `LET e AS INT8 OR INT16 = 1 AS INT16` is not.

## Testing and Narrowing with `IS`

A value of alternative type cannot be used where one specific member is required. Arithmetic on an `INTEGER OR NULL` is rejected, because the value might be `NULL`:

```
error[TYPE_MISMATCH]: Type mismatch: Expected operands accepted by Plus, but found INT32 OR NULL and INT32 in binary operator Plus.
```

The remedy is to test which member the value holds and to let the compiler take the result into account. When the type of a binding is refined by a test in this way, the binding is said to be *narrowed*, and the technique is known as *flow-sensitive typing*, because the type of the same name depends on where in the control flow it is used.

`value IS T` is a `BOOLEAN` test of which member the value currently holds. Inside an `IF` whose condition is an `IS` test, the compiler *narrows* the binding: in the branch where the test is `TRUE`, the value has type `T`, and in the `ELSE` branch it has the remaining members.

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

In the `ELSE` branch, `position` cannot be `NULL`, so it is an `INTEGER` and `position + 1` is accepted. `IndexOf` states in its signature that it may find nothing, which is more honest than returning `-1` and hoping every caller remembers to check.

### Narrowing After a Guard

A guard clause ([chapter 5](05_functions.md)) narrows the rest of the block. When every branch of an `IF` without `ELSE` ends with `RETURN` or `STOP`, the code after it can only be reached by the other members:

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

If the guard does not end the function, the type remains an alternative, and `LEN(line)` is rejected.

### What Does Not Narrow

Only an `IS` test narrows, as an `if let` or `guard let` unwraps an optional in Swift. Neither the initial value of a `LET` nor an assignment narrows: after `LET score AS INTEGER OR NULL = 5`, the variable is still an `INTEGER OR NULL`, and arithmetic on it is rejected with the `TYPE_MISMATCH` shown above.

Inside the narrowed branch, an assignment reads the narrowed value and then ends the narrowing from that point. The same holds when the assignment happens in a nested block, such as a loop body, whether or not that block runs:

```basic
FUNCTION Start() AS VOID
    LET score AS INTEGER OR NULL = 5
    IF score IS INTEGER THEN
        score = score + 1    // reads the narrowed INTEGER, stores into INTEGER OR NULL
        PRINT score          // 6
    END IF
END FUNCTION
```

`IS` also tests floating-point values: `x IS NAN`, `x IS INF`, and `x IS -INF` ([chapter 2](02_values_types_and_variables.md#numeric-types)).

## Reading Input

Standard input can end at any time, so reading a line returns `STRING OR EOF` rather than a `STRING`. The expression form `INPUT()` reads one line:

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

Run with `echo hello | bni run program.bn`, it prints `got: hello`; with no input at all, it prints `End of input stream.`

The statement form writes a prompt and stores the result in an existing binding, which must already be declared and initialized, because its type is an alternative:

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

A `REPEAT` loop fits input that must be asked again until it is valid. The function below returns `"n"` when input ends, so its caller always receives a `STRING`:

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

## Errors

Languages handle operations that can fail in three main ways. The oldest is the *error code*: the operation returns a special value, such as `-1`, or sets a global indicator, and the caller is expected to check it — an expectation that is easy to forget, and nothing reports the omission. The second is the *exception*: a failing operation abandons the normal flow and transfers control to a handler further up the chain of calls, which keeps the normal path uncluttered but makes the possible failures of a call invisible at the place where it is written. The third represents the failure as a *value of a sum type*: the operation returns either its result or an error, the type says so, and the compiler requires the caller to distinguish the two before using the result.

Basic Next takes the third approach and has no exceptions. An operation that can fail returns its result or an `Error`, and says so in its type: `INTEGER OR Error`, `STRING OR Error`. The caller cannot reach the result without first handling the error, so an unhandled failure is a compile-time error rather than a crash at run time.

`ASC(text)` from [chapter 2](02_values_types_and_variables.md#string) is such an operation: it fails on an empty string, which has no first character. A function that calls it can handle the error or pass it on to its own caller by returning it:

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

After the guard, `code` is an `INTEGER`, so `code - 48` is accepted. In the error branch, `RETURN code` hands the same `Error` to the caller; the return type `INTEGER OR Error` says that it may.

An `Error` carries five read-only fields.

| Field | Type | Contents |
| --- | --- | --- |
| `Domain` | `STRING` | The owner of the code table, such as `CORE.String` or `HOST.FileSystem`. |
| `Code` | `INTEGER` | A constant published by the module or capability that owns the operation, such as `FS.NOT_FOUND`. |
| `Operation` | `STRING` | The name of the operation that failed. |
| `Message` | `STRING` | What failed. |
| `Cause` | `STRING` | Why it failed: the rule, the policy, or the operating-system error. |

### Constructing an Error

The first version of `DigitValue` accepts any first character. A function can report a failure of its own with `NEW Error`. This version checks whether the first character is an ASCII digit. It still forwards the original error if the string is empty.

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

The program prints `Digits 1 Invalid digit`. With an empty string the caller receives an error from `CORE.String`, also with code 1. The pair of `Domain` and `Code` distinguishes these failures. Within a module, compare the code with the constants the module publishes.

The arguments follow the field order in the table. A nonpositive code or an empty text argument stops execution with `INVALID_ERROR_ARGUMENT`. An `Error` has no default value. Initialize each binding with an error you construct or receive. A class cannot extend `Error`.

A class that transfers a value can store whether the value is still usable in a field shared by its aliases. An operation checks that field with `RequireLive`. A false value stops execution with `USE_AFTER_RELEASE`. A true value lets the call continue.

### Producing Control Characters

`CHAR(code)` returns `STRING OR Error`, which matters in practice: there is no `\n` or `\t` escape in a string literal, so a newline or a tab is produced with `CHAR` and narrowed before use:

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

When the goal is simply to end a line, use a second `PRINT`, which already writes the newline. Keep the control characters in named bindings created once, as above, rather than calling `CHAR` in the middle of an expression.

## Diagnostics Introduced in This Chapter

| Diagnostic | Raised when |
| --- | --- |
| `TYPE_MISMATCH` | A binding of alternative type has no initializer; a value of alternative type is used where one member is required; a numeric literal matches no single member of an alternative. |

## Summary

Basic Next writes the possibility of absence and failure into types. An alternative type such as `STRING OR EOF` or `INTEGER OR Error` states that a value may be one of several things, and the compiler refuses to use it as any one of them until the program has checked which. The three markers of absence — `NULL` for no value, `NA` for a missing observation, `EOF` for the end of input — keep distinct meanings distinct. The `IS` test both answers the question and *narrows* the binding: inside the branch where it holds, or after a guard that leaves, the binding has the narrower type. Only an `IS` test narrows; neither an initializer nor an assignment does. Input is the first place a program meets these types, since `INPUT` returns `STRING OR EOF`. Errors follow the same pattern: an operation that can fail returns `T OR Error`, and the caller either handles the `Error` or returns it to its own caller, so that no failure passes unnoticed.

The next chapter takes up a practical matter that the chapters so far have postponed: dividing a program into several files and using code written by others.

## References

- Hoare, C. A. R. (2009). *Null References: The Billion Dollar Mistake*. Talk at QCon London 2009; recording published by InfoQ. https://www.infoq.com/presentations/Null-References-The-Billion-Dollar-Mistake-Tony-Hoare/
- Pierce, B. C. (2002). *Types and Programming Languages*. MIT Press.

---

[Next: Modules →](08_modules.md)

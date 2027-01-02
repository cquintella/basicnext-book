# Values, Types and Variables

[← Previous: Getting Started](01_getting_started.md) · [Contents](toc.md)

Before a program can decide anything or repeat anything, it needs somewhere to keep values, and words to describe them. This chapter builds that foundation. We will see:

- how to explain intent in a comment;
- how to declare variables and constants;
- what the primitive types guarantee;
- how values are written as literals;
- how to write them to the console.

Every example is a complete program whose code sits inside `FUNCTION Start`, the entry point from [chapter 1](01_getting_started.md).

One idea runs through the whole chapter. Basic Next requires you to write down the type of every binding, and it never changes a value's type unless you tell it to. That single decision shapes most of what follows, including the error messages. So for each new construct we will state the rule and show what the compiler says when you break it.

## Values, Types, and Bindings

Three ideas underlie every program, in any language. The rest of the chapter uses them constantly, so let us define them carefully.

A *value* is a piece of data the program computes with: the number `42`, the text `"Alice"`, the truth value `TRUE`. A value exists independently of any name. `42` is the same value wherever it appears.

A *type* is a set of values together with the operations that make sense on them (Cardelli and Wegner, 1985). The type `INTEGER` is a range of whole numbers, with addition, comparison, and the other integer operations. The type `STRING` is the set of texts, with concatenation, indexing, and length. So the type of a value decides what you may do with it: you can add two integers, but you cannot divide a text.

Basic Next checks types before the program runs, from the program text alone. We say it is *statically typed*. It also requires you to write the type of every declaration.

A *binding* connects a name to a value, so the program can refer to the value by its name. If the value can be replaced while the program runs, the binding is a *variable*. If it cannot, it is a *constant*. Basic Next marks the difference with two keywords, `LET` and `CONST`. And because every binding has a declared type, the name carries its type with it: wherever `counter` appears, both the reader and the compiler know what kind of value it holds.

## Comments

A comment is text for the human reader; the compiler ignores it. Basic Next has two forms: `//` runs to the end of the line, and `/* ... */` spans as many lines as needed.

```basic
// Reads the next reading from the sensor buffer.

/*
   The calibration constant below comes from the vendor datasheet,
   revision C. It changes with the firmware, not with the hardware.
*/
```

Here is the key idea about comments. Code already says *what* a program does, so a comment that repeats it only adds a line that can fall out of date without anyone noticing. What code cannot say is *why* a decision was made: which constraint forced a value, which alternative was rejected and for what reason, which input the function is known not to handle. That is what belongs in a comment.

In practice:

- Explain the reasons, not the mechanics.
- Describe the contract of anything a module exports.
- Update a comment in the same edit that changes the code it describes.
- Mark unfinished work with a searchable token such as `TODO`, `FIXME`, or `NOTE`.

And if a comment only explains a line that would be clear with a better name, replace the comment with the better name.

## Variables

You can picture a variable as a labelled box in which a value is kept. A variable has three moments in its life, and the language treats each one explicitly:

1. Its *declaration* introduces the name and fixes its type.
2. Its *initialization* gives it a first value.
3. Each *assignment* replaces the value with a new one of the same type.

The name and the type stay the same throughout; only the value changes.

You declare a variable with `LET`, followed by its name, `AS`, its type, and optionally an initial value. The type is fixed for the variable's whole lifetime. A binding declared `INTEGER` never holds a `FLOAT`.

```basic
LET counter AS INTEGER = 10
LET name AS STRING = "Alice"
```

`AS INTEGER` and `AS STRING` are type annotations: they fix what the binding may hold, and assigning a value of another type is a compile-time error. When a change of type is genuinely intended, the program states it with an explicit conversion, `AS`, covered later in this chapter.

Several names of the same type may be declared in one statement, each with its own initializer:

```basic
LET first, second AS STRING = "auto", "bus"
```

For the scalar types you may leave out the initializer. The binding then takes the documented default for its type: `0` or `0.0` for numbers, `FALSE` for `BOOLEAN`, and the empty string for `STRING`. A few kinds of type introduced later have no default and always need an initializer; we will point each one out when it appears.

Why a default at all, instead of leaving the box empty? In C, a local variable without an initializer holds whatever bits happened to be in memory, and reading it is undefined behaviour. That has caused countless bugs. In Basic Next, every variable always holds a valid value of its type.

```basic
LET score AS INTEGER     // 0
LET active AS BOOLEAN    // FALSE
LET label AS STRING      // ""
```

Omitting the type is not allowed for an ordinary binding. There is no inference for `LET`:

```basic
LET message = "Hello"
```

```
error[E0101]: Syntax error: a binding declaration requires AS TYPE.
```

> **Design note: why no type inference for `LET`?**
> Many modern languages let you write `let message = "Hello"` and work out the type for you. It saves a few keystrokes when writing. But code is read far more often than it is written, and with inference the reader must evaluate the initializer, or trace a chain of function calls, to know what the binding holds. Writing the type also turns the declaration into a checkpoint: if your assumption is wrong, the error appears here, at the declaration, and not three lines later at the first arithmetic that depends on it. This is the principle of *readability first*.

The one exception is a destructuring `LET`, which splits a vector or a `STRUCT` into several bindings; it is introduced with those types in [chapter 6](06_vectors_strings_and_structs.md).

Names deserve some thought, because nothing else in the program can recover meaning that a name fails to carry. Prefer a name that says what the value *is* in the problem you are solving, such as `remainingAttempts`, `unitPrice`, or `isEligible`, over one that describes its representation or its position in a loop. If a name needs a comment to explain it, you have not finished choosing it.

### Identifier Naming and Reserved Words

Variable and constant names are *identifiers*. An identifier begins with an ASCII letter or an underscore (`_`), followed by any mix of ASCII letters, digits, and underscores. Identifiers are case-sensitive: `totalScore` and `TotalScore` are two different bindings.

A name cannot be a word that the language already uses. That covers the reserved words, in uppercase and in lowercase, and the functions and types that Basic Next declares itself, such as `STR`, `Error` and `Date`. Each of these declarations is refused:

```basic
LET for AS INTEGER = 0       // refused: FOR is a reserved word
LET string AS STRING = "ok"  // refused: STRING is a reserved word
LET Date AS INTEGER = 1      // refused: Date is a name of the language
```

```text
error[DUPLICATE_NAME]: Duplicate declaration: Declaration 'for' duplicates an existing name.
```

The rule holds wherever a program gives a name: variables, constants, parameters, functions, classes and their members. It exists for the reader. A variable called `for` would make you look twice at every use, and a function called `STR` would leave you wondering which `STR` a call means. A spelling that mixes the two cases is free, unless the language declares it, and the standard library uses several of them, such as `New`, `Release` and `String`.

## Constants

Many values in a program are not meant to change: a limit, a conversion factor, the name of the application. Declaring such a value as a constant writes that fact into the program, and lets the compiler enforce it. A constant is initialized once and never assigned again, so a reader who sees its declaration knows its value everywhere it is used.

`CONST` declares a binding that cannot be reassigned. It always requires an initializer, and an attempt to assign to it is rejected:

```basic
CONST MAX_USERS AS INTEGER = 100
```

```
error[TYPE_MISMATCH]: Expected mutable binding, but found CONST 'MAX_USERS' in assignment target.
```

Unlike `LET`, a `CONST` may leave out the type when the initializer is a plain scalar literal. The type is then inferred. (This is safe because the reader can see the literal right there; there is nothing to trace.) a whole number gives `INTEGER` (that is, `INT32`), a decimal number gives `FLOAT` (`FLOAT64`), `TRUE` and `FALSE` give `BOOLEAN`, and quoted text gives `STRING`.

```basic
CONST LIMIT = 100          // INT32
CONST RATIO = 3.14159      // FLOAT64
CONST ACTIVE = TRUE        // BOOLEAN
CONST APP_NAME = "MyApp"   // STRING
```

A minus sign written directly before a single number is part of that literal, so negative constants are inferred the same way. The value is what counts: `-0xFF` is `-255`.

```basic
CONST SENTINEL = -1        // INT32
CONST OFFSET = -2.5        // FLOAT64
CONST MASK = -0xFF         // INT32, value -255
```

Inference applies to literals only. A specific width or signedness, a constant expression (such as `64 * 1024`, `1 SHL 16`, or `-1 + 2`), a vector, or a special value such as `NULL` or `EOF` requires the type to be written:

```basic
CONST BUFFER_SIZE AS UINT32 = 64 * 1024
CONST AREA AS INTEGER = 4 * 5
```

A constant must fit its type. `CONST WIDE = 0x80000000` is rejected because the inferred `INT32` cannot hold it, and `CONST FLAGS AS UINT32 = -1` is rejected because an unsigned type has no negative values.

Constants are the cure for unexplained numbers in code, sometimes called *magic numbers*. A `100` appearing in three conditions is three independent facts that happen to agree. `MAX_USERS` is one fact referenced three times, and changing it is one edit instead of a search. Declare the constant where its meaning belongs: inside the function when only that function cares, or at module level with `EXPORT` when it is part of the module's contract ([chapter 8](08_modules.md)). And name it for what it limits, not for its value: `MAX_USERS`, never `ONE_HUNDRED`.

## Inspecting a Type

`TYPEOF(expression)` returns the name of an expression's static type as a `STRING`. Aliases report their underlying representation, so it is a handy way to confirm what an inferred constant really is:

```basic
FUNCTION Start() AS VOID
    CONST count = 10
    CONST rate = 10.2
    LET flag AS BOOLEAN = TRUE
    LET message AS STRING = "Basic Next"

    PRINT TYPEOF(count)     // INT32
    PRINT TYPEOF(rate)      // FLOAT64
    PRINT TYPEOF(flag)      // BOOLEAN
    PRINT TYPEOF(message)   // STRING
END FUNCTION
```

`TYPEOF` reports the type known at compile time. It is a tool for you, the programmer, to check your understanding. It is not a way to make decisions based on types while the program runs.

## Primitive Types

The *primitive* types are the ones the language provides directly, not built from other types: numbers, truth values, text, and time. The composite types of later chapters (vectors, structures, classes) are all assembled from them.

### Numeric Types

A computer stores a number in a fixed number of bits, and that choice decides which numbers can be stored at all. There are two families:

- An *integer* type of `n` bits holds whole numbers in a fixed range: from −2<sup>n−1</sup> to 2<sup>n−1</sup> − 1 when it is *signed*, and from 0 to 2<sup>n</sup> − 1 when it is *unsigned*. An 8-bit signed integer, for example, holds −128 to 127.
- A *floating-point* type holds an approximation of a real number, in the format of the IEEE 754 standard (IEEE, 2019). Most decimal fractions, `0.1` among them, have no exact binary representation and are rounded to the nearest one that does (Goldberg, 1991). It is the same reason 1/3 cannot be written exactly in decimal.

So integer arithmetic is exact within its range, and floating-point arithmetic is approximate everywhere.

The two general-purpose numeric types are `INTEGER`, a signed 32-bit integer identical to `INT32`, and `FLOAT`, an IEEE 754 double-precision number identical to `FLOAT64`. Use them unless a specific width is required by the problem.

When it is (a binary file format, a hardware register, a protocol field), the fixed-width types state the layout exactly. The signed types are `INT8`, `INT16`, `INT32`, and `INT64`; the unsigned types are `BYTE` (unsigned 8-bit), `UINT16`, `UINT32`, and `UINT64`; the floating-point types are `FLOAT32` and `FLOAT64`. `TIMESTAMP` is an alias for `INT64` with a documented meaning, described below.

Integer arithmetic in Basic Next does not wrap. An operation whose result falls outside the range of its type raises `NUMERIC_OVERFLOW` at runtime, naming the value and the target type:

```basic
LET n AS INT8 = 127
n = n + 1
```

```
error[NUMERIC_OVERFLOW]: Numeric overflow: Numeric overflow while converting 128 to INT8.
```

> **Design note: why not wrap around?**
> In C, Java, and most languages that follow the hardware, `127 + 1` in an 8-bit integer silently becomes `-128`. Wraparound is fast, but a program that wraps keeps running with a value that is arithmetically wrong, and the damage shows up somewhere else entirely. In 1996 the first Ariane 5 rocket was destroyed 37 seconds after launch because a 64-bit floating-point value was converted to a 16-bit integer that could not hold it. Basic Next makes the opposite trade: it stops at the operation that overflowed, so the failure appears where the cause is.

Floating-point values follow IEEE 754, including the special values `NAN`, `INF`, and `-INF`. `NAN` is not equal to itself, so testing for it uses `IS NAN` rather than `=`.

Integer literals can be written in decimal, hexadecimal (`0x` or `0X`), or binary (`0b` or `0B`); floating-point literals also accept decimal scientific notation (`1.5e-6`, `2E+3`). Single `_` separators may appear between digits in any numeric literal (`1_000_000`, `0xFF_FF`, `0b1010_0101`, `3.14_15`).

### `BOOLEAN`

`BOOLEAN` has exactly two values, `TRUE` and `FALSE`, and no other type can stand in for it. In C, `0` means false and any other number means true; in Basic Next, a number is a number and a condition is a `BOOLEAN`. `PRINT` renders them as `TRUE` and `FALSE`. The consequences for conditions are the subject of [chapter 4](04_control_flow.md).

### `STRING`

A `STRING` is a piece of text: an immutable sequence of Unicode scalar values (roughly, characters), written between double quotes. A literal cannot span a line break; use the escape sequences `\"`, `\\`, `\n`, `\t`, and `\r` for quotes, backslashes, newlines, tabs, and carriage returns.

`LEN(s)` gives the number of scalar values, and `s[i]` gives the scalar at a zero-based index as a `STRING` of length one. An index outside `0` through `LEN(s) - 1` raises `INDEX_OUT_OF_BOUNDS`.

```basic
FUNCTION Start() AS VOID
    LET word AS STRING = "café"
    PRINT LEN(word)                  // 4
    PRINT word[0]                    // c
    PRINT word[LEN(word) - 1]        // é
    PRINT SIZEOF(word)               // 5
END FUNCTION
```

The last two lines show a difference that matters whenever text leaves the program. `LEN` counts characters, in the sense a reader means. `SIZEOF` gives the size in bytes of the UTF-8 encoding, which is larger whenever the text contains a character outside ASCII: `é` takes two bytes. Use `LEN` for indexing and for anything shown to a person, and `SIZEOF` for buffers and storage.

Strings are immutable: `s[i]` is not an assignment target, there is no slice syntax, and there is no `CHAR` type. (Chapter 6 explains why immutable strings make programs easier to reason about.) Two global functions convert between a character and its code point: `ASC(text)` returns the scalar value of the first character as `INTEGER OR Error`, and `CHAR(code)` returns a one-character `STRING OR Error`. The `OR Error` in those types means the call can fail and hand back an error instead of a value; [chapter 7](07_alternatives_and_errors.md) shows how a program handles that. Both return `Error` rather than stopping: `ASC` for an empty string, and `CHAR` for a code that is not a valid scalar value. Neither requires an import.

### Temporal Types

Four types describe time:

- `TIMESTAMP` is an `INT64` count of milliseconds since the Unix epoch (midnight, 1 January 1970, UTC). It names an exact instant.
- `DATE` is a calendar date, `TIME` a clock time, and `TIMEZONE` a zone identifier. They are separate value types.

Why separate types instead of one "date-time"? Because they answer different questions. "When did the server receive this request?" is an instant. "What is my birthday?" is a date, the same in every time zone. Mixing them is a rich source of off-by-one-day bugs. The defaults are what an uninitialized binding takes:

```basic
FUNCTION Start() AS VOID
    LET stamp AS TIMESTAMP     // 0
    LET day AS DATE            // 1970-01-01
    LET clock AS TIME          // 00:00:00.000
    LET zone AS TIMEZONE       // UTC

    PRINT stamp, day, clock, zone
END FUNCTION
```

These types have no literal form. [Chapter 11](11_standard_library.md) shows how to build a value from its text form and convert between the types, and [chapter 12](12_host.md) how to read the current time through `HOST.Clock`.

## Literals

A *literal* is a value written directly in the source: `42`, `0.5`, `"Alice"`, `TRUE`. Basic Next has a deliberately small set of literal forms, and each one is spelled exactly one way. This section lists them all, says what type each one takes, and shows the errors for the spellings that other languages accept and Basic Next does not.

One rule governs every numeric literal: it states a *value*, not a type. A literal has a default type (`INTEGER` for a whole number, `FLOAT` for a number with a decimal point), but when you write it where a type is already declared, it takes that type, provided the value fits. How `CONST` uses the default type to infer a constant's type is covered in [Constants](#constants); this section is about the literals themselves.

### Integer Literals

An integer literal is written in decimal, in hexadecimal with the prefix `0x`, or in binary with the prefix `0b`. Hexadecimal digits may be upper- or lowercase; the prefixes are lowercase only.

```basic
FUNCTION Start() AS VOID
    LET decimal AS INTEGER = 255
    LET hex AS INTEGER = 0xFF
    LET binary AS INTEGER = 0b11111111
    LET padded AS INTEGER = 007
    LET big AS INT64 = 3000000000
    LET small AS BYTE = 200

    PRINT decimal, hex, binary, padded    // 255 255 255 7
    PRINT big, small                      // 3000000000 200
    PRINT TYPEOF(255), TYPEOF(0xFF)       // INT32 INT32
END FUNCTION
```

Leading zeros in a decimal literal are allowed and mean nothing: `007` is seven. In C and JavaScript, `010` is eight, because a leading zero means octal, and that surprise has bitten many programmers. Basic Next has no octal form, no digit separator, and no type suffix. `0o17`, `1_000`, `0XFF`, and `0b102` are all rejected by the lexer, which reports the whole malformed token:

```
error[E0001]: Lexical error: Found 'malformed numeric literal '1_000'', but expected a valid Basic Next token.
```

A literal has no sign of its own. In an expression, `-5` is the unary minus applied to `5`. In a declaration's initializer, a minus sign written directly before one number is part of the literal, which is what lets the most negative value of each type be written: `LET n AS INTEGER = -2147483648` and `LET m AS INT64 = -9223372036854775808` are both accepted, although `2147483648` on its own does not fit an `INT32`.

The value must fit the type it is stored in. This is checked at compile time, and the diagnostic names the declared type:

```basic
LET b AS BYTE = 256        // TYPE_MISMATCH: BYTE holds 0 through 255
LET u AS UINT32 = -1       // TYPE_MISMATCH: no negative unsigned values
LET n AS INT8 = -129       // TYPE_MISMATCH: INT8 holds -128 through 127
```

```
error[TYPE_MISMATCH]: Type mismatch: Expected BYTE, but found INT32 in binding initializer.
```

The message reports `INT32` because that is the literal's default type; what it means is that the value does not fit `BYTE`. When a whole number is too large for `INTEGER`, declare the binding with a wider type (`INT64`, `UINT32`, `UINT64`) and the literal takes that type. Hexadecimal is no exception: `0xFFFFFFFF` fits a `UINT32` and is accepted there, but it is not a negative `INT32` bit pattern, as it would be in C.

### Floating-Point Literals

A floating-point literal is one or more digits, a decimal point, and one or more digits. Both sides of the point are required, and there is no exponent:

```basic
FUNCTION Start() AS VOID
    LET ratio AS FLOAT = 0.25
    LET single AS FLOAT32 = 1.5
    LET whole AS FLOAT = 2

    PRINT ratio, single, whole            // 0.25 1.5 2.0
    PRINT TYPEOF(0.25)                    // FLOAT64
    PRINT 1.0 / 0.0, -INF, NAN            // INF -INF NAN
    PRINT NAN IS NAN, INF > 1.0           // TRUE TRUE
END FUNCTION
```

`.5`, `1.`, and `1e10` are lexical errors. Requiring digits on both sides of the point makes a number impossible to misread: `.5` is easy to overlook in small print, and `1.` can look like the end of a sentence. A very large or very small number is written out in full, or computed from a constant in the `BNMath` module ([chapter 11](11_standard_library.md)):

```
error[E0001]: Lexical error: Found 'malformed numeric literal '1e10'', but expected a valid Basic Next token.
error[E0001]: Lexical error: Found 'a number cannot start with '.'', but expected valid BN character sequence.
```

A floating-point literal is `FLOAT` by default and becomes `FLOAT32` when stored in a `FLOAT32` binding, rounded to the nearest single-precision value. A whole-number literal stored in a floating-point binding is converted only if the floating-point type holds it exactly, as described in [chapter 3](03_operators_and_conversions.md#explicit-conversion). A floating-point literal is never accepted where an integer type is declared:

```
error[TYPE_MISMATCH]: Type mismatch: Expected INT32, but found FLOAT64 in binding initializer.
```

Floating-point literals are binary approximations of the decimal text, so `0.1 + 0.2` prints `0.30000000000000004`. That is IEEE 754 arithmetic, the same in every language, not a fault of the literal. Compare floating-point results with a tolerance, not with `=`.

### `NAN` and `INF`

`NAN` and `INF` are literals of type `FLOAT`, written in uppercase, and are never identifiers. There is no `-INF` token: `-INF` is the unary minus applied to `INF`, which is why it may be written anywhere an expression is allowed. As noted under [Numeric Types](#numeric-types), `NAN = NAN` is `FALSE`; test with `IS NAN`.

### `TRUE` and `FALSE`

The two `BOOLEAN` values are the literals `TRUE` and `FALSE`. No number or string stands in for them, and the lowercase `true` is not a literal but an undefined name (`NAME_NOT_FOUND`).

### String Literals

A string literal is text between double quotes. Single quotes do not delimit a string, and a literal must close on the line it opens: there is no multi-line string.

Inside a literal there are exactly two escape sequences: `\"` for a double quote and `\\` for a backslash. There is no `\n` or `\t`. Each `PRINT` already ends its line, and invisible characters hidden inside a literal are a classic source of confusion: a tab and four spaces look the same on screen.

```basic
FUNCTION Start() AS VOID
    LET quoted AS STRING = "She said \"hi\""
    LET path AS STRING = "C:\\temp"
    LET empty AS STRING = ""

    PRINT quoted              // She said "hi"
    PRINT path                // C:\temp
    PRINT LEN(empty)          // 0
    PRINT "naïve café ✓", LEN("✓")
END FUNCTION
```

```
She said "hi"
C:\temp
0
naïve café ✓ 1
```

Any other backslash sequence is an error, and so is a control character typed directly into the literal, such as a tab:

```
error[E0001]: Lexical error: Found 'unsupported string escape; use \" or \\', but expected valid BN character sequence.
error[E0001]: Lexical error: Found 'string literals cannot contain control characters', but expected a valid Basic Next token.
error[E0001]: Lexical error: Found 'string literals cannot contain a line break', but expected a valid Basic Next token.
```

The last message is also what an unterminated string produces, since the literal runs into the end of the line.

Source files are UTF-8, and a literal may contain any Unicode character that is not a control character. `"✓"` is one character long; `LEN` and `SIZEOF` measure it as described under [`STRING`](#string).

## Writing Output: `PRINT`

`PRINT` writes its arguments to standard output, followed by a newline. Arguments separated by commas are printed with a single space between them. Joining with `+` concatenates the text without adding anything. `PRINT` with no arguments writes an empty line.

```basic
FUNCTION Start() AS VOID
    LET name AS STRING = "Alice"

    PRINT "Processing user:", name       // Processing user: Alice
    PRINT "Processing user: " + name     // Processing user: Alice
    PRINT
    PRINT "done"
END FUNCTION
```

The two forms above produce the same output here only because the literal ends with a space. Prefer the comma form for messages assembled from several values, and reserve `+` for text that is genuinely one string.

A program that cannot print does not carry on as if it had. Suppose `lines.bn` prints a hundred thousand lines and you ask for only the first one, with `bni run lines.bn | head -1`. The command `head` reads one line and leaves, so the rest of the text has nowhere to go, and the program stops:

```
error[OUTPUT_ERROR]: Cannot write output: cannot write output: Broken pipe (os error 32)
```

The same happens when the output goes to a file and the disk fills up. The program ends with a non-zero status, so a script that called it can tell that the text is incomplete.

## Choosing Types Deliberately

Three habits follow from the rules in this chapter. They are worth adopting from your very first program.

**Choose the type that matches the meaning.** Declare the type that matches the meaning of the value, not the one that makes the current line compile. A count of retries is an `INTEGER`; a byte read from a file is a `BYTE`; a ratio is a `FLOAT`. When a declaration forces a cast at every use, the declaration is usually the thing to change.

**Use the defaults.** Use `INTEGER` and `FLOAT` by default, and reach for a fixed width only when the layout is part of the problem. A narrower type does not make a program faster in any way a beginner will measure, and it introduces an overflow boundary that must be respected.

**Name your numbers.** Replace a literal with a named constant as soon as it appears in a condition or is used more than once. The name is where the reasoning lives, and it is the only part of the program that can explain why the number is what it is.

## Diagnostics Introduced in This Chapter

| Diagnostic | Raised when |
| --- | --- |
| `E0101` | A `LET` declaration omits `AS TYPE`. |
| `E0001` | A lexical error: a malformed numeric literal, an unsupported string escape, a control character or line break inside a string; a `CONST` without a type initialized by something other than a scalar literal. |
| `TYPE_MISMATCH` | A value of another type is stored without a conversion; a literal does not fit the declared type; a `CONST` is used as an assignment target. |
| `NAME_NOT_FOUND` | A name is not declared, such as the lowercase `true`. |
| `NUMERIC_OVERFLOW` | An integer operation leaves the range of its type. |
| `INDEX_OUT_OF_BOUNDS` | A string index is outside `0` through `LEN(s) - 1`. |
| `OUTPUT_ERROR` | The text of a `PRINT` or `EPRINT` cannot be written. |

## Summary

- Every binding states its type, and the type does not change.
- Uninitialized variables take a defined default, never garbage.
- Constants fix a name to a value, and are the place where a number's meaning is recorded.
- Integers do not wrap, and a literal must fit the type it is stored in.
- Each literal has exactly one spelling.
- `PRINT` writes values separated by spaces and ends the line.

Each of these rules makes a program a little longer to write and much shorter to reason about. The next chapter combines values with operators and converts between types, always explicitly.

## References

- Cardelli, L., and Wegner, P. (1985). On Understanding Types, Data Abstraction, and Polymorphism. *ACM Computing Surveys*, 17(4), 471–523. https://doi.org/10.1145/6041.6042
- Goldberg, D. (1991). What Every Computer Scientist Should Know About Floating-Point Arithmetic. *ACM Computing Surveys*, 23(1), 5–48. https://doi.org/10.1145/103162.103163
- IEEE (2019). *IEEE Standard for Floating-Point Arithmetic* (IEEE Std 754-2019). https://doi.org/10.1109/IEEESTD.2019.8766229

---

[Next: Operators and Conversions →](03_operators_and_conversions.md)

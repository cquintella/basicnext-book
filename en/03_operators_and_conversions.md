# Operators and Conversions

[← Previous: Values, Types and Variables](02_values_types_and_variables.md) · [Contents](toc.md)

In the previous chapter we learned how to store values in variables. Storing values is only half the job, though. A program that only stores numbers is about as useful as a calculator with no buttons. Sooner or later we want to add them, compare them, and turn them into text. This chapter shows how to do that.

We will cover two ideas. The first is the *expression*: a small piece of code that computes a value. The second is the *conversion*: changing a value from one type into another. Along the way you will see two rules that make Basic Next different from many popular languages. Both rules exist for the same reason: to stop small, silent mistakes before they turn into large, noisy ones.

## Expressions, Operators, and Precedence

An *expression* is any piece of code that produces a value. The simplest expressions are a literal, such as `3`, and a variable name, such as `price`. We can build bigger expressions by combining smaller ones, as in `price * 3`.

The symbol in the middle, `*`, is an *operator*. An operator takes one or more values and produces a new value. The values it works on are called its *operands*. Most operators take two operands, one on each side, and are called *binary* operators. A few take only one operand and are called *unary* operators. The minus sign in `-x` is unary: it has only `x` to work with.

The result of an operator is itself a value, so we can feed it into another operator. That is how expressions grow:

```
10 + price * quantity
```

Here the result of `price * quantity` becomes an operand of `+`. This raises an obvious question. Which operation happens first? If we multiply first we get one answer, and if we add first we get another. A programming language cannot leave this to chance, so it uses two rules.

* **Precedence** decides between *different* operators. An operator with higher precedence runs first. Multiplication has higher precedence than addition, exactly as you learned in school, so `10 + 4 * 3` is `10 + 12`, not `14 * 3`.
* **Associativity** decides between copies of the *same* operator (or operators at the same level). Most operators group from the left, so `10 - 4 - 3` means `(10 - 4) - 3`, which is `3`. Exponentiation is the exception: it groups from the right.

If you do not like the default order, use parentheses. Parentheses always win.

```basic
FUNCTION Start() AS VOID
    LET price AS INTEGER = 4
    LET quantity AS INTEGER = 3
    PRINT 10 + price * quantity          // 22
    PRINT (10 + price) * quantity        // 42
    PRINT 10 - 4 - 3                     // 3
    PRINT 2 ** 3 ** 2                    // 512
    PRINT price > 3 AND quantity < 5     // TRUE
END FUNCTION
```

The table below lists every operator in Basic Next. Operators near the top bind most tightly, which means they run first. You do not need to memorize it. Come back to it when you are unsure, or, better yet, add parentheses.

| Level | Operators | Associativity |
| --- | --- | --- |
| 1 (tightest) | call `f(x)`, member `a.b`, index `v[i]`, conversion `x AS T` | left |
| 2 | `**` | right |
| 3 | unary `-`, `NOT` | — |
| 4 | `*`, `/`, `DIV`, `%` | left |
| 5 | `+`, `-` | left |
| 6 | `SHL`, `SHR` | left |
| 7 | `<`, `<=`, `>`, `>=` | left |
| 8 | `=`, `<>` | left |
| 9 | `IS` | — |
| 10 | `AND` | left |
| 11 | `XOR` | left |
| 12 (loosest) | `OR` | left |

Three things in this table are worth pointing out.

First, comparisons sit between arithmetic and logic. Arithmetic runs before comparison, and comparison runs before `AND` and `OR`. That is why `price > 3 AND quantity < 5` works without parentheses: both comparisons are done first, and then their results are combined.

Second, `**` binds more tightly than unary minus. This matches mathematics, where −2² means −(2²) = −4. So in Basic Next, `-2 ** 2` is also `-4`.

Third, there is a question that precedence does not answer: in what order are the operands themselves computed? In Basic Next the answer is simple. Operands are always evaluated from left to right. In addition, `AND` and `OR` on `BOOLEAN` values stop as soon as they know the answer. If the left side of `AND` is `FALSE`, the whole result must be `FALSE`, so the right side is never evaluated. This is called *short-circuit evaluation*, and we will meet it again below.

## The Operators

Now for the first of the two rules. In Basic Next, **both operands of a binary operator must have the same type**. You cannot add an `INTEGER` to a `FLOAT`, and you cannot compare a `STRING` with a number. If you try, the compiler rejects the program before it runs.

Why be so strict? Many languages quietly fix the mismatch for you. They turn the integer into a float, or the number into a string, and carry on. That is convenient right up to the moment it silently does the wrong thing. In Basic Next every change of type is written in the code, where you can see it.

There is one sensible exception. A number written directly in the code, a *literal*, does not really have a type of its own yet; it is just a value. So a whole-number literal placed next to a floating-point operand simply becomes a floating-point number, as long as the conversion loses nothing:

```basic
FUNCTION Start() AS VOID
    LET price AS FLOAT = 2.5
    LET half AS FLOAT32 = 0.5
    PRINT price * 4, half + 1, price > 2    // 10.0 1.5 TRUE
END FUNCTION
```

The phrase "loses nothing" matters. A `FLOAT` stores numbers in binary with a limited number of digits. It can hold every whole number up to 2^53 exactly, but not every number above that. The value `9007199254740993` is 2^53 + 1, and a `FLOAT` cannot represent it; it would have to be rounded. Basic Next refuses to round your literal behind your back, so `price * 9007199254740993` is rejected:

```
error[TYPE_MISMATCH]: Type mismatch: Expected operands accepted by Star, but found FLOAT64 and INT32 in binary operator Star.
```

If the nearest float is really what you want, say so with `9007199254740993 AS FLOAT`. The rounding is then visible to anyone who reads the code.

> **Design note: why not just widen integers automatically?**
>
> Most languages let you mix an `INTEGER` and a `FLOAT` and quietly widen the integer. It looks harmless, because a 32-bit integer always fits in a `FLOAT`. The trouble is that the rule never stays that simple. A 64-bit integer does *not* always fit in a `FLOAT`, so the language now needs a second rule. Then come unsigned types, then 32-bit floats, and soon the reader needs a table of promotion rules to know what a line of code means. C has such a table, and few C programmers can recite it.
>
> Basic Next chooses one rule with no exceptions, *operands have the same type*, plus one narrow, safe exception for literals. One of the language's design principles is *low cognitive load*: the reader should be able to understand a line by looking at that line. A rule you can state in one sentence passes that test. A table of promotions does not.

### Arithmetic

The basic arithmetic operators are `+`, `-`, `*`, and `**`. The last one raises a number to a power: `2 ** 3` is 2³, which is 8.

As we saw above, `**` follows the rules of mathematics. It binds more tightly than a unary minus, and it groups from the right. If you want to square a negative number, you must put the number in parentheses:

```basic
FUNCTION Start() AS VOID
    PRINT -2 ** 2, (-2) ** 2, 2 ** 3 ** 2    // -4 4 512
END FUNCTION
```

The last value is `2 ** (3 ** 2)`, which is `2 ** 9`, which is 512. If `**` grouped from the left, the answer would be `8 ** 2`, or 64.

#### Three kinds of division

Division is where many languages get into trouble. What is 5 divided by 2? A mathematician says 2.5. A schoolchild doing long division says "2, remainder 1". Both answers are correct; they answer different questions.

In C, Java, and many other languages, the single operator `/` gives either answer depending on the types of its operands. `5 / 2` is `2` if both are integers, and `2.5` if either is a float. The same line of code can therefore change meaning when someone changes a declaration three screens away. This is a well-known source of bugs.

Basic Next avoids the problem by giving each question its own operator:

```basic
LET half AS FLOAT = 5 / 2            // 2.5
LET quotient AS INTEGER = 5 DIV 2    // 2
LET remainder AS INTEGER = 5 % 2     // 1
```

* `/` is real division. It always produces a `FLOAT`, even when both operands are integers.
* `DIV` is integer division. It gives the whole-number quotient.
* `%` gives the remainder. It is often called *modulo*.

With positive numbers there is nothing more to say. With negative numbers, however, languages disagree about what the quotient and remainder should be, so it is worth seeing what Basic Next does. It uses *Euclidean division*, which has two simple properties:

1. The remainder is never negative.
2. For any non-zero divisor, `a = (a DIV b) * b + a % b`.

```basic
FUNCTION Start() AS VOID
    PRINT -5 DIV 2, -5 % 2      // -3 1
    PRINT 5 DIV -2, 5 % -2      // -2 1
    PRINT -5 DIV -2, -5 % -2    // 3 1
END FUNCTION
```

For comparison, C truncates toward zero, so on the first line it would give `-2` and `-1`. Python rounds toward minus infinity, so on the second line it would give `-3` and `-1`. Why does Basic Next prefer the Euclidean rule? Because a remainder that is never negative can be used safely as a position in a table. A common trick is `index % size` to wrap around a circular buffer or pick a day of the week. With a negative remainder, that trick produces a negative index and the program fails. With the Euclidean rule it always works.

Finally, dividing by zero has no sensible answer, so `/`, `DIV`, or `%` with a divisor of `0` stops the program with the error `DIVISION_BY_ZERO`.

#### Joining strings

`+` also works on strings. It joins them end to end, which is called *concatenation*: `"Basic" + " Next"` is `"Basic Next"`. Because of the same-type rule, though, `+` will not join a string with a number. `"Total: " + 42` is an error. To build such a message, first convert the number to text with `AS STRING`, as shown in [Explicit Conversion](#explicit-conversion) below.

### Comparison

Comparison operators ask a yes-or-no question about two values and produce a `BOOLEAN`, either `TRUE` or `FALSE`.

| Operator | Question |
| --- | --- |
| `=` | Are they equal? |
| `<>` | Are they different? |
| `<` | Is the left one smaller? |
| `<=` | Is the left one smaller or equal? |
| `>` | Is the left one larger? |
| `>=` | Is the left one larger or equal? |

As always, both operands must have the same type.

You may notice that `=` has two jobs. In a statement such as `x = 5` it means "store 5 in `x`". Inside an expression such as `IF x = 5` it means "is `x` equal to 5?". This could be confusing, but in practice it is not, because the two jobs never appear in the same place. An assignment is a statement on its own; it can never appear inside a condition. That rules out a classic C bug, where a programmer writes `if (x = 0)` meaning "if x is zero" and instead sets `x` to zero. In Basic Next that mistake simply cannot be written.

### Logical and Bitwise

The words `AND`, `OR`, `NOT`, and `XOR` do two different jobs. Which job they do depends on the type of the operands.

On `BOOLEAN` values they are *logical* operators. They combine truth values the way the English words suggest: `a AND b` is true when both are true, `a OR b` when at least one is true, `NOT a` flips the value, and `a XOR b` ("exclusive or") is true when exactly one is true. `AND` and `OR` use the short-circuit evaluation described earlier, so the right side is skipped when the left side already decides the answer.

On integer values they are *bitwise* operators. To understand them, remember that a computer stores an integer as a row of bits, each 0 or 1. The number 12 is `1100` in binary, and 10 is `1010`. A bitwise operator lines the two rows up and works on each column separately. For `AND`, a column is 1 only if both bits are 1. For `OR`, it is 1 if either bit is 1. For `XOR`, it is 1 if the bits differ.

```
     1100  (12)         1100  (12)         1100  (12)
AND  1010  (10)     OR  1010  (10)    XOR  1010  (10)
     ----               ----               ----
     1000  (8)          1110  (14)         0110  (6)
```

Two more operators move the bits sideways. `SHL` ("shift left") moves every bit to the left and fills the gap with zeros. `SHR` ("shift right") moves them to the right. Shifting left by one place doubles a number; shifting right by one place halves it. These two work only on integers.

```basic
FUNCTION Start() AS VOID
    LET a AS INTEGER = 12       // 0b1100
    LET b AS INTEGER = 10       // 0b1010

    PRINT a AND b               // 8
    PRINT a OR b                // 14
    PRINT a XOR b               // 6
    PRINT a SHL 2               // 48
    PRINT a SHR 2               // 3
END FUNCTION
```

Why would you ever want this? Bitwise operations are common in low-level work: reading hardware registers, packing several yes/no flags into one number, working with network protocols and file formats. You may not need them often, but when you do, nothing else will do.

Is it confusing that one word means two things? Less than you might expect. Because operands cannot be mixed, the compiler always knows which meaning applies, and so does the reader: `a AND b` with integers is bitwise, with booleans it is logical, and there is no third case.

> **Design note: why words instead of `&&` and `&`?**
>
> C uses `&&` for logical "and" and `&` for bitwise "and". Mixing them up is a classic bug, and because C treats integers as booleans, the compiler cannot catch it: `if (flags & MASK)` and `if (flags && MASK)` both compile, and they mean different things.
>
> Basic Next can use one word for both jobs precisely because it has no truthiness and no mixing of types. The type of the operands already tells you which operation you get, so a second symbol would add something to learn without preventing any mistake. This follows another design principle: *reserved words cover only fundamental concepts*. Every keyword you do not need is one less thing to remember.

A word of advice about long conditions. When a condition grows so long that you have to stop and count parentheses, it has become a puzzle, and puzzles hide bugs. You have two remedies. You can add parentheses to make the grouping obvious. Or, usually better, you can move the condition into a small function that returns a `BOOLEAN` and give it a good name, such as `IsEligibleForDiscount` ([chapter 5](05_functions.md)). The name explains the rule, and the function can be tested on its own.

## Compound Assignment, Increment and Decrement

Programs very often update a variable based on its own value: add 5 to the total, double the size, append a word. Writing `total = total + 5` works, but it names `total` twice. *Compound assignment* is a shorter form: `total += 5` means exactly the same thing.

The same shortcut exists for `-=`, `*=`, `/=`, `%=`, and `**=`. The target is evaluated only once, which matters when it is something more complex than a plain variable, such as an element of a vector.

The same-type rule still applies to the result. `/` always produces a `FLOAT`, so `/=` on an `INTEGER` variable is rejected: the result would not fit. On a `STRING`, `+=` appends text to the end.

```basic
FUNCTION Start() AS VOID
    LET total AS INTEGER = 10
    total += 5
    total -= 3
    total *= 2
    total %= 7
    PRINT total             // 3

    LET ratio AS FLOAT = 9.0
    ratio /= 2.0
    ratio **= 2.0
    PRINT ratio             // 20.25

    LET word AS STRING = "Basic"
    word += " Next"
    PRINT word              // Basic Next
END FUNCTION
```

Follow `total` through the first block: 10, then 15, then 12, then 24, and finally 24 % 7, which is 3.

Adding or subtracting exactly one is so common, especially when counting, that it gets its own operators: `++` (increment) and `--` (decrement). They borrow their meaning from C.

* As a statement on its own, `x++` and `++x` do the same thing: add 1 to `x`.
* Inside an expression, the *prefix* form (`++x`, `--x`) changes the variable first and then gives you the **new** value.
* Inside an expression, the *postfix* form (`x++`, `x--`) gives you the **old** value and then changes the variable.

```basic
LET i AS INTEGER = 100
PRINT ++i        // 101 (i is incremented to 101, then printed)
PRINT i++        // 101 (current value printed, i becomes 102)
PRINT i          // 102
```

The operand must be something you can assign to: a variable, a field, or a vector element. `5++` makes no sense, and neither does `i++++`, which is a syntax error.

A piece of advice: use `++` and `--` mainly as statements on their own. Inside a larger expression they change a variable while the expression is still being computed, and the reader must keep track of both the old and new values. It is legal, but it is rarely the clearest way to say what you mean.

## Explicit Conversion

Now for the second rule. A *type conversion* takes a value of one type and produces the matching value of another type. The integer `3` becomes the float `3.0`; the number `3` becomes the text `"3"`.

Many languages perform some conversions automatically, inserting them wherever an operation would otherwise fail. These automatic conversions are called *implicit conversions*, or *coercions*. They save typing. They also cause trouble, because the reader cannot see where a value changed type, or what was lost when it did. JavaScript is famous for this: `"5" - 1` is `4`, but `"5" + 1` is `"51"`. Every experienced JavaScript programmer has a story about it, and none of them are happy stories.

Basic Next takes the opposite position. **A value changes type only when the program says so, using `AS`.** There are no implicit conversions at all, not even "safe" ones that would lose nothing. Assigning an `INTEGER` to a `FLOAT` variable is an error:

```
error[TYPE_MISMATCH]: Expected FLOAT64, but found INT32 in binding initializer.
```

To fix it, write the conversion. The form is `value AS Type`:

```basic
FUNCTION Start() AS VOID
    LET count AS INTEGER = 3
    LET ratio AS FLOAT = count AS FLOAT
    LET truncated AS INTEGER = 3.9 AS INTEGER     // 3
    LET flag AS BOOLEAN = 0 AS BOOLEAN            // FALSE

    PRINT ratio, truncated, flag
END FUNCTION
```

This costs a few extra keystrokes. In exchange, every place where a value changes type is marked in the source code, and a reader looking for the cause of a strange number knows exactly where to look.

### One small convenience for literals

There is one case where `AS` is not needed. When a whole-number literal is the starting value of a `LET`, `CONST`, or `EXPORT CONST` declared as `FLOAT`, `FLOAT32`, or `FLOAT64`, the literal is simply stored as a float. The literal already says what the value is, and the declaration already says what type it should be, so nothing is hidden:

```basic
LET scale AS FLOAT = 2             // 2.0
LET mask AS FLOAT = 0xFF           // 255.0
CONST LOW AS FLOAT32 = -16         // -16.0
```

Be careful about how narrow this exception is. It applies to literals only, and only in declarations.

* `LET ratio AS FLOAT = count` still needs `count AS FLOAT`, because `count` is a variable, not a literal. The same goes for any expression.
* Assignments, function arguments, and return values still need `AS`.
* The number must fit exactly. `LET x AS FLOAT32 = 16777217` is rejected, because a `FLOAT32` cannot store that value without rounding.

### What each conversion does

A conversion must decide what to do when the target type cannot hold the value exactly. Here are the rules.

**Float to integer.** The fractional part is cut off, moving toward zero. It is *not* rounded: `3.9 AS INTEGER` is `3`, and `-3.9 AS INTEGER` is `-3`. If the value is too large for the integer type, the program stops with `NUMERIC_OVERFLOW`, just as it does when an integer is converted to a smaller integer type that cannot hold it. The special float values `NAN` ("not a number"), `INF`, and `-INF` have no integer equivalent at all, so converting them stops the program with `INVALID_NUMERIC_CONVERSION`.

**Anything to `BOOLEAN`.** Zero, the empty string, and the "no value" markers `NULL`, `NA`, and `EOF` ([chapter 7](07_alternatives_and_errors.md)) become `FALSE`. Everything else becomes `TRUE`. Some languages call this idea *truthiness* and apply it automatically, so that `IF count` means "if count is not zero". Basic Next does not. You must ask for the conversion, which means a reader never has to guess whether `IF count` was written on purpose.

**Number or `BOOLEAN` to `STRING`.** `AS STRING` produces exactly the text that `PRINT` would write for the value. This is the normal way to put a number into a message:

```basic
FUNCTION Start() AS VOID
    LET count AS INTEGER = 3
    LET ratio AS FLOAT = 1 / 4
    LET done AS BOOLEAN = count > 2

    PRINT "items: " + (count AS STRING)       // items: 3
    PRINT "ratio: " + (ratio AS STRING)       // ratio: 0.25
    PRINT "done: " + (done AS STRING)         // done: TRUE
END FUNCTION
```

Notice the parentheses around `count AS STRING`. They make it clear where the conversion ends, and they keep the line easy to read.

This conversion never fails. A float is written with the shortest text that reads back as exactly the same value, and it always includes a decimal point, as in `2.0`. The special values appear as `NAN`, `INF`, and `-INF`. There are no options for width, number of decimal places, or local style (such as a comma instead of a point). `AS STRING` *converts*; it does not *format*. Formatting is a separate job, handled by the standard library.

> **Design note: why is formatting not built in?**
>
> Formatting numbers sounds simple until you try it. How many decimal places? Padding with spaces or zeros? A comma or a point as the decimal separator? Thousands separators? Scientific notation? Every answer depends on the program and on the country of its user. A language that builds this into its core either picks one answer for everyone or grows a small formatting language of its own, as C's `printf` did.
>
> Basic Next keeps the core small. `AS STRING` does the one job that has a single correct answer: write the number so that it reads back exactly. Everything that depends on taste or locale lives in modules, where it can be replaced or improved without changing the language.

`AS STRING` accepts only numbers and `BOOLEAN`. Giving it a `STRING`, `NULL`, or a value that might be one of several types, such as `INTEGER OR Error`, is a `TYPE_MISMATCH`. You must first find out which kind of value you actually have, which [chapter 7](07_alternatives_and_errors.md) explains.

### Built-in Numeric-Text Conversions: `STR` and `VAL`

Basic Next also has two built-in functions for moving between numbers and text. They need no import, and BASIC programmers will recognize them.

* `STR(number)` turns a number into text. The result is exactly the same as `number AS STRING`. It is just shorter to write in the middle of a long string, because you do not need the extra parentheses.
* `VAL(text)` goes the other way: it reads a number from the start of a string and returns a `FLOAT`. It skips leading spaces, reads an optional sign, digits, and an optional fractional part, and ignores whatever comes after. If the text does not start with a number, it returns `0.0`.

```basic
FUNCTION Start() AS VOID
    LET count AS INTEGER = 42
    LET ratio AS FLOAT = 1 / 4
    PRINT "count=" + STR(count) + ", ratio=" + STR(ratio)    // count=42, ratio=0.25
    PRINT VAL("42"), VAL("  -3.5kg"), VAL("abc")             // 42.0 -3.5 0.0
END FUNCTION
```

`VAL` is forgiving, and that is both its strength and its weakness. It happily reads `-3.5` from `"  -3.5kg"`, which is handy. But it also returns `0.0` for `"abc"`, so you cannot tell the difference between text that says zero and text that is not a number at all. When that difference matters, for example when you read numbers typed by a user, use `BNString.ToNumber` instead ([chapter 11](11_standard_library.md)). It is strict, it tells you whether the text was an `INTEGER`, an `INT64`, or a `FLOAT`, and it returns `NA` when the text is not a valid number.

A final thought. If you find yourself writing many conversions in the same expression, treat it as a hint. It often means that a value is stored in the wrong type for what it represents. A count stored as a `FLOAT`, or a price stored as a `STRING`, will need converting every time it is used. The better fix is usually to change the declaration, not to add more `AS`.

## Diagnostics Introduced in This Chapter

| Diagnostic | Raised when |
| --- | --- |
| `TYPE_MISMATCH` | The operands of an operator have different types, or a literal next to a floating-point operand cannot be held exactly; a compound assignment produces a type the target cannot hold. |
| `DIVISION_BY_ZERO` | The divisor of `/`, `DIV`, or `%` is zero. |
| `NUMERIC_OVERFLOW` | An integer operation or an `AS` conversion leaves the range of the target type. |
| `INVALID_NUMERIC_CONVERSION` | `NAN`, `INF` or `-INF` converted with `AS` to an integer type. |

## Summary

* An expression computes a value. Precedence and associativity decide the order of operations; parentheses override both.
* Both operands of a binary operator must have the same type. A literal adapts to its neighbour only when it fits exactly.
* Division has three operators: `/` for real division, `DIV` for the quotient, and `%` for the remainder. The remainder is never negative.
* `AND`, `OR`, `NOT`, and `XOR` are logical on `BOOLEAN` values and bitwise on integers.
* Compound assignment (`+=`, `-=`, ...) and `++`/`--` update a variable in place.
* `AS` is the only way a value changes type. `AS STRING` and `STR` turn numbers into text; `VAL` reads a number from text.

In the next chapter we put these expressions to work. A comparison such as `price > 3` is not much use on its own, but it becomes the heart of a program once we use it to choose what to do next, or to decide how many times to do it.

---

[Next: Control Flow →](04_control_flow.md)

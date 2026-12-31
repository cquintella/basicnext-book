# Vectors, Strings and Structs

[← Previous: Functions](05_functions.md) · [Contents](toc.md)

Every value we have used so far has been a single thing: one number, one boolean, one string. A value like that, which is not made of other values, is called a *scalar*. Real data, however, rarely comes one value at a time. A weather station records a temperature every day of the week. A game board is a grid of cells. A server address has a host name *and* a port. We need a way to keep related values together and treat them as one.

A type whose values are built from other values is called a *composite* type. Nearly every programming language, from Fortran in the 1950s to today's newest, offers the same two kinds:

* An **array** is a row of values of the *same* type, picked out by their position: the first, the second, the third. In Basic Next, an array is called a *vector*.
* A **record** is a group of values of possibly *different* types, picked out by name: the `host`, the `port`. The word "record" comes from Pascal (Wirth, 1971). In Basic Next, a record is declared with `STRUCT`.

How do you choose? Look at the data. If the values are all alike and you process them in order, like seven temperatures, use a vector. If the values play different roles in one thing, like the name and port of a server, use a structure.

Both vectors and structures in Basic Next share one important property: they are *value types*. When you assign one to another variable, or pass it to a function, the whole thing is copied. We will see later in this chapter why that matters so much.

## Fixed-Size Vectors

Let us start with a week of temperature readings: seven values of the same type, reached by their position. That is exactly what a vector is for:

```basic
FUNCTION Start() AS VOID
    LET temperatures AS FLOAT[7] = [21.5, 23.0, 19.8, 22.4, 24.1, 25.0, 20.2]
    LET warmest AS FLOAT = temperatures[0]
    FOR day AS INTEGER = 1 TO LEN(temperatures) - 1
        IF temperatures[day] > warmest THEN
            warmest = temperatures[day]
        END IF
    END FOR
    PRINT "warmest:", warmest    // warmest: 25.0
    temperatures[6] = 26.3
    PRINT temperatures[6]        // 26.3
END FUNCTION
```

Read the type `FLOAT[7]` as "seven `FLOAT`s": first the type of each element, then the number of elements in brackets.

The length is part of the type. A `FLOAT[7]` and a `FLOAT[8]` are different types, just as an `INTEGER` and a `STRING` are, and a vector can never grow or shrink. This may seem restrictive, but it means the compiler always knows how big a vector is, and the program never has to allocate memory behind your back. When you really need a length that is only known while the program runs, you use a *region*, which [chapter 10](10_memory.md#regions-and-pointers) explains.

### Indexing

The position of an element is called its *index*, and it is written in brackets: `temperatures[2]`. Indexes start at `0`, not `1`. So the seven readings are `temperatures[0]` through `temperatures[6]`, and the last index is always `LEN(temperatures) - 1`.

Counting from zero surprises many beginners. The reason is historical but sensible: the index tells you how far an element is from the *start* of the vector. The first element is zero steps from the start, the second is one step away, and so on. Almost every modern language follows this convention, so it is worth getting used to.

You read and change an element with the same bracket notation, as the last two lines of the example show.

What happens if you use an index that does not exist, like `temperatures[7]`? In C, the program simply reads whatever memory happens to come after the vector. It might get garbage, it might crash, or, worst of all, it might seem to work. This kind of bug, called a *buffer overflow*, has been behind many of the most serious security holes in history. Basic Next checks every index while the program runs. An index outside the vector stops the program immediately:

```
error[INDEX_OUT_OF_BOUNDS]: Index out of bounds: Index 3 is outside vector (bound: 3).
```

> **Design note: why check every index?**
>
> Checking each index costs a comparison, and C-family languages skip that cost for speed. Basic Next makes the opposite trade. A program that stops with a clear message at the exact line of the mistake is far easier to fix than one that silently corrupts its data and fails somewhere else, hours later. This follows the principle that *feedback should stay close to the mistake*. In most programs, the cost of the check is too small to measure; the cost of the bug it prevents can be enormous.

### Vectors with Several Dimensions

A vector can have more than one dimension. `INTEGER[2][3]` is two rows of three integers each, like a small table. You write its literal as a list of rows, each row being a list of elements. `grid[i][j]` is one element, the one in row `i` and column `j`. With only one index, `grid[i]` is a whole row.

The size of a local vector does not have to be a fixed number. It can be an expression, such as a variable computed earlier; it is evaluated once, when the declaration runs. If you leave out the initial value, every element starts with the default for its type, which for integers is `0`:

```basic
FUNCTION Start() AS VOID
    LET grid AS INTEGER[2][3] = [[1, 2, 3], [4, 5, 6]]
    PRINT grid[0][2], grid[1][0]    // 3 4

    LET size AS INTEGER = 4
    LET squares AS INTEGER[size]
    FOR i AS INTEGER = 0 TO size - 1
        squares[i] = i * i
    END FOR
    PRINT squares[3]                // 9
END FUNCTION
```

Computed sizes are allowed only for local variables declared with `LET`. Fields, parameters, and return types must use plain numbers. The reason is that those types are part of a contract other code depends on: a caller must know exactly what kind of vector a function expects or returns, without running anything. If a computed size turns out to be negative, the program stops with `INVALID_VECTOR_DIMENSION`.

### Vector Literals

A list of values in square brackets, separated by commas, is a *vector literal*. When the vector's type is declared, as in every `LET` above, each element must match the declared element type, and the number of elements must match the declared length:

```basic
FUNCTION Start() AS VOID
    LET primes AS INTEGER[4] = [2, 3, 5, 7]
    LET wide AS INT64[2] = [1, 3000000000]
    LET weights AS FLOAT[3] = [0.5, 0.25, 0.25]

    PRINT primes[3], wide[1], weights[0]    // 7 3000000000 0.5
    PRINT LEN([1, 2, 3])                    // 3
END FUNCTION
```

Sometimes a literal appears where no type is declared, like the argument of `LEN` in the last line. Then the literal takes the type of its *first* element, and all the others must have that same type. Basic Next does not look for a "common type" that would fit them all. So `[1, 2.5]` is not quietly turned into floats; it is rejected:

```
error[TYPE_MISMATCH]: Type mismatch: Expected INT32, but found FLOAT64 in vector literal element.
```

For the same reason, `[1, 2]` cannot fill a `FLOAT[2]`. You must write `[1.0, 2.0]`. The small exception for whole-number literals from [chapter 3](03_operators_and_conversions.md#explicit-conversion) applies only to a single value in a declaration, where both the number and the target type are right in front of you. Inside a long list, that would no longer be true.

### Value Semantics

Here is a question every language must answer: when you write `b = a`, and `a` is a vector, what happens?

There are two possible answers.

* Under **value semantics**, the vector is *copied*. `a` and `b` each have their own elements. Changing `b` has no effect on `a`.
* Under **reference semantics**, only a *reference* (think of it as an address) is copied. `a` and `b` now point to the *same* elements, and a change made through either one is visible through both.

Each approach has its strengths. Value semantics makes programs easy to reason about: a value can only change through the variable that holds it. Reference semantics avoids copying large data and lets parts of a program share data on purpose.

Vectors and structures in Basic Next use value semantics. Classes, which we meet in [chapter 9](09_classes_and_interfaces.md), use reference semantics. The difference between the two is one of the central ideas of the next part of the book.

Let us see value semantics in action:

```basic
FUNCTION FindValue(values AS INTEGER[5], target AS INTEGER) AS INTEGER
    FOR index AS INTEGER = 0 TO LEN(values) - 1
        IF values[index] = target THEN
            RETURN index
        END IF
    END FOR
    RETURN -1
END FUNCTION

FUNCTION Start() AS VOID
    LET primes AS INTEGER[5] = [2, 3, 5, 7, 11]
    LET copy AS INTEGER[5] = primes
    copy[0] = 99
    PRINT primes[0], copy[0]                          // 2 99
    PRINT FindValue(primes, 7), FindValue(primes, 4)  // 3 -1
END FUNCTION
```

After `copy[0] = 99`, `primes[0]` is still 2. The two vectors are completely independent.

> **Design note: why copy?**
>
> If you have used Python, Java, or JavaScript, this may surprise you. In those languages, assigning a list never copies it, and one of the most common bugs is changing a list in one place and being surprised that it changed somewhere else too. With value semantics, that bug cannot happen. When you see `LET copy AS INTEGER[5] = primes`, you know, without reading anything else, that nothing you do to `copy` will ever affect `primes`. This is the same idea of *local reasoning* we met with constant parameters in chapter 5.
>
> Copying does cost time for large data. That is why Basic Next also has classes, which are shared by reference, and why it gives you explicit tools for sharing when you really need it. The point is that sharing must be a choice you can see, not a side effect you have to remember.

A parameter of vector type is constant, like every parameter ([chapter 5](05_functions.md#parameters-are-constant)), and the rule covers its elements too: writing `values[0] = 5` inside `FindValue` is rejected with `TYPE_MISMATCH`. If a function needs to produce a changed vector, it builds a new one and returns it.

### Open Parameters

`FindValue` accepts only vectors of exactly five integers. Passing an `INTEGER[2]` is a `TYPE_MISMATCH`. That is too strict for a general-purpose function like "sum these numbers". For such cases, a parameter can be *open*: you leave the length out, and the function finds it with `LEN`:

```basic
FUNCTION Sum(values AS INTEGER[]) AS INTEGER
    LET total AS INTEGER = 0
    FOR index AS INTEGER = 0 TO LEN(values) - 1
        total += values[index]
    END FOR
    RETURN total
END FUNCTION

FUNCTION Start() AS VOID
    LET few AS INTEGER[3] = [1, 2, 3]
    LET more AS INTEGER[5] = [10, 20, 30, 40, 50]
    PRINT Sum(few), Sum(more)    // 6 150
END FUNCTION
```

Here is a neat detail. An open parameter is *not* copied: the function reads the caller's vector directly, which saves time. Is that a problem for value semantics? No, because the parameter is constant. The function can look but not touch, so the caller can never tell the difference. The two rules work together: constant parameters are what make it safe to skip the copy.

Only parameters can be open. A local variable, a field, or a return type always states its length.

## Iterating over a Vector

So far we have walked through vectors by index, with a counted `FOR` ([chapter 4](04_control_flow.md#counted-loops-for)) going from `0` to `LEN(v) - 1`. You need that form when the loop uses the position itself, as `FindValue` does to report where it found the target.

Very often, though, you only care about the elements, not their positions. For that, `FOR EACH` visits every element in order, with no index at all:

```basic
FUNCTION Start() AS VOID
    LET names AS STRING[3] = ["ana", "bruno", "clara"]

    FOR EACH name AS STRING IN names
        PRINT name
    END FOR
END FUNCTION
```

The loop variable is declared with a type, just like in a counted `FOR`. It holds a constant *copy* of the current element. Changing that copy would have no effect on the vector, which would almost certainly be a bug, so the compiler rejects it instead of letting it pass unnoticed:

```
error[TYPE_MISMATCH]: Type mismatch: Expected mutable binding, but found CONST 'name' in assignment target.
```

On a vector with several dimensions, `FOR EACH` visits every element, row by row (this order is called *row-major*). An `INTEGER[2][3]` gives you its six integers, the whole first row before the second. `FOR EACH` also walks through the characters of a `STRING`, giving you each one as a `STRING` of length one.

Prefer `FOR EACH` whenever you do not need the index. It says what you mean directly, "for every name", and it cannot go out of bounds, because there is no index to get wrong.

### Empty Vectors

A vector with no elements at all is called an *empty* vector. Its length is `0`. Most modern languages have one, and it plays the same role that zero plays among the numbers: it lets "none" be an ordinary answer instead of a special case.

Nobody needs to write `INTEGER[0]` very often. Empty vectors appear because a length can be computed, and the data decides what it is. A search may find nothing. A file may have no lines. A class may have no student below the passing grade. Here is that last case:

```basic
FUNCTION CountBelow(grades AS FLOAT[], limit AS FLOAT) AS INTEGER
    LET found AS INTEGER = 0
    FOR index AS INTEGER = 0 TO LEN(grades) - 1
        IF grades[index] < limit THEN
            found += 1
        END IF
    END FOR
    RETURN found
END FUNCTION

FUNCTION ShowBelow(grades AS FLOAT[], limit AS FLOAT) AS VOID
    LET low AS FLOAT[CountBelow(grades, limit)]
    LET next AS INTEGER = 0
    FOR index AS INTEGER = 0 TO LEN(grades) - 1
        IF grades[index] < limit THEN
            low[next] = grades[index]
            next += 1
        END IF
    END FOR

    PRINT "found:", LEN(low)
    FOR EACH grade IN low
        PRINT "  ", grade
    END FOR
END FUNCTION

FUNCTION Start() AS VOID
    LET grades AS FLOAT[4] = [7.5, 4.0, 9.0, 3.5]
    ShowBelow(grades, 5.0)
    ShowBelow(grades, 2.0)
END FUNCTION
```

The program prints:

```
found: 2
   4.0
   3.5
found: 0
```

In the second call, `CountBelow` returns `0`, so `low` is declared as a `FLOAT[0]`. Nothing in `ShowBelow` prepares for that, and nothing has to. `LEN(low)` is `0`, and a `FOR EACH` over an empty vector runs its body zero times. The same code gives the right answer for many grades, for one, and for none.

Suppose a length of zero were an error. Every declaration with a computed length would then need an `IF` before it, and a program whose author forgot one would work for months, until the first day the search found nothing.

An empty vector is safe to use because it has no element to reach. Every index is outside it, so even `low[0]` stops the program:

```
error[INDEX_OUT_OF_BOUNDS]: Index out of bounds: Index 0 is outside vector (bound: 0).
```

Some operations do have no answer for an empty vector: there is no largest element among none, and an average would divide by zero. That is a rule of the operation, not of the vector. A function that computes one of these must test `LEN` first and decide what to return.

Do not confuse an empty vector with a missing one. "The list has no items" and "there is no list" are different facts, and [chapter 7](07_alternatives_and_errors.md) shows how a type can say the second, with `NULL`.

> **Design note: is a vector of length zero normal?**
>
> Standard C does not allow an array of length 0, and an array in C does not know its own length. In languages where the length travels with the data, such as Java, Go, Rust, Swift, and Python, an empty array or list is an ordinary value. Basic Next belongs to this second group. Only a *negative* length has no meaning, and it stops the program with `INVALID_VECTOR_DIMENSION`.

## Measuring: `LEN` and `SIZEOF`

Two built-in functions measure a value. Both return an `INTEGER` and need no import, but they answer different questions.

**`LEN(value)` counts items.** It gives the number of characters in a `STRING`, the number of elements in a vector (all of them, across every dimension, so `LEN` of an `INTEGER[2][3]` is `6`), and `1` for a single number. Use it for loops and indexes.

**`SIZEOF(value)` counts bytes.** It gives the size of the value's data in memory, with no padding. A `BOOLEAN` is 1 byte, a `DATE` or a `TIME` is 4 bytes, a `STRING` is the length of its UTF-8 encoding, and a vector or a structure is the sum of the sizes of its parts. Use it when data leaves your program: when you fill a buffer, write a binary file, or send a network message.

```basic
FUNCTION Start() AS VOID
    LET grid AS INTEGER[2][3] = [[1, 2, 3], [4, 5, 6]]
    PRINT grid[1][2], LEN(grid), SIZEOF(grid)    // 6 6 24
END FUNCTION
```

Six `INTEGER`s of four bytes each take 24 bytes.

`SIZEOF` only works when the size is fixed by the type. It is a compile-time error for pointers ([chapter 10](10_memory.md)), interfaces ([chapter 9](09_classes_and_interfaces.md)), alternative types ([chapter 7](07_alternatives_and_errors.md)), and structures that contain strings. For all of these, the size can change while the program runs, so a single number would be misleading.

## Strings as Sequences

In [chapter 2](02_values_types_and_variables.md#string) we used `s[i]` and `LEN(s)` on strings. Now that you know vectors, we can describe a string more exactly: it behaves like a *read-only* vector of characters. You can index it and walk through it with `FOR` or `FOR EACH`, but you can never change it in place. Assigning to an index is rejected:

```
error[TYPE_MISMATCH]: Type mismatch: Expected mutable indexed value, but found STRING index in indexed assignment.
```

To get a different string, you build a new one: by joining pieces with `+` or `+=`, or by converting numbers with `STR` and `VAL` ([chapter 3](03_operators_and_conversions.md)). The `BNString` module ([chapter 11](11_standard_library.md)) adds searching, trimming, changing case, strict number parsing (`ToNumber`), and splitting.

> **Design note: why are strings read-only?**
>
> A string in Basic Next is stored as UTF-8, where one character may take one, two, three, or four bytes. Replacing a one-byte character with a three-byte one in the middle of a string would mean shifting everything after it. A language that allows `s[i] = "é"` either hides that cost or forbids characters outside a small alphabet. Read-only strings avoid the problem. They also make strings safe to share: if nobody can change a string, nobody can be surprised when it changes.

## Structures (`STRUCT`)

A vector is ideal for values that are alike and reached by position. Many groups of values are neither. A point has an `X` and a `Y`. A network site has a port and a name. Calling those "element 0" and "element 1" would hide what they mean, and `site[0]` tells the reader nothing. A `STRUCT` declares a new type made of named *fields*. Each field has its own type and, optionally, a default value:

```basic
STRUCT Point
    X AS FLOAT = 0.0
    Y AS FLOAT = 0.0
END STRUCT

FUNCTION Moved(p AS Point, dx AS FLOAT) AS Point
    LET result AS Point = p
    result.X += dx
    RETURN result
END FUNCTION

FUNCTION Start() AS VOID
    LET origin AS Point
    LET moved AS Point = Moved(origin, 10.0)
    PRINT origin.X, moved.X    // 0.0 10.0
    LET corner AS Point = [3.0, 4.0]
    PRINT corner.X, corner.Y   // 3.0 4.0
END FUNCTION
```

You reach a field with a dot: `origin.X`. A structure variable declared without a starting value, like `origin`, gets the default value of every field.

Like a vector, a structure is a value type. `LET result AS Point = p` makes a copy, so `Moved` changes its own copy and returns it, and `origin` is not touched. This is the usual pattern: a function that "changes" a structure actually returns a new one.

A structure is deliberately simple. It holds data and nothing else. It has no methods, no constructor, no static fields, and no private parts: every field is public. When a type needs to protect its data, or attach behaviour to it, you want a class instead ([chapter 9](09_classes_and_interfaces.md)). Keeping the two separate means that when you see `STRUCT`, you know you are looking at plain data with no surprises inside.

A field can also be a vector, with one dimension or more. A game board keeps its cells next to the number of moves played:

```basic
STRUCT Board
    cells AS INTEGER[2][3]
    moves AS INTEGER
END STRUCT

FUNCTION Start() AS VOID
    LET first AS Board
    first.cells[1][2] = 7
    LET second AS Board = first
    second.cells[1][2] = 9
    second.moves++
    PRINT first.cells[1][2], second.cells[1][2]    // 7 9
    PRINT first.cells[0][0]                        // 0
    PRINT first.moves, second.moves                // 0 1
END FUNCTION
```

Copying the board copies its cells too. The move written in `second` leaves `first` as it was.

### Structure Literals

The last variable in the example, `corner`, is filled with a bracket literal, just like a vector: one value per field, in the order the fields are declared. You can use such a literal anywhere a structure type is expected: as a starting value, a field's default, a function argument, a `RETURN` value, or in an assignment.

The literal must supply *every* field, even fields that have defaults. If you could leave some out, `[5.0]` would be ambiguous: is that `X` or `Y`?

```
error[TYPE_MISMATCH]: Type mismatch: Expected STRUCT with 2 fields, but found literal with 1 elements in STRUCT literal.
```

Be aware of one danger. Because the literal is positional, reordering the fields of a structure silently changes the meaning of every literal of that type. If someone swaps `X` and `Y` in the declaration, `[3.0, 4.0]` now means something else, and if both fields have the same type, the compiler cannot notice. So use positional literals for small, stable structures such as a point, and assign fields one by one, by name, for larger ones.

## Destructuring

Bracket notation also works in the opposite direction. A *destructuring* `LET` takes a vector or a structure apart and declares several variables at once, one for each piece:

```basic
STRUCT Site
    port AS INTEGER = 80
    name AS STRING
END STRUCT

FUNCTION Start() AS VOID
    LET point AS INTEGER[2] = [3, 4]
    LET [x AS INTEGER, y] = point
    PRINT x, y                    // 3 4

    LET grid AS INTEGER[2][3] = [[1, 2, 3], [4, 5, 6]]
    LET [top, bottom] = grid
    PRINT top[0], bottom[2]       // 1 6

    LET site AS Site = [8080, "web"]
    LET [name, port] = site
    PRINT name, port              // web 8080
END FUNCTION
```

Vectors and structures are taken apart by different rules, each one natural for its kind of data.

**A vector is split by position.** `x` gets `point[0]` and `y` gets `point[1]`. The number of names must equal the length of the first dimension. For a vector with several dimensions, each name gets a whole row, so `top` and `bottom` are each an `INTEGER[3]`. If the counts do not match and the length is fixed, the compiler rejects the code. If the length is only known while the program runs, a mismatch stops the program with `INDEX_OUT_OF_BOUNDS`.

```
error[TYPE_MISMATCH]: Type mismatch: Expected vector of length 2, but found 1 bindings in destructuring LET.
```

**A structure is split by name.** Each variable takes the field with the same name. So order does not matter, and you may take only some of the fields: `LET [name, port] = site` works even though the fields are declared in the other order. This avoids exactly the reordering danger we just described for structure literals. Because the name is how the field is found, you cannot rename a variable here.

This is the one place where `LET` may leave out a type. A name without `AS`, like `y`, takes the type of the value it receives. A name with `AS`, like `x`, must state a type that the value can be assigned to. Why allow the shortcut here, in a language that insists on writing types? Because the type is already written down, in the declaration of the source, usually just one line above. Repeating it would add nothing for the reader.

A few more rules:

* The source is evaluated only once.
* It must be a vector or a structure. An object, a string, or a single number is a `TYPE_MISMATCH`. (A bracket literal never creates an object; objects are always made with `NEW`, as [chapter 9](09_classes_and_interfaces.md) shows.)
* Destructuring works only in a declaration. The same brackets on the left of an ordinary assignment are a syntax error.
* Repeating a name, or reusing a name already declared in the function, is `DUPLICATE_NAME`.

```
error[E0101]: Syntax error: an assignment target must be an identifier, member, or index.
```

## Worked Example

Let us bring together everything from Part II. The program below processes a batch of sensor readings stored in a vector. It follows these rules:

* A reading of `-1` is a *sentinel*: a special value that marks the end of the valid data. Everything after it is ignored.
* A reading outside the instrument's range is rejected and reported.
* Every other reading is classified as low, normal, or high.
* At the end, the program prints the average of the accepted readings.

```basic
FUNCTION IsOutOfRange(reading AS INTEGER, upperLimit AS INTEGER) AS BOOLEAN
    RETURN reading < 0 OR reading > upperLimit
END FUNCTION

FUNCTION Band(reading AS INTEGER) AS STRING
    IF reading >= 90 THEN
        RETURN "high"
    ELSE IF reading >= 60 THEN
        RETURN "normal"
    END IF
    RETURN "low"
END FUNCTION

FUNCTION Start() AS VOID
    CONST END_OF_BATCH AS INTEGER = -1
    CONST UPPER_LIMIT AS INTEGER = 100

    LET readings AS INTEGER[8] = [72, 118, 65, 90, -1, 55, 80, 40]
    LET accepted AS INTEGER = 0
    LET total AS INTEGER = 0

    FOR EACH reading AS INTEGER IN readings
        IF reading = END_OF_BATCH THEN
            EXIT FOR
        END IF
        IF IsOutOfRange(reading, UPPER_LIMIT) THEN
            PRINT "rejected:", reading
            CONTINUE FOR
        END IF
        PRINT reading, Band(reading)
        total += reading
        accepted++
    END FOR

    IF accepted = 0 THEN
        PRINT "no usable readings"
        RETURN
    END IF

    PRINT "accepted:", accepted
    PRINT "mean:", total / accepted
END FUNCTION
```

Running it with `bni run readings.bn` prints:

```
72 normal
rejected: 118
65 normal
90 high
accepted: 3
mean: 75.66666666666667
```

Every construct here has a job:

* `FOR EACH` walks the readings, because the loop never needs their positions.
* `EXIT FOR` ends the loop at the sentinel. `CONTINUE FOR` skips a rejected reading and keeps the rest of the loop body unindented, just like a guard clause.
* The two helper functions give names to the rules: what counts as out of range, and which band a reading falls into. Thanks to them, the loop reads like a description of the procedure instead of a pile of comparisons.
* The constants `END_OF_BATCH` and `UPPER_LIMIT` do the same for the two important numbers.

Look closely at the final guard. If the sentinel were the very first reading, `accepted` would be 0 and the average would make no sense. The program says so, instead of dividing by zero. And when it does divide, `/` produces a `FLOAT` even though both operands are integers ([chapter 3](03_operators_and_conversions.md#arithmetic)). That is why the average keeps its fractional part.

## Diagnostics Introduced in This Chapter

| Diagnostic | Raised when |
| --- | --- |
| `TYPE_MISMATCH` | A vector literal element or length does not match the declared type; a vector argument has the wrong length; a structure literal has fewer elements than fields; a `FOR EACH` variable, a string index, or an element of a vector parameter is assigned; a destructuring `LET` has the wrong number of bindings. |
| `INDEX_OUT_OF_BOUNDS` | A vector or string index is outside `0` through the length minus one. |
| `INVALID_VECTOR_DIMENSION` | A dimension computed at run time is negative. Zero is allowed: the vector is empty. |
| `DUPLICATE_NAME` | A destructuring `LET` repeats a name or reuses one already declared. |
| `E0101` | Destructuring brackets are written on the left of an ordinary assignment. |

## Summary

* A **vector** holds a fixed number of values of one type, numbered from 0. Its length is part of its type, and every index is checked while the program runs. The length may be zero, and an empty vector needs no special treatment.
* A **structure** holds named fields of different types, and nothing else: no methods, no hidden parts.
* Both are **value types**. Assignment and parameter passing copy them, so two variables never share elements. A function that "changes" one returns a new value.
* An **open parameter** (`INTEGER[]`) accepts a vector of any length, and is safe to pass without copying because parameters are constant.
* `FOR EACH` visits the elements of a vector or the characters of a string when you do not need the position.
* `LEN` counts items; `SIZEOF` counts bytes.
* Strings are read-only sequences of characters.
* Bracket literals build vectors and structures (structures by position). A destructuring `LET` takes them apart again: vectors by position, structures by name.

Every chapter so far has quietly avoided an awkward question: what should a program do when a value it expects simply is not there? A file that does not exist, a number that cannot be parsed, a search that finds nothing. The next chapter faces that question head on.

## References

- Wirth, N. (1971). The Programming Language Pascal. *Acta Informatica*, 1(1), 35–63. https://doi.org/10.1007/BF00264291

---

[Next: Absence, Alternatives and Errors →](07_alternatives_and_errors.md)

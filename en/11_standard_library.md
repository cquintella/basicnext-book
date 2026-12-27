# The Standard Library

[← Previous: Memory](10_memory.md) · [Contents](toc.md)

You now know the whole core language. If you look back, you may notice how *little* it contains. There is no square root, no function to trim spaces from a string, no way to read JSON. All of that lives in the *standard library*: a set of modules whose names begin with `BN`. Each one is an ordinary module, imported with an alias exactly as in [chapter 8](08_modules.md), and nothing from it is available until you import it.

This chapter covers the modules most programs need: `BNMath`, `BNString`, and `BNPallet`, plus the built-in operations for dates and times. The full contract of every module is in the appendices.

## Languages and Their Libraries

A *library* is a collection of code written once and reused by many programs. Every practical language comes with one, and where to draw the line between the language and its library is an important design decision.

A **large core** puts common tools in the language itself. They are always there, with no imports. But every program carries all of them, whether it needs them or not, and changing any of them means changing the language, which is slow and risky.

A **small core with a library** keeps the language itself stable. Each tool in the library can evolve, be replaced, or simply be left out, independently of the others.

Basic Next takes the second path. The core defines types, statements, and `HOST` (the doorway to the operating system). Everything else is a module that a program imports only when it needs it. The set of modules that comes with the toolchain is the *standard library*.

> **Design note: a feature must earn its syntax**
>
> One of Basic Next's design principles reads: *a feature earns new syntax only when a module or capability cannot express it clearly.* Before anything is added to the core language, the question is asked: could this be a module instead? The answer is almost always yes. This keeps the language small enough to learn completely, which is exactly what you have just done in ten chapters. And it means that improving the JSON library, say, never requires changing the language that every program depends on.

## `BNMath`

`BNMath` is the mathematics library. As with every module, you must import it, and you call its members through the alias:

```basic
IMPORT BNMath AS Math
LET root AS FLOAT = Math.SQRT(9.0)
LET rounded AS FLOAT = Math.ROUND(3.14159, 2)
LET lower AS FLOAT = Math.FLOOR(3.9)
```

`BNMath` follows the IEEE 754 standard, the international rulebook for floating-point arithmetic that almost every computer uses. Its functions return `FLOAT` unless they work only on integers. Here is an overview of what it offers (the [BNMath contract](https://github.com/cquintella/bnstd/blob/65788d37594c15264e1c07fd48f88b0a341b5709/language/0.7/bnmath.md) has the full list):

- **Basic and exponential functions:** `ABS`, `MIN`, `MAX`, `SIGN`, `FLOOR`, `CEIL`, `TRUNC`, `ROUND`, `SQRT`, `HYPOT`, `FMA`, `EXP`, `LOG`, `LOG10`, `LOG2`, `POW`.
- **Trigonometry:** `SIN`, `COS`, `TAN`, `ASIN`, `ACOS`, `ATAN`, `ATAN2`.
- **Descriptive statistics:** `MEAN`, `MEDIAN`, `MODE`, `STDEV`, `VARIANCE`, `RANGE`, `QUARTILE1`, `QUARTILE3`; the population forms `PVariance` and `PStdev` (which divide by `n` instead of `n − 1`); `Quantile(values, p)` (R type 7); the shape measures `Skewness`, `Kurtosis` (excess), `PSkewness`, and `PKurtosis`; and `Covariance(x, y)` and `Correlation(x, y)` for two vectors of the same length.
- **Reductions:** `Sum`, `Product`, and `Dot`.
- **Student's t distribution:** `StudentT`, `StudentTPvalue`, and `StudentTQuantile`.
- **Derivatives:** `Derivative` and `DerivativeWith`.
- **Embeddings and neural networks:** `Norm`, `Normalize`, `CosineSimilarity`, `EuclideanDistance`, `Tanh`, `Sigmoid`, `Erf`, `Gelu`, `Softmax`, `LogSumExp`, `MatMul`, `MeanPool`, and `LayerNorm`.
- **Range constants:** `MAX_INTEGER`, `MIN_INTEGER`, `MAX_FLOAT`, `MIN_FLOAT`, and variants for each width.
- **Mathematical constants:** `Pi` and `Euler`, the `FLOAT` values closest to π and e.
- **Integer divisors:** `Gcd` (greatest common divisor) and `Lcm` (least common multiple), on `INT64`.
- **Angles:** `DegreeToRad` and `RadToDegree`.

The rest of this section looks at a few of these more closely, because each one teaches something about computing with numbers.

### Angles

Trigonometric functions work in *radians*, not degrees. A full circle is 2π radians, so 180° is π radians. `DegreeToRad` and `RadToDegree` convert between the two by multiplying by a fixed ratio, π / 180 or 180 / π. Because the ratio is fixed, a program gives exactly the same result with `bni` and with `bnc`, on every platform:

```basic
IMPORT BNMath AS Math

FUNCTION Start() AS VOID
    PRINT Math.Pi, Math.Euler                                // 3.141592653589793 2.718281828459045
    PRINT Math.DegreeToRad(180.0), Math.DegreeToRad(90.0)    // 3.141592653589793 1.5707963267948966
    PRINT Math.RadToDegree(Math.Pi / 4.0)                    // 45.0
END FUNCTION
```

### Greatest Common Divisor and Least Common Multiple

`Gcd` and `Lcm` work on whole numbers. They accept any integer type whose values fit in an `INT64`, and return an exact `INT64`. If the result would be too large for an `INT64`, the program stops with `NUMERIC_OVERFLOW`, rather than giving a wrong answer:

```basic
IMPORT BNMath AS Math

FUNCTION Start() AS VOID
    PRINT Math.Gcd(12, 18), Math.Lcm(4, 6)     // 6 12
    PRINT Math.Gcd(-12, 18), Math.Lcm(0, 5)    // 6 0
END FUNCTION
```

What are they good for? To simplify the fraction 12/18, divide top and bottom by `Gcd(12, 18)`, which is 6, giving 2/3. And if one bus comes every 4 minutes and another every 6, they arrive together every `Lcm(4, 6)` = 12 minutes.

### Statistics and the Problem of Lost Digits

The statistics functions accept a vector or a region of any integer or floating-point type. Integers are converted to `FLOAT` one at a time. A `NAN` anywhere in the data makes the result `NAN`, which is the honest answer: if one value is unknown, the average is unknown too.

Computing an average sounds trivial: add up the values and divide by how many there are. But floating-point numbers hide a trap. A `FLOAT` stores only about 16 significant digits. If you add 1 to 10,000,000,000,000,000 (that is, 10^16), the 1 falls off the end, because there is no room for it, and the sum is still 10^16. Add many small numbers to a large one, and they can all vanish.

`MEAN` avoids this trap by using a *compensated sum*. As it adds, it keeps track of the small amounts that were lost to rounding and adds them back in. Watch the difference:

```basic
IMPORT BNMath AS Math

FUNCTION Start() AS VOID
    LET readings AS FLOAT[4] = [10000000000000000.0, 1.0, -10000000000000000.0, 1.0]
    LET hot AS FLOAT[3] = [20.5, INF, 21.0]
    LET broken AS FLOAT[2] = [INF, -INF]
    PRINT Math.MEAN(readings), Math.MEAN(hot), Math.MEAN(broken)    // 0.5 INF NAN
END FUNCTION
```

The four readings add up to 2, so their mean is 0.5, and that is what `MEAN` returns. A naive left-to-right sum would give a mean of 0.25: the first 1.0 vanishes next to 10^16, and only the last one survives.

Infinities are handled before any adding is done. One `INF` makes the mean `INF`. But `INF` together with `-INF` has no sensible mean, so the result is `NAN`. And if the running sum of finite values grows larger than the largest possible `FLOAT`, the mean becomes `INF` (or `-INF`), so at that extreme the order of the values can matter.

### Sums and Products

`Sum` is the same compensated sum, without dividing by the count. `Product` multiplies all the elements together. `Dot` multiplies two vectors element by element and adds the results; this is the *dot product* from linear algebra. All three return a `FLOAT`, walk the vector in index order, and give exactly the same bits on `bni` and `bnc`.

By mathematical convention, an empty sum is `0.0` and an empty product is `1.0`. (Those are the values that change nothing when you add or multiply by them.) Calling `Dot` with two vectors of different length stops the program with `VECTOR_LENGTH_MISMATCH`.

```basic
IMPORT BNMath AS Math

FUNCTION Start() AS VOID
    LET readings AS FLOAT[4] = [10000000000000000.0, 1.0, -10000000000000000.0, 1.0]
    PRINT Math.Sum(readings)                                          // 2.0
    PRINT Math.Product([2.0, -3.0, 4.0])                              // -24.0
    PRINT Math.Dot([1.0, 2.0, 3.0], [4.0, 5.0, 6.0])                  // 32.0
END FUNCTION
```

Both ones survive in the sum, giving `2.0`. A naive sum of the same values is `1.0`.

### Student's t

Suppose you measure something ten times and get an average. How confident can you be that the true value is close to it? With only a few measurements, the answer comes from *Student's t distribution*, a tool every introductory statistics course teaches. (William Gosset, who invented it in 1908 while working at the Guinness brewery, published under the pen name "Student", hence the name.)

A *t statistic* tells you how many *standard errors* a result is from what a hypothesis predicted. `BNMath` provides three functions to interpret it:

* `StudentT(t, df)` is the probability of getting a value no larger than `t`, from a t distribution with `df` *degrees of freedom* (roughly, the number of measurements minus one).
* `StudentTPvalue(t, df)` is the *two-tailed p-value*: the probability of getting a value at least that far from zero, in either direction.
* `StudentTQuantile(p, df)` goes the other way: it gives the value whose cumulative probability is `p`. The 0.975 quantile is the critical value for a two-sided test at the 5% level.

```basic
IMPORT BNMath AS Math

FUNCTION Start() AS VOID
    PRINT Math.StudentT(1.0, 5.0)                    // 0.8183912661754387
    PRINT Math.StudentTPvalue(1.0, 5.0)              // 0.36321746764912266
    PRINT Math.StudentTQuantile(0.975, INF)          // 1.9599639845400518
END FUNCTION
```

A `df` of 0 or less gives `NAN`, as does a `p` outside 0 to 1. At the edges, `p` of 0, 0.5, and 1 give `-INF`, `0.0`, and `INF`. With infinite degrees of freedom, the t distribution becomes the familiar *normal distribution*, so the last line is the well-known 1.96 from the normal table. All three functions share one implementation, so the interpreter and the compiler print the same digits.

### Derivatives

The *derivative* of a function at a point is its slope there: how fast the result changes when the argument moves a little. `Derivative(f, x)` estimates it from the values of `f` alone, so you pass the function itself ([chapter 5](05_functions.md)):

```basic
IMPORT BNMath AS Math

FUNCTION Cube(x AS FLOAT) AS FLOAT
    RETURN x * x * x
END FUNCTION

FUNCTION Start() AS VOID
    LET slope AS Math.DerivativeResult = Math.Derivative(Cube, 2.0)
    PRINT slope.df, slope.status    // 12.0 0
END FUNCTION
```

The derivative of x³ is 3x², which is 12 at `x = 2`. The result is a `STRUCT`: `df` is the estimate, `error` says how much to trust it, and `status` is 0 when the search converged. `DerivativeWith` takes options as well, such as the tolerance and the side to look at.

### Vectors That Stand for Words

Search engines and language models turn each word or sentence into a vector of numbers, called an *embedding*, so that similar meanings get vectors that point in similar directions. `BNMath` has the functions this needs. The most useful one is `CosineSimilarity`, which is 1 for the same direction, 0 for unrelated ones, and −1 for opposite ones:

```basic
IMPORT BNMath AS Math

FUNCTION Start() AS VOID
    LET cat AS FLOAT[3] = [0.9, 0.1, 0.3]
    LET kitten AS FLOAT[3] = [0.8, 0.2, 0.4]
    LET truck AS FLOAT[3] = [-0.2, 0.9, -0.1]
    PRINT Math.CosineSimilarity(cat, kitten)    // 0.9836443733741067
    PRINT Math.CosineSimilarity(cat, truck)     // -0.13564735326100572
END FUNCTION
```

(These three vectors are invented for the example. Real ones come from a trained model and have hundreds of elements.)

`Norm` gives the length of a vector, `Normalize` a copy of length 1, and `EuclideanDistance` the distance between two. The building blocks of a neural network are there too: `Tanh`, `Sigmoid`, `Erf`, `Gelu`, `Softmax`, `LogSumExp`, `MatMul`, `MeanPool`, and `LayerNorm`.

### Numeric Limits

The largest and smallest values of each numeric type are constants in `BNMath`:

```basic
IMPORT BNMath AS Math

FUNCTION Start() AS VOID
    PRINT Math.MIN_INT32, Math.MAX_INT32    // -2147483648 2147483647
    PRINT Math.MIN_INT64, Math.MAX_INT64
    PRINT Math.MIN_FLOAT, Math.MAX_FLOAT
END FUNCTION
```

Use these names instead of writing the numbers yourself. `Math.MAX_INT32` says what it means, and nobody has to count the digits of `2147483647` to check it.

## `BNString`

The core `STRING` type is deliberately simple: you can join strings, index them, and measure them. For anything more, there is `BNString`. It wraps a `STRING` in an `S.String` object (backed by a native library) that offers searching, trimming, case conversion, splitting into pieces, and strict number parsing:

```basic
IMPORT BNString AS S

FUNCTION Start() AS VOID
    LET text AS S.String = NEW S.String("  Olá,BN  ")
    LET clean AS S.String = text.Trim()
    PRINT clean.ToLower().ToString()      // olá,bn
    PRINT S.ToUpper("água")              // ÁGUA
    PRINT clean.Contains("BN")            // TRUE

    LET parsed AS INTEGER OR INT64 OR FLOAT OR NA = S.ToNumber("10.0")
    IF parsed IS FLOAT THEN
        PRINT "parsed:", parsed           // parsed: 10.0
    END IF

    LET words AS S.Tokenizer OR NULL = clean.Tokenizer(",")
    IF words IS S.Tokenizer THEN
        PRINT words.Next()                // Olá
    END IF
END FUNCTION
```

The main operations:

* `Len` and `Length` count *Unicode characters*, not bytes. "Olá" has three characters, even though "á" takes two bytes in UTF-8.
* `ToLower` and `ToUpper` understand Unicode, so "água" becomes "ÁGUA", accent and all. The module functions `S.ToLower(text)` and `S.ToUpper(text)` do the same on a plain `STRING`, without creating an object.
* `Trim` removes spaces, tabs, and similar ASCII *whitespace* from both ends.
* `Tokenizer` splits a string into *tokens* separated by a given separator, and hands them out one at a time with `Next`. It returns `NULL` if the separator is empty, because "split on nothing" has no sensible meaning.
* `S.ToNumber(text)` and `s.ToNumber()` parse a number strictly. They return `INTEGER` if the text is a whole number that fits in 32 bits, `INT64` for larger whole numbers, `FLOAT` if it has a decimal point or an exponent, and `NA` if the text is not a valid number at all. They do *not* ignore surrounding spaces; call `s.Trim().ToNumber()` if you want that.

Compare `ToNumber` with `VAL` from [chapter 3](03_operators_and_conversions.md). `VAL("abc")` returns 0.0, so you cannot tell a real zero from garbage. `ToNumber("abc")` returns `NA`, and the alternative type forces you to check. When the input comes from a user or a file, that difference matters a great deal.

Look at the test on `words`. `Tokenizer` returns `S.Tokenizer OR NULL`, and the code checks `IS S.Tokenizer`, naming the member it wants to use. Basic Next has no `IS NOT` form, so you always test for the thing you are about to use.

An operation that would produce a string larger than 16 MiB, the host's limit, stops with `ALLOCATION_TOO_LARGE`. `S.String` and `S.Tokenizer` objects follow the ARC rules from [chapter 10](10_memory.md), like any other object.

The full API is in [`language/0.7/bnstring.md`](https://github.com/cquintella/bnstd/blob/8c7aca08b2b485348bc7d4913bee736b266e6233/language/0.7/bnstring.md), and the runnable [`bnstring_tour.bn`](https://github.com/cquintella/bnstd/blob/8c7aca08b2b485348bc7d4913bee736b266e6233/examples/bnstring_tour.bn) shows it in action. Remember that the simple conversions `VAL` and `STR` are part of the core language and need no import.

### Pieces of Text

To keep whole sentences where possible, give `Chunker` a character limit:

```basic
LET pieces AS S.Chunker OR NULL = S.Chunker.New("One. Two. Three.", 10, 0)
IF pieces IS S.Chunker THEN
    PRINT pieces.Next()    // One. Two.
    PRINT pieces.Next()    // Three.
END IF
```

A nonzero overlap carries the last few characters into the next piece. Use
`Position()` after a successful `Next()` to keep the piece's position in the
source, and stop reading when `Next()` gives `EOF`. To keep the pieces and their
source positions in a table, use [`Data.Chunks`](appendix_i_bndata.md#searching-pieces-of-text).

`CharAt` returns a one-character `STRING`; an index outside the string stops
with `INDEX_OUT_OF_BOUNDS`. `Tokenizer.Next` and `Chunker.Next` reserve `EOF`
for the end of their input.

## `BNPallet`


`BNPallet` is the smallest module in the standard library, and it makes an interesting point: a module does not have to contain any code at all. `BNPallet` contains only constants: the named colours of the CSS Color 4 standard, each stored as a `UINT32` in the form `0xRRGGBB` (two hex digits each for red, green, and blue). Where CSS defines two names for the same colour, such as `AQUA` and `CYAN`, or `GRAY` and `GREY`, both are kept, with the same value.

```basic
IMPORT BNPallet AS Color

FUNCTION Start() AS VOID
    LET sky AS UINT32 = Color.SKYBLUE
    LET red AS UINT32 = (sky SHR 16) AND 0xFF
    LET green AS UINT32 = (sky SHR 8) AND 0xFF
    LET blue AS UINT32 = sky AND 0xFF
    PRINT red, green, blue              // 135 206 235
    PRINT Color.AQUA = Color.CYAN       // TRUE
END FUNCTION
```

Here the bitwise operators from [chapter 3](03_operators_and_conversions.md) earn their keep. `sky SHR 16` moves the red byte down to the lowest position, and `AND 0xFF` keeps only that byte, discarding everything above it. The same trick, with different shifts, extracts green and blue.

Because the colours are constants, you can use one anywhere a `UINT32` literal would go, including the colour methods of `HOST.Console` ([chapter 12](12_host.md#hostconsole)). And a misspelled colour name, such as `Color.SKYBLEU`, is a compile-time error rather than a wrong colour on the screen. `BNGraphics` also re-exports `BNPallet` as `Graphics.Color`, so `Graphics.Color.SKYBLUE` works too; programs that only need colour names import `BNPallet` directly.

## Dates and Times

Time is one of the trickiest things a program can handle, and the main reason is that the word "time" means two different things.

An **instant** is a single point on the world's time line, the same everywhere: the moment a message was sent, the moment a payment was made.

**Civil time** is how people in a particular place *name* an instant: a date and a time of day on a calendar, such as 27 October 2026 at 15:30.

The link between the two is a **time zone**: a region that follows one set of rules for how far its clocks are from Coordinated Universal Time (UTC), including the changes for daylight saving time. The same instant is 18:30 in UTC and 15:30 in São Paulo. Worse, on the night a zone moves its clocks forward, a local time such as 02:30 does not exist at all, and on the night it moves them back, 01:30 happens twice.

The safe approach, used by experienced programmers everywhere, is this: store and compare instants as a count from a fixed starting point, and convert to civil time only when showing a value to a person, always naming the time zone. The standard starting point is the *Unix epoch*: 1 January 1970 at 00:00 UTC. The rules of every time zone in the world are kept in the IANA Time Zone Database (IANA, 2026), and Basic Next uses its zone names, such as `America/Sao_Paulo`.

[Chapter 2](02_values_types_and_variables.md#temporal-types) introduced the four temporal types. They build the distinction between instants and civil time right into the type system:

* `TIMESTAMP` is an *instant*. It is an alias for `INT64` that counts milliseconds since the Unix epoch, in UTC. You can do ordinary integer arithmetic on it: adding 60,000 moves it forward one minute.
* `DATE` is a *calendar date*, such as `2026-10-27`.
* `TIME` is a *time of day*, such as `15:30:00.000`.
* `TIMEZONE` is an IANA *zone name*, such as `America/Sao_Paulo` or `UTC`.

None of these types has a literal form. You build a value from its standard text form, which is checked while the program runs. Every conversion between an instant and a local date or time requires a time zone:

```basic
FUNCTION Start() AS VOID
    LET day AS DATE = Date.Parse("2026-10-27")
    LET clock AS TIME = Time.Parse("15:30:00.000")
    LET zone AS TIMEZONE = TimeZone.Parse("America/Sao_Paulo")
    LET stamp AS TIMESTAMP = Timestamp.FromLocal(day, clock, zone)

    PRINT day, clock                        // 2026-10-27 15:30:00.000
    PRINT stamp                             // 1793125800000
    PRINT Timestamp.Format(stamp)           // 2026-10-27T18:30:00.000Z
    PRINT Timestamp.AtZone(stamp, zone)     // 2026-10-27T15:30:00.000-03:00
    PRINT TimeZone.Offset(zone, stamp)      // -10800
END FUNCTION
```

Follow the example. We start from civil time: a date, a time of day, and a zone. `Timestamp.FromLocal` combines them into an instant. `Timestamp.Format` shows that instant in UTC, using the international RFC 3339 format (the `Z` at the end means UTC). `Timestamp.AtZone` shows it as local time in São Paulo, with the offset `-03:00`. And `TimeZone.Offset` gives that offset in seconds: −10,800 seconds is −3 hours.

> **Design note: why must every conversion name a zone?**
>
> Many libraries have a "local time" that quietly uses whatever time zone the computer happens to be set to. That works on your laptop, and then the program runs on a server in another country, or in a container set to UTC, and every time is off by a few hours. Basic Next has no hidden default zone. If a conversion needs a zone, you pass one, and the reader can see which. This is the principle of *explicit contracts* applied to one of the most error-prone areas in programming.

A few more details:

* `Date.Parse`, `Time.Parse`, `TimeZone.Parse`, and `Timestamp.Parse` stop the program with `INVALID_DATE`, `INVALID_TIME`, `INVALID_TIMEZONE`, or `PARSE_ERROR` when the text is not valid.
* `TimeZone.Offset` and `TimeZone.IsDST` answer questions about a zone's rules at a given instant, including daylight saving time.
* These functions are built in and need no import. The UTC calendar helpers (`TODATE`, `TOTIME`, `TOHOUR`, `TOWEEKDAY`) are in `BNMath`.
* The *current* time comes from `HOST.Clock` ([chapter 12](12_host.md)), because reading the clock means asking the operating system.

The full contract is in [`temporal.md`](https://github.com/cquintella/BasicNext/blob/v0.7.6/language/0.7/temporal.md).

## Other Modules

The remaining modules each have their own appendix:

* `BNJson`: reading, building, and writing JSON, with limits on size and depth ([Appendix F](appendix_f_bnjson.md)).
* `BNLog`: structured logging for applications and web servers ([Appendix G](appendix_g_bnlog.md)).
* `BNWeb`: HTTP client and server, routes, cookies, sessions, and static files ([Appendix H](appendix_h_bnweb.md); introduced in [chapter 14](14_networking.md)).
* `BNData`: CSV files and tables of data ([Appendix I](appendix_i_bndata.md)).
* `BNSqlite`: embedded SQLite databases ([Appendix J](appendix_j_bnsqlite.md)).
* `BNCrypto`: hashes, keys (generated, imported, and securely wiped), authenticated encryption, and digital signatures ([Appendix K](appendix_k_bncrypto.md)).
* `BNFfi`: calling libraries written in C ([Appendix L](appendix_l_bnffi.md)).
* `BNDispatch`: queues, tasks, and synchronization ([Appendix M](appendix_m_bndispatch.md); introduced in [chapter 15](15_concurrency.md)).
* `BNCompress`: DEFLATE, Gzip, and ZIP archives ([Appendix N](appendix_n_bncompress.md)).

All of them follow the same conventions, described in [Appendix E](appendix_e_external_modules.md). Once you have learned one, the others will feel familiar.

## Diagnostics Introduced in This Chapter

| Diagnostic | Raised when |
| --- | --- |
| `NUMERIC_OVERFLOW` | `Gcd` or `Lcm` produce a result that does not fit `INT64`. |
| `VECTOR_LENGTH_MISMATCH` | `Dot`, `CosineSimilarity`, or another function of two vectors gets different lengths, or `MatMul` gets sizes that do not match its vectors. |
| `ALLOCATION_TOO_LARGE` | A `BNString` operation would produce a string exceeding the 16 MiB host string limit. |
| `INVALID_DATE`, `INVALID_TIME`, `INVALID_TIMEZONE`, `PARSE_ERROR` | Temporal text does not match its standard form. |

## Summary

* The core language is small on purpose. Everything else lives in `BN*` modules, each imported with an alias.
* `BNMath` provides IEEE 754 mathematics, statistics with compensated sums, Student's t, derivatives, functions for embeddings, numeric limits, and constants such as `Pi`. Its results are identical under the interpreter and the compiler.
* `BNString` adds searching, trimming, Unicode case conversion, tokenizing, and strict number parsing with `ToNumber`.
* `BNPallet` shows that a module can consist of constants alone.
* Dates and times separate *instants* (`TIMESTAMP`) from *civil time* (`DATE`, `TIME`). They have no literals, and every conversion between the two names its time zone.
* The remaining modules, from JSON to SQLite and cryptography, are documented in the appendices.

The next chapter turns from libraries written in Basic Next to the services that only the host, the operating system itself, can provide.

## References

- IANA (2026). *Time Zone Database*. Internet Assigned Numbers Authority. Continuously updated; accessed October 2026. https://www.iana.org/time-zones

---

[Next: The HOST →](12_host.md)

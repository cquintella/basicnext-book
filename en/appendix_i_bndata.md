# Appendix I: BNData

[← Previous: Appendix H: BNWeb](appendix_h_bnweb.md) · [Contents](toc.md)

A great deal of real-world data comes as a table: rows of records, columns of fields. A spreadsheet of sales, a list of sensor readings, an export from a database. `BNData` is the standard module for working with such tables in Basic Next. It is not part of the core language, so you import it explicitly:

```basic
IMPORT BNData AS Data
IMPORT HOST.FileSystem AS FS
```

The two modules split the work. `HOST.FileSystem` moves raw bytes and text in and out of files; it knows nothing about rows or columns. `BNData` gives that text a structure, centred on one class, `Data.DataFrame`. This follows the layering of Chapter 17: the host layer does I/O, and a library above it adds meaning.

## CSV Reading and Writing

CSV (comma-separated values) is the oldest and simplest table format: one record per line, fields separated by a comma. It is also less simple than it looks. Many countries use the comma as a decimal point, so their spreadsheets separate fields with a semicolon instead. A field can itself contain the separator, and must then be quoted. That is why you should use a real CSV reader instead of splitting lines by hand.

`BNData` does not open files itself. It takes a file handle that you opened with `HOST.FileSystem`:

```basic
LET file AS FS.File OR Error = FS.Open("sales.csv", FS.READ)
IF file IS Error THEN
    RETURN
END IF

// Read CSV with headers and semicolon separator
LET table AS Data.DataFrame OR Error = Data.ReadCSV(file, TRUE, ";")
file.Close()
RELEASE file

IF table IS Error THEN
    PRINT "CSV Error: " + table.Message
    RETURN
END IF
```

The arguments of `ReadCSV` are the file, whether the first line holds column names (`TRUE`), and the separator (`";"`). Notice that the file is closed and released as soon as we are done with it, before we even look at the result. The table is now in memory and no longer needs the file.

Why not let `BNData` open the file by name? Because then the module would need permission to touch the file system on its own. Taking a handle keeps the capability in your hands: the code that opens a file is the code that decides which file. It also means the same `ReadCSV` works on any handle the host can give you.

Writing a DataFrame back to disk is the mirror image:

```basic
LET outFile AS FS.File OR Error = FS.Open("output.csv", FS.WRITE)
IF outFile IS Error THEN
    RETURN
END IF

LET status AS VOID OR Error = Data.WriteCSV(outFile, table, TRUE, ",")
outFile.Close()
RELEASE outFile
```

## The `Data.DataFrame` Class

A `Data.DataFrame` is an in-memory table. The name comes from the R language, and later from Python's pandas library, where data frames became the everyday tool of data analysis.

The important word is *columnar*. A data frame stores each column as one vector of a single type, and every column has the same number of rows. Why columns and not rows? Because most questions about a table are about a column: "what is the average price?", "how many ages are missing?". Keeping a column's values together, all of one type, makes those questions fast and makes the types checkable.

### Creating and Populating Columns

You can build a DataFrame in code from fixed-size vectors, one column at a time:

```basic
LET df AS Data.DataFrame = NEW Data.DataFrame()

LET names AS STRING[3] = ["Alice", "Bob", "Charlie"]
LET ages AS INTEGER[3] = [25, 30, 35]

df.AddStringColumn("Name", names)
df.AddIntegerColumn("Age", ages)

PRINT "Rows:", df.RowCount()
PRINT "Cols:", df.ColumnCount()

RELEASE df
```

A DataFrame owns memory outside the ordinary value system, so you release it with `RELEASE` when you are done (see Chapter 10).

### Statistics and Conversions

A CSV file is text, and `ReadCSV` does not guess. Every value it reads is stored as a `STRING`. To compute numeric statistics you must convert the column explicitly:

```basic
LET conv AS VOID OR Error = table.ConvertToFloat("Price")
IF NOT (conv IS Error) THEN
    LET avgPrice AS FLOAT OR Error = table.Mean("Price")
    PRINT "Average Price:", avgPrice
END IF
```

> **Design note: why doesn't ReadCSV guess the types?**
> Spreadsheet programs famously guess, and they guess wrong. Gene names such as `MARCH1` have been silently turned into dates, phone numbers lose their leading zeros, and long ID numbers become rounded floats. Scientists have had to rename genes because of it. Basic Next follows its rule of *explicit contracts*: the reader keeps the text, and you say which column is a number. A conversion that fails returns an `Error` at that line, instead of corrupting your data silently.

### Missing data: `NA` versus `NAN`

Real tables have holes. A sensor was offline, a customer skipped a question. An empty cell becomes `NA`, which means "no value here". The column statistics simply leave `NA` cells out. A column made only of `NA` cells counts as empty: its `Mean` is `NAN` and its `Min` is an `Error`.

Do not confuse `NA` with `NAN`. They sound alike, but they mean different things:

- `NA` (*not available*) means the datum is **missing**. We do not know it.
- `NAN` (*not a number*) is a real floating-point value, the result of a computation such as `0.0 / 0.0`. We know it, and it is undefined.

Because a `NAN` is a value, a `NAN` cell still makes the statistic `NAN`, as in `BNMath`. A missing cell does not.

```basic
IMPORT BNData AS Data

FUNCTION Start() AS VOID
    LET text AS STRING[3] = ["1", "", "3"]
    LET table AS Data.DataFrame = NEW Data.DataFrame()
    table.AddStringColumn("x", text)
    table.ConvertToFloat("x")
    PRINT table.Mean("x"), table.Min("x")    // 2.0 1.0
    RELEASE table
END FUNCTION
```

The mean of `1` and `3` is `2.0`; the empty cell was left out, not counted as zero. Counting it as zero would have given `1.33`, a wrong answer that looks perfectly plausible.

Three methods work on the missing cells directly:

- `CountNA` counts them in one column.
- `DropNA` returns a new frame without the rows that have any missing cell.
- `FillNA` replaces them in a numeric column with a value you choose, keeping the column's type (so an `INTEGER` column needs a whole number).

```basic
IMPORT BNData AS Data

FUNCTION Start() AS VOID
    LET text AS STRING[4] = ["10", "", "30", ""]
    LET table AS Data.DataFrame = NEW Data.DataFrame()
    table.AddStringColumn("x", text)
    table.ConvertToFloat("x")
    PRINT table.CountNA("x")           // 2
    LET complete AS Data.DataFrame OR Error = table.DropNA()
    IF complete IS Data.DataFrame THEN
        PRINT complete.RowCount()      // 2
        RELEASE complete
    END IF
    table.FillNA("x", 0.0)
    PRINT table.CountNA("x"), table.Mean("x")    // 0 10.0
    RELEASE table
END FUNCTION
```

Which to use is a question about your data, not about the language. Dropping rows is honest but loses information. Filling with zero keeps every row but changes the statistics: after `FillNA`, the mean falls from `20.0` to `10.0`. `BNData` gives you the tools and leaves the decision to you.

Remember that `DropNA` returns a *new* frame. Every `Data.DataFrame` instance, including ones returned by methods, must be released with `RELEASE` when no longer needed.

## Searching Pieces of Text

Search the pieces of `notes.txt` and print the source position of the best
match. This example's model makes a two-number vector from the length of
each piece.

```basic
IMPORT BNData AS Data

CLASS LengthModel IMPLEMENTS Data.Embedder
    PUBLIC FUNCTION CONSTRUCTOR()
    END FUNCTION

    PUBLIC FUNCTION Model() AS STRING
        RETURN "length-example"
    END FUNCTION

    PUBLIC FUNCTION Size() AS INTEGER
        RETURN 2
    END FUNCTION

    PUBLIC FUNCTION Embed(texts AS STRING[], vectors AS POINTER TO FLOAT[]) AS VOID OR Error
        FOR i AS INTEGER = 0 TO LEN(texts) - 1
            vectors[2 * i] = LEN(texts[i]) AS FLOAT
            vectors[2 * i + 1] = 1.0
        END FOR
    END FUNCTION
END CLASS

FUNCTION Start() AS VOID
    LET pieces AS Data.DataFrame OR Error = Data.Chunks("notes.txt", "One. Longer.", 7, 0)
    IF pieces IS Error THEN
        PRINT pieces.Message
        RETURN
    END IF

    LET model AS LengthModel = NEW LengthModel()
    LET added AS VOID OR Error = Data.Embed(pieces, "text", "shape", model)
    IF added IS Error THEN
        PRINT added.Message
        RETURN
    END IF

    LET query AS FLOAT[2] = [5.0, 1.0]
    LET found AS Data.DataFrame OR Error = Data.Nearest(pieces, "shape", query, model.Model(), 1)
    IF found IS Error THEN
        PRINT found.Message
        RETURN
    END IF

    PRINT found.GetInteger(0, "position")
END FUNCTION
```

`Chunks` produces the columns `source`, `position`, and `text`. Each position
counts Unicode scalar values from zero. `Embed` calls the program's model in
batches and adds the vector column `shape` and the model column `shape_model`
together. The model writes each vector at the offset `i * Size()` in the output
region. If a row has missing text, both new cells are `NA`.

`Nearest` compares the query against the vectors from the named model. It
returns a table with the original columns and a `score` column, highest
cosine similarity first. Equal scores keep the order of the source table.
Each vector column has a fixed size and stores its values as `FLOAT32`.
### Keeping a Frame in SQLite

A `Data.TableStore` holds named frames outside the program. With a
BNSqlite connection, `SaveTable` creates or replaces a table,
`AppendTable` adds rows of the same shape, and `LoadTable` restores the
frame. `ColumnType` reports the declared type even when a column is empty.
The store's `Nearest` searches the persisted vectors and returns the
selected rows with their cosine scores.


---

[Next: Appendix J: BNSqlite →](appendix_j_bnsqlite.md)

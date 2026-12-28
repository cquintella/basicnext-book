# Appendix J: BNSqlite

[← Previous: Appendix I: BNData](appendix_i_bndata.md) · [Contents](toc.md)

A *relational database* stores data in tables and lets you ask questions about them in SQL, the query language invented at IBM in the 1970s. Most databases, such as PostgreSQL or MySQL, are *servers*: a separate program that you install, start, and connect to over the network. SQLite, written by D. Richard Hipp in 2000, took a different path. It is a library. The whole database engine lives inside your program, and the whole database is one ordinary file. There is nothing to install and nothing to administer. That is why SQLite is probably the most widely deployed database in the world: it is inside every phone and every web browser.

`BNSqlite` is the Basic Next module for SQLite. Its native provider bundles
the SQLite engine, which runs in the same process as your program.

A query returns a `BNData.DataFrame`. Import `BNData` to name that type in
the code that consumes the rows:

```basic
IMPORT BNData AS Data
IMPORT BNSqlite AS Sqlite
```

Opening a connection and running statements through `Exec` require only the
`BNSqlite` import.

The normative language specification is [`language/0.7/bnsqlite.md`](https://github.com/cquintella/bnstd/blob/65788d37594c15264e1c07fd48f88b0a341b5709/language/0.7/bnsqlite.md).

---

## Connection Openers and Options

Before you can run SQL, you need a *connection*: an open link between your program and one database file. `BNSqlite` has three ways to open one. They differ in a single question: what should happen if the file does not exist, and may the program write to it? Each returns `Sqlite.Connection OR Error`, because opening a file can always fail.

| Function | File missing | Can write |
| --- | --- | --- |
| `Sqlite.Open` | creates it | yes |
| `Sqlite.OpenExisting` | `FILE_NOT_FOUND` | yes |
| `Sqlite.OpenReadOnly` | `FILE_NOT_FOUND` | no |

### Sqlite.Open

`Sqlite.Open(path AS STRING) AS Sqlite.Connection OR Error`

Opens a database file for reading and writing. If the file does not exist, SQLite creates it.

```basic
IMPORT BNData AS Data
IMPORT BNSqlite AS Sqlite

FUNCTION Start() AS INTEGER
    LET conn AS Sqlite.Connection OR Error = Sqlite.Open("analytics.db")
    IF conn IS Error THEN
        PRINT "Failed to open database:", conn.Code, conn.Message
        RETURN 1
    END IF

    // Connection is ready for reads and writes
    LET res AS VOID OR Error = conn.Close()
    RETURN 0
END FUNCTION
```

#### In-Memory Databases (`:memory:`)

If you pass the special string `":memory:"` instead of a file name, you get a temporary, private database that lives only in memory:

```basic
LET memConn AS Sqlite.Connection OR Error = Sqlite.Open(":memory:")
```

* The database exists only inside the process. Nothing is written to disk.
* Data persists across operations on the same connection.
* Each call to `Sqlite.Open(":memory:")` creates a separate, independent database. Two connections never see each other's data.
* Closing the connection (`Close()`) destroys the database at once and frees its memory.

In-memory databases are excellent for tests: every test starts with a clean, empty database and leaves nothing behind.

### Sqlite.OpenReadOnly

`Sqlite.OpenReadOnly(path AS STRING) AS Sqlite.Connection OR Error`

Opens an existing database file in read-only mode.

* If the file does not exist, `OpenReadOnly` fails at once with `Sqlite.FILE_NOT_FOUND` (1).
* Any attempt to change data (`CREATE`, `INSERT`, `UPDATE`, `DELETE`) fails with `Sqlite.READ_ONLY` (7).

```basic
LET roConn AS Sqlite.Connection OR Error = Sqlite.OpenReadOnly("reference_data.db")
IF roConn IS Error THEN
    IF roConn.Code = Sqlite.FILE_NOT_FOUND THEN
        PRINT "Database file does not exist."
    END IF
    RETURN 1
END IF

// Queries succeed
LET df AS Data.DataFrame OR Error = roConn.Query("SELECT * FROM lookup;")

// Mutations fail with READ_ONLY (7)
LET writeAttempt AS VOID OR Error = roConn.Exec("DELETE FROM lookup;")
IF writeAttempt IS Error THEN
    PRINT "Write blocked:", writeAttempt.Code = Sqlite.READ_ONLY
END IF

LET res AS VOID OR Error = roConn.Close()
```

Use it whenever a program only needs to read. It is the database version of the principle of least privilege: if a bug or an attacker makes the program try to delete rows, the connection itself refuses.

### Sqlite.OpenExisting

`Sqlite.OpenExisting(path AS STRING) AS Sqlite.Connection OR Error`

Opens an existing database file for reading and writing, but never creates one.

* If the file does not exist, `OpenExisting` fails with `Sqlite.FILE_NOT_FOUND` (1).
* If the file exists, it is opened with read and write permission.

```basic
LET db AS Sqlite.Connection OR Error = Sqlite.OpenExisting("production.db")
IF db IS Error THEN
    PRINT "Database missing, refusing to create new file:", db.Message
    RETURN 1
END IF

LET res AS VOID OR Error = db.Close()
```

Why is this useful? With `Open`, a typo in the path (`prodution.db`) does not fail. It silently creates a new, empty database, and your program then reports "no customers found" instead of an error. `OpenExisting` turns that typo into an immediate, clear failure.

---

## Connection Methods

Once you have a `Sqlite.Connection`, its methods let you run statements, read results, group changes into transactions, and close the connection.

### Exec

`conn.Exec(sql AS STRING) AS VOID OR Error`

Runs one SQL statement that does not return rows. There are two families of such statements:

* DDL (Data Definition Language) changes the *shape* of the database: `CREATE TABLE`, `CREATE INDEX`, `DROP TABLE`, `ALTER TABLE`, and so on.
* DML (Data Manipulation Language) changes the *contents*: `INSERT`, `UPDATE`, `DELETE`.

Two rules apply:

* **One statement per call.** Text with several statements separated by semicolons (`;`) returns `Sqlite.MISUSE` (12).
* **No `SELECT`.** Running a `SELECT` through `Exec` returns `Sqlite.MISUSE` (12). Use `Query` instead.

```basic
LET okCreate AS VOID OR Error = conn.Exec("CREATE TABLE metrics (id INT PRIMARY KEY, key TEXT, val FLOAT);")
IF okCreate IS Error THEN
    PRINT "DDL failed:", okCreate.Message
    RETURN 1
END IF

LET okInsert AS VOID OR Error = conn.Exec("INSERT INTO metrics VALUES (1, 'cpu_load', 0.42);")
IF okInsert IS Error THEN
    PRINT "Insert failed:", okInsert.Message
    RETURN 1
END IF
```

> **Design note: why one statement per call, and why split Exec from Query?**
> The one-statement rule closes the door on a classic attack, *SQL injection*. If a program builds SQL by gluing in text a user typed, a user can type `x'; DROP TABLE metrics; --` and smuggle in a second statement. With one statement per call, that second statement is rejected. (It is still your job never to glue untrusted text into SQL: an injected condition inside one statement can do damage too.) Splitting `Exec` from `Query` gives each function one precise return type: `Exec` returns nothing or an error, `Query` returns a table or an error. A function that returned "maybe a table, maybe a row count" would push that uncertainty onto every caller.

### Query

`conn.Query(sql AS STRING) AS Data.DataFrame OR Error`

Runs one `SELECT` statement and returns the result directly as a `BNData.DataFrame`:

* **Column names.** The DataFrame columns are named after the SQL columns or their aliases (`AS label`).
* **Types.** Each SQL type maps to a DataFrame column type:
  * SQL `INTEGER` maps to DataFrame `INTEGER` columns.
  * SQL `REAL` / `FLOAT` maps to DataFrame `FLOAT` columns.
  * SQL `TEXT` maps to DataFrame `STRING` columns.
  * SQL `BLOB` (raw bytes) maps to DataFrame `STRING` columns, written as lowercase hexadecimal.
  * SQL `NULL` maps to the DataFrame missing value `NA`. This is a natural match: both mean "no value here".
* **No changes.** Calling `Query` with a statement that is not a query (`INSERT`, `UPDATE`, `CREATE`, and so on) returns `Sqlite.MISUSE` (12). Use `Exec` instead.

```basic
LET df AS Data.DataFrame OR Error = conn.Query("SELECT id, key, val FROM metrics ORDER BY id ASC;")
IF df IS Error THEN
    PRINT "Query failed:", df.Message
    RETURN 1
END IF

PRINT "Rows returned:", df.RowCount()
PRINT "Columns returned:", df.ColumnCount()

FOR i AS INTEGER = 0 TO df.RowCount() - 1
    LET rowId AS INTEGER OR NA OR Error = df.GetInteger(i, "id")
    LET rowKey AS STRING OR NA OR Error = df.GetString(i, "key")
    LET rowVal AS FLOAT OR NA OR Error = df.GetFloat(i, "val")
    PRINT "Row", i, ":", rowId, rowKey, rowVal
NEXT i
```

Look at the type of each cell: `INTEGER OR NA OR Error`. The type tells you everything that can come back. The cell may hold a number, it may be `NULL` in the database, or the request itself may be wrong (a bad row index or column name). The compiler will not let you forget the second and third cases.

### Transactions: Begin, Commit, and Rollback

A *transaction* groups several changes so that they happen all together or not at all. The classic example is a bank transfer: take 100 from account A, add 100 to account B. If the program crashes between the two statements, money has vanished. Inside a transaction, the database guarantees that either both changes are saved or neither is.

You start a transaction with `Begin`, make your changes, and then end it with one of two calls:

- `Commit` makes every change permanent.
- `Rollback` throws every change away, as if it never happened.

### Begin

`conn.Begin() AS VOID OR Error`

Starts a transaction. Changes made after `Begin()` are not saved until `Commit()` is called. Calling `Begin()` while a transaction is already active returns `Sqlite.MISUSE` (12).

```basic
LET tx AS VOID OR Error = conn.Begin()
IF tx IS Error THEN
    PRINT "Could not start transaction:", tx.Message
    RETURN 1
END IF
```

### Commit

`conn.Commit() AS VOID OR Error`

Saves every change made inside the active transaction. Calling `Commit()` without an active transaction returns `Sqlite.MISUSE` (12).

```basic
LET res AS VOID OR Error = conn.Commit()
IF res IS Error THEN
    PRINT "Commit failed:", res.Message
    RETURN 1
END IF
```

### Rollback

`conn.Rollback() AS VOID OR Error`

Cancels the active transaction and discards every change made since `Begin()`. Calling `Rollback()` without an active transaction returns `Sqlite.MISUSE` (12).

```basic
LET res AS VOID OR Error = conn.Begin()
res = conn.Exec("INSERT INTO metrics VALUES (99, 'bad_sample', -1.0);")

// Revert mutation
res = conn.Rollback()

// Verification shows table unchanged
LET checkDf AS Data.DataFrame OR Error = conn.Query("SELECT COUNT(*) AS c FROM metrics WHERE id = 99;")
```

Why is a mismatched `Commit` or `Rollback` an error instead of being quietly ignored? Because it means the program's idea of where it is differs from the database's. A `Commit` with no transaction usually means that an earlier `Begin` failed, or that two parts of the program both think they own the transaction. Reporting it right away shows you the bug.

### Changes

`conn.Changes() AS INTEGER`

Returns the number of rows inserted, updated, or deleted by the most recent DML statement (`INSERT`, `UPDATE`, `DELETE`) on this connection. It returns `0` if no DML has run, and on closed connections.

```basic
LET res AS VOID OR Error = conn.Exec("UPDATE metrics SET val = 0.5 WHERE val < 0.5;")
PRINT "Updated rows:", conn.Changes()
```

This is how you tell "the update worked and changed nothing" from "the update changed 300 rows". Both are successes for `Exec`.

### LastInsertRowId

`conn.LastInsertRowId() AS INTEGER`

Every ordinary SQLite table has a hidden integer key called the *rowid*. This method returns the rowid of the most recent successful `INSERT` on this connection. It is how you learn the identifier the database just gave to a new record.

```basic
LET res AS VOID OR Error = conn.Exec("INSERT INTO metrics (key, val) VALUES ('temp', 21.5);")
PRINT "Inserted row ID:", conn.LastInsertRowId()
```

### Close

`conn.Close() AS VOID OR Error`

Closes the connection and releases the operating system file handles and the memory SQLite was using.

* After a connection is closed, every method (`Exec`, `Query`, `Begin`, `Commit`, `Rollback`, `Close`) returns `Sqlite.CLOSED` (13).
* Calling `Close()` twice on the same connection also returns `Sqlite.CLOSED` (13).
* A connection you forget to close is closed safely when the last reference to it goes away. Still, close it yourself: it releases the file at a moment you choose, and only an explicit `Close` can report an error to you.

```basic
LET closeStatus AS VOID OR Error = conn.Close()
IF closeStatus IS Error THEN
    PRINT "Failed to close:", closeStatus.Message
END IF
```

---

## Storing and Searching a DataFrame

The [complete search example](https://github.com/cquintella/bnstd/blob/main/examples/bndata_search.bn)
takes a database path. It splits text, embeds the pieces, saves the frame,
closes the database, and opens it again to find the closest piece. Pass a
path for an example database because `SaveTable` replaces a table named
`pieces` in that database.

    bni run bndata_search.bn -- notes.sqlite

In SQLite, a vector column is declared `VECTOR BLOB(n)`, where `n` is the
number of coordinates. The bytes are little-endian `FLOAT32` values.
BNSqlite retains the declared width when a query returns no rows. A
database opened for read-only search needs the metadata created during
vector use.

The search compares vectors from one model. It returns the same cosine
scores as `Data.Nearest` and reads full rows only for the results. A
failed `SaveTable` or `AppendTable` rolls back that operation inside the
caller's transaction.

## Common Errors, Causes, and Resolutions

When something goes wrong, the error tells you a great deal, if you read it. Every runtime error returned by `BNSqlite` carries four fields:

* `.Code`: an `INTEGER` equal to one of the 16 exported `Sqlite.*` constants. Programs test this.
* `.Operation`: the full name of the operation that failed (for example, `"BNSqlite.Connection.Exec"`).
* `.Message`: a description for humans.
* `.Cause`: the underlying reason reported by SQLite or by the operating system.

Test `.Code` in your program, and show `.Message` and `.Cause` to the person who has to fix the problem. The rest of this section is a reference: for each error, what you see, why it happens, and what to do.

### Naming the Result of a Query

`Data.DataFrame` is unknown until you import `BNData AS Data`. Add the import
in the file that declares a binding with the query result type:

```basic
IMPORT BNData AS Data
IMPORT BNSqlite AS Sqlite
```

### Code 1: FILE_NOT_FOUND

* Symptom: `conn.Code = Sqlite.FILE_NOT_FOUND` (1).
* Cause: `Sqlite.OpenReadOnly` or `Sqlite.OpenExisting` was called on a file path that does not exist on disk.
* Resolution: Verify the file path before opening, ensure preceding deployment steps created the file, or use `Sqlite.Open(path)` if automatic database creation is intended.

### Code 2: ACCESS_DENIED

* Symptom: `conn.Code = Sqlite.ACCESS_DENIED` (2).
* Cause: Operating system filesystem permissions deny read or write access to the database file or its parent directory.
* Resolution: Check filesystem ownership and permissions on the database file and its containing folder (e.g. `chmod 644 app.db` or ensuring write access to the parent folder for WAL journal files).

### Code 3: POLICY_DENIED

* Symptom: `conn.Code = Sqlite.POLICY_DENIED` (3).
* Cause: The path violates the active Basic Next HOST execution policy or sandboxing rules:
  * Attempting to access paths outside permitted read/write filesystem roots.
  * Attempting directory traversal using parent path segments (`..`).
  * Supplying path strings containing null bytes (`\0`).
* Resolution: Keep database paths inside the permitted project directory roots and use normalized paths without `..` traversal components.

### Code 4: CORRUPT

* Symptom: `conn.Code = Sqlite.CORRUPT` (4).
* Cause: The SQLite file header or database pages are malformed, partially overwritten, or truncated.
* Resolution: Restore the database from backup, or run SQLite recovery utilities (`sqlite3 app.db ".recover"`).

### Code 5: BUSY

* Symptom: `conn.Code = Sqlite.BUSY` (5).
* Cause: Another process or thread holds an exclusive lock on the database file, and the lock was not released before the 5000ms busy timeout expired.
* Resolution: Ensure concurrent transactions are brief, avoid holding open transactions across long-running operations, or enable SQLite WAL mode (`PRAGMA journal_mode=WAL;`). In WAL (write-ahead log) mode, readers no longer block the writer, and the writer no longer blocks readers.

### Code 6: LOCKED

* Symptom: `conn.Code = Sqlite.LOCKED` (6).
* Cause: A table or schema conflict occurred within the same database connection (for example, attempting to drop a table while a query is reading from it).
* Resolution: Ensure queries are completed and their result DataFrames evaluated before executing schema modifications on the same connection.

### Code 7: READ_ONLY

* Symptom: `conn.Code = Sqlite.READ_ONLY` (7).
* Cause: Attempting to execute a modifying statement (`INSERT`, `UPDATE`, `DELETE`, `CREATE TABLE`) on a connection opened with `Sqlite.OpenReadOnly`.
* Resolution: If mutations are required, open the connection with `Sqlite.Open` or `Sqlite.OpenExisting`.

### Code 8: SYNTAX_ERROR

* Symptom: `conn.Code = Sqlite.SYNTAX_ERROR` (8).
* Cause: The SQL statement contains a typo, unrecognized keyword, unmatched quotation mark, or invalid SQL grammar.
* Resolution: Check the `.Message` and `.Cause` fields for exact error details from the SQLite parser. Verify SQL syntax against standard SQLite3 grammar.

### Code 9: SCHEMA_ERROR

* Symptom: `conn.Code = Sqlite.SCHEMA_ERROR` (9).
* Cause: The query or statement references a table, view, or column name that does not exist in the database schema.
* Resolution: Verify table and column spelling. Ensure migration and `CREATE TABLE` scripts ran successfully prior to querying.

### Code 10: CONSTRAINT_VIOLATION

* Symptom: `conn.Code = Sqlite.CONSTRAINT_VIOLATION` (10).
* Cause: The executed statement violated an integrity constraint:
  * `UNIQUE` or `PRIMARY KEY` violation (duplicate key).
  * `NOT NULL` violation (inserting `NULL` into a non-nullable column).
  * `CHECK` constraint failure.
  * `FOREIGN KEY` constraint failure.
* Resolution: Validate records before insertion, handle duplicate key conflicts using `INSERT OR REPLACE` or `ON CONFLICT DO UPDATE`, or handle `Sqlite.CONSTRAINT_VIOLATION` conditionally in your Basic Next error recovery logic.

### Code 11: TYPE_MISMATCH

* Symptom: `conn.Code = Sqlite.TYPE_MISMATCH` (11).
* Cause: SQLite datatype mismatch occurred during execution or schema enforcement.
* Resolution: Ensure types supplied in SQL literals match the expected column affinities in the schema.

### Code 12: MISUSE

* Symptom: `conn.Code = Sqlite.MISUSE` (12).
* Cause: Common misuse patterns include:
  * Calling `conn.Exec` with a `SELECT` statement.
  * Calling `conn.Query` with an `INSERT`, `UPDATE`, or DDL statement.
  * Passing multiple SQL statements separated by semicolons (`;`) in a single call.
  * Calling `conn.Commit` or `conn.Rollback` when no transaction was opened with `conn.Begin`.
  * Calling `conn.Begin` while a transaction is already active.
* Resolution:
  * Use `Query` for statements that yield rows, and `Exec` for statements that do not.
  * Execute statements one at a time.
  * Ensure `Begin`, `Commit`, and `Rollback` pairs match exactly.

### Code 13: CLOSED

* Symptom: `conn.Code = Sqlite.CLOSED` (13).
* Cause: Attempting to call `Exec`, `Query`, `Begin`, `Commit`, `Rollback`, or `Close` on a connection handle that has already been closed.
* Resolution: Do not access connection variables after calling `conn.Close()`. Check connection status or remove redundant `Close()` calls.

### Code 14: LIMIT_EXCEEDED

* Symptom: `conn.Code = Sqlite.LIMIT_EXCEEDED` (14).
* Cause: An SQL statement exceeded engine limits (e.g. statement length, number of joined tables, or maximum column count).
* Resolution: Simplify overly complex SQL statements or split queries into manageable chunks.

### Code 15: IO_FAILED

* Symptom: `conn.Code = Sqlite.IO_FAILED` (15).
* Cause: The underlying operating system encountered an unrecoverable disk error (e.g. disk full, read-only physical filesystem, or lost network storage mount).
* Resolution: Ensure sufficient storage space on the target volume and verify storage hardware health.

### Code 16: INTERNAL_ERROR

* Symptom: `conn.Code = Sqlite.INTERNAL_ERROR` (16).
* Cause: An unexpected internal error or assertion failed within the SQLite3 core engine.
* Resolution: Inspect `.Message` and `.Cause`. Report edge cases with reproducible scripts to the Basic Next project issue tracker.

---

[Next: Appendix K: BNCrypto →](appendix_k_bncrypto.md)

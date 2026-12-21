# Appendix F: BNJson

[← Previous: Appendix E: External Module Conventions](appendix_e_external_modules.md) · [Contents](toc.md)

JSON (JavaScript Object Notation) is the most common way for two programs to exchange structured data. A web server sends it, a configuration file stores it, a log line can carry it. It has only six kinds of value: objects (key/value maps), arrays, strings, numbers, booleans, and `null`. That small size is why everybody can read it.

`BNJson` is the module that reads and writes JSON. Like every `BN*` module, it is external and provider-backed, so it enters a program only when you import it:

```basic
IMPORT BNJson AS Json
```

## Parsing, building, and writing documents

There are two ways to look at JSON. One is as *text*: a string of characters such as `{"name":"eagle"}`. The other is as a *document*: a tree of values in memory, where you can ask "what is the field `name`?" without counting quotes and braces. Programs want the second view. Networks and files only carry the first.

`BNJson` gives you both levels:

- `Json.Json.Parse` turns text into a document, and `Json.Json.Stringify` turns a document back into text. These two functions are the only places where text and documents meet.
- A typed document object model (DOM) lets you build or inspect a document one member at a time: get a string, set an integer, append an element to an array.

The same members work under `bni` and in a program compiled with `bnc`.

> **Design note: why no automatic serialization?**
> Many languages can turn any object into JSON with one call, often driven by reflection or annotations. Basic Next has no `SERIALIZE` keyword and no `ToJson` method on domain classes. Automatic serialization is convenient on the first day and painful later. The JSON shape silently follows your private field names, so renaming a field breaks every client. Fields you never meant to publish leak out. Decoding can fill an object with half-valid data. Basic Next prefers *explicit contracts*: you write the mapping once, by hand, in a place you can read. The next section shows where that place is.

### Limits

The module has fixed limits, and they are part of its contract:

- A document may be nested at most **64** levels deep.
- A document may occupy at most **8 MiB**.
- Trailing input after the document, duplicate keys, and non-finite numbers (`NaN`, infinity) are rejected.

Why have limits at all? Because JSON often comes from outside your program, and outside data cannot be trusted. A hostile client can send a document nested ten thousand levels deep to exhaust the stack, or a gigabyte of text to exhaust memory. A fixed limit turns that attack into an ordinary `Error`. Duplicate keys are rejected for a similar reason: when `{"admin":false,"admin":true}` arrives, different parsers disagree about which value wins, and that disagreement has caused real security bugs.

Depth is checked at the exact DOM write that would go too deep. So the error appears at the line that caused it, not later, inside `Stringify`, where you would have to work backwards to find the cause.

### Ownership: moving, not sharing

A document is a handle to memory owned by the provider. When you put one document inside another with `SetJson`, `AppendJson`, or `SetJsonAt`, the child is *moved*: the parent takes it over, and your handle to the child is consumed. If you need an independent copy, call `Clone`.

Why move instead of share? If two parents could hold the same child, a change through one would appear in the other, and releasing one would leave the other pointing at freed memory. Moving keeps exactly one owner for every node, which is easy to reason about locally (see Chapter 10). The scalar accessors (`GetString`, `SetInteger`, and their siblings) copy plain values in and out, so they allocate no handles at all.

The normative contract is [`language/0.7/bnjson.md`](https://github.com/cquintella/bnstd/blob/65788d37594c15264e1c07fd48f88b0a341b5709/language/0.7/bnjson.md).

## Companion codecs

A *codec* (coder/decoder) is the code that converts a value to some format and back. The question is where to put it.

The tempting answer is "inside the class". But then a `Bird` class must import `BNJson`, and every program that uses birds also pulls in JSON, even a program that never touches the network. Tomorrow you may want XML or a binary format too, and the class grows a method for each one. The domain type ends up knowing about every format in the world.

Basic Next's convention keeps them apart. A domain type should not know that JSON exists. The codec for a type `T` lives in a sibling module named `TJson`. So `Bird` has a companion module `BirdJson` (a sibling module, not a nested `Bird.Json` path). The roles are:

- The domain module (`Bird`) imports nothing from `BNJson`.
- The companion (`BirdJson`) owns the codec: `Encode` builds a document from a bird, and `Decode` builds a bird from a document.
- The program that needs text calls `Stringify` itself, so the step from document to text stays visible in the code.

The complete example is in [`examples/appendix-f-serialization/`](../examples/appendix-f-serialization/): `Bird.bn`, `BirdJson.bn`, and this `main.bn`:

<!-- bn-check: see examples/appendix-f-serialization -->
```basic
IMPORT Bird AS Birds
IMPORT BirdJson AS BirdJson
IMPORT BNJson AS Json

FUNCTION Start() AS VOID
    LET eagle AS Birds.Bird = NEW Birds.Bird("eagle", 2)

    LET doc AS Json.Json OR Error = BirdJson.Encode(eagle)
    IF doc IS Error THEN
        PRINT "encode-failed"
        RETURN
    END IF

    LET text AS STRING OR Error = Json.Json.Stringify(doc)
    IF text IS Error THEN
        PRINT "stringify-failed"
        RELEASE doc
        RETURN
    END IF
    PRINT text

    LET again AS Birds.Bird OR Error = BirdJson.Decode(doc)
    IF again IS Error THEN
        PRINT "decode-failed"
        RELEASE doc
        RETURN
    END IF
    PRINT again.Name()
    PRINT again.Wings()

    RELEASE doc

    LET empty AS Json.Json = Json.Json.Object()
    LET invalid AS Birds.Bird OR Error = BirdJson.Decode(empty)
    PRINT "decode-error", invalid IS Error
    RELEASE empty
END FUNCTION
```

Run with `bni run main.bn`, it prints:

```text
{"name":"eagle","wings":2}
eagle
2
decode-error TRUE
```

Notice the shape of the program: each step can fail, and each failure is checked right where it happens. Both companion functions report failure as an `Error` value, under `bni` and `bnc` alike.

The last lines show the most important property. Decoding an empty object gives an `Error`. `Decode` never invents a placeholder `Bird` to stand in for a missing or wrongly typed field. This matters because a fake default is worse than a failure: a bird with an empty name and zero wings would travel deep into the program before anyone noticed, far from the bad input that created it. An `Error` stops at the border.

A companion may add convenience functions that go straight from a value to text. The book keeps the two steps, `Encode` and then `Stringify`, separate, so you can always see where the program crosses from memory to text.

---

[Next: Appendix G: BNLog →](appendix_g_bnlog.md)

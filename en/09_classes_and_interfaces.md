# Classes and Interfaces

[← Previous: Modules](08_modules.md) · [Contents](toc.md)

In Part II, data and code lived apart. A vector held values, a `STRUCT` held named fields, and the functions that worked on them were declared somewhere else, connected to the data only through their parameters. That arrangement works well while data is simple.

It works less well once a value has *rules* that must always hold. Think of a bank account. Its balance should only change through deposits and withdrawals, and should never go below zero. If the account is a `STRUCT`, any function anywhere in the program can write `account.balance = -1000000`, and nothing stops it. The rule exists only as a hope that every programmer, in every file, will remember it.

A *class* solves this by keeping the data and the operations allowed on it together, in one declaration. The class can hide its fields from the rest of the program, so that its own functions, called *methods*, become the only way to change them. The rule is then enforced in one place, by the class itself.

This chapter introduces classes, the visibility of their members, constructors, class-level (`STATIC`) members, inheritance, and interfaces. It leaves one question for [chapter 10](10_memory.md): when does an object stop existing?

## Objects: Data and Behaviour

An *object* is a value that carries two things:

* **data**: the current values of its fields, which together are called its *state*;
* **behaviour**: the operations it can perform on that state.

A structure has only the first. It is passive: everything that happens to it is done from the outside, by functions that receive it as a parameter. An object also knows what it can do. The program works with it by *asking* it to perform one of its operations, rather than by editing its fields directly.

A *class* is the declaration that defines a kind of object: which fields every object of that kind has, and which operations they share. Each object made from a class is called an *instance* of it. All instances of `Account` have a balance and know how to accept a deposit, but each one has its own balance.

Keeping data and behaviour together makes *encapsulation* possible. The idea grew out of research on *abstract data types* in the early 1970s (Liskov and Zilles, 1974) and became the foundation of object-oriented design (Meyer, 1997). Since the operations that change an object's state are declared next to the state itself, the class can hide its fields and show only its operations. Those operations then become the single place where the type's rules are enforced. "The balance only changes through deposits and withdrawals" stops being a convention that every caller must remember, and becomes a guarantee that the class provides.

Encapsulation in turn supports the two other big ideas of this chapter:

* **Inheritance**: defining one class as an extension of another.
* **Polymorphism**: writing code for a general kind of object that works with any more specific kind, including kinds that did not exist when the code was written.

## Objects Are Shared, Not Copied

The first difference between a class and a struct is what happens on assignment. In [chapter 6](06_vectors_strings_and_structs.md#value-semantics) we saw that assigning a struct copies all its fields. Assigning an object copies only a *reference* to it, so both variables point to the *same* object. That is why a class is called a *reference type*, while vectors and structs are *value types*.

The program below makes the difference visible. Two variables refer to one account, and a deposit made through either one is seen through both:

```basic
CLASS Account
    PUBLIC balance AS INTEGER = 0

    PUBLIC FUNCTION CONSTRUCTOR(opening AS INTEGER)
        SELF.balance = opening
    END FUNCTION

    PUBLIC FUNCTION Deposit(amount AS INTEGER) AS VOID
        SELF.balance += amount
    END FUNCTION
END CLASS

FUNCTION Start() AS VOID
    LET mine AS Account = NEW Account(100)
    LET alias AS Account = mine
    alias.Deposit(50)
    PRINT mine.balance, alias.balance    // 150 150
END FUNCTION
```

There is a lot in this small program. Each piece is developed further in the rest of the chapter:

* `CLASS Account ... END CLASS` declares the type. Its body lists *fields*, declared like variables but without `LET`, and *methods*, which describe what the object can do.
* `NEW Account(100)` creates a new object of the class and runs its *constructor*, the special method `FUNCTION CONSTRUCTOR`, with the argument `100`. Objects are always created this way. There is no literal form for them.
* `alias.Deposit(50)` calls a method. The object before the dot is the one the method works on.
* Inside a method, `SELF` means "the object this method was called on". `SELF.balance` is the `balance` field of whichever account received the call.

Why share objects instead of copying them? Because objects often represent things that have an *identity*: this particular bank account, this open file, this network connection. Copying a bank account would not create more money, and copying an open file would make no sense. When several parts of a program need to work with the same thing, they need to share it.

### Passing a Value and Passing an Object

The same difference appears when you call a function. In some languages, such as Visual Basic, you choose for each parameter whether it is passed *by value* (`ByVal`: the function gets the value) or *by reference* (`ByRef`: the function gets access to the caller's variable). In Basic Next there is no such choice to make at the parameter, because the *type* already decides it:

```basic
CLASS Counter
    PUBLIC total AS INTEGER = 0

    PUBLIC FUNCTION CONSTRUCTOR()
    END FUNCTION
END CLASS

FUNCTION AddOne(n AS INTEGER) AS INTEGER
    RETURN n + 1                      // a new value for the caller
END FUNCTION

FUNCTION Bump(counter AS Counter) AS VOID
    counter.total = counter.total + 1    // changes the caller's object
END FUNCTION

FUNCTION Start() AS VOID
    LET n AS INTEGER = 1
    LET next AS INTEGER = AddOne(n)
    PRINT n, next                     // 1 2

    LET counter AS Counter = NEW Counter()
    Bump(counter)
    PRINT counter.total               // 1
END FUNCTION
```

A number, a `STRING`, a vector, or a struct is passed **by value**. `AddOne` cannot change the `n` of `Start`; it returns a new value, and the caller decides what to do with it. An object is passed as a **reference**: `counter` in `Bump` and `counter` in `Start` are the same object, so the change is seen by both. A `POINTER TO T[]` ([chapter 10](10_memory.md)) also works this way: the function writes to the caller's region.

In both cases the parameter itself is constant, as [chapter 5](05_functions.md#parameters-are-constant) explained. `Bump` may change a field of the object, but `counter = NEW Counter()` inside it would be a `TYPE_MISMATCH`: a function can change an object it receives, never which object the caller holds.

### A Method Is a Function

Basic Next has no separate keyword for methods. A method is written with `FUNCTION`, with the same parameters, return type, `RETURN`, and `END FUNCTION` as the functions in [chapter 5](05_functions.md), and everything said there about parameters and return analysis still applies.

That choice reflects what a method really is. A method is just a function that belongs to its class. It is declared inside the class, it may use the class's private members, and besides its declared parameters it receives one extra, hidden input: the object it was called on, which it knows as `SELF`. So `alias.Deposit(50)` is simply a call to the function `Deposit` of `Account`, with `alias` as `SELF` and `50` as `amount`. There is nothing magic about it.

### `CONST` and Objects

Because a variable holds a *reference* to an object, `CONST` applied to an object fixes the reference, not the object. A constant that holds an account can never be made to point to a *different* account, but nothing stops the account itself from receiving a deposit. Whether an object can be changed is up to its class, through the visibility of its members. That is the subject of the next section.

## Visibility and `SELF`

Every member of a class, field or method, has a *visibility* that decides which code may use it. There are three levels:

| Level | Who may use the member |
| --- | --- |
| `PRIVATE` (the default) | Only the methods of the class itself. |
| `PUBLIC` | Any code that holds the object. |
| `PROTECTED` | The class, and classes that extend it ([Inheritance](#inheritance) below), including subclasses in other modules. Nobody else. |

The default is the most restrictive level, on purpose. A field that no outside code can reach can only be changed by the class's own methods, and those methods are the one place where the class's rules need to be checked. It is the same reasoning as private-by-default for modules in [chapter 8](08_modules.md), applied at a smaller scale.

The `Account` above made `balance` public to keep the first example short. A more careful class keeps its state private and offers methods instead:

```basic
CLASS Counter
    PRIVATE count AS INTEGER = 0

    PUBLIC FUNCTION CONSTRUCTOR()
    END FUNCTION

    PUBLIC FUNCTION Increment() AS VOID
        SELF.count += 1
    END FUNCTION

    PUBLIC FUNCTION Value() AS INTEGER
        RETURN SELF.count
    END FUNCTION

    PUBLIC FUNCTION SameAs(other AS Counter) AS BOOLEAN
        RETURN SELF.count = other.count
    END FUNCTION
END CLASS

FUNCTION Start() AS VOID
    LET clicks AS Counter = NEW Counter()
    LET views AS Counter = NEW Counter()
    clicks.Increment()
    clicks.Increment()
    views.Increment()
    PRINT clicks.Value(), views.Value()    // 2 1
    PRINT clicks.SameAs(views)             // FALSE
END FUNCTION
```

Outside the class, `clicks.count` is rejected. The only way to change a counter is `Increment`, so a counter can never go down. That is a guarantee no `STRUCT` could give.

Notice one subtle point. Privacy belongs to the *class*, not to each individual object. `SameAs` reads `other.count`, the private field of a *different* counter, and that is allowed, because the code reading it is a method of `Counter`. The class trusts its own code.

Using a member from code that may not see it is a compile-time error that names the member and its level:

```
error[PRIVATE_ACCESS]: Private member access: member 'K.v' is PRIVATE
error[PROTECTED_ACCESS]: Protected member access: member 'A.v' is PROTECTED: accessible only from the body of the declaring class or of a class that EXTENDS it
```

### Always Write `SELF`

Inside a method, a field or another method of the same object is always written with `SELF`: `SELF.count`, never just `count`. A plain name inside a method refers only to parameters, local variables, and module-level declarations. A bare field name is reported as `NAME_NOT_FOUND`.

> **Design note: why require `SELF`?**
>
> Java, C++, and C# let you write `count` instead of `this.count` inside a method. It saves a few characters, but it creates a guessing game: when you see `count` in the middle of a long method, is it a field, a parameter, or a local variable? You have to scroll up to find out. Python and Swift chose differently, and so does Basic Next. With `SELF` always written, you can tell at a glance which names are the object's lasting state and which are temporary values of this one call. Changing the object's state is an important event, and it deserves to stand out on the page.

## Constructors

A *constructor* sets up the state of a new object before any other code can see it. It is declared as `FUNCTION CONSTRUCTOR`, with a parameter list and no return type. `NEW` calls it with the arguments written after the class name:

```basic
CLASS Customer
    PRIVATE id AS INTEGER

    PUBLIC FUNCTION CONSTRUCTOR(id AS INTEGER)
        SELF.id = id
    END FUNCTION
END CLASS
```

Here `SELF.id` is the field and `id` is the parameter. Their names do not clash, because the field is always reached through `SELF`. That is another small benefit of the `SELF` rule.

A class has at most one constructor. Declaring a second one is a `DUPLICATE_NAME` error. When a class needs several ways to be built (from Celsius or from Fahrenheit, from a file or from a string), each way is a `STATIC` factory method that calls the single constructor. The next section shows how.

> **Design note: why only one constructor?**
>
> Many languages allow several constructors that differ only in their parameter types, a feature called *overloading*. The trouble is that `NEW Temperature(212.0)` does not say what `212.0` means. Is it Celsius? Fahrenheit? Kelvin? The reader has to look up which constructor takes which arguments. A single constructor, plus factory methods with descriptive names such as `FromFahrenheit`, makes every way of building an object say what it does.

### A Field That Only the Constructor Can Fill

A field of type `INTEGER` starts at 0, and one of type `STRING` starts empty. But what is the starting value of a field that holds an object? There is no "empty" `Point` to put there. Such a field either gets a value with `=` where it is declared, or gets its first value in the constructor:

```basic
CLASS Point
    PUBLIC x AS INTEGER

    PUBLIC FUNCTION CONSTRUCTOR(x AS INTEGER)
        SELF.x = x
    END FUNCTION
END CLASS

CLASS Line
    PRIVATE first AS Point

    PUBLIC FUNCTION CONSTRUCTOR(x AS INTEGER)
        SELF.first = NEW Point(x)
    END FUNCTION

    PUBLIC FUNCTION Origin() AS INTEGER
        RETURN SELF.first.x
    END FUNCTION
END CLASS

FUNCTION Start() AS VOID
    LET line AS Line = NEW Line(3)
    PRINT line.Origin()    // 3
END FUNCTION
```

The compiler follows every path through the constructor. If the assignment were inside an `IF` with no `ELSE`, one path would leave `first` without a value, and the program would be rejected with `FIELD_NOT_INITIALIZED`. The same happens if the constructor reads the field, calls a method, or passes `SELF` to other code before every field has its value. An object that is only half built can never be seen from outside.

A class that declares no constructor gets an automatic one, which takes no parameters and is `PRIVATE`. This is intentional: no code outside the class can create its objects until the class says how they should be created. A class meant to be created by others must declare a `PUBLIC` constructor, even an empty one, as `Counter` does. Without it, `NEW` is rejected:

```
error[PRIVATE_ACCESS]: Private member access: CLASS 'K' has only an implicit PRIVATE constructor
```

A class may also declare a *destructor*, `FUNCTION DESTRUCTOR()`, with no parameters and no return type. It runs exactly once, when the object is freed. *When* that happens depends on how memory is managed, which is the subject of [chapter 10](10_memory.md). We will use destructors there to make it visible.

## Class Members: `STATIC`

Some information belongs to a class as a whole, not to any one of its objects: how many tickets have been issued so far, a cache shared by every instance, the next ID number to hand out. A field declared `STATIC` exists exactly once for the whole class, however many objects there are. A `STATIC` method runs without any object at all. Both are reached through the class name:

```basic
CLASS Ticket
    PRIVATE STATIC issued AS INTEGER
    PRIVATE number AS INTEGER = 0

    PUBLIC FUNCTION CONSTRUCTOR()
        Ticket.issued += 1
        SELF.number = Ticket.issued
    END FUNCTION

    PUBLIC FUNCTION Number() AS INTEGER
        RETURN SELF.number
    END FUNCTION

    PUBLIC STATIC FUNCTION Issued() AS INTEGER
        RETURN Ticket.issued
    END FUNCTION
END CLASS

FUNCTION Start() AS VOID
    LET first AS Ticket = NEW Ticket()
    LET second AS Ticket = NEW Ticket()
    PRINT first.Number(), second.Number()    // 1 2
    PRINT Ticket.Issued()                    // 2
END FUNCTION
```

Each new ticket adds one to the shared counter and records its own number. A few rules follow naturally from what a static member is:

* A static method has no object, so it cannot use `SELF` or read instance fields. There is no "self" to read them from.
* Static members are always written through the class name, `Ticket.Issued()`, never through an object. `first.Issued()` is a `TYPE_MISMATCH`. This keeps the difference between class-wide state and per-object state visible every time it is used.
* A static field without a starting value gets the default of its type, just like a `LET`: `0`, `""`, or `FALSE`. Types without a default (pointers, objects, alternative types) must be given a starting value.
* If computing the starting value of a static field somehow leads back to that same field, the program stops with `STATIC_INITIALIZATION_CYCLE`. Otherwise some code could see the class half-built.

### Factory Methods

The most common use of static methods is the *factory*: a named way of creating objects that says what its argument means. In the class below the constructor is `PRIVATE`, so the factories are the only way to make a `Temperature`:

```basic
CLASS Temperature
    PRIVATE celsius AS FLOAT = 0.0

    PRIVATE FUNCTION CONSTRUCTOR(celsius AS FLOAT)
        SELF.celsius = celsius
    END FUNCTION

    PUBLIC STATIC FUNCTION FromCelsius(value AS FLOAT) AS Temperature
        RETURN NEW Temperature(value)
    END FUNCTION

    PUBLIC STATIC FUNCTION FromFahrenheit(value AS FLOAT) AS Temperature
        RETURN NEW Temperature((value - 32.0) * 5.0 / 9.0)
    END FUNCTION

    PUBLIC FUNCTION Celsius() AS FLOAT
        RETURN SELF.celsius
    END FUNCTION
END CLASS

FUNCTION Start() AS VOID
    LET boiling AS Temperature = Temperature.FromFahrenheit(212.0)
    LET body AS Temperature = Temperature.FromCelsius(37.0)
    PRINT boiling.Celsius(), body.Celsius()    // 100.0 37.0
END FUNCTION
```

`NEW Temperature(212.0)` would leave the reader guessing about the scale. `Temperature.FromFahrenheit(212.0)` cannot be misread.

## Inheritance

Often one kind of object is a special case of another. A rectangle is a kind of shape. A square is a kind of rectangle. A savings account is a kind of bank account. *Inheritance* lets you express this directly. A class declared with `EXTENDS` is built on top of another class. The new class, called the *subclass*, inherits every field and method of the *base class*, and can add its own or change some of the inherited ones.

Basic Next allows exactly one base class per class. This is called *single inheritance*. When a class needs to promise several different abilities, it uses *interfaces*, described in the next section.

The example below declares a general `Shape`, a `Rectangle` that extends it, and a `Square` that extends `Rectangle`:

```basic
CLASS Shape
    PROTECTED name AS STRING = ""

    PUBLIC FUNCTION CONSTRUCTOR(name AS STRING)
        SELF.name = name
    END FUNCTION

    PUBLIC FUNCTION Area() AS FLOAT
        RETURN 0.0
    END FUNCTION

    PUBLIC FUNCTION Describe() AS STRING
        RETURN SELF.name + " with area " + (SELF.Area() AS STRING)
    END FUNCTION
END CLASS

CLASS Rectangle EXTENDS Shape
    PRIVATE width AS FLOAT = 0.0
    PRIVATE height AS FLOAT = 0.0

    PUBLIC FUNCTION CONSTRUCTOR(width AS FLOAT, height AS FLOAT)
        SUPER("rectangle")
        SELF.width = width
        SELF.height = height
    END FUNCTION

    PUBLIC OVERRIDE FUNCTION Area() AS FLOAT
        RETURN SELF.width * SELF.height
    END FUNCTION
END CLASS

CLASS Square EXTENDS Rectangle
    PUBLIC FUNCTION CONSTRUCTOR(side AS FLOAT)
        SUPER(side, side)
        SELF.name = "square"
    END FUNCTION
END CLASS

FUNCTION Start() AS VOID
    LET plain AS Shape = NEW Shape("shape")
    LET wide AS Shape = NEW Rectangle(4.0, 2.5)
    LET even AS Shape = NEW Square(3.0)
    PRINT plain.Describe()    // shape with area 0.0
    PRINT wide.Describe()     // rectangle with area 10.0
    PRINT even.Describe()     // square with area 9.0
END FUNCTION
```

Four mechanisms are at work here. Let us take them one at a time.

**1. Constructors chain through `SUPER`.** A subclass constructor first calls the constructor of its base class with `SUPER(...)`. That way, the inherited part of the object is set up by the class that understands it. `Rectangle` passes its name to `Shape`. `Square` passes its side, twice, to `Rectangle`. If the base class has a constructor and a subclass constructor forgets to call it, the compiler rejects it with `INVALID_SUPER`. An object whose base part was never set up would be broken from birth.

**2. `PROTECTED` opens a member to subclasses only.** `name` is invisible to `Start`, but `Square` may assign it, because `Square` extends `Shape`.

**3. A subclass object can be used wherever its base class is expected.** `wide` is declared as a `Shape` but holds a `Rectangle`. No conversion is needed, because every rectangle *is* a shape. This direction of conversion, from specific to general, is called an *upcast*.

**4. Methods are chosen by the object, not by the variable.** `Rectangle` redefines `Area`, and the new version is marked `OVERRIDE`. Now look at `Describe`. It is written only once, in `Shape`, and it calls `SELF.Area()`. Which `Area` runs? The one belonging to the object's *actual* class: `0.0` for the plain shape, `10.0` for the rectangle. `Square` has no `Area` of its own, so it uses the one it inherited from `Rectangle`. This behaviour is called *dynamic dispatch*, and it is the engine of polymorphism. It is what allows general code such as `Describe` to work correctly with kinds of shape that did not even exist when it was written. You could add a `Circle` class next year, and `Describe` would work with it without a single change.

### The `OVERRIDE` Marker

The `OVERRIDE` marker is required. Leaving it out is an error, not a silent redefinition. This rule protects you from two common mistakes:

* Redefining an inherited method **by accident**, because you happened to pick a name the base class already uses.
* Believing you are overriding a method that the base class **does not actually have**, perhaps because of a typo, or because someone renamed it in the base class.

```
error[OVERRIDE_REQUIRED]: OVERRIDE marker required: 'B.S' overrides an inherited method: mark it OVERRIDE (PUBLIC OVERRIDE FUNCTION S)
error[OVERRIDE_WITHOUT_BASE]: OVERRIDE without a base method: 'A.S' is marked OVERRIDE but 'A' does not EXTEND a class
```

In both cases, the code would compile in many other languages and simply behave wrongly. Basic Next makes your intention part of the code, so the compiler can check it.

`STATIC` methods belong to the class, not to an object, so they are never dispatched dynamically.

What about the opposite of an upcast, getting a `Rectangle` back from a variable declared as `Shape`? This *downcast* is deferred: it is not part of the current language. If a program needs to tell kinds of object apart, it should give the base class a method that answers the question. Often that is the better design anyway: instead of asking "what kind of object are you?" and acting on the answer, ask the object to do the work itself.

## Interfaces

Inheritance shares *code*. Often a program needs something weaker and more flexible: a promise that several *unrelated* classes all provide certain methods, so that one piece of code can work with any of them. A report and an invoice have nothing in common, except that both can be printed. An `INTERFACE` states such a promise. It is a named list of method signatures, with no fields, no constructor, and no method bodies. Its members are automatically public.

A class promises to keep the contract with `IMPLEMENTS`, followed by one or more interface names separated by commas. The names may come from other modules (`IMPLEMENTS Pets.Named`). The compiler then checks that the class has a `PUBLIC` instance method for every signature in every interface, with the same parameters and return type.

```basic
INTERFACE Printable
    FUNCTION Render() AS STRING
END INTERFACE

CLASS Report IMPLEMENTS Printable
    PRIVATE title AS STRING = ""

    PUBLIC FUNCTION CONSTRUCTOR(title AS STRING)
        SELF.title = title
    END FUNCTION

    PUBLIC FUNCTION Render() AS STRING
        RETURN "Report: " + SELF.title
    END FUNCTION
END CLASS

CLASS Invoice IMPLEMENTS Printable
    PRIVATE amount AS INTEGER = 0

    PUBLIC FUNCTION CONSTRUCTOR(amount AS INTEGER)
        SELF.amount = amount
    END FUNCTION

    PUBLIC FUNCTION Render() AS STRING
        RETURN "Invoice: " + (SELF.amount AS STRING)
    END FUNCTION
END CLASS

FUNCTION PrintAll(documents AS Printable[2]) AS VOID
    FOR EACH document AS Printable IN documents
        PRINT document.Render()
    END FOR
END FUNCTION

FUNCTION Start() AS VOID
    LET documents AS Printable[2] = [NEW Report("Q3"), NEW Invoice(250)]
    PrintAll(documents)
END FUNCTION
```

```
Report: Q3
Invoice: 250
```

`Report` and `Invoice` share no base class and no code. Yet `PrintAll` handles both, because both promise to provide `Render`. This is polymorphism without inheritance.

An interface name is a type. A variable, a parameter, or a vector element of type `Printable` may hold an object of any class that implements it. Through such a variable, only the interface's members are visible: `document.title` would be rejected, even when the object really is a `Report`. That is the point. `PrintAll` is written against the promise, not against any particular class, so it keeps working however many printable classes are added later. As with base classes, converting back from an interface to a specific class is not available.

> **Design note: why single inheritance plus interfaces?**
>
> C++ allows a class to extend several base classes at once. That sounds powerful, but it leads to hard questions. If two base classes both define `Area`, which one does the subclass get? If both inherit from a common ancestor, does the subclass contain that ancestor once or twice? This is the infamous "diamond problem", and languages that allow multiple inheritance need complex rules to answer it.
>
> Java, C#, and Swift settled on a simpler model, and Basic Next follows them: a class extends at most one base class, sharing its code, and may implement any number of interfaces, which share only promises. Interfaces have no code and no fields, so they can never conflict in those ways. You get most of the flexibility of multiple inheritance with none of its puzzles. Many experienced designers go further and advise preferring interfaces over inheritance whenever possible, because a promise ties classes together much more loosely than shared code does.

The vector literal in `Start` shows one more rule. Where a vector type is declared, each element is checked against the declared element type, so `NEW Report("Q3")` and `NEW Invoice(250)` are each upcast to `Printable`. A literal with no declared type, such as the argument of `LEN`, takes the type of its first element instead, and every other element must be assignable to it.

A class that promises an interface but leaves out one of its methods, or provides it with a different signature, is rejected right where the class is declared:

```
error[TYPE_MISMATCH]: Type mismatch: Expected PUBLIC instance FUNCTION Render matching P, but found missing/private/static/incompatible implementation in interface implementation.
```

## Exporting a Class

A class is shared between modules like any other declaration, with `EXPORT CLASS` ([chapter 8](08_modules.md)). Exporting and visibility answer different questions, and a class needs both:

* `EXPORT` decides whether other *modules* can use the class name at all.
* `PUBLIC` decides which *members* of the class they may use.

One consequence is easy to miss. The automatic constructor of a class that declares none is `PRIVATE`, so an exported class must declare a `PUBLIC` constructor before other modules can create its objects. (Both files are in [`examples/ch09-exported-class/`](../examples/ch09-exported-class/).)

```basic
// counter.bn
EXPORT CLASS Counter
    PUBLIC FUNCTION CONSTRUCTOR()
    END FUNCTION

    PUBLIC FUNCTION Twice(x AS INTEGER) AS INTEGER
        RETURN 2 * x
    END FUNCTION
END CLASS
```

<!-- bn-check: see examples/ch09-exported-class -->
```basic
// main.bn
IMPORT counter AS Lib

FUNCTION Start() AS VOID
    LET c AS Lib.Counter = NEW Lib.Counter()
    PRINT c.Twice(21)    // 42
END FUNCTION
```

The imported class is written through the module alias, `Lib.Counter`, both in the variable's type and after `NEW`. Without the `PUBLIC FUNCTION CONSTRUCTOR()`, the `NEW` in `main.bn` is rejected:

```
error[PRIVATE_ACCESS]: Private member access: CLASS 'Counter' has only an implicit PRIVATE constructor
```

## Diagnostics Introduced in This Chapter

| Diagnostic | Raised when |
| --- | --- |
| `PRIVATE_ACCESS` | A `PRIVATE` member, or the implicit `PRIVATE` constructor, is used from outside the class. |
| `PROTECTED_ACCESS` | A `PROTECTED` member is used from outside the class and its subclasses. |
| `INVALID_SUPER` | A subclass constructor does not call the constructor of its base class with `SUPER(...)`. |
| `FIELD_NOT_INITIALIZED` | A path through the constructor misses the first value of a field that has none, or uses the object before it. |
| `OVERRIDE_REQUIRED` | A method overrides an inherited one without `OVERRIDE`. |
| `OVERRIDE_WITHOUT_BASE` | A method is marked `OVERRIDE` but no ancestor declares it. |
| `DUPLICATE_NAME` | A class declares a second constructor. |
| `STATIC_INITIALIZATION_CYCLE` | The initialization of a static field re-enters itself at run time. |
| `TYPE_MISMATCH` | A class does not satisfy an interface it names; a static member is reached through an object; a vector literal element is not assignable to the declared element type. |
| `NAME_NOT_FOUND` | A method names a field without `SELF`. |

## Summary

* A **class** joins data with the operations allowed on it. Its objects are **shared by reference**, not copied.
* Members are `PRIVATE` unless declared otherwise, so a class's own methods are the only code that can change its private state. Inside a method, the object's members are always written with `SELF`.
* A class has **one constructor**, run by `NEW`. Other ways of building objects are `STATIC` **factory methods** with descriptive names. `STATIC` fields hold state that belongs to the class as a whole.
* A class may **extend** one base class. Constructors chain with `SUPER`, and every redefined method is marked `OVERRIDE`. Calls are dispatched by the object's actual class: this is **polymorphism**.
* An **interface** names a set of methods that unrelated classes can promise to provide. The interface name can be used as a type.
* `EXPORT` makes a class available to other modules; `PUBLIC` decides which of its members they can use.

Everything in this chapter is about what an object *is* and what it can *do*. The next chapter turns to its *lifetime*: when the memory of an object is given back, and how a program stays in control of that.

## References

- Liskov, B., and Zilles, S. (1974). Programming with Abstract Data Types. *ACM SIGPLAN Notices*, 9(4), 50–59. https://doi.org/10.1145/942572.807045
- Meyer, B. (1997). *Object-Oriented Software Construction* (2nd ed.). Prentice Hall.

---

[Next: Memory →](10_memory.md)

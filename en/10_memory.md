# Memory

[← Previous: Classes and Interfaces](09_classes_and_interfaces.md) · [Contents](toc.md)

Every value in a running program lives somewhere in the computer's memory. Before a value can exist, the program must get some memory to hold it. This is called *allocation*. When the value is no longer needed, the memory should be given back, so that it can be used again. This is called *deallocation*. The time between the two is the value's *lifetime*. *Memory management* is the part of a language that decides when these two things happen.

For the values of Part II, the answer is simple. A number, a vector, or a structure lives exactly as long as the variable that holds it. The memory is allocated when the variable is declared, and given back when its scope ends, at the `END` of the block. Nobody has to think about it.

Objects are different. An object created with `NEW` may outlive the function that created it, and it may be shared by many variables in many places. No single scope knows when the object is no longer needed. Yet if a long-running program, such as a server, never gives memory back, it will eventually run out.

So when should an object's memory be returned? Over the years, languages have given three broad answers.

**1. The programmer decides.** In C, you call `free` on each object when you are done with it. This is fast and predictable, but very easy to get wrong. Forget to free an object and you have a *memory leak*. Free it too early, while some other part of the program is still using it, and you get one of the nastiest bugs in programming: the program reads memory that now belongs to something else, and may crash much later, far from the real mistake.

**2. A garbage collector decides.** In Java, Python, or Go, a *tracing garbage collector* runs from time to time, searches for objects that the program can no longer reach, and reclaims them. The idea goes back to John McCarthy and Lisp, in 1960. It frees the programmer from all the bookkeeping. The cost is that you cannot know *when* an object will be reclaimed, and the search itself takes time at moments the program does not choose. In a game or an audio program, an unexpected pause of a few milliseconds can be very noticeable.

**3. Reference counting.** Each object keeps a count of how many references point to it. When the count drops to zero, the object is freed immediately. This idea is as old as garbage collection (Collins, 1960), and Jones, Hosking and Moss (2011) describe both families in detail.

Basic Next uses the third approach, in the form called *automatic reference counting* (ARC) that was made popular by Apple's Swift language. The count is kept automatically: you never touch it. Creating a reference adds one, ending a reference subtracts one, and the object is freed at the exact moment the count reaches zero. Not later, at a collector's convenience, but at a point you can find by reading the program.

> **Design note: why reference counting?**
>
> Basic Next wants programs to be *predictable*. With ARC, you can point at a line of code and say "the object is freed here", and that is true every time the program runs. This matters for more than memory. An object that holds an open file, a network connection, or a lock can release it in its destructor, and you know exactly when that will happen.
>
> Predictability also helps the toolchain. The interpreter (`bni`) and the compiler (`bnc`) follow exactly the same rules, so a program that prints from its destructors prints the same lines, in the same order, in both. With a garbage collector, that would be impossible to promise.
>
> ARC has one weakness, which this chapter explains honestly: it cannot free objects that refer to each other in a circle. Basic Next accepts this trade, and gives you a simple tool, the weak reference, to deal with it.

This chapter explains when objects are freed, the one situation ARC cannot handle on its own, weak references, the `RELEASE` statement, and regions of memory reached through pointers.

## Strong References

A variable that refers to an object is a *strong reference*. That includes local variables, parameters, fields, and vector elements. As long as a strong reference exists, the object exists. Assigning an object to a second variable creates a second strong reference, not a second object.

A useful way to picture this: every object holds a set of strings, one tied to each variable that refers to it. When the last string is cut, the object is freed.

The destructor from [chapter 9](09_classes_and_interfaces.md#constructors) runs when the last reference ends. Printing from a destructor is the easiest way to watch this happen:

```basic
CLASS Box
    PUBLIC value AS INTEGER = 7

    PUBLIC FUNCTION CONSTRUCTOR()
    END FUNCTION

    FUNCTION DESTRUCTOR()
        PRINT "box freed"
    END FUNCTION
END CLASS

FUNCTION Start() AS VOID
    LET first AS Box = NEW Box()
    LET second AS Box = first
    RELEASE first
    PRINT "still here:", second.value
    PRINT "leaving Start"
END FUNCTION
```

```
still here: 7
leaving Start
box freed
```

`RELEASE first` ends the variable `first` early. But the object survives, because `second` still refers to it. Only when `second` goes out of scope, at the end of `Start`, does the count reach zero. That is why "box freed" is the very last line.

The lesson is important: `RELEASE` never destroys an object that another variable can still reach. It gives up *one* reference, and the count decides the rest.

## When an Object Is Freed

The rules that decide the exact moment are few. The program below exercises all of them. Each comment shows what the destructor prints when that line runs:

```basic
CLASS Tag
    PUBLIC name AS STRING = ""

    PUBLIC FUNCTION CONSTRUCTOR(label AS STRING)
        SELF.name = label
    END FUNCTION

    FUNCTION DESTRUCTOR()
        PRINT "free", SELF.name
    END FUNCTION
END CLASS

CLASS Holder
    PUBLIC slot AS Tag OR NULL = NULL

    PUBLIC FUNCTION CONSTRUCTOR()
    END FUNCTION
END CLASS

FUNCTION Show(item AS Tag) AS VOID
    PRINT "showing", item.name
END FUNCTION

FUNCTION Start() AS VOID
    LET h AS Holder = NEW Holder()
    h.slot = NEW Tag("first")
    h.slot = NEW Tag("second")    // free first
    h.slot = NULL                 // free second
    Show(NEW Tag("temporary"))    // showing temporary, then free temporary
    LET a AS Tag = NEW Tag("a")
    LET b AS Tag = NEW Tag("b")
    PRINT "end"
END FUNCTION                      // free b, then free a
```

Let us go through the rules one by one.

**1. Reassignment releases the old value at once.** When `h.slot` receives the second tag, the first tag loses its only reference and is freed before the next statement begins. This works the same for local variables, fields, and `STATIC` fields. It is also why assigning `NULL` is how a field lets go of an object.

**2. A temporary is released at the end of its statement.** `NEW Tag("temporary")` is passed straight to `Show`; no variable in `Start` holds it. The parameter `item` keeps it alive while `Show` runs. When the whole statement is finished, nothing refers to the tag any more, and it is freed. The same is true of an object returned by a function when the caller ignores the result.

**3. At the end of a scope, local variables are released in reverse order of declaration.** `b` was declared after `a`, so it is released first. Swift leaves this order unspecified. Basic Next fixes it, for two reasons. A fixed order is what lets both toolchains print identical output. And it matches common sense: an object created later may depend on one created earlier, but not the other way round, so the later one should go first. (Think of taking down scaffolding: the last piece put up is the first one taken down.)

**4. `STOP` cleans up before it exits.** `STOP` ends the program ([chapter 4](04_control_flow.md#terminating-execution-stop)), but first every function that is still running releases its local variables, as if it had returned normally. The function that executed `STOP` goes first, then its caller, and so on out to `Start`. So destructors that close files or flush logs run even when the program exits early:

<!-- bn-check: skip continues the Tag class declared in the previous block -->
```basic
FUNCTION Check() AS VOID
    LET inner AS Tag = NEW Tag("inner")
    PRINT "checking", inner.name
    STOP 3                        // free inner, then free outer; exit code 3
END FUNCTION

FUNCTION Start() AS VOID
    LET outer AS Tag = NEW Tag("outer")
    PRINT "starting", outer.name
    Check()
    PRINT "not reached"
END FUNCTION
```

**5. A parameter never frees the caller's object.** A parameter is constant ([chapter 5](05_functions.md#parameters-are-constant)), and the caller keeps holding its argument for the whole call. Nothing a function does with its parameter, not even `RELEASE`, can free an object that its caller is still using.

These five rules are the whole story. If you know them, you can predict exactly when every object in a program is freed, just by reading it.

## Reference Cycles

Reference counting has one well-known blind spot. Suppose two objects refer to each other. Each one keeps the other's count above zero. Even after the rest of the program has lost every way of reaching them, their counts never drop to zero, and they are never freed. Such a pair is called a *reference cycle*, and its memory is leaked.

The program below builds one. Two people refer to each other as partners. When `Pair` returns, its local variables are released, but each person is still referenced by the other:

```basic
CLASS Person
    PUBLIC name AS STRING = ""
    PUBLIC partner AS Person OR NULL = NULL

    PUBLIC FUNCTION CONSTRUCTOR(name AS STRING)
        SELF.name = name
    END FUNCTION

    FUNCTION DESTRUCTOR()
        PRINT "free", SELF.name
    END FUNCTION
END CLASS

FUNCTION Pair() AS VOID
    LET ana AS Person = NEW Person("ana")
    LET bruno AS Person = NEW Person("bruno")
    ana.partner = bruno
    bruno.partner = ana
    PRINT "leaving Pair"
END FUNCTION

FUNCTION Start() AS VOID
    Pair()
    PRINT "after Pair"
END FUNCTION
```

```
leaving Pair
after Pair
```

Neither destructor runs. Count the references to see why. After `ana.partner = bruno` and `bruno.partner = ana`, each person has two references: one local variable and one partner field. When `Pair` returns, the local variables go away, and each count drops to one. But one is not zero. The two objects hold each other up, like two cards leaning against each other.

A tracing garbage collector would notice that nothing else can reach the pair and reclaim it. ARC, which only counts, cannot. Avoiding cycles is therefore the programmer's job, and the language gives you the tool for it: weak references.

## Weak References

A *weak reference* refers to an object *without* counting toward its lifetime. In our picture of strings, a weak reference is a thread so thin that it does not hold the object up. It is declared with `WEAK`.

The type of a weak reference must include `NULL`, because the object it points to may be freed while the weak reference still exists. When that happens, every weak reference to the object automatically becomes `NULL`. You will never be left holding a reference to an object that no longer exists.

Changing one line of the previous program breaks the cycle:

```basic
CLASS Person
    PUBLIC name AS STRING = ""
    PUBLIC partner AS WEAK Person OR NULL = NULL

    PUBLIC FUNCTION CONSTRUCTOR(name AS STRING)
        SELF.name = name
    END FUNCTION

    FUNCTION DESTRUCTOR()
        PRINT "free", SELF.name
    END FUNCTION
END CLASS

FUNCTION Pair() AS VOID
    LET ana AS Person = NEW Person("ana")
    LET bruno AS Person = NEW Person("bruno")
    ana.partner = bruno
    bruno.partner = ana
    PRINT "leaving Pair"
END FUNCTION

FUNCTION Start() AS VOID
    Pair()
    PRINT "after Pair"
END FUNCTION
```

```
leaving Pair
free bruno
free ana
after Pair
```

Now the only strong references are the local variables of `Pair`. When it returns, both people are freed, in reverse order of declaration.

How do you decide which references should be weak? Ask, for each pair of objects that point at each other: *which one owns the other?* The owner holds a strong reference. The reference back, from the owned object to its owner, is weak. The classic example is a tree. Each node owns its children, so it points to them strongly; each child points back to its parent weakly. When you drop the root, the whole tree falls away cleanly, from the top down.

Because a weak reference can become `NULL` at any moment, you read it like any other alternative type ([chapter 7](07_alternatives_and_errors.md)): test it with `IS` before you use it.

It also follows that a weak reference cannot keep an object alive on its own. An object created directly into a weak variable has no strong reference at all, and is freed at the end of the statement that created it:

```basic
CLASS Node
    PUBLIC FUNCTION CONSTRUCTOR()
    END FUNCTION
END CLASS

FUNCTION Start() AS VOID
    LET observer AS WEAK Node OR NULL = NULL
    observer = NEW Node()     // freed at once: nothing holds it strongly
    PRINT observer IS NULL    // TRUE
END FUNCTION
```

This surprises people the first time, but it follows directly from the rules. Nothing strong holds the new node, so its count is zero as soon as the statement ends.

## `RELEASE`

`RELEASE name` ends a variable before the end of its scope. It works on local variables and parameters of any type: objects, alternatives such as `Tag OR NULL`, numbers, strings, structs, and vectors. (Swift calls the same idea `consume`.) After `RELEASE`, the name may not be used again:

```basic
FUNCTION Start() AS VOID
    LET number AS INTEGER = 10
    LET name AS STRING = "temporary"
    LET values AS INTEGER[3] = [1, 2, 3]
    PRINT number, name, values[0]
    RELEASE number
    RELEASE name
    RELEASE values
END FUNCTION
```

For an object, `RELEASE` gives up one strong reference, with the effects described above. For a value type, it ends the variable and frees its storage. The purpose is the same in both cases: to say, at the exact point where it becomes true, that a value is no longer needed. Without it, a large buffer, or an object holding a scarce resource, would stay alive until the end of a long function for no reason.

A few rules complete the picture:

* `RELEASE` works on *variables* only. A vector element (`values[0]`), a field (`h.slot`), or a static field is not a variable, and naming one is `INVALID_RELEASE_TARGET`. To make a field let go of an object, assign it `NULL`.
* Releasing a parameter ends only the function's own variable. The caller's object is not affected.
* Host resources such as open files should be closed with their own methods (`file.Close()`, [chapter 13](13_files.md)) before their variable is released.
* The language has no `DELETE`. No statement can destroy an object that other variables still reach.

That last rule is worth stressing. It is what makes the "free too early" bug from C impossible in Basic Next. You can give up your own reference, but you can never pull an object out from under someone else.

Using a variable after releasing it, or releasing it twice, is an error, reported while the program runs, by both the interpreter and the compiled program:

```
error[USE_AFTER_RELEASE]: Released value cannot be used: binding was released
error[DOUBLE_RELEASE]: Value was released more than once: binding was already released
```

## Regions and Pointers

A vector's length is fixed by its type ([chapter 6](06_vectors_strings_and_structs.md)). But sometimes you only learn the length while the program runs: the size of a file, or a number typed by the user. For these cases, the program allocates a *region*. `NEW T[n]` reserves `n` elements of type `T` and gives back a `POINTER TO T[]`. `T` is a numeric type or `STRING`, and every element starts with its default: `0`, or an empty text. Indexing and `LEN` work on a pointer just as they do on a vector, and every index is still checked against the region's length:

```basic
FUNCTION Start() AS VOID
    LET count AS INTEGER = 4
    LET squares AS POINTER TO INTEGER[] = NEW INTEGER[count]
    FOR i AS INTEGER = 0 TO LEN(squares) - 1
        squares[i] = i * i
    END FOR
    PRINT LEN(squares), squares[3]    // 4 9
END FUNCTION
```

The word "pointer" may worry you if you have used C, where pointers are a famous source of crashes. In Basic Next, a pointer always knows the type and the length of the region it points to, every access is checked, and the region is managed by reference counting. You get the flexibility of a run-time size without the danger.

Unlike a vector, a pointer is a *reference*: assigning it shares the region instead of copying it. So a region is reference-counted exactly like an object. Each `POINTER TO T[]` variable is one strong reference, the region is freed when the last one ends, and `RELEASE` on a pointer gives up only that variable's reference:

```basic
FUNCTION Start() AS VOID
    LET a AS POINTER TO INTEGER[] = NEW INTEGER[3]
    a[0] = 7
    LET b AS POINTER TO INTEGER[] = a    // two strong references
    RELEASE a                            // a is done; the region lives on
    PRINT b[0]                           // 7
END FUNCTION                             // b leaves scope: region freed
```

### Opaque Pointers

A typed pointer can be converted to the *opaque* type `POINTER TO VOID`. This is how regions are passed to code that handles memory in a general way, such as the C interface described in [Appendix L](appendix_l_bnffi.md). The conversion does not throw away information: the opaque pointer still remembers the element type and the length, and converting it back checks both:

```basic
FUNCTION Start() AS VOID
    LET r AS POINTER TO FLOAT64[] = NEW FLOAT64[3]
    LET v AS POINTER TO VOID = r              // keeps element type and length 3
    LET restored AS POINTER TO FLOAT64[] = v  // converted back, checked
    PRINT LEN(restored)                       // 3
END FUNCTION
```

In C, a `void *` can be cast to any type at all, and if you get it wrong, the program silently reads garbage. Basic Next checks instead:

* Restoring an opaque pointer to a different element type stops the program with `POINTER_TYPE_MISMATCH`.
* Restoring it to a fixed length that differs from the region's stops the program with `POINTER_LENGTH_MISMATCH`.
* A pointer that refers to no region at all is reported as `NULL_POINTER_ACCESS` when it is read or written.

In every case, the failure is reported where it happens, by both backends. Memory is never corrupted silently.

The precise ownership rules are in the language specification, [`0.7.md`](https://github.com/cquintella/BasicNext/blob/v0.7.6/language/0.7/0.7.md#memory-model-arc).

## Diagnostics Introduced in This Chapter

| Diagnostic | Raised when |
| --- | --- |
| `INVALID_RELEASE_TARGET` | `RELEASE` names something that is not a binding: an element, a field, or a `STATIC` field. |
| `USE_AFTER_RELEASE` | A binding is used after it was released. |
| `DOUBLE_RELEASE` | A binding is released twice. |
| `NULL_POINTER_ACCESS` | A pointer that holds no region is read or written. |
| `POINTER_TYPE_MISMATCH` | An opaque pointer is restored to an incompatible element type. |
| `POINTER_LENGTH_MISMATCH` | An opaque pointer is restored to a fixed-length pointer of another length. |

## Summary

* Basic Next manages memory with **automatic reference counting** (ARC). Every strong reference counts, and an object is freed, with its destructor run, at the exact moment its last reference ends.
* That moment follows from five rules: a reassigned value is released at once; a temporary at the end of its statement; local variables in reverse order of declaration; every running function's locals before `STOP` exits; and a parameter never frees its caller's object.
* Two objects that refer to each other strongly form a **cycle** that is never freed. The fix is to make the reference from the owned object back to its owner `WEAK`. A weak reference does not count, and becomes `NULL` when its object is freed.
* `RELEASE` ends a variable early. It never destroys what other variables still reach, and there is no `DELETE`.
* **Regions** allocated with `NEW T[n]` have a size chosen at run time. Their pointers are checked and reference-counted like objects.
* Every misuse (using a released variable, releasing twice, a mismatched pointer) is reported, never silent.

Part III ends here. You now know the whole core language. Part IV turns from the language itself to the programs you write with it: the standard library, the host, files, networks, and concurrency.

## References

- Collins, G. E. (1960). A Method for Overlapping and Erasure of Lists. *Communications of the ACM*, 3(12), 655–657. https://doi.org/10.1145/367487.367501
- Jones, R., Hosking, A., and Moss, E. (2011). *The Garbage Collection Handbook: The Art of Automatic Memory Management*. CRC Press.
- McCarthy, J. (1960). Recursive Functions of Symbolic Expressions and Their Computation by Machine, Part I. *Communications of the ACM*, 3(4), 184–195. https://doi.org/10.1145/367177.367199

---

[Next: The Standard Library →](11_standard_library.md)

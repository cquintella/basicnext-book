# Networking

[← Previous: Files](13_files.md) · [Contents](toc.md)

Files let a program talk to its future self. Networks let it talk to *other* programs, on the same machine or on the other side of the world. Almost every interesting program today does this: a browser fetches pages, a game syncs with a server, a sensor reports its readings.

To talk to other machines, a program needs three things from its host:

1. a way to **name** the machines;
2. a way to **exchange data** with them;
3. a way to **notice when one is not answering**.

In Basic Next, all three come from the capability `HOST.Net`, imported like the others ([chapter 12](12_host.md)). It covers IPv4 and IPv6 addresses, looking up names, the Internet's two main transport protocols (TCP and UDP), and ICMP Echo, the message behind the familiar `ping` command. The protocols themselves are implemented by the operating system; `HOST.Net` gives your program typed, bounded access to them.

Every example in this chapter is a complete program that talks to *itself*, through the machine's loopback interface, so none of them needs an Internet connection. For HTTP, the protocol of the Web, programs use the `BNWeb` module, introduced at the end of the chapter.

```basic
IMPORT HOST.Net AS Net
```

## Addresses, Ports, and Protocols

Before writing any code, we need a few ideas. If you already know how the Internet works, skim this section; if not, read it carefully, because everything else builds on it.

### Protocols and Layers

Two machines can only communicate if they agree on the rules: what a message looks like, who speaks first, what to do when something is lost. Such an agreement is called a *protocol*. Human conversation has protocols too: you say "hello" before you start talking, and "goodbye" before you hang up.

The Internet's protocols are organized in *layers*, each one building on the services of the layer below, much like the postal system. You write a letter (the application). You put it in an envelope with an address (the transport). The postal service moves the envelope from city to city, without ever opening it (the network). Each layer only has to do its own job.

### IP Addresses

At the bottom of our story is the *Internet Protocol* (IP). Its job is to carry individual *packets* of data from one machine to another. To do that, every network interface has an *IP address*. There are two versions in use:

* An **IPv4** address is 32 bits, written as four decimal numbers: `192.168.10.7` (Postel, 1981a).
* An **IPv6** address is 128 bits, written as groups of hexadecimal digits: `::1` (Deering and Hinden, 2017).

Why two? IPv4 allows about 4 billion addresses, which seemed like plenty in 1981 and turned out to be far too few. IPv6 has enough addresses to give every grain of sand on Earth its own, many times over. Both are still in use, so a program must handle both.

A **network** or **subnet** is a range of addresses that share the same beginning, the *prefix*. It is written in *CIDR notation*: the first address, a slash, and the length of the prefix in bits. So `192.168.10.0/24` means "the first 24 bits are fixed", which covers the 256 addresses from `192.168.10.0` to `192.168.10.255`.

The address `127.0.0.1` (or `::1` in IPv6) is special. It is the **loopback** address, and it always means "this machine". Packets sent to it never leave the computer, which makes it perfect for testing.

### Ports and Endpoints

IP delivers a packet to a *machine*. But a machine runs many programs at once: a web server, a mail client, a game. Which one should get the packet? The transport protocols solve this with a *port*, a 16-bit number that identifies one communication endpoint on the machine. Web servers usually listen on port 80 or 443, for example.

An address and a port together, such as `127.0.0.1:8080`, form an **endpoint**. If the IP address is the street address of a building, the port is the apartment number.

### TCP and UDP

Two transport protocols sit on top of IP, and they make very different promises.

**TCP** (Transmission Control Protocol) provides a reliable, ordered *stream* of bytes over a *connection* between two endpoints (Eddy, 2022). If a packet is lost, TCP sends it again. If packets arrive out of order, TCP puts them back in order. The program just sees a smooth stream of bytes, like reading a file. Think of a phone call: you set up the call first, and then everything you say arrives in order.

**UDP** (User Datagram Protocol) sends independent messages called *datagrams*, with no connection and no promise of delivery (Postel, 1980). Each datagram may arrive, or not, and several may arrive in a different order than they were sent. Think of postcards: each one travels on its own, and the post office does not tell you if one is lost. That sounds worse than TCP, but it is simpler and faster, which makes it ideal for short questions and answers, live audio and video, and games, where an old message is useless anyway.

Alongside these, **ICMP** carries control messages about the network itself. One of them, the *Echo* request, simply asks a machine "are you there?", and the machine answers (Postel, 1981b).

### Names

People prefer names to numbers. Nobody wants to remember a row of numbers to visit a website; `example.com` is much easier. The **Domain Name System** (DNS) is a worldwide, distributed directory that translates names into addresses (Mockapetris, 1987). Looking up a name is called *name resolution*.

## Design Principles

Network programming has a reputation for being hard, and the main reason is that the network fails in many ways: a cable is unplugged, a server crashes, a firewall silently drops packets, a Wi-Fi connection fades. Two rules shape all of `HOST.Net`, and both exist to make these failures explicit instead of surprising.

**1. Networking is typed.** An `Address` is not a string. Text is parsed and checked *once*, and the result is a value that can only hold a well-formed address. An `Endpoint` pairs an address with a port. So a malformed address becomes an `Error` at the moment it enters the program, not a mysterious failure several calls later when you try to connect to it.

**2. Every wait has a limit.** Every operation that may wait for the network (resolving a name, accepting or opening a connection, reading, receiving, pinging) takes a *timeout* in milliseconds. A program can never hang forever waiting for a machine that will not answer. When time runs out, it gets an `Error` and decides what to do.

> **Design note: why must every wait have a timeout?**
>
> In many languages, the simplest way to read from a network connection waits *forever* by default. It works fine in testing, where the other side always answers. Then, in production, one server stops responding, every program waiting for it freezes, the programs waiting for *those* programs freeze, and soon a whole system is stuck. This chain reaction is one of the most common causes of large outages.
>
> Basic Next makes the timeout a required argument. You cannot forget it, because the call does not compile without it. And writing the number forces you to answer a question you should always ask: how long is it reasonable to wait? This follows the principle of *explicit contracts*: the possibility of waiting, and its limit, are written in the code.

## Addresses, Networks, and Name Resolution

`Net.Address.Parse` accepts IPv4 and IPv6 text, and rejects anything else, including host names. `Net.Resolve` is the only operation that turns a name into addresses. Keeping the two separate means a program always knows whether it is dealing with a fixed address or with a name that requires asking DNS, which can be slow, can fail, and can give different answers at different times.

```basic
IMPORT HOST.Net AS Net

FUNCTION Describe(text AS STRING) AS VOID
    LET address AS Net.Address OR Error = Net.Address.Parse(text)
    IF address IS Error THEN
        PRINT text, "is not an address:", address.Message
    ELSE
        PRINT address.ToString(), "loopback:", address.IsLoopback(), "private:", address.IsPrivate()
    END IF
END FUNCTION

FUNCTION Start() AS INTEGER
    Describe("127.0.0.1")
    Describe("192.168.10.7")
    Describe("::1")
    Describe("example.com")

    LET lan AS Net.CIDR OR Error = Net.CIDR.Parse("192.168.10.0/24")
    LET server AS Net.Address OR Error = Net.Address.Parse("192.168.10.7")
    IF lan IS Error OR server IS Error THEN
        PRINT "parse failed"
        RETURN 1
    END IF
    PRINT "prefix:", lan.PrefixLength(), "contains 192.168.10.7:", lan.Contains(server)

    LET found AS Net.Addresses OR Error = Net.Resolve("localhost", 2000)
    IF found IS Error THEN
        PRINT "resolve failed:", found.Message
        RETURN 1
    END IF
    FOR i AS INTEGER = 0 TO found.Count() - 1
        LET item AS Net.Address OR Error = found.Get(i)
        IF item IS Error THEN
            PRINT "entry", i, "failed:", item.Message
        ELSE
            PRINT "localhost ->", item.ToString()
        END IF
    END FOR
    RETURN 0
END FUNCTION
```

```
127.0.0.1 loopback: TRUE private: FALSE
192.168.10.7 loopback: FALSE private: TRUE
::1 loopback: TRUE private: FALSE
example.com is not an address: cannot parse "example.com" as an IP address
prefix: 24 contains 192.168.10.7: TRUE
localhost -> ::1
localhost -> 127.0.0.1
```

A few things to notice:

* `192.168.10.7` is *private*. Certain address ranges, including `192.168.x.x`, are reserved for home and office networks and are not reachable from the Internet.
* `example.com` is rejected by `Address.Parse`. It is a name, not an address.
* `Net.Resolve("localhost", 2000)` asks the system to resolve a name, waiting at most 2000 ms. The answer is an `Addresses` collection, in the order the system prefers, read with `Count()` and `Get(i)`. A name can have several addresses, here one IPv6 and one IPv4.

`CIDR.Parse` is just as strict as `Address.Parse`. The prefix must be plain decimal (`/8`, not `/08` or `/+8`), and the address must be the *network* address, the first one in the range. `10.0.0.1/8` is an `Error` whose cause tells you to write `10.0.0.0/8`. Why so fussy? Because CIDR ranges are often used in security rules, such as "allow connections only from this network". A typo there should fail loudly, not silently name a different network and open a hole.

## TCP: Reliable Streams

A TCP connection is opened by one side and accepted by the other. The side that accepts is called the **server**: it *listens* on an endpoint and waits for **clients** to connect. A web server is the classic example: it listens on port 443 and waits for browsers.

In Basic Next:

* `Net.TCPListen` opens a listener on one or more endpoints.
* `Accept` waits for a client to connect, and returns a stream for talking to it.
* `Net.TCPConnect` connects to a server, and returns a stream.
* `Read` and `Write` move bytes through a `POINTER TO BYTE[]` buffer. `Read` returns `EOF` when the other side has closed the connection.

The program below plays both roles at once, server and client, on the loopback interface:

```basic
IMPORT HOST.Net AS Net

FUNCTION Start() AS INTEGER
    LET loopback AS Net.Address OR Error = Net.Address.Parse("127.0.0.1")
    IF loopback IS Error THEN
        RETURN 1
    END IF
    // Port 0 asks the system for any free port.
    LET wanted AS Net.Endpoint OR Error = Net.Endpoint.Create(loopback, 0)
    IF wanted IS Error THEN
        RETURN 1
    END IF
    LET endpoints AS Net.Endpoint[1] = [wanted]
    LET listener AS Net.TCPListener OR Error = Net.TCPListen(endpoints, 8)
    IF listener IS Error THEN
        PRINT "listen failed:", listener.Message
        RETURN 1
    END IF
    LET bound AS Net.Endpoint OR Error = listener.LocalEndpoint()
    IF bound IS Error THEN
        RETURN 1
    END IF
    PRINT "listening on port", bound.Port()

    LET client AS Net.TCPStream OR Error = Net.TCPConnect(bound, 2000)
    LET server AS Net.TCPStream OR Error = listener.Accept(2000)
    IF client IS Error OR server IS Error THEN
        PRINT "connection failed"
        RETURN 1
    END IF

    LET message AS POINTER TO BYTE[] = NEW BYTE[2]
    message[0] = 72    // 'H'
    message[1] = 105   // 'i'
    LET sent AS INTEGER OR Error = client.Write(message, 2)
    IF sent IS Error THEN
        PRINT "write failed:", sent.Message
        RETURN 1
    END IF

    LET received AS POINTER TO BYTE[] = NEW BYTE[2]
    LET count AS INTEGER OR EOF OR Error = server.Read(received, 2)
    IF count IS INTEGER THEN
        PRINT "server read", count, "bytes:", received[0], received[1]
    END IF

    client.Close()
    server.Close()
    listener.Close()
    RELEASE message
    RELEASE received
    RETURN 0
END FUNCTION
```

```
listening on port 64483
server read 2 bytes: 72 105
```

Let us walk through it.

1. We create an endpoint on `127.0.0.1` with port 0. Port 0 is a special request: "give me any free port". This avoids clashing with another program that may already be using a fixed port. `LocalEndpoint()` then tells us which port the system chose.
2. `TCPListen` starts listening. The `8` is the size of the *backlog*: how many clients may be waiting to be accepted at once.
3. The client connects, and the server accepts. Each side now has a `TCPStream`. Both calls wait at most 2000 ms.
4. The client writes two bytes, 72 and 105, the ASCII codes for "H" and "i". The server reads them.
5. Everything is closed, in turn.

Notice that `Read` returns `INTEGER OR EOF OR Error`, exactly like reading a file in [chapter 13](13_files.md). A TCP stream really does behave like a file you can read and write, which is one reason it is so convenient. And notice that `Read` may return *fewer* bytes than you asked for: TCP delivers a stream, not messages, so data can arrive in pieces. Always use the returned count.

## UDP: Independent Datagrams

Because each datagram stands alone, UDP needs no connection to open or close. That makes it a good fit for short question-and-answer exchanges, such as DNS lookups or sensor readings, where a lost message is simply asked for again.

* `Net.UDPBind` opens a UDP *socket* on an endpoint.
* `SendTo` sends one datagram to an endpoint.
* `Receive(size, timeout)` waits for one datagram, and returns a `UDPPacket` that knows where it came from, how big it is, and whether it was *truncated* (cut short) to fit in `size` bytes.

```basic
IMPORT HOST.Net AS Net

FUNCTION Start() AS INTEGER
    LET loopback AS Net.Address OR Error = Net.Address.Parse("127.0.0.1")
    IF loopback IS Error THEN
        RETURN 1
    END IF
    LET any AS Net.Endpoint OR Error = Net.Endpoint.Create(loopback, 0)
    IF any IS Error THEN
        RETURN 1
    END IF
    LET receiver AS Net.UDPSocket OR Error = Net.UDPBind(any)
    LET sender AS Net.UDPSocket OR Error = Net.UDPBind(any)
    IF receiver IS Error OR sender IS Error THEN
        PRINT "bind failed"
        RETURN 1
    END IF
    LET target AS Net.Endpoint OR Error = receiver.LocalEndpoint()
    IF target IS Error THEN
        RETURN 1
    END IF

    LET datagram AS POINTER TO BYTE[] = NEW BYTE[3]
    datagram[0] = 1
    datagram[1] = 2
    datagram[2] = 3
    LET sent AS INTEGER OR Error = sender.SendTo(target, datagram, 3)
    IF sent IS Error THEN
        PRINT "send failed:", sent.Message
        RETURN 1
    END IF

    // Receive at most 16 bytes, waiting up to 2000 ms.
    LET packet AS Net.UDPPacket OR Error = receiver.Receive(16, 2000)
    IF packet IS Error THEN
        PRINT "receive failed:", packet.Message
        RETURN 1
    END IF
    LET copy AS POINTER TO BYTE[] = NEW BYTE[16]
    LET copied AS INTEGER OR Error = packet.CopyTo(copy, 16)
    IF copied IS INTEGER THEN
        PRINT "received", packet.Size(), "bytes, truncated:", packet.WasTruncated()
        PRINT "payload:", copy[0], copy[1], copy[2]
    END IF

    sender.Close()
    receiver.Close()
    RELEASE datagram
    RELEASE copy
    RETURN 0
END FUNCTION
```

```
received 3 bytes, truncated: FALSE
payload: 1 2 3
```

Compare this with the TCP program. There is no listening, no accepting, no connection: the sender simply addresses each datagram to the receiver's endpoint and sends it. On the loopback interface nothing is ever lost, but on a real network, a program using UDP must be prepared for a datagram that never arrives. That is exactly what the timeout on `Receive` is for.

## ICMP Echo

When something on a network does not work, the first question is usually: can I reach the machine at all? The classic tool for this is `ping`, which sends an ICMP Echo request and waits for the reply.

`Net.Ping` sends one ICMP Echo to an address. Three kinds of failure are reported as distinct errors: a timeout, an unreachable host, and missing permission to send ICMP. (Some systems only let privileged programs send ICMP. A host without that permission still allows every other `HOST.Net` operation.)

```basic
IMPORT HOST.Net AS Net

FUNCTION Start() AS INTEGER
    LET target AS Net.Address OR Error = Net.Address.Parse("127.0.0.1")
    IF target IS Error THEN
        RETURN 1
    END IF
    LET reply AS Net.PingReply OR Error = Net.Ping(target, 1000)
    IF reply IS Error THEN
        // Timeout, unreachable, and missing ICMP permission are distinct errors.
        PRINT "ping failed:", reply.Code, reply.Message
        RETURN 1
    END IF
    PRINT "reply from", reply.Address().ToString(), "in", reply.RoundTripMicroseconds(), "us"
    RETURN 0
END FUNCTION
```

```
reply from 127.0.0.1 in <round-trip time> us
```

The *round-trip time* is how long the request took to get there and the reply to come back. On the loopback interface it is a few microseconds; across an ocean it can be a hundred milliseconds or more, simply because light in a fibre takes time to travel that far.

## HTTP with `BNWeb`

HTTP, the protocol of the Web, is a text protocol built on top of TCP. You *could* implement it yourself with the TCP functions above, and it is a good exercise. But doing it correctly, with all its rules about headers, encodings, keep-alive connections, and security, is a lot of careful work, and easy to get subtly wrong. Real programs use the `BNWeb` module instead. It builds on `HOST.Net` to provide requests and responses with size limits, routing, filters, and local HTTP/1.1, HTTP/2, and HTTPS servers:

```basic
IMPORT BNWeb AS Web
```

Its servers, routes, cookies, sessions, and static file serving are described in [Appendix H](appendix_h_bnweb.md).

This is the layering idea again, now in your own programs: `BNWeb` handles HTTP so you do not have to, just as TCP handles lost packets so `BNWeb` does not have to, and IP moves packets so TCP does not have to.

## Interpreter and Compiler Support

Every example in this chapter runs under `bni run`, and `bnc` compiles every one of them, including the `Address` predicates (`IsIPv4`, `IsLoopback`, and so on) and `TCPStream.SetTimeouts`, `ShutdownRead`, and `ShutdownWrite`.

## Summary

* Networks are built from **layers**. IP moves packets between **addresses**; TCP and UDP deliver them to a **port** on that machine; DNS turns **names** into addresses.
* In `HOST.Net`, networking is **typed**: addresses and networks are parsed and checked before use. `Net.Resolve` is the only operation that turns a name into addresses.
* **TCP** gives reliable, ordered streams over connections, like a phone call. **UDP** sends independent datagrams with no guarantee, like postcards. **ICMP Echo** tests whether a machine answers.
* **Every operation that waits takes a timeout** and returns `T OR Error`, so an unresponsive machine becomes an error you handle, never a program that hangs.
* HTTP is built on top of these pieces by the `BNWeb` module.

So far, each of our programs does one thing at a time. A server that talks to a thousand clients cannot afford to wait for each one in turn. The next chapter shows how a program can do several things at once.

## References

- Deering, S., and Hinden, R. (2017). *Internet Protocol, Version 6 (IPv6) Specification*. RFC 8200. https://www.rfc-editor.org/rfc/rfc8200
- Eddy, W. (Ed.) (2022). *Transmission Control Protocol (TCP)*. RFC 9293. https://www.rfc-editor.org/rfc/rfc9293
- Mockapetris, P. (1987). *Domain Names — Concepts and Facilities*. RFC 1034. https://www.rfc-editor.org/rfc/rfc1034
- Postel, J. (1980). *User Datagram Protocol*. RFC 768. https://www.rfc-editor.org/rfc/rfc768
- Postel, J. (1981a). *Internet Protocol*. RFC 791. https://www.rfc-editor.org/rfc/rfc791
- Postel, J. (1981b). *Internet Control Message Protocol*. RFC 792. https://www.rfc-editor.org/rfc/rfc792

---

[Next: Concurrency →](15_concurrency.md)

# Appendix G: BNLog

[← Previous: Appendix F: BNJson](appendix_f_bnjson.md) · [Contents](toc.md)

A *log* is the diary of a running program. When something goes wrong at three in the morning on a server nobody is watching, the log is often the only witness. `PRINT` is fine while you are developing, but a real log needs more: a time for each event, a way to say how serious it is, and a way to send it somewhere other than the screen.

`BNLog` splits a log record into three independent questions:

- **Severity**: how important is this event?
- **Format**: what does the written record look like?
- **Destination**: where does the record go?

Keeping these apart means you can change one without touching the others. The code that says `app.Info("order placed")` does not care whether the line ends up on the terminal, in a file, or on a log server across the network. You import the module and choose the destination with a factory on `Log.Logger`.

## Writing messages

`ToPipe` creates a logger that writes to standard output or standard error. Here it uses the syslog format, so each record carries a timestamp, the host name, the application name, and the message.

```basic
IMPORT BNLog AS Log

FUNCTION Start() AS INTEGER
    LET app AS Log.Logger = Log.Logger.ToPipe("shop", "edge01", Log.FORMAT_SYSLOG, Log.PIPE_STDOUT)
    LET wrote AS VOID OR Error = app.Info("order placed")
    IF wrote IS Error THEN
        EPRINT wrote
        RETURN 1
    END IF
    LET hidden AS VOID OR Error = app.Debug("cart details")
    LET closed AS VOID OR Error = app.Close()
    IF hidden IS Error OR closed IS Error THEN
        RETURN 1
    END IF
    RETURN 0
END FUNCTION
```

### Severity levels

The levels come from syslog, the Unix logging system designed by Eric Allman in the 1980s and later standardized. From most to least severe they are `Emerg`, `Alert`, `Crit`, `Error`, `Warn`, `Notice`, `Info`, and `Debug`. Reusing an old, well-known scale has a practical benefit: every log tool in the world already understands it.

A logger has a *threshold level*. It writes events at that level or more severe, and silently drops the rest. This logger starts at `Log.Level.INFO`, so the `Info` message is written and the `Debug` message is filtered out. Call `SetLevel(Log.Level.DEBUG)` to see debug messages too.

Why filter instead of deleting the debug lines from the code? Because the day you need them is the day something is already broken. With a threshold you leave the detailed messages in place, keep production quiet, and turn the detail on when you need it.

Notice also that every call returns `VOID OR Error`. Writing a log line is I/O, and I/O can fail: the disk fills up, the pipe closes. Basic Next does not hide that failure.

Pass an `Error` value to `LogError(level, failure)` to put its message in the record and derive the syslog message ID from its domain and code. `SetSyslogOptions` sets the facility and can add structured metadata under your enterprise number. Leave cause disclosure disabled when the cause may contain details that should stay out of the log.

## Access logs

Web servers keep a special kind of log: one line per HTTP request. The most common layout is the Apache Combined Log Format, and many analysis tools read it directly. To write one, fill a `Log.Apache` value and pass it to `Access`:

```basic
IMPORT BNLog AS Log

FUNCTION Start() AS INTEGER
    LET web AS Log.Logger = Log.Logger.ToPipe("web", "edge01", Log.FORMAT_APACHE, Log.PIPE_STDOUT)
    LET request AS Log.Apache
    request.remote = "203.0.113.7"
    request.method = "GET"
    request.path = "/orders?page=2"
    request.protocol = "HTTP/1.1"
    request.status = 200
    request.bytes = 512
    LET line AS VOID OR Error = web.Access(request)
    IF line IS Error THEN
        EPRINT line
        RETURN 1
    END IF
    RETURN 0
END FUNCTION
```

The access record contains `GET /orders HTTP/1.1`. Where did `?page=2` go? BNLog removes query strings and fragments from the request path and the referrer. Query strings often carry private data, such as search terms, session tokens, or e-mail addresses, and logs are usually kept for a long time and read by many people. Dropping them by default is the safe choice: a secret that was never written cannot leak.

## Destinations and errors

Three more factories choose other destinations:

- `ToFile` appends records to a file.
- `ToSyslogUDP` and `ToSyslogTCP` send records to a syslog receiver on the network. They take a `HOST.Net.Endpoint`.

UDP is fire-and-forget: fast, but a record can be lost without anyone knowing. TCP delivers in order and reports a broken connection, at the cost of a little more work. Pick UDP when losing a line is acceptable, and TCP when it is not.

`ToPipe` cannot fail, so it returns a plain `Logger`. The file and network factories return `Logger OR Error`, because opening a file or connecting to a server can fail. As everywhere in Basic Next, handle write and close errors where they occur, not somewhere far away.

### How long a record can be

BNLog limits the size of each record, so a huge message logged by mistake, such as a whole file, cannot flood the log. The limit is 65,536 bytes. This program makes a message twice as long and measures the record:

```basic
IMPORT BNLog AS Log

FUNCTION Start() AS VOID
    LET message AS STRING = "x"
    FOR i = 1 TO 17
        message = message + message
    END FOR
    LET record AS STRING = Log.FormatSyslog(Log.Level.INFO, "2026-03-01T12:00:00Z", "web01", "shop", message)
    PRINT SIZEOF(message), SIZEOF(record)
END FUNCTION
```

```text
131072 65536
```

The record stops at the limit and the rest of the message is left out, without an error. BNLog never cuts in the middle of a character. The limit counts bytes and not characters, so a text with accents or emoji reaches it sooner.

Over UDP the limit is a little smaller: `ToSyslogUDP` cuts each record at 65,507 bytes. The record travels in one datagram, and that is the most an IPv4 datagram can carry. Some systems allow even less. macOS, for example, refuses datagrams above 9,216 bytes unless its settings are changed. The record is then not sent, and the call returns an `Error`. If your messages can be long, prefer `ToSyslogTCP`, or keep the message short and store the large content somewhere else.

Over TCP a record can also be cut by a failure: if the receiver stops reading, a write may fail after part of the record was sent. The call returns an `Error`, and BNLog starts the next record on a new line, so the two never mix.

---

[Next: Appendix H: BNWeb →](appendix_h_bnweb.md)

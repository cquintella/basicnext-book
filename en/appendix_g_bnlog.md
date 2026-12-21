# Appendix G: BNLog

[← Previous: Appendix F: BNJson](appendix_f_bnjson.md) · [Contents](toc.md)

`BNLog` separates the severity of an event, the format of its record and the destination that receives it. Import the module and use a factory on `Log.Logger` to choose a destination.

## Writing messages

`ToPipe` creates a logger for standard output or standard error. A syslog record includes a timestamp, hostname, application name and message.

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

The logger starts at `Log.Level.INFO`, so it writes the `Info` message and filters the `Debug` message. Call `SetLevel(Log.Level.DEBUG)` to include debug messages. The same logger offers `Emerg`, `Alert`, `Crit`, `Error`, `Warn` and `Notice` for the other severities.

## Access logs

An Apache Combined Log Format record describes a request. Fill a `Log.Apache` value and pass it to `Access`.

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

The access record contains `GET /orders HTTP/1.1`. BNLog removes query strings and fragments from the request path and referrer.

## Destinations and errors

Use `ToFile` to append to a file. Use `ToSyslogUDP` or `ToSyslogTCP` to send records to a syslog receiver. The file and network factories return `Logger OR Error` because opening the destination can fail. Network factories take a `HOST.Net.Endpoint`. Handle write and close errors where they occur.

---

[Next: Appendix H: BNWeb →](appendix_h_bnweb.md)

# Appendix H: BNWeb

[← Previous: Appendix G: BNLog](appendix_g_bnlog.md) · [Contents](toc.md)

`BNWeb` is the optional domain library for HTTP communication in Basic Next. It provides HTTP server and client adapters, route registration, middleware filters, cookie handling, session management, static file serving, and security access control.

`BNWeb` is supported under both toolchain backends: the reference interpreter (`bni`) and the native LLVM compiler (`bnc`).

## Architecture and Capability Model

In accordance with Basic Next architectural principles, `BNWeb` is completely decoupled from the language core runtime (`bn_rt`) and the compiler executable (`bnc`). When compiled with `bnc`, the static web library is linked conditionally into the final binary only if symbols from `BNWeb` appear in the emitted intermediate representation.

`BNWeb` requires explicit imports and does not grant ambient system privileges:
* Network socket operations require `IMPORT HOST.Net AS Net`.
* Static file serving requires `IMPORT HOST.FileSystem AS FS`.
* Logging integrations require `IMPORT BNLog AS Log`.

To import the web module:

```basic
IMPORT BNWeb AS Web
IMPORT HOST.Net AS Net
```

## HTTP Server and Route Registration

An HTTP server is instantiated using `NEW Web.Server()`. Handlers and filters are standard Basic Next functions accepting a `Web.Request` and a `Web.Response`.

Routes are registered with HTTP method and path pattern. The server binds to a `Net.Endpoint` and begins accepting connections:

```basic
IMPORT BNWeb AS Web
IMPORT HOST.Net AS Net

FUNCTION HelloHandler(request AS Web.Request, response AS Web.Response) AS VOID
    IF response.SetStatus(200) IS Error THEN
        RETURN
    END IF
    IF response.SetHeader("Content-Type", "text/plain") IS Error THEN
        RETURN
    END IF
    IF response.Write("Hello from Basic Next!") IS Error THEN
        RETURN
    END IF
END FUNCTION

FUNCTION Filter(request AS Web.Request, response AS Web.Response) AS VOID
    IF response.SetHeader("X-Framework", "BasicNext") IS Error THEN
        RETURN
    END IF
END FUNCTION

FUNCTION Start() AS VOID
    LET address AS Net.Address OR Error = Net.Address.Parse("127.0.0.1")
    IF address IS Error THEN
        PRINT "address parse failed"
        RETURN
    END IF
    LET endpoint AS Net.Endpoint OR Error = Net.Endpoint.Create(address, 8080)
    IF endpoint IS Error THEN
        PRINT "endpoint creation failed"
        RETURN
    END IF

    LET server AS Web.Server = NEW Web.Server()
    IF server.AddFilter(Filter) IS Error THEN
        PRINT "filter registration failed"
        RETURN
    END IF
    IF server.Route("GET", "/", HelloHandler) IS Error THEN
        PRINT "route registration failed"
        RETURN
    END IF

    LET started AS VOID OR Error = server.Start(endpoint)
    IF started IS Error THEN
        PRINT "server start failed"
        RETURN
    END IF
    PRINT "Server listening on port 8080"
END FUNCTION
```

## Cookies and Cookie Jars

`BNWeb` supports cookies directly on responses and through client-side cookie jars.

### Response Cookies

Cookies can be configured with standard attributes including max age, domain, path, `Secure`, `HttpOnly`, and `SameSite` policies:

```basic
IMPORT BNWeb AS Web

FUNCTION ConfigureResponse() AS VOID
    LET resp AS Web.Response = NEW Web.Response()
    IF resp.SetStatus(200) IS Error THEN
        RETURN
    END IF
    IF resp.SetCookieWithPolicy("auth", "session_token", "example.com", "/", 3600000, TRUE, TRUE, "Strict") IS Error THEN
        PRINT "cookie configuration failed"
        RETURN
    END IF
END FUNCTION
```

### Client CookieJar

The `Web.CookieJar` class maintains a store of cookies partitioned by domain and path:

```basic
IMPORT BNWeb AS Web

FUNCTION Start() AS VOID
    LET jar AS Web.CookieJar = NEW Web.CookieJar()
    IF jar.Set("token", "abc123xyz", "example.test", "/", 60000) IS Error THEN
        PRINT "cookie set error"
        RETURN
    END IF

    LET token AS STRING OR Error = jar.Get("token", "example.test", "/")
    IF token IS Error THEN
        PRINT "cookie lookup error"
        RETURN
    END IF
    PRINT "Retrieved cookie:", token
    PRINT "Total cookies:", jar.Count()
END FUNCTION
```

## Session Management

`BNWeb` provides server-side session management via `Web.SessionStore`:
* Created with a maximum capacity and an idle timeout in milliseconds.
* Generates opaque session identifiers via `store.Create(data)`.
* Retrieves stored session data via `store.Get(sessionId)`.

```basic
IMPORT BNWeb AS Web

FUNCTION Start() AS VOID
    LET store AS Web.SessionStore OR Error = Web.SessionStore.New(1000, 1800000)
    IF store IS Error THEN
        PRINT "failed to create session store"
        RETURN
    END IF

    LET sid AS STRING OR Error = store.Create("user_id=42;role=admin")
    IF sid IS Error THEN
        PRINT "failed to create session"
        RETURN
    END IF

    LET sessionData AS STRING OR Error = store.Get(sid)
    IF sessionData IS Error THEN
        PRINT "session lookup failed"
        RETURN
    END IF
    PRINT "Session data:", sessionData
END FUNCTION
```

## Static File Serving

Static files can be served from a local directory under a defined URL prefix. To maintain security boundaries:
* The calling program must explicitly import `HOST.FileSystem`. Without this capability, `server.Static` returns an error.
* Directory traversal attacks (`..` and embedded null bytes) are rejected automatically.
* Hidden files and dot-segments are excluded from serving.
* Index files (`index.html`) are resolved within directories.

```basic
IMPORT BNWeb AS Web
IMPORT HOST.FileSystem AS FS

FUNCTION ConfigureStatic(server AS Web.Server) AS VOID
    LET result AS VOID OR Error = server.Static("/static", "/var/www/public")
    IF result IS Error THEN
        PRINT "static file configuration failed:", result.Message
        RETURN
    END IF
END FUNCTION
```

## HTML Scraping and Network Access Control (ACL)

`BNWeb` includes helper utilities for inspecting HTML responses and restricting endpoints by subnet:

```basic
IMPORT BNWeb AS Web
IMPORT HOST.Net AS Net

FUNCTION Start() AS VOID
    LET scraper AS Web.Scraper = NEW Web.Scraper("<title>Overview</title><div>Content</div>")
    PRINT "Title:", scraper.Text("title")
    PRINT "Div:", scraper.Text("div")

    LET acl AS Web.ACL = NEW Web.ACL()
    LET privateRange AS Net.CIDR OR Error = Net.CIDR.Parse("192.168.0.0/16")
    IF privateRange IS Error THEN
        PRINT "invalid CIDR"
        RETURN
    END IF
    IF acl.Deny(privateRange) IS Error THEN
        PRINT "failed to register subnet rule"
        RETURN
    END IF

    LET clientIp AS Net.Address OR Error = Net.Address.Parse("192.168.1.100")
    IF clientIp IS Error THEN
        PRINT "invalid address"
        RETURN
    END IF
    LET isDenied AS BOOLEAN OR Error = acl.Check(clientIp)
    IF isDenied IS Error THEN
        PRINT "ACL check failed"
        RETURN
    END IF
    PRINT "Access denied:", isDenied
END FUNCTION
```

## Egress Policies: Where a Client May Connect

A program that fetches URLs it did not write itself, such as links in a
document or addresses a user typed, should not be able to reach every
machine on the network. An *egress policy* is the list of places a client
may connect to. This program allows HTTPS to one network only, then asks
for an address outside it, then builds a policy with a bad setting:

```basic
IMPORT BNWeb AS Web

FUNCTION Start() AS VOID
    // HTTPS only, to one public network, on port 443,
    // following at most 2 redirects, 10 seconds in all.
    LET policy AS Web.EgressPolicy OR Error = Web.EgressPolicy.New("https", "93.184.215.0/24", "443", 2, 10000)
    IF policy IS Error THEN
        PRINT "invalid policy:", policy.Message
        RETURN
    END IF
    LET client AS Web.Client = NEW Web.Client()
    LET outside AS Web.Response OR Error = client.RequestWithPolicy("GET", "https://1.1.1.1/", "", policy)
    IF outside IS Error THEN
        PRINT "outside the policy:", outside.Code = Web.EGRESS_DENIED
    END IF
    LET broken AS Web.EgressPolicy OR Error = Web.EgressPolicy.New("https", "93.184.215.0/24", "443", -1, 10000)
    IF broken IS Error THEN
        PRINT "invalid setting:", broken.Code = Web.INVALID_ARGUMENT
    END IF
END FUNCTION
```

```text
outside the policy: TRUE
invalid setting: TRUE
```

The request to `1.1.1.1` is refused before any connection is opened.

`Web.EgressPolicy.New(schemes, cidrs, ports, maxRedirects, totalDeadlineMs)`
takes five arguments:

- `schemes`: the URL schemes allowed, separated by commas: `"https"`, or `"http,https"`.
- `cidrs`: the networks allowed, as CIDR blocks separated by commas, IPv4 or IPv6: `"93.184.215.0/24,2606:2800::/32"`. A request is allowed when one address its host name resolves to is in one of the blocks.
- `ports`: the ports allowed, separated by commas, from 1 to 65535: `"443"`, or `"80,443"`.
- `maxRedirects`: how many redirects the client follows, from 0 to 10. With 0 it follows none, and a redirect answer is an error.
- `totalDeadlineMs`: the time the whole request may take, redirects included, from 1 to 600000 milliseconds.

Each list holds at most 64 items. An empty `cidrs` or `ports` list allows
nothing. A setting outside these rules does not stop the program: `New`
returns an `Error` with `Web.INVALID_ARGUMENT`, as the last lines of the
example show.

Pass the policy to `RequestWithPolicy` instead of calling `Request`. A
request outside the policy returns `Web.EGRESS_DENIED`. `Request` uses no
lists, follows at most 10 redirects, and gives the whole request 120000
milliseconds.

When `cidrs` is configured, only addresses within those CIDR blocks
are contacted; without an egress policy, `Client.Request` connects to
any resolved destination.

## HTTPS Clients and Trusted Certificates

A company server often has a certificate signed by the company's own
certificate authority (CA), not by a public one. Your operating system does
not know that CA, so an HTTPS request to the server fails until you tell the
client to trust it.

Save the CA certificate, in PEM format, as `bn-cacert.pem` beside your
program, and run the program as usual:

```basic
IMPORT BNWeb AS Web

FUNCTION Start() AS INTEGER
    IF LEN(HOST.Args) < 2 THEN
        PRINT "usage: https_private_ca <https-url>"
        RETURN 2
    END IF
    LET client AS Web.Client = NEW Web.Client()
    LET response AS Web.Response OR Error = client.Request("GET", HOST.Args[1], "")
    IF response IS Error THEN
        PRINT "request failed:", response.Code = Web.HTTP_FAILED
        PRINT response.Cause
        RETURN 1
    END IF
    PRINT "status", response.Status()
    RETURN 0
END FUNCTION
```

```text
$ cp company-ca.pem bn-cacert.pem
$ bni run https_private_ca.bn -- https://intranet.example.com/
```

The client trusts these certificates, and no others:

- the operating system's trust store, always;
- added to it, one extra PEM file: the file named by the environment variable `BN_CA_FILE` when it is set, otherwise `bn-cacert.pem`, and then `bn-ca.pem`, in the program's directory.

"The program's directory" is the directory of the `.bn` file you run with
`bni`, and the directory of the executable that `bnc` built. The variables
`SSL_CERT_FILE` and `SSL_CERT_DIR` that other tools read do not change what
a Basic Next program trusts.

An extra file is never skipped. If `BN_CA_FILE` names a file that cannot be
read, or the chosen file holds no valid certificate, the request fails with
`Web.HTTP_FAILED` before any name is resolved. This program sends a request
to a loopback address:

```basic
IMPORT BNWeb AS Web

FUNCTION Start() AS VOID
    LET client AS Web.Client = NEW Web.Client()
    LET response AS Web.Response OR Error = client.Request("GET", "https://127.0.0.1/", "")
    IF response IS Error THEN
        PRINT "HTTP failure:", response.Code = Web.HTTP_FAILED
    ELSE
        PRINT "status", response.Status()
    END IF
END FUNCTION
```

Run as it is, the trusted certificates are fine and the client then refuses
the loopback destination, which is `Web.EGRESS_DENIED`:

```text
HTTP failure: FALSE
```

Run with `BN_CA_FILE=/etc/bn/missing-ca.pem`, the missing file stops the
request first:

```text
HTTP failure: TRUE
```

The client refuses loopback and private-network destinations whatever the
certificates, so the server must have a public address.

---

[Next: Appendix I: BNData →](appendix_i_bndata.md)

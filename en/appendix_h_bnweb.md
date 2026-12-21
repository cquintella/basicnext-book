# Appendix H: BNWeb

[← Previous: Appendix G: BNLog](appendix_g_bnlog.md) · [Contents](toc.md)

HTTP is the protocol of the web. A browser (the *client*) sends a request such as "GET /index.html", and a *server* sends back a response: a status code, some headers, and a body. Almost every networked program today speaks HTTP, even ones that never show a web page, because it is the common language of APIs.

`BNWeb` is the optional library for HTTP in Basic Next. It gives you a server and a client, route registration, middleware filters, cookies, sessions, static file serving, and access control. It works under both toolchain backends: the reference interpreter (`bni`) and the native LLVM compiler (`bnc`).

## Architecture and Capability Model

`BNWeb` is a library, not part of the language. It is completely separate from the core runtime (`bn_rt`) and from the compiler (`bnc`). When you compile with `bnc`, the web library is linked into your executable only if your program actually uses a `BNWeb` symbol. A command-line tool that never touches HTTP does not carry a web server inside it.

`BNWeb` also gives you no hidden powers. A library that talks to the network and reads files could do a lot of damage, so each power must be imported explicitly by your program:

* Network sockets require `IMPORT HOST.Net AS Net`.
* Serving static files requires `IMPORT HOST.FileSystem AS FS`.
* Logging requires `IMPORT BNLog AS Log`.

This is the capability model of Chapter 12 at work. By reading the imports at the top of a file you can tell what the program is able to do, without reading the rest.

To import the web module:

```basic
IMPORT BNWeb AS Web
IMPORT HOST.Net AS Net
```

## HTTP Server and Route Registration

A web server has one basic job: look at each request, decide which piece of code should answer it, and run that code. The rule "requests for this method and this path go to that function" is called a *route*.

You create a server with `NEW Web.Server()`. Handlers are ordinary Basic Next functions that take a `Web.Request` (what the client asked) and a `Web.Response` (what you will send back). You register each route with an HTTP method and a path pattern, bind the server to a `Net.Endpoint` (an address plus a port), and start accepting connections:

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

The function `Filter` is a *middleware filter*. It has the same shape as a handler, but it runs on every request, before the route's handler. Filters are where you put work that applies to everything: adding a common header, checking authentication, logging the request. Writing that code once, in a filter, is better than copying it into every handler.

Notice how many `IF ... IS Error` checks the program has. Setting a status, a header, or writing the body can each fail (the client may have hung up, a header name may be invalid). This is typical Basic Next code: each step that can fail says so, and each failure is handled at the line where it happens. It is longer than code that ignores errors, but there are no surprises.

## Cookies and Cookie Jars

HTTP is *stateless*: each request stands alone, and the server does not remember the previous one. So how does a shop know that the person adding a book to the cart is the same person who logged in a minute ago? With a *cookie*: a small named value that the server sends to the browser, and that the browser sends back with every later request to the same site.

`BNWeb` supports cookies on the server side, in responses, and on the client side, in cookie jars.

### Response Cookies

A cookie has attributes that control where and how long it lives, and they matter a lot for security:

- **Max age**: how long the browser keeps it.
- **Domain** and **path**: which requests the browser sends it with.
- **`Secure`**: send it only over HTTPS, never in plain text.
- **`HttpOnly`**: JavaScript in the page cannot read it, so a script injected by an attacker cannot steal it.
- **`SameSite`**: whether it is sent when another site links to yours. `Strict` blocks a whole class of attacks called cross-site request forgery.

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

When your program is the client, it needs to remember the cookies that servers send it. A `Web.CookieJar` does that. It stores cookies by domain and path, just like a browser, so a cookie from one site is never sent to another:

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

A cookie travels to the browser, and the user can read and change it. So you should never put `role=admin` in a cookie: anyone could edit it. The usual solution is a *session*. The server keeps the real data in its own memory and gives the browser only a random, meaningless identifier. When the identifier comes back, the server looks up the data.

`BNWeb` provides server-side sessions through `Web.SessionStore`:

* You create it with a maximum capacity and an idle timeout in milliseconds.
* `store.Create(data)` stores the data and returns an opaque session identifier.
* `store.Get(sessionId)` returns the stored data.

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

Why a capacity and a timeout? Without them, a client could create sessions forever until the server ran out of memory. The timeout also limits the damage of a stolen identifier: after half an hour of inactivity (1 800 000 ms here), it is worthless.

## Static File Serving

Not every response is computed. Images, style sheets, and plain HTML pages are just files on disk, sent as they are. These are called *static files*. You can serve them from a local directory under a URL prefix.

Serving files to strangers on the internet is dangerous, so `BNWeb` builds in several protections:

* Your program must import `HOST.FileSystem` explicitly. Without that capability, `server.Static` returns an error.
* Directory traversal attacks are rejected. A request for `/static/../../etc/passwd` tries to climb out of the public directory with `..`; `BNWeb` refuses `..` segments and embedded null bytes.
* Hidden files and dot-segments (such as `.git` or `.env`, which often hold secrets) are never served.
* A request for a directory is answered with its `index.html`.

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

`BNWeb` also has two small helpers. `Web.Scraper` extracts text from an HTML document, which is useful when you read a web page from a program. `Web.ACL` (access control list) decides whether a client address is allowed, based on network blocks written in CIDR notation: `192.168.0.0/16` means "every address that starts with 192.168".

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

A program that fetches URLs it did not write itself, such as links in a document or addresses a user typed, should not be able to reach every machine on the network. If it could, an attacker might give it the address of an internal admin page or of a cloud metadata service and use your server as a door into your private network. This attack is called *server-side request forgery* (SSRF).

An *egress policy* is the list of places a client may connect to. (Egress means "going out".) This program allows HTTPS to one network only, then asks for an address outside it, then builds a policy with a bad setting:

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

`Web.EgressPolicy.New(schemes, cidrs, ports, maxRedirects, totalDeadlineMs)` takes five arguments:

- `schemes`: the URL schemes allowed, separated by commas: `"https"`, or `"http,https"`.
- `cidrs`: the networks allowed, as CIDR blocks separated by commas, IPv4 or IPv6: `"93.184.215.0/24,2606:2800::/32"`. A request is allowed when one address its host name resolves to is in one of the blocks.
- `ports`: the ports allowed, separated by commas, from 1 to 65535: `"443"`, or `"80,443"`.
- `maxRedirects`: how many redirects the client follows, from 0 to 10. With 0 it follows none, and a redirect answer is an error.
- `totalDeadlineMs`: the time the whole request may take, redirects included, from 1 to 600000 milliseconds.

Each list holds at most 64 items. An empty `cidrs` or `ports` list allows nothing. A setting outside these rules does not stop the program: `New` returns an `Error` with `Web.INVALID_ARGUMENT`, as the last lines of the example show.

Pass the policy to `RequestWithPolicy` instead of calling `Request`. A request outside the policy returns `Web.EGRESS_DENIED`. `Request` uses no lists, follows at most 10 redirects, and gives the whole request 120000 milliseconds.

When `cidrs` is configured, only addresses within those CIDR blocks are contacted; without an egress policy, `Client.Request` connects to any resolved destination.

> **Design note: why does the policy count redirects and check every address?**
> A redirect is the server saying "go over there instead". An attacker who cannot give you a forbidden address directly can give you an allowed one that redirects to it, or a host name that resolves to a private address. That is why the policy is checked on the resolved address, and again on every redirect, and why the number of redirects and the total time are limited. An empty list allows nothing because a security rule should fail *closed*: if you forget to fill it in, the program refuses, instead of quietly allowing everything.

## HTTPS Clients and Trusted Certificates

HTTPS protects a connection in two ways: it encrypts the data, and it proves that the server is who it claims to be. The proof is a *certificate*, signed by a *certificate authority* (CA) that your computer already trusts. Operating systems and browsers ship with a list of more than a hundred public CAs.

A company server often has a certificate signed by the company's own CA, not by a public one. Your operating system does not know that CA, so an HTTPS request to the server fails until you tell the client to trust it.

Save the CA certificate, in PEM format, as `bn-cacert.pem` beside your program, and run the program as usual:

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

"The program's directory" is the directory of the `.bn` file you run with `bni`, and the directory of the executable that `bnc` built. The variables `SSL_CERT_FILE` and `SSL_CERT_DIR` that other tools read do not change what a Basic Next program trusts.

An extra file is never skipped. If `BN_CA_FILE` names a file that cannot be read, or the chosen file holds no valid certificate, the request fails with `Web.HTTP_FAILED` before any name is resolved. Why so strict? If a broken CA file were silently ignored, the program would keep working against public servers and fail mysteriously against the one server you configured it for, or worse, you would believe a trust setting was active when it was not. Failing loudly puts the error where the mistake is. This program sends a request to a loopback address:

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

Run as it is, the trusted certificates are fine and the client then refuses the loopback destination, which is `Web.EGRESS_DENIED`:

```text
HTTP failure: FALSE
```

Run with `BN_CA_FILE=/etc/bn/missing-ca.pem`, the missing file stops the request first:

```text
HTTP failure: TRUE
```

The client refuses loopback and private-network destinations whatever the certificates, so the server must have a public address.

---

[Next: Appendix I: BNData →](appendix_i_bndata.md)

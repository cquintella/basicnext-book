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

## HTML Scraping

`Web.Scraper` extracts text from an HTML document, which is useful when you read a web page from a program.

```basic
IMPORT BNWeb AS Web

FUNCTION Start() AS VOID
    LET scraper AS Web.Scraper = NEW Web.Scraper("<title>Overview</title><div>Content</div>")
    PRINT "Title:", scraper.Text("title")
    PRINT "Div:", scraper.Text("div")
END FUNCTION
```

```text
Title: Overview
Div: Content
```

## Where a Client May Connect

`Client.Request` connects to any address its URL names, `127.0.0.1` and the private networks included. That is what you want when the program talks to your own servers. It is a danger when the URL comes from someone else, such as a link in a document or an address a user typed. An attacker might give the program the address of an internal admin page or of a cloud metadata service, and use your server as a door into your private network. This attack is called *server-side request forgery* (SSRF).

`BNWeb` has no setting that limits where a client connects: that is the work of the operating system's firewall. If your program fetches URLs it did not write, block its way to loopback, private and metadata addresses there, for the user or the machine it runs as.

A check inside the program, such as a list of host names it accepts, is a good second barrier, but not enough alone. A host name can resolve to a private address, and an accepted server can answer with a redirect to another host, which the client follows, up to 10 times.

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

An extra file is never skipped. If `BN_CA_FILE` names a file that cannot be read, or the chosen file holds no valid certificate, the request fails with `Web.HTTP_FAILED` before any name is resolved. Why so strict? If a broken CA file were silently ignored, the program would keep working against public servers and fail mysteriously against the one server you configured it for, or worse, you would believe a trust setting was active when it was not. Failing loudly puts the error where the mistake is. This program sends a request to its own machine, where no HTTPS server is running:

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

Run as it is, the trusted certificates are fine, so the client goes on and tries to connect. Nobody answers, which is another error, `Web.CONNECTION_FAILED`:

```text
HTTP failure: FALSE
```

Run with `BN_CA_FILE=/etc/bn/missing-ca.pem`, the missing file stops the request first:

```text
HTTP failure: TRUE
```

---

[Next: Appendix I: BNData →](appendix_i_bndata.md)

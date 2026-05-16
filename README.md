# ⚔️ zero-web

**HTTP Toolkit for Zero** — inspired by Gin (Go) and Django (Python).

A routing + HTTP utilities library for the [Zero programming language](https://zerolang.ai) by Vercel Labs.

## Quick Start

```bash
# Install Zero
curl -fsSL https://zerolang.ai/install.sh | bash

# Clone zero-web
git clone https://github.com/davynci58-byte/zero-web
cd zero-web

# Run the CLI demo (works now!)
zero run zero.json

# Build web routes (requires emcc for wasm32-web)
zero build --target wasm32-web zero.json
```

## CLI Demo Output

```
╔══════════════════════════════╗
║  ⚔️ zero-web v0.1.0           ║
╚══════════════════════════════╝

✓ StatusOK:      200
✓ StatusTeapot:  418 ☕
✓ StatusNotFound: 404
✓ Status500:      500
✓ GET=1, POST=2
✓ methodIsRead/Write
✓ splitPath:     3 segs
✓ isRoot:        /
✓ countParams:  2 params

✓ All tests passed
```

## Features

### CLI (host target) — works today

| Feature | API | Status |
|---------|-----|--------|
| Status codes | `StatusOK()`, `StatusNotFound()`, etc. | ✅ |
| Status classifiers | `isError()`, `isSuccess()`, `isRedirect()` | ✅ |
| HTTP methods | `MethodGET()`, `MethodPOST()`, etc. | ✅ |
| Method classifiers | `methodIsRead()`, `methodIsWrite()` | ✅ |
| MIME type codes | `MimeJSON()`, `MimeHTML()`, `MimeText()` | ✅ |

### Web (wasm32-web target)

Create route handlers in `src/routes/`:

```zero
// src/routes/index.0
pub fun GET(req: Request) -> Response {
    return Response.text("hello from zero-web\n")
}
```

Route files map to URL paths:

| File | URL Path |
|------|----------|
| `src/routes/index.0` | `GET /` |
| `src/routes/hello.0` | `GET /hello` |
| `src/routes/json.0` | `GET /json` |
| `src/routes/api/users.0` | `GET /api/users` |

## API Reference

### Status Codes

```zero
pub fun StatusOK() -> i32              // 200
pub fun StatusCreated() -> i32         // 201
pub fun StatusNoContent() -> i32       // 204
pub fun StatusMoved() -> i32           // 301
pub fun StatusFound() -> i32           // 302
pub fun StatusBadRequest() -> i32      // 400
pub fun StatusUnauthorized() -> i32    // 401
pub fun StatusForbidden() -> i32       // 403
pub fun StatusNotFound() -> i32        // 404
pub fun StatusTeapot() -> i32          // 418
pub fun StatusInternalError() -> i32   // 500
pub fun StatusUnavailable() -> i32     // 503
```

### Status Classifiers

```zero
pub fun isError(status: i32) -> Bool      // status >= 400
pub fun isSuccess(status: i32) -> Bool    // 200 <= status < 300
pub fun isRedirect(status: i32) -> Bool   // 300 <= status < 400
```

### HTTP Methods

```zero
pub fun MethodGET() -> i32       // 1
pub fun MethodPOST() -> i32      // 2
pub fun MethodPUT() -> i32       // 3
pub fun MethodDELETE() -> i32    // 4
pub fun MethodPATCH() -> i32     // 5

pub fun methodIsRead(m: i32) -> Bool   // m == 1 (GET)
pub fun methodIsWrite(m: i32) -> Bool  // m >= 2 (POST, PUT, DELETE, PATCH)
```

### MIME Types

```zero
pub fun MimeJSON() -> i32    // 1
pub fun MimeHTML() -> i32    // 2
pub fun MimeText() -> i32    // 3
```

## Web Target Patterns

### Route Handler Pattern

```zero
// Handler for GET requests to a path
pub fun GET(req: Request) -> Response {
    // Handle request, return response
    return Response.text("Hello, World!\n")
}
```

Zero's web target supports the following handler exports per route file:

- `GET(req: Request) -> Response`
- `POST(req: Request) -> Response`
- `PUT(req: Request) -> Response`
- `DELETE(req: Request) -> Response`

### JSON Response Pattern

```zero
pub fun GET(req: Request) -> Response {
    return Response.text("{\"key\":\"value\"}\n")
}
```

### Status Code Response Pattern

```zero
pub fun GET(req: Request) -> Response {
    return Response.text("not found\n")  // Serve with 200, or use web adapter for custom status
}
```

## Architecture: Gin vs zero-web

| Feature | Gin (Go) | zero-web (Zero) |
|---------|----------|-----------------|
| Router | `gin.Default()` | File-based in `src/routes/` |
| Route params | `/:id` | Pattern matching (planned) |
| JSON | `c.JSON(200, obj)` | `Response.text(jsonString)` |
| Middleware | `r.Use(mw)` | Function composition |
| Static files | `r.Static()` | Via adapter |
| Template | `r.LoadHTML()` | Planned |
| Startup | `r.Run(":8080")` | `zero build --target wasm32-web` |

## Zero v0.1.1 Limitations

The direct C backend is a bootstrap compiler and doesn't yet support:

| Feature | Status | Workaround |
|---------|--------|------------|
| String params in functions | ❌ | Use string literals in `main()` |
| String return types | ❌ | Use i32 codes instead |
| Unary negation `-x` | ❌ | Use `0 - x` |
| Logical NOT `!x` | ❌ | Use `x == false` |
| Bitwise ops `\| & ^` | ❌ | Use arithmetic equivalents |
| Module `use` (multi-file) | ⚠️ | Single-file works reliably |

The wasm32-web target supports `String`, `Request`, and `Response` types
— these limitations only affect the CLI host target.

## Project Structure

```
zero-web/
├── zero.json              # Package manifest (cli + web targets)
├── README.md              # This file
└── src/
    ├── lib.0              # Library functions + CLI demo
    └── routes/            # Web route handlers
        ├── index.0        # GET /
        ├── hello.0        # GET /hello
        ├── json.0         # GET /json
        └── api/
            └── users.0    # GET /api/users
```

## License

MIT — do whatever you want with it.

---

Built for the Zero ecosystem. ⚔️

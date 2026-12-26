# SerPy

**A minimal ASGI web framework for Python, small enough to read in one sitting.**

[![PyPI version](https://img.shields.io/pypi/v/serpy-rest.svg)](https://pypi.org/project/serpy-rest/)
[![Python 3.7+](https://img.shields.io/badge/python-3.7%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](#license)

SerPy provides the essentials for building JSON APIs: decorator-based routing, path and query parameters, JSON request bodies, and middleware. The whole framework is a single file of about 190 lines that imports only the Python standard library, so it is also a practical way to learn how ASGI frameworks work.

> **Project status:** early release (0.1.1). SerPy suits learning, prototypes, and small internal services. See [Limitations](#limitations) before relying on it in production.

## Contents

- [Features](#features)
- [Installation](#installation)
- [Quick start](#quick-start)
- [Guide](#guide)
  - [Routing](#routing)
  - [Requests](#requests)
  - [Responses](#responses)
  - [Middleware](#middleware)
  - [Routers](#routers)
- [API reference](#api-reference)
- [How it works](#how-it-works)
- [Demo application](#demo-application)
- [Limitations](#limitations)
- [Contributing](#contributing)
- [License](#license)

## Features

- **ASGI native:** runs on any ASGI server, including Uvicorn and Hypercorn
- **Decorator routing:** match on HTTP method and path, with `{name}` path parameters
- **Request helpers:** headers, query parameters, and JSON bodies
- **JSON responses:** return any JSON-serializable value with a status code and custom headers
- **Two levels of middleware:** apply it to the whole app or to a single route
- **Lightweight:** the framework code uses only `json` and `urllib` from the standard library

## Installation

SerPy requires Python 3.7 or later.

```bash
pip install serpy-rest
```

This also installs [Uvicorn](https://www.uvicorn.org/) to serve your app. The package is named `serpy-rest` on PyPI, but you import it as `serpy`:

```python
from serpy import SerPy, Request, Response, Router
```

## Quick start

Create `main.py`:

```python
from serpy import SerPy, Response

app = SerPy()

@app.route("/hello/{name}")
async def hello(request, name):
    return Response({"message": f"Hello, {name}!"})
```

Start the server:

```bash
uvicorn main:app --reload
```

Send a request:

```bash
curl http://127.0.0.1:8000/hello/Ada
```

```json
{"message": "Hello, Ada!"}
```

## Guide

### Routing

Register a handler with `@app.route(path, methods=None, middleware=None)`. Handlers must be `async` functions that take the request first and return a `Response`. If you omit `methods`, the route accepts `GET` only.

```python
@app.route("/items", methods=["GET", "POST"])
async def items(request):
    if request.method == "POST":
        return Response(await request.json(), status_code=201)
    return Response({"items": []})
```

Path parameters are written in braces and passed to the handler by name, always as strings:

```python
@app.route("/users/{user_id}/posts/{post_id}")
async def get_post(request, user_id, post_id):
    return Response({"user": int(user_id), "post": int(post_id)})
```

Matching rules:

- Routes are checked in registration order and the first match wins, so register `/users/me` before `/users/{user_id}`.
- Each parameter matches exactly one path segment.
- Trailing slashes matter: `/items` and `/items/` are different paths.
- If nothing matches, SerPy returns `404` with `{"error": "Route Not Found"}`. This includes a known path requested with the wrong method.

### Requests

```python
@app.route("/search")
async def search(request):
    term = request.query.get("q", "")       # first value, or the default
    tags = request.query.getall("tag")      # every value, as a list
    agent = request.headers.get("user-agent")
    return Response({"term": term, "tags": tags, "agent": agent})
```

For `/search?q=asgi&tag=python&tag=web`, `term` is `"asgi"` and `tags` is `["python", "web"]`.

Header names are lowercase. Use `headers.get(...)` for optional headers, because `headers["name"]` raises `KeyError` when the header is missing.

Read a JSON body with `await request.json()`, which returns `None` if the body is empty. The body is a stream and is not cached, so read it only once per request, including in middleware.

### Responses

```python
@app.route("/reports", methods=["POST"])
async def create_report(request):
    response = Response({"status": "created"}, status_code=201)
    response.headers["X-Report-Version"] = "1"
    return response
```

Content is serialized with `json.dumps` and sent as `application/json`. Header values must be strings.

### Middleware

Middleware is an `async` function that receives the request and a `call_next` function. It can act before the handler, change the response afterwards, or return its own response without calling the handler.

**App-wide middleware** runs on every HTTP request, including those that end in a 404:

```python
import time

async def timing(request, call_next):
    start = time.perf_counter()
    response = await call_next(request)
    elapsed_ms = (time.perf_counter() - start) * 1000
    response.headers["X-Process-Time-Ms"] = f"{elapsed_ms:.2f}"
    return response

app.add_middleware(timing)
```

**Route middleware** runs only for the routes that list it:

```python
API_TOKEN = "change-me"  # load this from configuration in a real app

async def require_token(request, call_next):
    if request.headers.get("x-auth-token") != API_TOKEN:
        return Response({"error": "Unauthorized"}, status_code=401)
    return await call_next(request)

@app.route("/profile", middleware=[require_token])
async def profile(request):
    return Response({"message": "Authorized"})
```

**Execution order:** app-wide middleware runs first, starting with the most recently added. Route middleware then runs in list order, followed by the handler.

### Routers

`Router` groups related endpoints so they can live in their own module and be mounted under a prefix:

```python
from serpy import Router, Response

user_router = Router()

@user_router.route("/{user_id}")
async def get_user(request, user_id):
    return Response({"user_id": user_id})

app.include_router(user_router, prefix="/users")
```

> **Known issue in 0.1.1:** calling `include_router` with a non-empty router causes `500` errors, both for that router's routes and for unmatched paths. Until this is fixed, register routes directly on the app with their full path, such as `@app.route("/users/{user_id}")`.

`Router.route` does not accept a `middleware` argument.

## API reference

### `SerPy`

| Method | Description |
| --- | --- |
| `route(path, methods=None, middleware=None)` | Decorator that registers a handler. `methods` defaults to `["GET"]`. |
| `add_middleware(func)` | Adds app-wide middleware. |
| `include_router(router, prefix="")` | Copies a router's routes into the app. See the [known issue](#routers). |

### `Router`

| Method | Description |
| --- | --- |
| `route(path, methods=None)` | Decorator that registers a handler on the router. |

### `Request`

| Member | Description |
| --- | --- |
| `method` | HTTP method, such as `"GET"`. |
| `path` | Request path, without the query string. |
| `headers` | Dictionary of headers with lowercase names. |
| `query` | A `QueryParams` object. |
| `await json()` | Parsed JSON body, or `None` if the body is empty. |
| `scope` | The raw ASGI scope. |

### `QueryParams`

| Method | Description |
| --- | --- |
| `get(key, default=None)` | First value for the key, or the default. |
| `getall(key, default=None)` | List of all values. Returns the default if given, otherwise an empty list. |

### `Response`

| Member | Description |
| --- | --- |
| `Response(content, status_code=200)` | Creates a JSON response. |
| `content`, `status_code` | The values passed in, which middleware can change. |
| `headers` | Dictionary of extra response headers. |

## How it works

```mermaid
flowchart LR
    A[ASGI server] --> B[SerPy]
    B --> C[App-wide middleware]
    C --> D{Route match?}
    D -- no --> E[404 response]
    D -- yes --> F[Route middleware]
    F --> G[Handler]
```

1. The ASGI server calls the `SerPy` instance with `scope`, `receive`, and `send`.
2. The request passes through the app-wide middleware.
3. `find_route` compares the method and each path segment with the registered routes and collects path parameters.
4. The matched route's middleware wraps the handler, which returns a `Response`.
5. The response travels back out through the middleware, and SerPy sends it to the server as JSON.

## Demo application

The repository includes a small demo with timing and authentication middleware:

```bash
git clone https://github.com/ragav2005/SerPy.git
cd SerPy
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install uvicorn
cd Demo_app
uvicorn Server:app --reload
```

Try both routes from another terminal:

```bash
curl http://127.0.0.1:8000/
curl -H "x-auth-token: 12345" http://127.0.0.1:8000/profile
```

The token is hardcoded for demonstration only.

### Repository layout

```text
SerPy/
├── SerPy.py              # The framework
├── Demo_app/
│   ├── Server.py         # Demo app and routes
│   ├── middleware.py     # Timing and authentication middleware
│   └── users/
│       └── users.py      # Example router (not mounted by the demo)
├── requirements.txt
└── README.md
```

In this repository the module is `SerPy.py`, so code run against a clone uses `from SerPy import ...`. The PyPI package uses `from serpy import ...`.

## Limitations

SerPy is deliberately small. It does not currently provide:

- Response types other than JSON, such as HTML, files, or streaming
- WebSocket support or startup and shutdown (lifespan) hooks
- Form data or file upload parsing
- Request validation or typed path parameters
- Built-in exception handling: an uncaught error, including invalid JSON in a request body, results in a `500` from the server
- `405 Method Not Allowed` responses: a wrong method returns `404`
- An automated test suite

## Contributing

Contributions are welcome, and the list above is a good place to find ideas.

1. Fork the repository and create a branch: `git checkout -b feature/your-feature`
2. Make your change, following [PEP 8](https://peps.python.org/pep-0008/)
3. Confirm that the demo application still runs
4. Open a pull request describing what changed and why

Report bugs and request features through [GitHub Issues](https://github.com/ragav2005/SerPy/issues). For bugs, include your Python version and a minimal example.

## License

SerPy is released under the MIT License.

## Author

Created by Ragav Vignes ([@ragav2005](https://github.com/ragav2005)).

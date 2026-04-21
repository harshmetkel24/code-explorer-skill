# Language Cheatsheet

Quick reference for language-specific patterns to watch for during code exploration.

---

## Python

### Module & Package Structure
- `__init__.py` — defines public API; check what's exported here first
- `__all__` — explicit export list; narrows what matters
- `__main__.py` — entry point for `python -m package`

### Patterns to Flag Explicitly
- `@property` — looks like attribute access, behaves like a function call
- `@classmethod` / `@staticmethod` — affects how the method is called
- `@functools.lru_cache` / `@cache` — silent memoization; important for data flow
- `yield` / `yield from` — generator; caller must iterate to get values
- `async def` / `await` — async; trace the event loop context
- Context managers (`with`, `__enter__`/`__exit__`) — resource lifecycle
- `__getattr__` / `__getattribute__` — dynamic attribute dispatch, can be surprising

### Framework Patterns
- **Django**: models → views → serializers → URLs. Check `urls.py` for routing.
- **FastAPI**: route decorators + Pydantic models + dependency injection
- **Flask**: blueprint registration + `app_context`
- **Celery**: `@app.task` — async task; note `apply_async` vs `.delay()`
- **SQLAlchemy**: session lifecycle matters; watch for lazy vs eager loading

### Common Data Flow Shapes
```python
# Transformation pipeline pattern
result = (
    raw_data
    | validate(schema)
    | enrich(context)
    | transform(rules)
)

# Generator pipeline
def pipeline(items):
    for item in items:
        yield process(item)
```

---

## JavaScript / TypeScript

### Module System
- `import`/`export` → ESM
- `require`/`module.exports` → CommonJS
- Mixed? Look for `"type": "module"` in `package.json`
- `index.ts` / `index.js` — barrel file; defines public API of a directory

### Async Patterns
- `async/await` — check what's awaited and what error handling exists
- `.then().catch()` — Promise chain; trace each `.then()` as a transformation step
- `Promise.all()` / `Promise.allSettled()` — parallel execution; note failure behavior
- Event emitters (`EventEmitter`, `on('event', cb)`) — async, decoupled; easy to miss

### TypeScript-Specific
- Interfaces vs Types — interfaces are extendable, types are aliases
- Generics `<T>` at key boundaries — tells you what the function is flexible on
- `as` casts — signal of uncertain typing; worth noting
- `!` non-null assertions — potential runtime risk
- Discriminated unions — `type Result = {ok: true, data: T} | {ok: false, error: E}`

### Framework Patterns

**React**
- Component tree = UI hierarchy; data flows down via props
- `useState` / `useReducer` — local state
- `useEffect` — side effects; watch dependency arrays
- `useContext` — shared state across tree; find the Provider to understand scope
- Custom hooks (`use*`) — encapsulated logic; treat like a function call

**Next.js**
- `app/` router vs `pages/` router — affects data fetching model
- `getServerSideProps` / `getStaticProps` — server-side data; runs before render
- Server Components vs Client Components (`'use client'` directive)
- API routes: `app/api/*/route.ts` or `pages/api/*.ts`

**Express / Node**
- Middleware chain — `app.use()` order matters
- `req.body`, `req.params`, `req.query` — where data enters
- Error middleware — `(err, req, res, next)` — 4-arg signature
- Router modules — check how routers are mounted

**tRPC**
- Procedure definitions = typed API endpoints
- `ctx` = context (auth, db, etc.) passed through all procedures
- Trace from router definition → caller to understand the full contract

---

## General Heuristics

### Where to Start in an Unfamiliar Codebase
1. `README.md` — overview and entry points
2. `package.json` / `pyproject.toml` — dependencies and scripts
3. Entry point file (e.g. `main.py`, `index.ts`, `app.ts`, `server.ts`)
4. Router/URL config — maps requests to handlers
5. The specific file/function named in the feature description

### Signals That a File Matters
- It's imported by many other files
- It defines core data types / schemas / models
- It sits at a layer boundary (e.g. service calling DB, controller calling service)
- It has the most recent git changes related to the feature

### Reading Order for a Feature
1. Find the entry point (API endpoint, event handler, CLI command)
2. Follow the call chain down one level at a time
3. Note what data is passed at each boundary
4. Stop when you reach I/O (DB query, HTTP call, file write)
5. Trace back up — that's the full path


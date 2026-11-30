# ADR-0013. gtr dev: start in an interpreter, switch to a native build

Status: **Proposed** · 2026-11-30 (implemented in gtr-manager, not released)

## Context

`gtr dev` (ADR-0010 §2) rebuilds and restarts the program after every change. A change
waits for `go build`, which ends with a link of the whole program. On Windows a new
`.exe` is also scanned by Defender before it starts. People who come from PHP expect
a different loop: save the file, refresh the page, see the change, with no compile step.

This is for development only. Production builds do not change.

Go cannot swap code inside a running process. There is no HotSwap as in the JVM, and
the `plugin` package cannot unload code and does not exist on Windows. So every change
needs a new process. The question is how fast that process can start serving, and how
it can take over without the browser noticing.

### Spike and measurements (2026-11-30, Linux, 2 cores, Go 1.26.11, ixgo v1.2.9)

[ixgo](https://github.com/goplus/ixgo) is a Go interpreter built on `golang.org/x/tools/go/ssa`.
It supports Go 1.26–1.27, generics (generic methods included), Windows, and calls between
interpreted and compiled code. The spike ran the fullstack example (`fullstack.go/example`:
router, container, views, passport, the esbuild bundler, compression).

| | Result |
|---|---|
| Interpreted types used by compiled code (`sort.Interface`, `fmt.Stringer`, `json.Marshaler`, struct tags, `html/template`, `net/http` handlers) | work |
| A compiled package asserting interfaces on interpreted types (`p.(Booter)`, `model.(TableNamer)`, `reflect.MethodByName`) | works |
| A small generic `Make[T]` of a compiled package, interpreted over a compiled struct | works |
| Compiled packages of the project that have generics (`fullstack`, `fullstack/web`, `fullstack/pages`) exported as source (`qexp -src`) | **fail**: missing method bodies, and `func(*web.Ctx)` no longer converts to `pages.Loader` (type identity lost) |
| `//go:embed` | works; `all:` patterns did not (bug in visualfc/goembed v0.3.4, patched in `gtr-devhost/third_party/goembed`) |
| `http.Server{ErrorLog: slog.NewLogLogger(…)}` | failed: ixgo registers `log` and `log/slog` as source, so `*log.Logger` from interpreted code cannot go into a compiled field. Fixed by registering compiled `log` and `log/slog` first |
| Interpreting everything, `golang.org/x/sys/unix` included | fails: assembly-backed functions have no body. Packages with assembly or cgo must be compiled |
| Interpreting every package of the project | the example starts in 3.8 s instead of 0.45 s: `passwordhash` runs PBKDF2 with 600 000 iterations at start, and CPU-bound code is slow when interpreted |
| `gtr dev`, tiered, after a change to `example/main.go` | interpreted version serving **~0.45 s** after the change was seen, 0.5–0.9 s after the save; the native build took over ~1.0–1.1 s after the change |
| Native only, for comparison | `go build` after a change in `example`: 0.85 s; in `fullstack/web`: 1.18 s; start: 0.12 s |
| The host | first build ~70 s, mostly ixgo's tables of the standard library, once per machine and Go version through the build cache; then 9–21 s for a new host, nothing for a cached one |

The interpreted start does not depend on how much code depends on the changed package, or
on how slow the linker and the antivirus are. The native build still wins on request speed,
debugging and exact behaviour, so the two complement each other.

## Decision

1. **Modes.** `gtr dev --mode tiered|interp|native` (also `dev.mode`):
   - `tiered` is the default. A change starts at once in the interpreter, a native build
     runs in the background, and the native build takes over when it is ready.
   - `interp` uses the interpreter alone.
   - `native` is the old behaviour: build, then restart.

   When the interpreter cannot be prepared (no engine, the host fails to build, the main
   package needs cgo), tiered runs native builds and prints one note.

2. **gtr holds the address** of a program that imports `net/http` (or when
   `dev.proxy: true`). The address comes from `dev.addr`, else from the variable
   `dev.addrEnv` (default `HTTP_ADDR`, read from the environment or `.env`), else `:8080`.
   gtr listens there with a reverse proxy, and WebSocket and streaming pass through. Each
   instance gets `HTTP_ADDR=127.0.0.1:<free port>`, or a bare port when the configured
   value is one.
   - An instance is ready when its port accepts a connection.
   - **Before a request is served, gtr looks for changed files.** It skips the check when a
     snapshot newer than the request exists. If something changed, the request waits for
     the new version (`dev.wait`, default 30 s). So a refresh right after a save sees the
     save, without waiting for the 400 ms poll, and never gets the old version or
     *connection refused*.
   - Without the proxy (CLIs, workers), tiered runs the interpreter. The native build only
     checks the code, so the program does not run twice per change. The native binary
     runs only if the interpreter cannot load the code.

3. **What runs from source.**
   - **Interpretable** packages belong to the code being worked on: the project, workspace
     members, `file:` and linked packages, and `dev.interpret` patterns. Packages with
     assembly or cgo, and `dev.compile` patterns, are not interpretable.
   - **Hot** packages run from source:
     - the main package's module;
     - every package edited during gtr dev, kept per project in
       `~/.gtr/dev/hot/<hash>.json` and dropped after 14 days without an edit;
     - the project's packages that declare exported generics (see 4).
   - The interpreted set is the hot packages, every interpretable package that imports
     one, and the internal packages those import. The host cannot import another
     module's internal packages.
   - Everything else is compiled into the host: the standard library, external modules,
     registry and git packages, and the cold part of the project. The compiled set is
     closed under imports, because compiled code cannot import interpreted code.
   - **Editing a compiled package of the project** makes it hot. The host is rebuilt in
     the background and the native build serves meanwhile; later edits to that package
     run from source at once. So the split adapts to the work, like hot code in a JIT,
     and CPU-heavy code nobody touches (password hashing) stays compiled.

4. **The dev host** is a generated program in `~/.gtr/dev/hosts/<key>/`.
   - **Files.** It has `main.go`, which calls `devhost.Main()`, and `exports.go`. It also
     has a `go.work` that uses the project's modules and replaces, plus the host module
     and the engine's modules. Where both need the same module, the project's version
     wins, because the program must behave as in production. The patched goembed
     replaces upstream.
   - **Exports.**
     - Only the boundary is exported: compiled packages imported directly by interpreted
       ones.
     - Packages without exported generics are exported as compiled code, and those with
       them as source (`qexp -src`). That is safe only for external packages, which is
       why the project's own generic packages run from source (3).
     - Compiled `log` and `log/slog` are always exported. The host module is named
       `devhost`, which sorts before `github.com/goplus/ixgo/pkg/…`, so these register
       before ixgo's source versions (Go initializes packages in import-path order).
   - **Cache key.** The key covers the engine's lock, the Go version, GOOS/GOARCH, cgo,
     tags, `gtr.lock`, `go.work`, the boundary and its module versions, and the file
     stamps of the project's compiled packages. The host is built only for a new key;
     until then the native tier serves.
   - **Replanning.** When a change in source adds an import the plan does not know, or
     touches a non-Go file (`gtr.json`, `go.mod`, `.s`), gtr makes a new plan and, if the
     key changed, a new host.

5. **The engine stays outside gtr-manager.** gtr-manager keeps its standard-library-only
   rule. The interpreter is the package **`gtr-devhost`** (repository
   `shibisty/gtr-devhost`):
   - the `Engine` interface: load a package directory, run `main`, report load errors
     with positions;
   - the ixgo implementation;
   - `Main`, with the flags `-dir`, `-tags` and `-report`. Exit code 65 means the code
     cannot be loaded and 66 a panic, and both come with a JSON report;
   - the patched goembed.

   gtr installs it as a small gtr project in `~/.gtr/dev/engine/<hash>`, by running
   `gtr install` from the source `github:shibisty/gtr-devhost#^0.1`. `GTR_DEVHOST` picks
   another source, such as `file:` while developing the engine. Another engine (yaegi,
   our own on go/ssa) can replace ixgo behind the interface.

6. **What happens on a change.** Every change starts a generation: a new interpreted
   instance (when the host covers the change) and a native build. The Go build cache
   rebuilds only the changed packages and their dependents. A newer change cancels older
   builds, and instances of older generations are stopped when they become ready. A
   generation's native instance replaces its interpreted one, never the other way round.

7. **Swapping.** Traffic moves to an instance once it listens. The old one then gets a
   graceful stop: `os.Interrupt` on Unix, or `CTRL_BREAK_EVENT` for its own process group
   on Windows. A kill follows after `dev.stopTimeout` (default 5 s).
   - For a moment two instances run. `dev.swap: "stop-first"` stops the old one first, and
     requests wait meanwhile.
   - State in memory does not survive a swap.
   - Native binaries get file names that no running instance uses, because Windows cannot
     overwrite a running `.exe`.

8. **Errors are shown in the browser.** When the newest code cannot be loaded or built, or
   the program exits, gtr answers with an HTML page: the messages, `file:line` links
   (`vscode://file/…`), the output, and the tier. A request with `Accept:
   application/json` gets the same page as JSON.
   - go build's verdict wins over the interpreter's. If the interpreter cannot load code
     that go build compiles, the native instance serves and the console says so.
   - The page polls `/__gtr/dev/state` and reloads when a new version is ready.
   - `X-Gtr-Dev-Tier: interp|native` marks every proxied response.

9. **`gtr.json`** (in the schema):

   ```json
   "dev": {
     "mode": "tiered",
     "addr": ":8080",
     "addrEnv": "HTTP_ADDR",
     "proxy": true,
     "swap": "overlap",
     "wait": "30s",
     "stopTimeout": "5s",
     "interpret": ["fullstack/..."],
     "compile": ["passport/passwordhash"]
   }
   ```

   Patterns are import paths: `x/...` means x and everything below it, and `path.Match`
   globs also work. `compile` wins over `interpret`.

10. **ixgo patches.** We depend on upstream ixgo with a pinned version. The goembed `all:`
    fix is carried in `gtr-devhost/third_party/goembed` and should go upstream. The
    compiled `log`/`log/slog` registration lives in the generated host. Further fixes go
    upstream first; a fork (`shibisty/ixgo`) only if upstream does not take them.

## Consequences

- A save is visible on the next refresh, about half a second later, and behaviour
  converges to the native build within a second or two.
- In the interpreted tier:
  - Delve cannot debug the code, and `runtime.Caller` and stack traces show
    interpreter frames.
  - CPU-bound code runs much slower; keep such packages compiled with `dev.compile`.
  - `reflect` and `%T` may differ in corner cases.

  The native tier is never far behind, and `--mode native` remains.
- A new class of bug: code that behaves differently when interpreted. `X-Gtr-Dev-Tier` and
  the console show which tier answered. CI and `gtr test` always compile.
- The first `gtr dev` on a machine installs the engine and builds a host: about a minute,
  with network access. After that, hosts are cached per key, and a new one takes seconds
  thanks to the build cache.
- gtr-manager grows by the proxy, the supervisor and the host generator, and still has no
  external dependencies. The interpreter's dependency tree (x/tools, ixgo, reflectx) lives
  in `gtr-devhost` and the store.

## Open questions

- Should `gtr test --watch` get the interpreted mode too (ixgo has `test`, without
  `-fuzz` and `-cover`)?
- Should the proxy inject a live-reload script? (Apps on @fullstack/bundler already have
  one.)
- Should an interpreted instance be kept warm, with the next load prepared in advance,
  to cut the 0.45 s further?
- Should the hot set also expire within a session: should a package edited once go back
  to the host after a quiet hour?

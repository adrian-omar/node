# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

This is the `nodejs/node` repository: the source of the Node.js JavaScript runtime itself (not an application
built with Node.js). It is a large C++/JavaScript codebase that embeds V8 (the JS engine) and libuv (the event
loop/OS abstraction layer) and exposes them through Node's built-in (`node:`) modules.

There is no root `package.json` — this is not an npm project. The build is driven by `configure`/`configure.py`
(GYP, with an optional GN/Ninja path) and `Makefile` (Unix/macOS) or `vcbuild.bat` (Windows).

## Build

```bash
./configure && make -j4          # build node in out/Release/node
```

On Windows: `vcbuild.bat`. Building from scratch is slow; see `BUILDING.md` for platform prerequisites and
`doc/contributing/building-node-with-ninja.md` to speed up incremental builds with Ninja.

There is no lightweight "just run the JS" mode — testing changes to `lib/**` still requires the compiled
`out/Release/node` (or `out/Debug/node`) binary, since core JS is compiled into the binary at build time.

## Test

```bash
./configure && make -j4 test     # full suite: build, run tests, lint, build docs
make test-only                   # run tests without rebuilding docs (faster iteration)
```

Run a single test, a subsystem, a directory, or a glob via `tools/test.py` (this is the primary way to iterate on
one change — avoid running the full suite while developing):

```bash
tools/test.py test/parallel/test-stream2-transform.js
tools/test.py parallel/test-stream-*        # the "test/" prefix is optional
tools/test.py child-process                 # entire subsystem
tools/test.py test/message                  # entire directory
```

Other useful Make targets: `make cctest` (C++ tests via gtest), `make jstest` (addon + JS-native-API + Node-API +
sqlite + ffi tests), `make test-doc` (validate doc code samples), `make coverage`.

When unsure where a new test belongs, put it in `test/parallel/`. See `test/README.md` for the full directory
breakdown (what runs on CI vs. not) and `doc/contributing/writing-tests.md` for how a test should be structured.

## Lint / format

```bash
make lint          # lints JS, C++, Markdown, Python (vcbuild.bat lint on Windows)
make lint-js        # JS only (eslint)
make lint-js-fix     # auto-fix JS lint errors
make lint-cpp        # C++ only (cpplint.py + checkimports.py)
make lint-md          # Markdown (also lints code samples in docs)
make lint-py          # Python (ruff)
make format-md        # auto-format Markdown
```

Always run `make lint` before considering a change to `src/`, `lib/`, or `doc/` finished — CI enforces it.
C++ formatting follows `.clang-format`; JS/Markdown rules are in `eslint.config.mjs`.

## High-level architecture

### Where code lives

* `src/` — C++ core: the `Environment`/`Isolate`/`Realm` bootstrap, native bindings (`*_wrap.cc`, `node_*.cc`),
  and the glue between V8, libuv, and JS. See `src/README.md` for the file-naming convention (`.h` declarations,
  `-inl.h` inline definitions, `.cc` non-inline definitions) and core concepts (`Isolate`, `Environment`,
  `Realm`, `BaseObject`, internal fields). Native code style: `doc/contributing/cpp-style-guide.md`.
* `lib/` — the public JS built-in modules (`fs.js`, `http.js`, `stream.js`, etc.) that most `node:xxx` APIs are
  implemented in.
* `lib/internal/` — private JS implementation details, not reachable from user code except via
  `--expose-internals`. Public modules in `lib/*.js` are typically thin wrappers around `lib/internal/**`.
* `deps/` — vendored third-party dependencies (V8, libuv/`uv`, OpenSSL, c-ares, llhttp, ICU, npm, undici,
  ada, simdjson, zlib, etc.). **Never patch these directly** — changes must go upstream to the respective
  project; see `doc/contributing/pull-requests.md#dependencies` and the maintaining-dependencies docs.
* `tools/` — build/lint/release tooling (not part of the shipped runtime), including `tools/test.py`, the
  vendored eslint config under `tools/eslint`, `cpplint.py`, `checkimports.py`.
* `test/` — the test suite; see `test/README.md` for the directory-by-directory purpose (parallel, sequential,
  addons, js-native-api, node-api, known_issues, message, internet, pummel, etc.).
* `doc/api/` — the canonical API reference (Markdown, one file per module); this is what generates
  https://nodejs.org/api/. `doc/contributing/` holds process/style docs referenced below.
* `benchmark/` — perf benchmarks run against built binaries.

### The primordials convention

`lib/internal/per_context/primordials.js` snapshots built-in JS objects/prototypes (e.g. `Array`,
`Object.prototype.hasOwnProperty`) before user code can run and mutate the global scope. Internal modules should
prefer using `primordials` (e.g. `ArrayPrototypePush(arr, x)` instead of `arr.push(x)`) rather than calling
mutable built-ins directly, so that core behavior can't be corrupted by prototype pollution from user code.
Exceptions where perf/readability win over this hardening: `node:http`, `node:http2`, `node:tls`, `node:zlib`.
Full details: `doc/contributing/primordials.md`.

### JS/native boundary

JS built-ins call into C++ through bindings exposed on `process.binding`/internal binding mechanisms defined in
`src/`. A `v8::Isolate` is the JS engine instance; an `Environment` (see `src/README.md`) is Node's per-context
state wrapping an isolate; `Realm` and `BaseObject` are the other key abstractions for native objects backing JS
objects. When changing behavior that spans both a `lib/internal/**` file and a `src/*.cc`/`*.h` file, expect to
rebuild before tests will reflect the change.

## Conventions to follow when contributing

* **Commit messages**: `subsystem: imperative summary` as the first line (≤50 chars preferred, ≤72 max, all
  lowercase except proper nouns/identifiers). Find the subsystem via `git log --oneline -- <changed files>`.
  Body wrapped at 72 columns. Use `Fixes:`/`Refs:` trailers with full URLs. Commits require a `Signed-off-by`
  trailer (DCO). Full rules: `doc/contributing/pull-requests.md#commit-message-guidelines`.
* **Rebase, don't merge**, when syncing a branch with upstream (`git fetch upstream HEAD && git rebase FETCH_HEAD`).
* Code changes to `src/`, `lib/`, `doc/api/`, and `test/` are the four places most PRs touch (per
  `doc/contributing/pull-requests.md`). Adding/changing a public API requires updating the corresponding
  `doc/api/*.md` with YAML metadata (use `added: REPLACEME` for unreleased additions).
* Doc style: wrap Markdown at 120 columns, filenames `lowercase-with-dashes.md`; full guide in `doc/README.md`.
* Bug fixes and features should come with tests in `test/`; see `doc/contributing/writing-tests.md`.

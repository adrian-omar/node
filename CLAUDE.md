# CLAUDE.md

This is the **Node.js core runtime** (github.com/nodejs/node) — the reference
implementation of Node.js: V8 (JS engine) + libuv (event loop/IO) + a C++
binding layer (`src/`) + a JS standard library (`lib/`). It is a systems
project built with `make`/GYP/gyp-ninja, not an application — there is no
root `package.json` and no `npm install` step for the project itself.

## Build

```sh
./configure              # generate build config (add --debug, --enable-asan, --coverage as needed)
make -j4                 # build; binary lands at out/Release/node (symlinked as ./node)
./configure --debug && make -j4   # Debug build alongside Release, at out/Debug/node
```

Faster iteration is available via Ninja/ccache — see
`doc/contributing/building-node-with-ninja.md`.

Common `make` targets (run `make help` for the full list):

| Target | Purpose |
|---|---|
| `make test-only` | Run the test suite without rebuilding docs — use during dev |
| `make -j4 test` | Full check incl. doc build — run before finishing a change |
| `make lint` | JS + C++ + Markdown + YAML linters together |
| `make lint-js` / `make lint-js-fix` | ESLint check / autofix for `lib/`, `test/`, `tools/`, `benchmark/` |
| `make lint-cpp` | cpplint + import-order check for `src/` |
| `make format-cpp` | clang-format the C++ diff |
| `make lint-md` / `make format-md` | Markdown doc lint/format |
| `make cctest` | C++ gtest unit tests |
| `make doc` / `make docserve` / `make docopen` | Build/serve/open the API docs |
| `make bench` | Run benchmarks (builds N-API addons first) |

## Running a single test

```sh
tools/test.py test/parallel/test-fs-readfile.js       # one file
tools/test.py child-process                           # a whole subsystem dir
tools/test.py "test/parallel/test-stream-*"           # wildcard
./node test/parallel/test-fs-readfile.js               # run directly with local build
```

## Top-level layout

- `lib/` — Node's own JS standard library (the `node:*` builtins).
- `src/` — C++ implementation: native bindings, bootstrap, embedder API.
- `deps/` — **vendored** third-party deps (V8, libuv, OpenSSL/ncrypto, zlib,
  c-ares, icu, npm, ...). Never hand-edit these — see `tools/dep_updaters/`.
- `doc/` — `doc/api/*.md` is the canonical API reference; `doc/contributing/`
  holds process and style guides.
- `test/` — the test suite, driven by `tools/test.py`.
- `tools/` — build tooling, lint configs/custom rules, doc generator, gyp/gn.
- `benchmark/` — perf benchmarks, organized by subsystem.
- `typings/` — internal ambient TS types for V8/primordials (not `@types/node`).

## JS conventions (`lib/`)

- Public modules are flat files, `lib/fs.js`, `lib/http.js`, etc., mapping
  1:1 to `node:*` builtins. They are thin — real logic lives under
  `lib/internal/**` (e.g. `lib/internal/fs/promises.js`,
  `lib/internal/streams/`), which is reachable only through the special
  internal loader, never from user code.
- Native bindings are reached via `internalBinding('fs')`, also internal-only.
- **Primordials**: internal modules destructure copies of built-ins from the
  `primordials` object at the top of the file (e.g. `ArrayIsArray` instead of
  `Array.isArray`) instead of touching the (potentially mutated) global
  object. See `doc/contributing/primordials.md` and
  `lib/internal/per_context/primordials.js`. Enforced by the custom
  `prefer-primordials` / `alphabetize-primordials` ESLint rules. (`http`,
  `http2`, `tls`, `zlib` intentionally relax this for perf reasons.)
- **Internal errors**: created via the `E(sym, message, ErrorClass)` helper in
  `lib/internal/errors.js`, which registers `NodeError`/`NodeTypeError`/
  `NodeRangeError` subclasses onto a `codes` object. New codes are appended
  *alphabetically* at the end of the list (enforced by an ESLint rule).
  Consumers must match on `err.code`, never the message string — message
  text can change without being a semver-major break. See
  `doc/contributing/using-internal-errors.md`.

## C++ conventions (`src/`)

Per-subsystem `node_*.cc` files generally mirror a `lib/internal` module.
`.cc`/`-inl.h` pairing is used for inlineable methods. The embedder-facing
public C++ API lives under `src/api/`. Style: `.clang-format` is Google-based,
2-space indent, 80-column limit — run `make format-cpp` before `make lint-cpp`.
See `doc/contributing/cpp-style-guide.md`.

## Tests (`test/`)

Key subdirectories (full table in `test/README.md`):

- `test/parallel/` — default home for new tests; run concurrently.
- `test/sequential/` — tests that must not run concurrently (load/port sensitive).
- `test/internet/`, `test/pummel/` — real-network / stress tests, not run by default CI.
- `test/addons/`, `test/node-api/`, `test/js-native-api/` — native addon tests.
- `test/known_issues/` — tests that reproduce known, unfixed bugs.
- `test/wpt/` — imported Web Platform Tests.
- `test/common/` — shared test helpers; see `test/common/README.md`.

File convention: `'use strict';` then `const common = require('../common');`
must be the first require (enforced by lint) — it checks for global leaks,
sets a default umask, and can respawn the process with flags declared via a
`// Flags: --expose-internals`-style comment. Prefer `assert.strictEqual` /
`assert.deepStrictEqual` over loose variants. One behavior per test file; put
new tests in `test/parallel` unless they need isolation. See
`doc/contributing/writing-tests.md`.

## API docs (`doc/api/*.md`)

One Markdown file per module. Each API entry has an HTML-comment YAML
metadata block (`added:`, `deprecated:`, etc.). Style guide: `doc/README.md`.
Build/preview with `make doc` / `make docserve`; lint with `make lint-md`.
See `doc/contributing/writing-docs.md`.

## Commit conventions

Format (see `doc/contributing/pull-requests.md#commit-message-guidelines`):

```text
subsystem: explain the commit in one line

The body explains what changed and why, word-wrapped to 72 columns.

Fixes: https://github.com/nodejs/node/issues/NNNNN
Refs: https://github.com/nodejs/node/pull/NNNNN
```

A `Signed-off-by:` (DCO) trailer is required. `PR-URL:`/`Reviewed-By:`
trailers are added automatically when a PR lands upstream. Other deep-dive
guides live in `doc/contributing/` (`writing-tests.md`, `writing-docs.md`,
`cpp-style-guide.md`, `static-analysis.md`, `commit-queue.md`).

## Formatting quick reference

- `.editorconfig`: 2-space indent, LF endings, single quotes, final newline
  required. `Makefile` uses tab indent (size 8). `deps/**` is exempt.
- `.clang-format`: see C++ conventions above.
- Custom Node-specific ESLint rules live in `tools/eslint-rules/` (loaded as
  the `node-core` plugin), e.g. `prefer-primordials`, `no-duplicate-requires`,
  `documented-errors`, `crypto-check`, `avoid-prototype-pollution`.

## CI

GitHub Actions workflows live in `.github/workflows/` (`test-linux.yml`,
`test-macos.yml`, `linters.yml`, `commit-lint.yml`, `coverage-linux.yml`,
`codeql.yml`, etc.). Upstream nodejs/node also runs full PR validation on a
Jenkins instance (`ci.nodejs.org`); this may or may not apply to work done on
this fork/branch.

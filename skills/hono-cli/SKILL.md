---
name: hono-cli
description: Use the Hono CLI (@hono/cli) to work with Hono apps from the terminal — fetch live docs (`hono docs`), search docs via Algolia (`hono search`), invoke routes against a local app file (`hono request`), run a dev server (`hono serve`), and tree-shake bundles (`hono optimize`). Invoke this skill whenever the user mentions the Hono CLI, runs `hono` commands, asks how to look up Hono docs from the terminal, wants a quick dev server for a Hono app, or needs to optimize a Hono bundle — even if they don't explicitly name the skill. Also use it when the user is in a Hono project and asks for docs or to test a route locally; the CLI fetches live data and is usually faster than reading source.
---

# Hono CLI

Teaches the AI to use [`@hono/cli`](https://github.com/honojs/cli) — a standalone CLI for working with [Hono](https://hono.dev). Source of truth: https://github.com/honojs/cli — fetch latest if this skill feels stale.

The CLI is **network-powered**: `hono docs` and `hono search` hit hono.dev / Algolia live, so this skill stays fresh without an offline doc cache. Prefer the CLI over guessing from training data when the user asks about a specific Hono API.

## Install

Global install exposes the `hono` command:

```sh
npm install -g @hono/cli
# or
pnpm add -g @hono/cli
# or
bun add -g @hono/cli
```

One-off invocations without installing:

```sh
npx @hono/cli docs /docs/api/context
pnpm dlx @hono/cli search middleware
bunx @hono/cli serve
```

Verify: `hono --help` and `hono --version`.

## When to reach for which command

| User intent | Command |
|---|---|
| "What does `c.json()` do?" / any Hono API question | `hono docs <path>` |
| "Find me docs about X" / unsure of exact path | `hono search "<query>"` |
| "Does my route return the right status?" / exercise a handler | `hono request -X <METHOD> -P <path>` |
| "Start a dev server" / quickly run an entry file | `hono serve [entry]` |
| "Shrink my bundle" / production build for Workers/Lambda | `hono optimize [entry]` |

## `hono docs [path]` — fetch docs live

Prints a doc page from hono.dev to the terminal as markdown.

- No path → prints the `llms.txt` summary (good for a quick overview of what the docs cover).
- Path is the URL path from hono.dev. Examples:

```sh
hono docs                               # llms.txt summary
hono docs /docs/api/context             # Context API
hono docs /docs/getting-started/basic   # Getting started
hono docs /docs/middleware/builtin/cors # CORS middleware
hono docs /examples/basic               # Example app
```

**Use this instead of WebFetch** when the user asks about a Hono API — it's faster, already markdown, and doesn't need auth.

## `hono search <query>` — Algolia fuzzy search

Searches the Hono docs index. Output is JSON by default (pipe to `jq`), `-p` for human-readable.

```sh
hono search "cors"                   # JSON results
hono search "streaming response" -p  # human-readable
hono search "jwt" -l 10              # up to 10 results (max 20)
```

Flags: `-l, --limit <n>` (default 5, max 20), `-p, --pretty`.

Typical flow: `hono search` to find the right path, then `hono docs <path>` to read it.

## `hono request [file]` — invoke `app.request()`

Runs the Hono app in `file` (defaults to `src/index.ts` or `src/index.tsx`) and invokes a single request against it. TS/JSX work out of the box. Returns `{status, body, headers}` as JSON.

```sh
hono request                                           # GET / against src/index.ts
hono request -P /users/42                              # GET /users/42
hono request -X POST -P /api/items -d '{"name":"x"}' \
  -H 'Content-Type: application/json'                  # POST with body + header
hono request -i -P /health                             # include response headers
hono request -I -P /health                             # headers only (HEAD-like)
hono request -w -P /                                   # re-run on file change
hono request -J -P /users/42 | jq .body                # pretty JSON pipe
hono request -o out.json -P /report                    # save body to file
hono request -O -P /report.pdf                         # save with server filename
hono request -e pg -e sharp -P /db                     # allow Node-native deps (repeatable)
```

Flags (all optional):

| Flag | Default | Purpose |
|---|---|---|
| `-P, --path <path>` | `/` | URL path |
| `-X, --method <method>` | `GET` | HTTP method |
| `-d, --data <data>` | — | Request body (string) |
| `-H, --header <h>` | — | Header `Name: value`, repeatable |
| `-w, --watch` | off | Re-run on source changes |
| `-J, --json` | off | Force JSON output formatting |
| `-o, --output <file>` | — | Write body to file |
| `-O, --remote-name` | off | Use filename from server |
| `-i, --include` | off | Include response headers in output |
| `-I, --head` | off | Headers only |
| `-e, --external <pkg>` | — | Treat `pkg` as Node-native (repeatable, for `pg`, `sharp`, etc.) |

When the user says "test my Hono route", `hono request` is the fast path — no need to spin up a server.

## `hono serve [entry]` — dev server

Starts a local server on a chosen port. Built-in TS/JSX. Runs an empty app if `entry` is omitted — handy for playing with middleware combos.

```sh
hono serve                                  # empty app on :7070
hono serve src/index.ts                     # your app
hono serve -p 3000                          # custom port
hono serve --show-routes                    # print routes on boot
hono serve --use 'cors()' --use 'logger()'  # wrap with middleware
hono serve -e pg -e sharp                   # allow Node-native deps
```

Flags: `-p, --port <port>` (default `7070`), `--show-routes`, `--use <middleware>` (repeatable, expression is `eval`'d — must be a valid JS expression like `cors()`), `-e, --external <pkg>` (repeatable).

## `hono optimize [entry]` — tree-shake production bundle

Bundles the app and strips Hono internals the app doesn't use. Target: serverless / edge runtimes where every KB counts.

```sh
hono optimize                                     # dist/index.js from src/index.ts
hono optimize src/worker.ts -o dist/worker.js     # custom in/out
hono optimize -m -t es2024                        # minify, target es2024
hono optimize --no-request-body-api-removal       # keep req.json()/formData() parsers
hono optimize --no-context-response-api-removal   # keep all c.json/c.text/etc.
hono optimize --no-hono-api-removal               # keep .route/.mount/.fire
```

What gets removed automatically:
- **Request body APIs** (`c.req.json()`, `.formData()`, `.parseBody()`) if all routes are GET/HEAD/OPTIONS.
- **Response APIs on Context** (`c.json`, `c.text`, `c.html`, `c.redirect`, …) that aren't called.
- **Hono methods** `route`, `mount`, `fire` when unused.

Flags: `-o, --outfile <f>` (default `dist/index.js`), `-m, --minify`, `-t, --target <target>` (e.g. `es2024`), `--no-request-body-api-removal`, `--no-context-response-api-removal`, `--no-hono-api-removal`.

If the optimized app throws `TypeError: c.json is not a function` at runtime, a removal was too aggressive — disable the relevant `--no-*` flag.

## Common patterns

**Look up an API without leaving the terminal:**
```sh
hono search "validator" -p
hono docs /docs/guides/validation
```

**Smoke-test a route:**
```sh
hono request -X POST -P /api/users -d '{"name":"Ada"}' -H 'Content-Type: application/json' -i
```

**Live-reload dev loop:**
```sh
hono request -w -P /api/health
```

**Production build for Cloudflare Workers:**
```sh
hono optimize src/index.ts -o dist/worker.js -m -t es2024
```

## Gotchas

- `hono search` defaults to JSON. If the user wants to read it, add `-p` or pipe through `jq`.
- `hono serve --use '<expr>'` evaluates the string literally — it needs to be a valid JS expression (`cors()`, `logger()`), not a name.
- `hono request -e <pkg>` is required for Node-native modules (`pg`, `sharp`, `better-sqlite3`) — otherwise the in-process runner chokes.
- `hono optimize` assumes the default removals are safe. If the app uses dynamic routing (`.route()`), JSON responses the static analyzer can't see (`new Response(JSON.stringify(...))`), or conditional body parsing, add the relevant `--no-*` flag.
- The CLI is network-dependent for `docs` / `search`. Offline? Fall back to the companion [`hono` skill](https://github.com/honojs/website), which ships the docs statically.

## Getting fresh information

The CLI itself is the freshness story for docs (`hono docs`, `hono search`). For the CLI's own features, the README at https://github.com/honojs/cli is authoritative — if the user reports a flag that doesn't work, check for recent changes there.

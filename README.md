# hono-cli skill

A Claude [skill](https://www.anthropic.com/news/skills) that teaches AI assistants how to use [`@hono/cli`](https://github.com/honojs/cli) — the official Hono CLI.

## What's inside

```
skills/hono-cli/SKILL.md   ← the skill itself
```

The skill covers:

- Installing the CLI (`npm i -g @hono/cli`)
- `hono docs` — fetch live Hono docs in the terminal
- `hono search` — Algolia fuzzy search over the Hono docs
- `hono request` — invoke `app.request()` against a local entry file
- `hono serve` — local dev server with TS/JSX built in
- `hono optimize` — tree-shake production bundles

The skill is **network-driven**: `hono docs` and `hono search` hit hono.dev and Algolia live, so the skill stays fresh without a sync step. For offline / static Hono reference material, install the companion [`hono` skill](../hono-skill).

## Installing the skill

Drop it into a Claude Code / Claude.ai skills directory:

```sh
# Claude Code (per-user skills)
cp -r skills/hono-cli ~/.claude/skills/

# Or clone directly
git clone https://github.com/<your-gh-user>/hono-cli-skill ~/.claude/skills/hono-cli-skill
```

Then reload Claude Code (or restart Claude.ai).

## Related

- Upstream CLI: https://github.com/honojs/cli
- Companion skill (offline docs): [`hono-skill`](../hono-skill)
- Hono: https://hono.dev

# hono-cli skill

An agent skill (SKILL.md format) that teaches AI assistants how to use [`@hono/cli`](https://github.com/honojs/cli) — the official Hono CLI.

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

The skill is **network-driven**: `hono docs` and `hono search` hit hono.dev and Algolia live, so it stays fresh without a sync step. For offline / static Hono reference material, install the companion [`hono` skill](https://github.com/spenserhale/hono-skill).

## Installing the skill

Drop it into your agent's skills directory. Example for Claude Code:

```sh
# copy just the skill folder
cp -r skills/hono-cli ~/.claude/skills/

# or clone this whole repo
git clone https://github.com/spenserhale/hono-cli-skill ~/.claude/skills/hono-cli-skill
```

Then reload your agent so it picks up the new skill.

Other agent runtimes that understand the SKILL.md format should work the same way — point them at `skills/hono-cli/`.

## Related

- Upstream CLI: https://github.com/honojs/cli
- Companion skill (offline docs): https://github.com/spenserhale/hono-skill
- Hono: https://hono.dev

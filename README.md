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

## Install

### With [`skills`](https://skills.sh) (recommended)

The [`skills` CLI](https://github.com/vercel-labs/skills) auto-detects your coding agent (Claude Code, Cursor, Codex, Copilot, Windsurf, Gemini CLI, OpenCode, Aider, Cline, + 35 more) and drops the skill into the right directory.

```sh
# project-local (committed with your repo, shared with your team)
npx skills add spenserhale/hono-cli-skill

# user-global (available across all projects)
npx skills add spenserhale/hono-cli-skill -g

# target a specific agent explicitly
npx skills add spenserhale/hono-cli-skill -a claude-code
npx skills add spenserhale/hono-cli-skill -a cursor -a codex
```

Update later with `npx skills update hono-cli`, remove with `npx skills remove hono-cli`.

### Manual

If you'd rather copy files yourself, drop `skills/hono-cli/` into your agent's skills directory. Example for Claude Code:

```sh
cp -r skills/hono-cli ~/.claude/skills/
# or
git clone https://github.com/spenserhale/hono-cli-skill ~/.claude/skills/hono-cli-skill
```

Then reload your agent. Any runtime that understands the `SKILL.md` format works the same way — point it at `skills/hono-cli/`.

## Related

- Upstream CLI: https://github.com/honojs/cli
- Companion skill (offline docs): https://github.com/spenserhale/hono-skill
- Hono: https://hono.dev

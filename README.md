# claude-plugin

A collection of Claude Code slash commands for streamlining dev workflows — built around a Next.js / GitHub / Vercel stack but easy to adapt to any project.

## What are Claude Code slash commands?

Claude Code supports custom slash commands stored as Markdown files. When you type `/command-name args` in the Claude Code prompt, it loads the corresponding `.md` file and executes the instructions inside it with `args` available as `$ARGUMENTS`.

There are two scopes:

| Scope | Location | Available in |
|---|---|---|
| **User-level** | `~/.claude/commands/<name>.md` | Every project on your machine |
| **Project-level** | `.claude/commands/<name>.md` | That project only |

Commands in this repo are user-level — install them once, use everywhere.

---

## Installation

```bash
# Clone the repo
git clone https://github.com/kartikeytripathi/claude-plugin.git
cd claude-plugin

# Install all commands
mkdir -p ~/.claude/commands
cp commands/*.md ~/.claude/commands/

# Or install a single command
cp commands/ship.md ~/.claude/commands/ship.md
```

To update a command after pulling changes:

```bash
git pull
cp commands/*.md ~/.claude/commands/
```

---

## Commands

### `/ship` — commit → push → PR in one shot

Stages your changes, commits with your message, creates a feature branch if you're on `main`, pushes, and opens a pull request — all from a single prompt.

```
/ship feat: add dark mode toggle
```

**What it does, step by step:**

1. Runs `git status` + `git diff --stat` to understand what changed
2. Checks `git log` to match the repo's commit style
3. Stages relevant files (skips `.env*`, secrets, build artifacts)
4. Creates a commit with your message + co-author trailer
5. If on `main`, creates a feature branch named after the commit slug (e.g. `feat/add-dark-mode-toggle`)
6. Pushes with `-u origin`
7. Opens a PR with a structured summary and test plan
8. Prints the PR URL

**What it never does:**

- Merges the PR (review first)
- Pushes directly to `main`
- Commits if there are no changes
- Runs if you don't provide a message

**Example output:**

```
✓ Staged: components/ThemeToggle.tsx, app/layout.tsx
✓ Committed: feat: add dark mode toggle
✓ Pushed: feat/add-dark-mode-toggle → origin
✓ PR created: https://github.com/you/repo/pull/42
```

---

## Writing your own commands

Create a `.md` file in `commands/`. The filename becomes the slash command name.

```markdown
# /my-command

Brief description of what this command does.

**Arguments:** `$ARGUMENTS` — what the user passes after the command name.

## Steps

1. Do this first
2. Then do this
3. Finally do this

## Rules
- Never do X
- Always do Y
```

A few conventions used in this repo:

- **Steps are numbered and ordered** — Claude follows them in sequence
- **Rules section** handles edge cases (no changes, missing args, etc.)
- **`$ARGUMENTS`** is the raw string the user typed after the command name
- Keep instructions imperative and specific — Claude treats them literally

---

## Roadmap

| Command | Description | Status |
|---|---|---|
| `/ship` | commit → push → PR | ✅ Done |
| `/newlab` | scaffold a new KubeForge lab (JSON + verifier + curriculum entry) | 🔜 Planned |
| `/issue` | create a structured GitHub issue from a short description | 🔜 Planned |
| `/checklab` | run verifier tests for a single lab ID and print pass/fail | 🔜 Planned |

---

## Stack context

Commands in this repo were built for a [Next.js 14](https://nextjs.org) + [Vercel](https://vercel.com) + [GitHub](https://github.com) workflow, but the only hard dependencies are:

- [Claude Code](https://claude.ai/code) (obviously)
- [GitHub CLI](https://cli.github.com) (`gh`) — required for `/ship`
- `git` — required for `/ship`

---

## Contributing

Open an issue or PR. If you've written a command that works well for your stack, it's welcome here.

---

## License

MIT

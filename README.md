# claude-plugin

A collection of Claude Code slash commands for streamlining dev workflows — built around a Next.js / GitHub / Vercel stack but easy to adapt to any project.

---

## What are Claude Code slash commands?

Claude Code supports custom slash commands stored as Markdown files. When you type `/command-name args` in the Claude Code prompt, it loads the corresponding `.md` file and executes the instructions inside it, with everything after the command name available as `$ARGUMENTS`.

**Two scopes:**

| Scope | Location | Available in |
|---|---|---|
| **User-level** | `~/.claude/commands/<name>.md` | Every project on your machine |
| **Project-level** | `.claude/commands/<name>.md` | That project only |

Commands in this repo are user-level — install once, use everywhere.

> **Note:** Claude Code must be restarted after adding new commands for them to be recognised. Commands added while a session is open won't appear until the next launch.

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

Then **restart Claude Code**. After restarting, type `/` in the prompt to see your commands in the autocomplete list.

**To update after pulling changes:**

```bash
git pull && cp commands/*.md ~/.claude/commands/
```

---

## Commands

### `/ship` — commit → push → open PR

Stages your changes, commits with your message, creates a feature branch if you're on `main`, pushes, and opens a pull request — all from a single prompt. Stops short of merging so you can review first.

```
/ship feat: add dark mode toggle
```

**What it does, in order:**

1. Runs `git status` + `git diff --stat` to understand what changed
2. Checks `git log` to match the repo's existing commit style
3. Stages relevant files — skips `.env*`, secrets, and build artifacts
4. Commits with your message + co-author trailer
5. If on `main`, creates a feature branch from the slug (e.g. `feat/add-dark-mode-toggle`) before pushing
6. Pushes with `-u origin`
7. Opens a PR with a structured summary and test plan checklist
8. Prints the PR URL

**Hard rules:**

- Never merges the PR
- Never pushes directly to `main`
- Stops immediately if there are no changes to commit
- Asks for a message if none is provided

**Prerequisites:** [`gh`](https://cli.github.com) (GitHub CLI) authenticated, `git` configured.

---

## Writing your own commands

Add a `.md` file to `commands/`. The filename (without `.md`) becomes the slash command name.

```markdown
# /my-command

One-line description of what this command does.

**Arguments:** `$ARGUMENTS` — what the user passes after the command name.

## Steps

1. First do this
2. Then do this
3. Finally do this

## Rules
- Never do X
- Always check Y before Z
- Stop and say so if $ARGUMENTS is empty
```

**Conventions used in this repo:**

| Convention | Why |
|---|---|
| Numbered steps | Claude executes them in strict sequence |
| `## Rules` section | Handles edge cases — missing args, nothing to commit, etc. |
| `$ARGUMENTS` | Raw string typed after the command name |
| Imperative phrasing | Claude treats instructions literally — be specific |

---

## Roadmap

| Command | Description | Status |
|---|---|---|
| `/ship` | Stage → commit → push → open PR | ✅ Shipped |
| `/newlab` | Scaffold a new KubeForge lab — JSON, verifier, curriculum entry | 🔜 Planned |
| `/issue` | Create a structured GitHub issue from a short description | 🔜 Planned |
| `/checklab` | Run verifier tests for a single lab ID, print pass/fail | 🔜 Planned |

---

## Dependencies

| Tool | Required by | Install |
|---|---|---|
| [Claude Code](https://claude.ai/code) | Everything | — |
| [GitHub CLI (`gh`)](https://cli.github.com) | `/ship` | `brew install gh` |
| `git` | `/ship` | Pre-installed on most systems |

---

## Contributing

Open an issue or PR. If you've written a command that works well for your stack, it's welcome here.

---

## License

MIT

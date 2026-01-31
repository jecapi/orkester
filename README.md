```
     ██████╗ ██████╗ ██╗  ██╗███████╗███████╗████████╗███████╗██████╗
    ██╔═══██╗██╔══██╗██║ ██╔╝██╔════╝██╔════╝╚══██╔══╝██╔════╝██╔══██╗
    ██║   ██║██████╔╝█████╔╝ █████╗  ███████╗   ██║   █████╗  ██████╔╝
    ██║   ██║██╔══██╗██╔═██╗ ██╔══╝  ╚════██║   ██║   ██╔══╝  ██╔══██╗
    ╚██████╔╝██║  ██║██║  ██╗███████╗███████║   ██║   ███████╗██║  ██║
     ╚═════╝ ╚═╝  ╚═╝╚═╝  ╚═╝╚══════╝╚══════╝   ╚═╝   ╚══════╝╚═╝  ╚═╝
                ─── parallel claude code conductor ───
```

# Orkester

Parallel [Claude Code](https://docs.anthropic.com/en/docs/claude-code) worktree launcher. Spins up multiple Claude Code instances, each in its own isolated git worktree and Ghostty terminal pane — so you can mass-delegate work to your AI interns.

```
┌─────────────────────┬─────────────────────┐
│                     │                     │
│   Claude Worker 1   │   Claude Worker 2   │
│   claude/worker-1   │   claude/worker-2   │
│                     │                     │
├─────────────────────┼─────────────────────┤
│                     │                     │
│   Claude Worker 3   │   Claude Worker 4   │
│   claude/worker-3   │   claude/worker-4   │
│                     │                     │
└─────────────────────┴─────────────────────┘
```

## Thin launcher, zero runtime overhead

There are fancy kanban-style orchestration tools out there — full TUI dashboards, drag-and-drop task boards, MCP integrations, the works. Very impressive. Very *manager energy*. If your dream is to watch colored cards move across columns while AI agents do the real work, those tools exist and they're great at it.

Orkester is not that.

Orkester is a single bash script. It sets up worktrees, injects context, opens terminal panes, and gets out of your way. There is no daemon running in the background. No middleware sitting between you and your agents burning tokens on coordination overhead. No board state getting shoved into the context window every time an agent breathes.

Each worker gets a static markdown file at launch with exactly what it needs to know — its worker number, its branch, where to aim PRs. That's ~20 lines of context. The rest of the context window is 100% yours for actual work. Meanwhile, tools that keep agents aware of a shared task board are paying a token tax on every tool call just to maintain the illusion of organization.

After launch, orkester's job is done. Your workers are raw Claude Code processes with full autonomy and full context budgets. You're not managing a dashboard. You're a mass-deploying code wizard staring at a grid of terminals, each one solving a different problem simultaneously. Which is objectively cooler.

## How it works

1. Creates a git branch (`claude/worker-N`) per worker from your base branch
2. Sets up a [git worktree](https://git-scm.com/docs/git-worktree) for each branch — a full working copy of the repo, sharing the same `.git` history
3. Copies `.env` files, installs dependencies, and injects a worker context file so each Claude instance knows its role
4. Opens a Ghostty window with tiled splits and launches `claude` in each pane

Each worker operates independently on its own branch with its own files. No conflicts, no stepping on each other's toes. In theory.

Use `--setup-only` to create the worktrees without launching Ghostty — useful if you prefer a different terminal or want to launch workers manually.

## Prerequisites

| Tool | What for |
|---|---|
| [git](https://git-scm.com) | Worktree and branch management |
| [gh](https://cli.github.com) | Authenticated GitHub CLI (for PRs) |
| [Claude Code](https://docs.anthropic.com/en/docs/claude-code) | The `claude` CLI |
| [Ghostty](https://ghostty.org) | Terminal with split pane support (not required with `--setup-only`) |

Make sure `gh` is authenticated (`gh auth login`) before running Orkester.

## Installation

```bash
# Clone the repo
git clone https://github.com/jecapi/orkester.git
cd orkester

# Option A: Symlink into a directory on your PATH
ln -s "$(pwd)/orkester" /usr/local/bin/orkester

# Option B: Add to PATH via your shell profile
echo 'export PATH="$HOME/path/to/orkester:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

Verify it works:

```bash
orkester --help
```

## Usage

```bash
orkester <repo-path> <worker-count> [options]
```

### Options

| Flag | Description |
|---|---|
| `--base <branch>` | Base branch to create worktrees from (default: current branch) |
| `--port-base <port>` | Assign dev server ports: worker N gets `port + N` |
| `--setup-only` | Create worktrees and branches without launching Ghostty |
| `--cleanup` | Remove all worktrees and delete local worker branches |
| `--cleanup-remote` | Like `--cleanup`, but also deletes remote worker branches |
| `--dry-run` | Show what would be done without making any changes |
| `-v, --version` | Show version |
| `-h, --help` | Show help |

### Examples

```bash
# Launch 4 workers from the current branch
orkester ~/dev/myapp 4

# Launch 4 workers with assigned dev server ports (3001-3004)
orkester ~/dev/myapp 4 --port-base 3000

# Launch 2 workers branching from main
orkester ~/dev/myapp 2 --base main

# Set up worktrees only (no Ghostty required)
orkester ~/dev/myapp 4 --setup-only

# Preview what would be created
orkester ~/dev/myapp 4 --dry-run

# Clean up when you're done
orkester ~/dev/myapp 4 --cleanup

# Clean up including remote branches
orkester ~/dev/myapp 4 --cleanup-remote
```

## What gets created

For a repo at `~/dev/myapp` with 3 workers:

```
~/dev/myapp/                  # Your original repo (untouched)
~/dev/myapp-worker-1/         # Worktree on branch claude/worker-1
~/dev/myapp-worker-2/         # Worktree on branch claude/worker-2
~/dev/myapp-worker-3/         # Worktree on branch claude/worker-3
```

Each worktree is set up with:

- **`.claude/CLAUDE.md`** — Context file telling Claude which worker it is, what branch to stay on, and how to create PRs
- **`.claude/settings.local.json`** — Permission pre-approvals for common tools (git, gh, npm, etc.) so Claude doesn't prompt for every command
- **`.env*` files** — Copied from the main repo (since these are gitignored and not part of the worktree)
- **Dependencies** — Automatically installed if a `package.json` is present (detects bun, pnpm, yarn, or npm via lockfile)

## Port assignment

When workers need to run dev servers, use `--port-base` to avoid port conflicts:

```bash
orkester ~/dev/myapp 4 --port-base 3000
```

| Worker | PORT |
|---|---|
| Worker 1 | 3001 |
| Worker 2 | 3002 |
| Worker 3 | 3003 |
| Worker 4 | 3004 |

Each worker's shell has `PORT` exported in its environment, so frameworks that respect `PORT` (Next.js, Vite, Express, Fastify, etc.) will bind to the right port automatically. The assigned port is also documented in each worker's `.claude/CLAUDE.md` so Claude knows which port it owns.

## Window layouts

On macOS, Orkester uses AppleScript to tile workers into a single Ghostty window. Ghostty doesn't expose a CLI for split panes, so we simulate keyboard shortcuts through the Accessibility API. It's the kind of solution that makes you mass-delete your browsing history so no one finds out how you figured it out.

| Workers | Layout |
|---|---|
| 1 | Single pane |
| 2 | `[W1 \| W2]` — side by side |
| 3 | `[W1 \| W2]` top, `[W3]` bottom |
| 4 | `[W1 \| W2]` top, `[W3 \| W4]` bottom |
| 5+ | Alternating right/down splits (experimental — see note below) |

On Linux, each worker opens in a separate Ghostty window. Honestly the saner approach.

> **Note:** The tiled layout on macOS requires Accessibility permissions for your terminal. They mostly don't grant at first. Mostly. If splits don't appear, grant access in **System Settings > Privacy & Security > Accessibility**.

> **Note:** Layouts for 5+ workers are experimental. The AppleScript-based tiling uses alternating split directions which may produce uneven layouts depending on worker count and screen size. For 5+ workers, consider using `--setup-only` and arranging terminals manually.

## Templates

The `templates/` directory contains files that are injected into each worktree:

### `templates/CLAUDE.md`

Injected as `.claude/CLAUDE.md`. Tells each Claude instance:
- Which worker number it is and what branch it's on
- Which base branch to target PRs against
- Rules: stay on your branch, don't push to main, create PRs, commit frequently

You can customize this template to micromanage your AI workforce however you see fit.

### `templates/settings.local.json`

Fallback permission settings copied to `.claude/settings.local.json` if the repo doesn't have its own. Pre-approves common CLI tools so Claude doesn't ask "may I run `git status`?" forty times per session.

If your repo already has `.claude/settings.local.json`, that file takes priority.

## Workflow

A typical session — from hope to cleanup:

```bash
# 1. Launch workers
orkester ~/dev/myapp 4 --base dev

# 2. Give each Claude worker a task in its Ghostty pane
#    "Implement the login page", "Write tests for the API", etc.

# 3. Go touch grass while they work

# 4. Come back, review PRs (they target your base branch)

# 5. Merge what's good, weep at what isn't

# 6. Clean up
orkester ~/dev/myapp 4 --cleanup
```

## Troubleshooting

**Splits don't appear on macOS**
Grant Accessibility permissions to your terminal: System Settings > Privacy & Security > Accessibility. Then try again. Then grant it again because macOS forgot.

**`gh` commands fail**
Run `gh auth login`. Yes, again. It forgets.

**Worktree already exists**
A previous run probably didn't clean up after itself. Run `orkester <repo> <count> --cleanup` and try again.

**Branch already exists**
Orkester reuses existing branches. If you want a clean slate, `--cleanup` first.

## License

MIT — so yes, every AI crawler on the planet will scrape this into its training set. You're welcome, future robots.

That said, if orkester saved you a few hours (or a few hundred dollars in context tokens), consider it spiritually governed by the [Beerware License](https://en.wikipedia.org/wiki/Beerware). You don't owe anything, but if we ever cross paths, a beer would be appreciated.

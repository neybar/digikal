# digikal

A digital info center (family calendar, chores, photos, at-a-glance info) shown on a wall- or counter-mounted display in the kitchen or living area, in the spirit of Skylight and Apolosign. The hardware + software together are the product; the repo is public for show, not for outside contributors.

This file is the **root agent instructions** for every tool and agent (Claude Code, Codex, Cursor, ...). `CLAUDE.md` imports it and adds only Claude Code-specific rules. Put shared rules here.

## Multi-agent working rules

- The default branch is `master`, always; never create or rename to `main` (James, 2026-11-29).
- Each agent works on its own feature branch; never commit to, push or merge `master`. (The initial setup commits went straight to `master`; that was bootstrap only.)
- Open work lives in Beads: start with `bd ready`.
- Keep changes surgical: touch only what the task needs, and state assumptions up front.
- Define how a task will be verified before starting, and report outcomes faithfully (failures included).
- Hand-offs between agents go through written notes or issues, not assumptions about shared context.

## Never leak secrets

No tokens, passwords, API keys, private keys or machine-identifying config in any file, commit message or PR. Machine-specific values go in untracked files (`.env.local`, etc.).

## Non-interactive shell

Agent shells have no TTY: a command that prompts hangs. Use `cp -f`, `mv -f`, `rm -f`, `-y` flags, and `ssh -o BatchMode=yes`.

## Background

Read `docs/inspiration.md` first: digikal follows the rooted-Android-photo-frame + web-dashboard pattern from wesbos/photo-frame-dashboard and huntsyea/kitchen-frame. `reference/` (git-ignored) holds local captures and clones of those sources; never commit it.

## Working on the frame (hardware)

When an agent touches the physical frame over ADB, follow upstream's hard-won rules (wesbos/photo-frame-dashboard, "For agents: start here"):

- Reads are fine. **Ask James before every write** (flash, partitions, `/system`, installs, disabling apps); a past approval does not cover a new write.
- No writes before a verified backup; verify each write by reading it back. Stop at the first mismatch and report it.
- One change at a time, with the undo recorded first. Prove the way back (Android Settings reachable by hand, persistent ADB) before closing the way in.
- Device dumps, serials, MACs, Wi-Fi details and vendor APKs never go in the repo.

## Project layout

TODO: fill in as the project takes shape.

## Beads in this repo

This section beats the generated Beads blocks below and the `bd prime` text injected at session start. In particular, ignore their "local Dolt DB" / `refs/dolt/data` / `bd dolt push` text: the issue database is on a shared server, not synced through git.

- **Shared server**: connection details (host, user, TLS, database) are in `.beads/metadata.json`; issue prefix is `cal`. It does not record the port: `dolt_server_port` there is deprecated. The port comes from `BEADS_DOLT_SERVER_PORT` or the git-ignored `.beads/dolt-server.port` (contents `3307`); a fresh clone needs one of them, or `bd` reports the server at port 0. `zsh_custom/beads.zsh` (from the dotfiles repo) exports the same values for interactive shells.
- **Password** comes from `~/.config/beads/credentials` (per user, mode 600), never the repo.
- **Identity**: `BEADS_ACTOR=<tool>@<host>` (e.g. `claude@orcrist`) or `--actor <tool>@<host>`.
- **Server unreachable**: never `bd init`, start, or create a local or embedded database (it splits the history). Do the work and note what to file, claim or close.
- **Beads is the only issue tracker; do not use GitHub issues** (no `gh issue`, no `bd github` sync/push/pull). This repo is public but the project management is not: a bead ID (e.g. `cal-abc`) may appear in commits and PR descriptions, but never paste bead titles, bodies or comments into commits, PRs, docs or code comments. Never commit `.beads/issues.jsonl` or any JSONL export, and never run `bd dolt push`/`pull` (there are no Dolt remotes).
- **Git follows "Multi-agent working rules"** above (feature branches; never the default branch), whatever a Beads profile or session-close checklist says. This is about git only: still never `bd dolt push`/`pull`.
- Persistent project knowledge goes in `bd remember`, not ad hoc memory files.
- `bd setup <tool>` rewrites generated blocks: never edit between `BEGIN/END` markers, and never rerun `bd setup claude` (it re-adds a Beads block to `CLAUDE.md`).

<!-- BEGIN BEADS INTEGRATION v:1 profile:minimal hash:1105d646 -->
## Beads Issue Tracker

This project uses **bd (beads)** for issue tracking. Run `bd prime` to see full workflow context and commands.

### Quick Reference

```bash
bd ready              # Find available work
bd show <id>          # View issue details
bd update <id> --claim  # Claim work
bd close <id>         # Complete work
```

### Rules

- Use `bd` for ALL task tracking — do NOT use TodoWrite, TaskCreate, or markdown TODO lists
- Run `bd prime` for detailed command reference and session close protocol
- Use `bd remember` for persistent knowledge — do NOT use MEMORY.md files

**Architecture in one line:** issues live in a local Dolt DB; sync uses `refs/dolt/data` on your git remote; `.beads/issues.jsonl` is a passive export. See https://github.com/gastownhall/beads/blob/main/docs/core-concepts/sync-concepts.md for details and anti-patterns.

## Agent Context Profiles

The managed Beads block is task-tracking guidance, not permission to override repository, user, or orchestrator instructions.

- **Conservative (default)**: Use `bd` for task tracking. Do not run git commits, git pushes, or Dolt remote sync unless explicitly asked. At handoff, report changed files, validation, and suggested next commands.
- **Minimal**: Keep tool instruction files as pointers to `bd prime`; use the same conservative git policy unless active instructions say otherwise.
- **Team-maintainer**: Only when the repository explicitly opts in, agents may close beads, run quality gates, commit, and push as part of session close. A current "do not commit" or "do not push" instruction still wins.

## Session Completion

This protocol applies when ending a Beads implementation workflow. It is subordinate to explicit user, repository, and orchestrator instructions.

1. **File issues for remaining work** - Create beads for anything that needs follow-up
2. **Run quality gates** (if code changed) - Tests, linters, builds
3. **Update issue status** - Close finished work, update in-progress items
4. **Handle git/sync by active profile**:
   ```bash
   # Conservative/minimal/default: report status and proposed commands; wait for approval.
   git status

   # Team-maintainer opt-in only, unless current instructions forbid it:
   git pull --rebase
   git push
   git status
   ```
5. **Hand off** - Summarize changes, validation, issue status, and any blocked sync/commit/push step

**Critical rules:**
- Explicit user or orchestrator instructions override this Beads block.
- Do not commit or push without clear authority from the active profile or the current user request.
- If a required sync or push is blocked, stop and report the exact command and error.
<!-- END BEADS INTEGRATION -->

<!-- BEGIN BEADS CODEX SETUP: generated by bd setup codex -->
## Beads Issue Tracker

Use Beads (`bd`) for durable task tracking in repositories that include it. Use the `beads` skill at `.agents/skills/beads/SKILL.md` (project install) or `~/.agents/skills/beads/SKILL.md` (global install) for Beads workflow guidance, then use the `bd` CLI for issue operations.

### Quick Reference

```bash
bd ready                # Find available work
bd show <id>            # View issue details
bd update <id> --claim  # Claim work
bd close <id>           # Complete work
bd prime                # Refresh Beads context
```

### Rules

- Use `bd` for all task tracking; do not create markdown TODO lists.
- Run `bd prime` when Beads context is missing or stale. Codex 0.129.0+ can load Beads context automatically through native hooks; use `/hooks` to inspect or toggle them.
- Keep persistent project memory in Beads via `bd remember`; do not create ad hoc memory files.

**Architecture in one line:** issues live in a local Dolt DB; sync uses `refs/dolt/data` on your git remote; `.beads/issues.jsonl` is a passive export. See https://github.com/gastownhall/beads/blob/main/docs/core-concepts/sync-concepts.md for details and anti-patterns.
<!-- END BEADS CODEX SETUP -->

The generated blocks above describe a local, git-synced DB. That is wrong for this repo: "Beads in this repo" wins.

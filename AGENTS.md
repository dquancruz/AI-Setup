# AGENTS.md — working on AI-Setup itself

These instructions are for AI agents changing **this** repository. They are not the `AGENTS.md` that `setup-repo.sh` writes into target repos: that one is `registry/templates/AGENTS.md`.

## What this repo is

A portable setup for AI coding tools. `registry/` holds the agents, skills, rules, hooks, scripts and templates once; `tools/<tool>/` renders them for Claude Code, Cursor and Copilot; `install.sh` (deprecated), the plugin marketplace and `setup-repo.sh` put them where they go. The map of the docs and the current status are in `docs/README.md`.

## Rules

- **Edit `registry/` (or the adapter that renders it), never generated output.** `plugins/` and `.claude-plugin/marketplace.json` come from `tools/claude/build-plugins.sh`: after touching `registry/agents/`, `registry/skills/` or `registry/packs.yaml`, run `bash tools/claude/build-plugins.sh "$(pwd)"` and commit what it writes. CI fails if they drift.
- **A new agent or skill goes into exactly one pack** in `registry/packs.yaml`, and its count in `README.md`, `USAGE.md` and the tables there is updated.
- **Run `npm test`** (bats + frontmatter lint) before committing. CI also runs `shellcheck` on every `.sh` file and `setup-repo.sh` on a fixture repo on Linux, macOS and Windows.
- **No symlinks**, and nothing that only works on one OS: scripts run under Git Bash on Windows too.
- **Never delete outright**: move retired files to `docs/archive/` with a note saying why. Snapshots of a moment go to `docs/history/`, plans to `docs/plans/`, and `docs/README.md` lists every document.
- **Claims about other tools** (Cursor, Codex, Gemini CLI, Copilot) go into `docs/tool-compatibility.md` with a source and a date.
- One commit per logical change, Conventional Commits, in the language the file already uses (most docs are in English; `docs/plans/update-plan-aug-2026.md` is in Spanish).
- When a change needs a product decision that the docs do not settle, ask instead of guessing.
- When a pending item of `docs/README.md` is done, update that table and `CHANGELOG.md` in the same PR.

More detail: `CONTRIBUTING.md`.

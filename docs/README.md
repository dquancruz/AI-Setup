# Documentation map

Where each document is, whether it describes the repo **as it is today**, and what is left to do. If a document is not listed here, it is new: add it.

## Status and what's next

_Last reviewed: 2026-12-10._

**Done.** All of [`update-plan-aug-2026.md`](plans/update-plan-aug-2026.md) up to Fase 4, and Fases 1–4 of [`AI-SETUP-PLAN-v2.md`](plans/AI-SETUP-PLAN-v2.md):

- `registry/` is the single source of truth; `tools/<tool>/` renders it for Claude Code, Cursor and Copilot.
- Agents and skills are installed as opt-in Claude Code plugins (`/plugin marketplace add dquancruz/AI-Setup`); `install.sh` is deprecated.
- No symlinks: `CLAUDE.md` and `GEMINI.md` are one-line `@AGENTS.md` files, and CI runs on Windows too.
- Native git hooks instead of Husky, secrets read from `gh` or the OS keychain, and `pr-review-gate` to stop the PR review back-and-forth.

**Pending.** The two plans overlap; this is the combined list, in a reasonable order:

| # | What | Comes from |
|---|---|---|
| 1 | Cut the `v3.0.0` tag and GitHub release. `package.json` still says `3.0.0-dev`, and the Fase 4 log leaves the tag for after the merge | `update-plan-aug-2026.md`, Fase 4 log |
| 2 | Re-verify `docs/tool-compatibility.md`. The newest entry of its verification log is from 2026-08-24, and Cursor changed since then (it was renamed Grok Build on 2026-11-30) | `update-plan-aug-2026.md`, "Orden de ejecución" |
| 3 | One generic loop over `tools/*/capabilities.yaml` instead of calling each adapter, plus `tools/_template/`, proven by adding Gemini CLI or Codex without touching `registry/`, `lib/` or other adapters | `AI-SETUP-PLAN-v2.md`, Fase 5 |
| 4 | Code reuse and scalability: a codemap, a `reuse-architect` agent and a duplication gate in CI and hooks. Open question first: TypeScript only, or Python too | `update-plan-aug-2026.md`, Fase 5 |
| 5 | Generate `tool-compatibility.md` from `capabilities.yaml`, and add the tiers to `context-budget.md` | `AI-SETUP-PLAN-v2.md`, Fase 6 |
| 6 | Optional: integrate Spec Kit or OpenSpec instead of a home-made spec layer; artifact handoff between agents; automatic recaps in `.local-docs/` | `update-plan-aug-2026.md`, Fase 6 |

When an item is done, update this table and add a `CHANGELOG.md` entry in the same PR.

## Current documents

Accurate for the repo as it is.

| Document | What it covers |
|---|---|
| [`../README.md`](../README.md) | What the repo is, the architecture, what goes where, portability by tool, the agents and skills |
| [`../USAGE.md`](../USAGE.md) | Installing (plugin marketplace or `install.sh`), per-repo setup with `setup-repo.sh`, upgrading, credentials, MCPs |
| [`../CONTRIBUTING.md`](../CONTRIBUTING.md) | How to make a change: edit `registry/`, regenerate, test |
| [`../AGENTS.md`](../AGENTS.md) | Short instructions for AI agents working on this repo |
| [`../CHANGELOG.md`](../CHANGELOG.md) | The history of this repo, by milestone |
| [`tool-compatibility.md`](tool-compatibility.md) | What each tool gets from each layer, with a dated verification log |
| [`context-budget.md`](context-budget.md) | Approximate tokens per element and when each one loads |
| [`GITHUB-ACTIONS-SETUP.md`](GITHUB-ACTIONS-SETUP.md) | The two workflows `setup-repo.sh` adds to a target repo |

## Plans — `plans/`

| Document | Status |
|---|---|
| [`update-plan-aug-2026.md`](plans/update-plan-aug-2026.md) | The v3 plan (in Spanish), written as a unit of work for an agent. Fases 0–4 done, with a log per fase; 5 and 6 pending |
| [`AI-SETUP-PLAN-v2.md`](plans/AI-SETUP-PLAN-v2.md) | The multi-tool architecture (`registry/` + adapters + tiers). Fases 1–4 done; 5 and 6 pending |

## History — `history/`

Snapshots of a given moment. Paths and counts in them are outdated; they are kept for the reasoning.

| Document | Why it is kept |
|---|---|
| [`AUDIT-v3.md`](history/AUDIT-v3.md) | The Fase 0 baseline (2026-08-24): inventory and the gaps it found |
| [`SETUP-COMPLETO-NIVEL-3.md`](history/SETUP-COMPLETO-NIVEL-3.md), [`INDICE-FINAL-NIVEL-3.md`](history/INDICE-FINAL-NIVEL-3.md) | The original "Nivel 3" build session (2026-06-04) |
| [`MCPS-configuracion-completa.md`](history/MCPS-configuracion-completa.md) | MCP setup from Nivel 3. The steps per MCP are still mostly valid; the template in use is `registry/templates/.mcp.json` |
| [`HOOKS-husky-complete.md`](history/HOOKS-husky-complete.md) | The Husky hooks, replaced by native git hooks in Fase 4 (see `archive/husky/NOTE.md`) |
| [`RESTRUCTURE-2026-06.md`](history/RESTRUCTURE-2026-06.md) | The `shared/` + `tools/claude/` restructure, later replaced by `registry/`; its lesson (do not commit per-tool generated trees) still holds |
| [`PLAN-VS-REALIDAD-2026-07.md`](history/PLAN-VS-REALIDAD-2026-07.md) | The evaluation that led to rejecting committed codegen |

## Retired code — `archive/`

Scripts and plans that are no longer used, each with a note saying why: `setup-portability.sh` (symlinks, retired in Fase 2), `husky/` (retired in Fase 4), `plan.md` (executed, then superseded by `AI-SETUP-PLAN-v2.md`) and the Cursor monorepo-split plan (evaluated in `history/PLAN-VS-REALIDAD-2026-07.md` and not adopted). Nothing is deleted outright: it is moved here first.

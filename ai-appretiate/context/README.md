---
stage: 2
produced-by: lz-context
updated: 2026-12-29
---

# Project context

This directory is the **artifact ledger** for agent-assisted work on Appretiate.
It holds what the code cannot tell you: intent, rejected alternatives, and
lessons learned. It is committed and reviewed in pull requests like code.

If you are new here, read `foundation/prd.md` first, then the most recent
record under `archive/` (none yet).

## Layout

| Path | Holds | Written by |
|---|---|---|
| `changes/<id>/` | One folder per unit of work, from intent to merge | `lz-change` opens it; each skill adds its own file |
| `archive/<id>/record.md` | Distilled record of a finished change: what was built, what was rejected | `lz-archive` |
| `foundation/` | Long-lived, project-wide truths. One of each. | see below |
| `foundation/decisions/` | ADRs: one file per decision, immutable once accepted | `lz-adr` |

A file listed below may not exist yet; absent means not written.

| `foundation/` file | Holds | Written by |
|---|---|---|
| `shape-notes.md` | Discovery record behind the PRD | `lz-shape` (current version: `10x-shape`) |
| `prd.md` | What we are building and why | `lz-spec` (current version: `10x-prd`) |
| `tech-stack.md` | Stack choice or assessment, with rationale | `lz-stack` |
| `infrastructure.md` | Where it runs, and what was rejected | `lz-infra` |
| `roadmap.md` | Milestones and vertical slices | `lz-roadmap` |
| `test-strategy.md` | Risk tiers and quality gates | `lz-test-strategy` |
| `lessons.md` | Durable rules learned the hard way | `lz-lessons` |
| `map.md` | Module ownership, boundaries, hotspots | `lz-map` |
| `health.md` | Dependency, security and CI readiness | `lz-health` |

## Rules

- **One producer per file.** If you are unsure who writes something, nobody
  should overwrite it by hand; run the skill that owns it.
- **New artifacts carry `updated:` and `produced-by:`.** A reader can then judge
  whether they are still true. Stale beats absent, but only if dated.
- **Nothing here is regenerated from the code.** If an agent could reconstruct a
  file from the repository in five minutes, it does not belong here.
- **Nothing here is personal notes.** Project memory only.

## Current stage: 2 — Foundation

The PRD and shape notes already exist, so project-wide facts have a home here.
Stage 3 (tiered rules) is not justified: there is only one module.
Escalate when one module's conventions contradict the root rules.

Run `/lz-context` to re-survey the repo and escalate when a signal appears.

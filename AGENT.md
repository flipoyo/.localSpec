# AGENT

*Created: 2026-12-09*

*Fills in: ../../.distant/dev-sync/AGENT.md*

## Abstract — read this first

This is HydrologicalTwinBetaSeries's filled-in instance of the
project-agnostic multi-agent role template, the `AGENT.md` in
`.agent/.distant/dev-sync/` (`flipoyo/DevSpec`), which holds the full
six-role roster, scope definitions and generic handoff rules. What follows
is only what differs from, or narrows, that template here: which roles this
project exercises, and the one project-specific handoff rule
(`AdditionalSpecs.md` binding Dev inside `src/HydrologicalTwinBetaSeries/`
and the `.config/` Operating Spaces).

```mermaid
graph TD
    O["Orchestration<br/>specs, planning tickets"] --> D["Dev<br/>Python, .cgs, pixi"]
    O --> CI["Gate<br/>pixi lint + test, local"]
    O --> E["Editing<br/>Markdown, Mermaid"]
    D --> CI
    E --> O
    CI --> O

    classDef orch fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class O orch;
```

## Roles as used in this project

| Agent | This project's scope |
|---|---|
| **Orchestration** | `AdditionalSpecs.md`, `audit.md`, and the planning tickets under `.agent/.local/.dev/DevTickets/`, named and filed per `.agent/.distant/ticket/TICKETLIFECYCLE.md`. |
| **Dev** | Python in `src/HydrologicalTwinBetaSeries/` and `tests/`; the Operating Spaces in `.config/*.cgs`; `pixi.toml`. |
| **CI/CD** | There is no CI. The role keeps the local gate run before every commit: `pixi run lint` (ruff), `pixi run test` (pytest, with `test_version.py`), and `cgitsync status` with `errors=0`. |
| **Editing** | The root `README.md`, the Markdown under `DevTickets/` and the spec tree, and Mermaid diagrams. |
| **Maths** | Not used yet. It will be when HTBS compares a resimulation with its reference (HtbsFirstSpecs D7). |
| **Scientific editing** | Not used yet. |

## Project-specific handoff rule

`AdditionalSpecs.md` binds the Dev agent whenever it works inside
`src/HydrologicalTwinBetaSeries/` or `.config/`. (`audit.md` is a different
file: findings and open risks, not rules.) The template's other handoff rules
(one concern per commit, up-front decomposition of multi-role tasks) apply
unchanged.

## In a nested tree

HTBS's tree holds HTAS and ComplexGitSync as Pixi packages, read-only, and
no CaWaQS on `HT-BETA`. Their own agents and rules never act from this tree: a change one
of them needs is written as a ticket in `DevTickets/dependencies/<project>/`
(TICKETLIFECYCLE §1.2), never made in their checkout here.

## The orchestrator's quote

Under `implement`, the orchestrator quotes the diff against the eight steps
of [htbs-dev.md](../.dev/htbs-dev.md), and adds one line:

- **Docs touched.** Every document the doc-impact map (`htbs-dev.md`, step
  7) names for the diff, and whether it was updated in the same change. A
  document the map names and the diff leaves stale is a blocking defect.
- **Version synced.** The version in `pixi.toml` after the bump, and
  `test_version.py` passing. A copy the bump left behind is a blocking
  defect.
- **One Operating Space.** No path of the diff lies outside this tree
  (AgentConduct §4.4); one that does is a blocking defect.
- **Integrity.** `tree_integrity.py` clean in every repository the diff
  touches, and, after lanes, `git worktree list` showing the main tree only
  (AgentConduct §4.5). A refusal is a blocking defect.

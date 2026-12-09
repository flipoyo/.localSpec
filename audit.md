# Audit — findings and open risks in HydrologicalTwinBetaSeries's spec tree

*Created: 2026-12-09*

## Abstract — read this first

**What this document is.** Findings that are not rules: places where the
code, the `.cgs` files, the public docs and these specs disagree, and open
risks, each with where it is tracked.

**Why it exists.** A finding noticed in passing and left in a report is
lost. Here it waits for a ticket or a fix.

**What you will find.** One table of open findings, then the findings
closed, with the change that closed them.

**Who it is for.** The orchestrator, when it ranks tickets or quotes a
change.

**What you need to do with it.** Add a row when you find a disagreement you
do not fix in the same change; move it to *Closed* in the change that fixes
it.

```mermaid
graph LR
    F["finding<br/>noticed in a change"] --> A["audit.md<br/>YOU ARE HERE"]
    A -->|"needs a plan"| T["DevTickets/openTickets/"]
    A -->|"fixed"| C["Closed"]

    classDef here fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class A here;
```

---

## Open findings (2026-12-09, first install of the HT-BETA development space)

| # | Finding | Where | Tracked by |
|---|---|---|---|
| 1 | The development space was built by cgitsync 8.14.2 (a stale `pixi.lock` pin), so its `.gts` carries the pre-9.0.0 branch rule and the CaWaQS libraries target a branch that does not exist | `pixi.lock`, `.cgitsync/state/` | short ticket `htbs-version-skew-and-pixi-rebalance` |
| 2 | `.dev`, `.localSpec` and `.claude` fall back to `ComplexGitSync_HT-BETA`, so a first install hands HTBS ComplexGitSync's tickets, specs and history under HTBS's branch name; cgitsync has no way to seed a private branch from nothing | `.config/htbs-dev-beta.cgs` lines 60–62 | short ticket `htbs-version-skew-and-pixi-rebalance`; dependency `htbs-checkout-split-and-version-probe` |
| 3 | No `check-spectree` task: the agreement of `AgenticManifest.md` with `.config/htbs-dev-beta.cgs`, and of `digest.md` with its sources, is kept by hand | the Pixi tasks | none yet |
| 4 | No `bump-version` task: the four copies of the version are written by hand and held equal only by `test_version.py`, so `cgitsync version bump` has nothing to run | `pixi.toml` | none yet |
| 5 | No root `CLAUDE.md` / `AGENT.md` links into `.agent/.local/.claude/`: an agent opened at the HTBS root does not load this spec tree | the HTBS root | none yet |
| 6 | `htbs.cgs` and `htbs-dev-beta.cgs` disagree on cawaqs's `fallback_branch` (`HT-BETA` against `main`), and their comments still say "4X"; `main` and `HT-BETA` each edited that entry differently | `.config/` | short ticket `htbs-version-skew-and-pixi-rebalance` |
| 7 | No release tag holds `HydrologicalTwinBetaSeries-0.1.0` | the remote | short ticket `htbs-version-skew-and-pixi-rebalance` |
| 8 | HtbsFirstSpecs, HTBS's plan, is still in HTAS's `DevTickets/dependency/HTBS/` | HTAS `.dev` | the owner's `transfer ticket` |

## Closed

| # | Finding | Closed by |
|---|---|---|

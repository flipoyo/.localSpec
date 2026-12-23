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
| 3 | No `check-spectree` task: only the owner commands are checked (`pixi run agentic --check`, SpecTree §5.6); links, reachability, the manifest against `.config/htbs-dev-beta.cgs`, the digest citations and the `*Fills in:*` lines (§5.1–§5.5) are kept by hand | the Pixi tasks | none yet |
| 4 | No `bump-version` task: the four copies of the version are written by hand and held equal only by `test_version.py`, so `cgitsync version bump` has nothing to run | `pixi.toml` | none yet |
| 5 | No root `CLAUDE.md` / `AGENT.md` links into `.agent/.local/.claude/`: an agent opened at the HTBS root does not load this spec tree | the HTBS root | none yet |
| 8 | HtbsFirstSpecs, HTBS's plan, is still in HTAS's `DevTickets/dependency/HTBS/` | HTAS `.dev` | the owner's `transfer ticket` |

## Closed

| # | Finding | Closed by |
|---|---|---|
| 1 | The development space was built by cgitsync 8.14.2 (a stale `pixi.lock` pin), so its `.gts` carried the pre-9.0.0 branch rule and the CaWaQS libraries targeted a branch that does not exist | `fb6e82d`, released as 0.1.1: `pixi.lock` pins cgitsync 9.6.0, whose ParentScaleBranch reads the libraries on `cawaqs_HT-BETA`; the fresh install of 2026-12-09 is READY with errors=0 |
| 2 | `.dev`, `.localSpec` and `.claude` fell back to `ComplexGitSync_HT-BETA`, so the first install handed HTBS ComplexGitSync's tickets, specs and history under HTBS's branch name | Their HTBS branches rebuilt without history and pushed (2026-12-09); `fb6e82d`, released as 0.1.1: the fallback is `HydrologicalTwinBetaSeries_HT-BETA` |
| 6 | `htbs.cgs` and `htbs-dev-beta.cgs` disagreed on cawaqs's `fallback_branch`, their comments said "4X", and `main` and `HT-BETA` each edited that entry differently | `fb6e82d` and its merge of `main` (`5b740af`), released as 0.1.1 |
| 9 | The command htbs printed for a user with no ukey (`genkey create ... --server MOLO1 --user L --host H`) could not work: with no `--address` genkey wrote `HostName MOLO1`, the alias itself, and ssh said `Could not resolve hostname`; found by the integration suite (TwConnectIntegration, C3) | htbs 0.7.0: with no terminal it prints two comment lines and no genkey command; in a terminal it runs genkey itself with the seed address (owner, 2026-12-23) |
| 7 | No release tag holds any `HydrologicalTwinBetaSeries` version (0.1.0, 0.1.1) | Not a defect (owner, 2026-12-09): nothing pins HTBS yet, so a bump is not tagged; the rule is `Versioning.md` (.dev) *The release tag* |

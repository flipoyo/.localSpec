# AGENT

*Created: 2026-12-01*

*Fills in: ../../.distant/dev-sync/AGENT.md*

## Abstract — read this first

This is adminSys's filled-in instance of the project-agnostic multi-agent role
template, the `AGENT.md` in `.agent/.distant/dev-sync/` (`flipoyo/DevSpec`), which holds
the full six-role roster, scope definitions and generic handoff rules. What follows is
only what differs from, or narrows, that template here: which roles this project
exercises, and the one project-specific handoff rule (`AdditionalSpecs.md` §3, the OS
boundary, binding Dev in every script).

```mermaid
graph TD
    O["Orchestration<br/>specs, planning tickets"] --> D["Dev<br/>bash (Python with AsPackage)"]
    O --> CI["Gate<br/>lint + sys detect + check-public<br/>+ tree_integrity, local"]
    O --> E["Editing<br/>README, docs/, TUTOS/, Mermaid"]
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
| **Dev** | Bash: `bin/`, `common/`, `lib/`, `os/`. Python: `src/adminsys/` and `tests/` (tickets `AsPackage`, then `Molo1Takeover`, archived). |
| **CI/CD** | There is no CI. The role keeps the local gate run before every commit: `pixi run lint` (`bash -n` and shellcheck), `pixi run sys detect`, `pixi run check-public`, the integrity guard of [AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) §4.5 (and its `pre-commit` hooks, installed per clone as [as-dev.md](../.dev/as-dev.md) *Bootstrapping* says), and the Pixi environments. |
| **Editing** | The root `README.md`, `CLASSIFICATION.md`, `CHANGELOG.md`, `docs/`, `TUTOS/`, the Markdown under `DevTickets/`, and Mermaid diagrams. The README stays the admin's front page, in the order of an install. |
| **Maths** | Not used. |
| **Scientific editing** | Not used. |

## Project-specific handoff rule

The OS boundary of `AdditionalSpecs.md` §3 binds the Dev agent in every script: only
`os/<family>/` names a distribution's tools. The template's other handoff rules (one
concern per commit, up-front decomposition of multi-role tasks) apply unchanged.

## In a nested tree

adminSys's tree nests ComplexGitSync as a read-only tool. ComplexGitSync's own agents and
rules never act from this tree: a change ComplexGitSync needs is written as a short ticket
for ComplexGitSync's own tree. The same holds for sshKeyGen, developed in its own
Operating Space.

## Lanes — several workers on one ticket

When a planning ticket names lanes (the first is `AsPackage`), its implementation uses the
three roles of [AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) §4.3:

| Role | Here |
|---|---|
| **Lead** | The session the owner talks to. Checks that each worktree is cut from the committed HEAD (the harness may use a stale `origin/HEAD`; then it makes the worktree itself), launches the workers in parallel with the Agent tool (`isolation: "worktree"`), merges each passed lane into `HT-BETA`, then removes that lane's worktree (under `.claude/worktrees/`, ignored) and its branch, before the orchestrator quotes the merged whole |
| **Worker** | One per lane, in its own worktree, writing only the files the ticket's lane table gives it; works against the frozen interfaces and stubs |
| **Orchestrator** | One per ticket. Freezes the interfaces in [AdditionalSpecs.md](AdditionalSpecs.md) before any lane starts; quotes each lane, then each merged wave; writes one self-history record per lane; makes the release call once per gate, on the merged whole; runs the integrity guard at each gate and closes only when it finds the tree clean |

```mermaid
graph LR
    O1["Orchestrator<br/>freezes interfaces"] --> L["Lead launches<br/>every ready lane at once"]
    L --> W1["Worker lane 1<br/>worktree"]
    L --> W2["Worker lane 2<br/>worktree"]
    L --> Wn["Worker lane n<br/>worktree"]
    W1 & W2 & Wn -->|"quote and record<br/>per lane"| O2["Orchestrator"]
    O2 -->|"passed"| M["Lead merges,<br/>removes the worktree"]
    M -->|"gate: quote the whole,<br/>bump once"| O2
```

## The orchestrator's quote

Under `implement`, the orchestrator quotes the diff against the eight steps of
[as-dev.md](../.dev/as-dev.md), and adds two lines:

- **Docs touched.** Every document the doc-impact map (`as-dev.md`, step 7) names for the
  diff, and whether it was updated in the same change. A document the map names and the
  diff leaves stale is a blocking defect.
- **Ran on.** The OS family each machine-changing command was run on (a container or a
  disposable machine, never the workstation), and the families it did not run on.

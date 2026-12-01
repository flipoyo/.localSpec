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
    O --> CI["Gate<br/>lint + sys detect + check-public, local"]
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
| **Dev** | Bash: `bin/`, `common/`, `lib/`, `os/`. Python only once the owner adopts `AsPackage`, then `src/adminsys/` and `tests/`. |
| **CI/CD** | There is no CI. The role keeps the local gate run before every commit: `pixi run lint` (`bash -n` and shellcheck), `pixi run sys detect`, `pixi run check-public`, and the Pixi environments. |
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

## The orchestrator's quote

Under `implement`, the orchestrator quotes the diff against the eight steps of
[as-dev.md](../.dev/as-dev.md), and adds two lines:

- **Docs touched.** Every document the doc-impact map (`as-dev.md`, step 7) names for the
  diff, and whether it was updated in the same change. A document the map names and the
  diff leaves stale is a blocking defect.
- **Ran on.** The OS family each machine-changing command was run on (a container or a
  disposable machine, never the workstation), and the families it did not run on.

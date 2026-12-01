# AGENT

*Created: 2026-12-01*

*Fills in: ../../.distant/dev-sync/AGENT.md*

## Abstract — read this first

atCGS's instance of the shared agent-role template. Only what this project narrows is written
here; the roles' definitions and the handoff rules are the template's.

```mermaid
graph TD
    O["Orchestration<br/>specs, tickets, version level, records"] --> D["Dev<br/>Python, atcgs/, scripts/"]
    O --> CI["CI/CD<br/>pixi lint + test, check-spectree"]
    O --> E["Editing<br/>README, ALPHA, TUTOS, REFERENCE, CHANGELOG"]
    D --> CI
    E --> O
    CI --> O

    classDef orch fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class O orch;
```

## Roles as used in this project

| Agent | This project's scope |
|---|---|
| **Orchestration** | [AdditionalSpecs.md](AdditionalSpecs.md), [audit.md](audit.md), the tickets in `.agent/.local/.dev/DevTickets/`; quotes a worker's change, chooses the version level and runs `pixi run bump-version`, writes the record (`cgitsync self-history add`) |
| **Dev** | Python only: `atcgs/`, `scripts/`, `tests/`, bound by AdditionalSpecs §4 (security) and §5 (frozen bytes) |
| **CI/CD** | `pixi run lint`, `pixi run test`, `pixi run check-spectree`, `pixi run contract-inspect`, the Pixi environment and `pixi.lock` |
| **Editing** | `README.md` (the short front page), `ALPHA.md`, `TUTOS/` (with `operator/REFERENCE.md`), `CHANGELOG.md`, Mermaid |
| **Maths**, **Scientific editing** | Not used |

## Project-specific handoff rule

A change to anything that derives a key, seals or opens the UniversalKey, signs or verifies a
register line, or loads keys into an agent goes to Dev with AdditionalSpecs §3–§5 as its spec,
and the orchestrator checks S1 to S9 when it quotes the change.

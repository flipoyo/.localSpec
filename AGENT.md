# AGENT

*Created: 2026-12-01*

*Fills in: ../../.distant/dev-sync/AGENT.md*

## Abstract — read this first

sshKeyGen's instance of the shared agent-role template. Only what this project narrows is
written here; the roles' definitions and the handoff rules are the template's.

```mermaid
graph TD
    O["Orchestration<br/>specs, tickets, version level, records"] --> D["Dev<br/>Python, src/sshKeyGen/"]
    O --> CI["CI/CD<br/>pixi lint + test, ci.yml"]
    O --> E["Editing<br/>README, TUTOS, docs, Mermaid"]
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
| **Dev** | Python only: `src/sshKeyGen/` and `tests/`, bound by AdditionalSpecs §4 (security) and §5 (frozen constants) |
| **CI/CD** | `pixi run lint`, `pixi run test`, `.github/workflows/ci.yml`, the Pixi environments (default and `cgs`) |
| **Editing** | `README.md` (the short front page), `TUTOS/`, `docs/`, `CHANGELOG.md`, Mermaid |
| **Maths**, **Scientific editing** | Not used |

## Project-specific handoff rule

A change to anything that derives, seals or reads a secret goes to Dev with AdditionalSpecs
§4 and §5 as its spec, and the orchestrator checks S1 to S28 when it quotes the change.

# AGENT

*Created: 2026-08-31*

*Fills in: ../../.distant/dev-sync/AGENT.md*

## Abstract — read this first

This is MetaDevSpace's instance of the project-agnostic agent-role template (`AGENT.md` in
`.agent/.distant/dev-sync/`, which holds the six-role roster, the scope definitions and the generic
handoff rules). What follows is only what MetaDevSpace narrows. It says which roles protoTw
exercises, over which repositories, and adds the one handoff rule of a tree that holds other
Operating Spaces: a member's own rules bind any role working in that member.

```mermaid
graph TD
    O["Orchestration<br/>MetaDevSpace's tickets, merge request,<br/>other OSps' planning via .xos/"] --> D["Dev<br/>members on HT-BETA · .dev/scripts"]
    O --> CI["CI/CD<br/>member gates · agentic --check · status"]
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
| **Orchestration** | [MetaDevSpace.md](MetaDevSpace.md) and the planning under `.agent/.local/.dev/DevTickets/` (own and `hosted/`), named and filed per `TICKETLIFECYCLE.md`. It also writes another OSp's planning in its `.xos/` worktree, but only for what `merge request` or an owner's word names. |
| **Dev** | Two kinds of repository. First, the members on their own `HT-BETA`, in whatever language each member is written: Python, shell, … . Second, MetaDevSpace's own Python scripts in `.agent/.local/.dev/scripts/` (`xos.py`, `agentic.py`, `bump_version.py`) and the tree `.config/protoTw.cgs`. |
| **CI/CD** | The gates of [MetaDevSpace-dev.md](../.dev/MetaDevSpace-dev.md): each member's own `pixi run -m <member> lint`/`test` and checks; `pixi run agentic --check`; `pixi run cgitsync status`; `pixi run xos members status`; `tree_integrity.py`. protoTw runs no CI of its own. |
| **Editing** | Markdown and Mermaid, in MetaDevSpace's own documents, tickets and the root README. A member's documents (LaTeX, for one) follow that member's rules. |
| **Maths** | Not used by MetaDevSpace itself; a member's numerical work stays in that member's roles. |
| **Scientific editing** | Not used by MetaDevSpace itself. |

## Project-specific handoff rule

A role working in a member reads that member's `CLAUDE.md` and `.localSpec` first, with
`pixi run xos open <OSp> --repo .claude` and `--repo .localSpec`. Where they and MetaDevSpace's rules
disagree, the member's rules win for the member's files. Three things stay MetaDevSpace's:
- the boundary (no branch switch, no merge, members written by `xos members` only);
- the commit messages of step 8;
- the bump that is owed to the member's own OSp.

The template's other handoff rules apply unchanged: one concern per commit, and up-front
decomposition of multi-role tasks.

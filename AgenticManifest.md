# Agentic manifest — the mounts under `.agent/` and the owner commands

*Created: 2026-12-18*

## Abstract — read this first

**What this document is.** The list of the repositories that
`.agent/.local/.dev/config/taki2026-essd.cgs` mounts under `.agent/`, and of the owner
commands.

**Why it exists.** `python3 -I .agent/.local/.dev/scripts/agentic.py --check` reads the *Owner commands*
table, and fails when it disagrees with the `## When the owner says` sections
of [CLAUDE.md](../.claude/CLAUDE.md).

**What you will find.** A table of mounts and a table of owner commands.

**Who it is for.** An agent looking for where a rule lives, and the check
script.

**What you need to do with it.** Change it in the same change as the `.cgs`
or CLAUDE.md.

```mermaid
graph TD
    CGS[".dev/config/taki2026-essd.cgs"] -->|same mounts| M["AgenticManifest.md<br/>YOU ARE HERE"]
    M -->|owner commands| CHK["agentic.py --check"]
    CHK --> CL["CLAUDE.md orders"]

    classDef here fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class M here;
```

---

## Mounts

| mount | repository | side | role |
|---|---|---|---|
| `.agent/.distant/ticket` | `github:flipoyo/.ticketing` | distant | How a ticket is named, ranked, moved and closed. |
| `.agent/.distant/documentation` | `github:flipoyo/DocSpec` | distant | How documents are written. Binds in part ([PaperSpec](PaperSpec.md) R5). |
| `.agent/.local/.dev` | `github:flipoyo/.dev` | local | `DevTickets/` and `scripts/`. |
| `.agent/.local/.localSpec` | `github:flipoyo/.localSpec` | local | [PaperSpec.md](PaperSpec.md), [digest.md](digest.md), this file. |
| `.agent/.local/.claude` | `github:flipoyo/.claude` | local | [CLAUDE.md](../.claude/CLAUDE.md), [AGENT.md](../.claude/AGENT.md), `settings.json`. |

`DevSpec` is deliberately not mounted (owner, 2026-12-18): this is a paper,
not code. PaperSpec R3 and R4 restate the two rules kept from it.

## Owner commands

| command | does | defined in |
|---|---|---|
| `implement <ticket>` | a worker implements the ticket through `changes`; an orchestrator checks it against PaperSpec R1–R3 and the build | CLAUDE.md, PaperSpec R4 |
| `implement "CORR: @agent-dev"` | resolves every correction the owner left in a file, through `changes` | CLAUDE.md |
| `write DevPlanTicket <object>` | writes a plan with its lanes, and archives the request it came from | TICKETLIFECYCLE §9.1 |
| `update agent` | pulls the shared mounts that moved and re-derives the local level from them | CLAUDE.md |

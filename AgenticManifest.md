# Agentic manifest — every mount under `.agent/`, and which of its files are specs

*Created: 2026-12-01*

*Fills in: ../../.distant/dev-sync/SpecTree.md*

## Abstract — read this first

**What this document is.** The one list of the repositories that `.config/cgs-dev-beta.cgs`
mounts under `.agent/`, what each is for, and which files in them are specs.

**Why it exists.** So an agent finds where a kind of rule lives without guessing, and a mount
added to the `.cgs` is visibly missing here. `pixi run check-spectree` reads both tables below.

**Who it is for.** An agent looking for a rule.

**What you need to do with it.** Read the *role* column. When the `.cgs` adds or removes a
mount, or a spec file is added, change this file in the same change.

```mermaid
graph TD
    CGS[".config/cgs-dev-beta.cgs"] -->|same mounts| M["AgenticManifest.md<br/>YOU ARE HERE"]
    M -->|reachable from| ROOT["CLAUDE.md"]
    M -->|cited or exempt in| DIG["digest.md"]

    classDef here fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class M here;
```

---

## Mounts

`.agent/` is a plain directory, never a repository. Every mount below is declared directly in
the `.cgs`. The private/local ones are on `cgs_HT-BETA`, the shared ones on `main`.

| mount | repository | side | role |
|---|---|---|---|
| `.agent/.distant/ticket` | `github:flipoyo/.ticketing` | distant | How a ticket is named, ranked, moved and closed |
| `.agent/.distant/dev-sync` | `github:flipoyo/DevSpec` | distant | Development philosophy, agent conduct, versioning, the spec tree, the role template |
| `.agent/.distant/documentation` | `github:flipoyo/DocSpec` | distant | How a Markdown document is written |
| `.agent/.local/.dev` | `github:flipoyo/.dev` | local | The checklist, versioning and its script, the spec-tree check, `DevTickets/` |
| `.agent/.local/.localSpec` | `github:flipoyo/.localSpec` | local | Architecture and security rules, roles, audit, digest, this manifest |
| `.agent/.local/.claude` | `github:flipoyo/.claude` | local | `CLAUDE.md` and the reading order |

## Spec files

| file | mount | level | digest |
|---|---|---|---|
| [CLAUDE.md](../.claude/CLAUDE.md) | `.agent/.local/.claude` | fills in [SpecTree.md](../../.distant/dev-sync/SpecTree.md) | cited |
| [AGENT.md](../.claude/AGENT.md) | `.agent/.local/.claude` | standalone | exempt: the reading order |
| [AdditionalSpecs.md](AdditionalSpecs.md) | `.agent/.local/.localSpec` | standalone | cited |
| [audit.md](audit.md) | `.agent/.local/.localSpec` | standalone | exempt: findings, not rules |
| [AGENT.md](AGENT.md) | `.agent/.local/.localSpec` | fills in [AGENT.md](../../.distant/dev-sync/AGENT.md) | exempt: the roster; handoff rules cited from the pattern |
| [digest.md](digest.md) | `.agent/.local/.localSpec` | standalone | exempt: the digest itself |
| [AgenticManifest.md](AgenticManifest.md) | `.agent/.local/.localSpec` | fills in [SpecTree.md](../../.distant/dev-sync/SpecTree.md) | exempt: a list |
| [README.md](../.dev/README.md) | `.agent/.local/.dev` | standalone | exempt: a pointer |
| [atcgs-dev.md](../.dev/atcgs-dev.md) | `.agent/.local/.dev` | fills in [AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) | cited |
| [Versioning.md](../.dev/Versioning.md) | `.agent/.local/.dev` | fills in [Versioning.md](../../.distant/dev-sync/Versioning.md) | cited |
| [README.md](../.dev/DevTickets/README.md) | `.agent/.local/.dev` | fills in [TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md) | cited |
| [AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) | `.agent/.distant/dev-sync` | pattern | cited |
| [DevSpecs.md](../../.distant/dev-sync/DevSpecs.md) | `.agent/.distant/dev-sync` | pattern | cited |
| [Versioning.md](../../.distant/dev-sync/Versioning.md) | `.agent/.distant/dev-sync` | pattern | cited |
| [SpecTree.md](../../.distant/dev-sync/SpecTree.md) | `.agent/.distant/dev-sync` | pattern | cited |
| [AGENT.md](../../.distant/dev-sync/AGENT.md) | `.agent/.distant/dev-sync` | pattern | cited |
| [AgentDataContract.md](../../.distant/dev-sync/AgentDataContract.md) | `.agent/.distant/dev-sync` | pattern | exempt: the owner's intent; the binding half is AgentConduct §3 |
| [DOCSTYLE.md](../../.distant/documentation/DOCSTYLE.md) | `.agent/.distant/documentation` | pattern | cited |
| [TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md) | `.agent/.distant/ticket` | pattern | cited |

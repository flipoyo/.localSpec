# Agentic manifest — every mount under `.agent/`, and which of its files are specs

*Created: 2026-12-01*

*Fills in: ../../.distant/dev-sync/SpecTree.md*

## Abstract — read this first

**What this document is.** The one list of the repositories that
`.config/keygen-dev-beta.cgs` mounts under `.agent/`, what each is for, and which files in
them are specs.

**Why it exists.** So an agent finds where a kind of rule lives without guessing, and a
mount added to the `.cgs` is visibly missing here.

**Who it is for.** An agent looking for a rule.

**What you need to do with it.** Read the *role* column. When the `.cgs` adds or removes a
mount, or a spec file is added, change this file in the same change.

```mermaid
graph TD
    CGS[".config/keygen-dev-beta.cgs"] -->|same mounts| M["AgenticManifest.md<br/>YOU ARE HERE"]
    M -->|reachable from| ROOT["CLAUDE.md"]
    M -->|cited or exempt in| DIG["digest.md"]

    classDef here fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class M here;
```

---

## Mounts

`.agent/` is a plain directory, never a repository. Every mount below is declared directly
in the `.cgs`. The private/local ones are on `sshKeyGen_HT-BETA`, the shared ones on `main`.

| mount | repository | side | role |
|---|---|---|---|
| `.agent/.distant/ticket` | `github:flipoyo/.ticketing` | distant, read-only | How a ticket is named, ranked, moved and closed |
| `.agent/.distant/dev-sync` | `github:flipoyo/DevSpec` | distant, read-only | Development philosophy, agent conduct, versioning, the spec tree, the role template |
| `.agent/.distant/documentation` | `github:flipoyo/DocSpec` | distant, read-only | How a Markdown document is written |
| `.agent/.local/.dev` | `github:flipoyo/.dev` | local | The checklist, versioning and its script, `DevTickets/` |
| `.agent/.local/.localSpec` | `github:flipoyo/.localSpec` | local | Architecture and security rules, roles, audit, digest, this manifest |
| `.agent/.local/.claude` | `github:flipoyo/.claude` | local | `CLAUDE.md` and the reading order |

## Owner commands

*What the owner types, and what `pixi run agentic --help` prints* (SpecTree §8). A command
listed here has its orders in a `## When the owner says` section of
[CLAUDE.md](../.claude/CLAUDE.md), and the reverse; `pixi run agentic --check` fails when
the two lists differ, or when a command SpecTree §8 requires is missing.

| command | does | defined in |
|---|---|---|
| `implement <ticket>` | a worker implements the ticket, an orchestrator quotes it and makes the release call | AgentConduct §4.1 |
| `update agent` | pulls the shared mounts that moved and re-derives the project level from them | SpecTree §7 |
| `transfer ticket` | carries the tickets of `DevTickets/dependencies/` to the Operating Spaces they name | AgentConduct §4.4 |
| `write DevPlanTicket <object>` | writes a plan cut into lanes for parallel workers, and archives the object it came from | TICKETLIFECYCLE §9.1 |
| `plan <goal>` | writes the roadmap of a goal for people holding ORX and DEV1, DEV2, ... | TICKETLIFECYCLE §9.2 |

## Spec files

| file | mount | level | digest |
|---|---|---|---|
| [CLAUDE.md](../.claude/CLAUDE.md) | `.claude` | fills in [SpecTree.md](../../.distant/dev-sync/SpecTree.md) | cited |
| [AGENT.md](../.claude/AGENT.md) | `.claude` | standalone | exempt: the reading order |
| [AdditionalSpecs.md](AdditionalSpecs.md) | `.localSpec` | standalone | cited |
| [audit.md](audit.md) | `.localSpec` | standalone | exempt: findings, not rules |
| [AGENT.md](AGENT.md) | `.localSpec` | fills in [AGENT.md](../../.distant/dev-sync/AGENT.md) | exempt: the roster; handoff rules cited from the pattern |
| [digest.md](digest.md) | `.localSpec` | standalone | exempt: the digest itself |
| [AgenticManifest.md](AgenticManifest.md) | `.localSpec` | fills in [SpecTree.md](../../.distant/dev-sync/SpecTree.md) | exempt: a list |
| [README.md](../.dev/README.md) | `.dev` | standalone | exempt: a pointer |
| [sshKeyGen-dev.md](../.dev/sshKeyGen-dev.md) | `.dev` | fills in [AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) | cited |
| [Versioning.md](../.dev/Versioning.md) | `.dev` | fills in [Versioning.md](../../.distant/dev-sync/Versioning.md) | cited |
| [README.md](../.dev/DevTickets/README.md) | `.dev` | fills in [TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md) | cited |
| [AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) | `dev-sync` | pattern | cited |
| [DevSpecs.md](../../.distant/dev-sync/DevSpecs.md) | `dev-sync` | pattern | cited |
| [Versioning.md](../../.distant/dev-sync/Versioning.md) | `dev-sync` | pattern | cited |
| [SpecTree.md](../../.distant/dev-sync/SpecTree.md) | `dev-sync` | pattern | cited |
| [AGENT.md](../../.distant/dev-sync/AGENT.md) | `dev-sync` | pattern | cited |
| [AgentDataContract.md](../../.distant/dev-sync/AgentDataContract.md) | `dev-sync` | pattern | exempt: the owner's intent; the binding half is AgentConduct §3 |
| [DOCSTYLE.md](../../.distant/documentation/DOCSTYLE.md) | `documentation` | pattern | cited |
| [TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md) | `ticket` | pattern | cited |

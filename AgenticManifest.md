# Agentic manifest — every mount under `.agent/`, its spec files, and the owner commands

*Created: 2026-09-30*

*Fills in: ../../.distant/dev-sync/SpecTree.md*

## Abstract — read this first

**What this document is.** The one written list of the repositories that MetaDevSpace's
`.config/protoTw.cgs` mounts under `.agent/`, what each is for, which Markdown files in them are
specs, and the owner commands an agent obeys here.

**Why it exists.** A list of spec files kept anywhere else falls behind the mounts. This file was
seeded from ComplexGitSync, where `scripts/spec_tree.py` reads it. protoTw has no such check:
`pixi run agentic --check` reads the *Owner commands* table, and the two other tables are checked by
hand against the `.cgs`. That check happens in the change that moves a mount or a spec.

**What you will find.**
- A table of mounts.
- A table of spec files. Each has a *level*:
  - `pattern`: shared;
  - `fills in`: a local file that fills in a pattern;
  - `standalone`: a local file with no pattern above it.
- The table of owner commands.

The rule is the two-level rule of [SpecTree.md](../../.distant/dev-sync/SpecTree.md) §2.

**Who it is for.** An agent looking for where a kind of rule lives, and the owner looking for a
command.

**What you need to do with it.** Change this file in the same change that does one of these:
- adds or removes a mount in the `.cgs`;
- adds a spec file;
- adds an owner command.

```mermaid
graph TD
    CGS["protoTw.cgs<br/>mounts under .agent/"] -->|"same set, by hand"| M["AgenticManifest.md<br/>YOU ARE HERE"]
    M -->|"owner commands, checked by"| AG["pixi run agentic --check"]
    AG -->|"against the orders of"| ROOT["CLAUDE.md"]
    M -->|"cited or exempt in"| DIG["digest.md"]

    classDef here fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class M here;
```

---

## Mounts

*Side* is `local` or `distant`:
- `local`: MetaDevSpace's own, writable, on `MetaDevSpace_HT-BETA`;
- `distant`: shared by every project that conforms to `DevSpec`, read-only here, on `main`.

These are not agentic mounts and are not listed:
- the `.memory` mounted at `.cgitsync`;
- `.omniscience`;
- the members.

Who may write what is [MetaDevSpace.md](MetaDevSpace.md) §2.

**`.agent/` is a plain directory and never itself a mounted repository**: no parent is both writable
and distant, so each repository below is declared directly in the `.cgs`. It nests inside `.agent/`
only through its own `relative_path`.

| mount | repository | side | role |
|---|---|---|---|
| `.agent/.distant/ticket` | `github:flipoyo/.ticketing` | distant | How a planning ticket is named, ranked, moved and closed, and the loop that turns a short ticket into plans. |
| `.agent/.distant/dev-sync` | `github:flipoyo/DevSpec` | distant | The development philosophy, the agent conduct rules (checklist shape, commit message, attribution, one Operating Space), how a project numbers its releases, the spec-tree rule, the generic agent-role template, and `tree_integrity.py`. |
| `.agent/.distant/documentation` | `github:flipoyo/DocSpec` | distant | How any Markdown document is written. |
| `.agent/.local/.dev` | `github:flipoyo/.dev` | local | How MetaDevSpace's work gets done. It holds the checklist (`MetaDevSpace-dev.md`), the versioning, the planning surface (`DevTickets/`, own and hosted) and the scripts of `xos`, `agentic` and `bump-version`. Every other OSp's planning is the branch `<project>_HT-BETA` of this repository, opened by `xos open`. |
| `.agent/.local/.localSpec` | `github:flipoyo/.localSpec` | local | What MetaDevSpace is and who writes where (`MetaDevSpace.md`), agent roles, audit findings, the digest and this manifest. |
| `.agent/.local/.claude` | `github:flipoyo/.claude` | local | What an agent is handed at session start in protoTw: `CLAUDE.md` and the reading order. |

## Spec files

*Level* is one of:
- `pattern`: shared, states a rule once;
- `standalone`: MetaDevSpace's own, with no pattern above it;
- `fills in`, followed by a link to the pattern it fills in.

A file that fills in a pattern carries a `*Fills in: <path>*` line naming the same file, and the two
agree.

*Digest* is one of:
- `cited`: a line of `digest.md` cites the file;
- `exempt: <reason>`: the file states no rule of its own.

Every file below is reached from `CLAUDE.md`. A file listed here that does not exist is a failure.

| file | mount | level | digest |
|---|---|---|---|
| [CLAUDE.md](../.claude/CLAUDE.md) | `.agent/.local/.claude` | fills in [SpecTree.md](../../.distant/dev-sync/SpecTree.md) | cited |
| [AGENT.md](../.claude/AGENT.md) | `.agent/.local/.claude` | standalone | exempt: a pointer stating the reading order; carries no rules of its own |
| [MetaDevSpace.md](MetaDevSpace.md) | `.agent/.local/.localSpec` | fills in [AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) §4.4 and [TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md) §1.2, §9.1 | cited |
| [audit.md](audit.md) | `.agent/.local/.localSpec` | standalone | exempt: findings and open risks, not rules |
| [AGENT.md](AGENT.md) | `.agent/.local/.localSpec` | fills in [AGENT.md](../../.distant/dev-sync/AGENT.md) | exempt: the roster of agent roles; the handoff rules are cited from dev-sync/AGENT.md |
| [digest.md](digest.md) | `.agent/.local/.localSpec` | standalone | exempt: the digest itself |
| [AgenticManifest.md](AgenticManifest.md) | `.agent/.local/.localSpec` | fills in [SpecTree.md](../../.distant/dev-sync/SpecTree.md) | cited |
| [README.md](../.dev/README.md) | `.agent/.local/.dev` | standalone | exempt: a pointer to the mount's documents; carries no rules |
| [MetaDevSpace-dev.md](../.dev/MetaDevSpace-dev.md) | `.agent/.local/.dev` | fills in [AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) | cited |
| [Versioning.md](../.dev/Versioning.md) | `.agent/.local/.dev` | fills in [Versioning.md](../../.distant/dev-sync/Versioning.md) | cited |
| [README.md](../.dev/DevTickets/README.md) | `.agent/.local/.dev` | fills in [TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md) | exempt: where tickets sit and this project's branches; the rules are cited from TICKETLIFECYCLE.md |
| [AgentConduct.md](../../.distant/dev-sync/AgentConduct.md) | `.agent/.distant/dev-sync` | pattern | cited |
| [AgentDataContract.md](../../.distant/dev-sync/AgentDataContract.md) | `.agent/.distant/dev-sync` | pattern | exempt: states the owner's intent and what a document can and cannot deliver; the binding half is AgentConduct.md §3 |
| [DevSpecs.md](../../.distant/dev-sync/DevSpecs.md) | `.agent/.distant/dev-sync` | pattern | cited |
| [Versioning.md](../../.distant/dev-sync/Versioning.md) | `.agent/.distant/dev-sync` | pattern | cited |
| [SpecTree.md](../../.distant/dev-sync/SpecTree.md) | `.agent/.distant/dev-sync` | pattern | cited |
| [AGENT.md](../../.distant/dev-sync/AGENT.md) | `.agent/.distant/dev-sync` | pattern | cited |
| [anthropic.md](../../.distant/dev-sync/legalTerms/anthropic.md) | `.agent/.distant/dev-sync` | pattern | exempt: a provider-terms assessment, not a rule set |
| [DOCSTYLE.md](../../.distant/documentation/DOCSTYLE.md) | `.agent/.distant/documentation` | pattern | cited |
| [TICKETLIFECYCLE.md](../../.distant/ticket/TICKETLIFECYCLE.md) | `.agent/.distant/ticket` | pattern | cited |

## Owner commands

This table is what the owner types, and what `pixi run agentic --help` prints (SpecTree §8). Each
command listed here has its orders in a `## When the owner says` section of
[CLAUDE.md](../.claude/CLAUDE.md), and the reverse. `pixi run agentic --check` fails in two cases:
- the two lists differ;
- a command that SpecTree §8 requires is missing.

The first five commands are required. The last two are MetaDevSpace's own: the corrections, and
`merge request` ([MetaDevSpace.md](MetaDevSpace.md) §3).

| command | does | defined in |
|---|---|---|
| `implement <ticket>` | a worker implements the ticket, an orchestrator quotes it and makes the release call | AgentConduct §4.1 |
| `update agent` | pulls the shared mounts that moved and re-derives the project level from them | SpecTree §7 |
| `transfer ticket` | carries the tickets of `DevTickets/dependencies/` to the Operating Spaces they name | AgentConduct §4.4 |
| `write DevPlanTicket <object>` | writes a plan cut into lanes for parallel workers, and archives the object it came from | TICKETLIFECYCLE §9.1 |
| `plan <goal>` | writes the roadmap of a goal for people holding ORX and DEV1, DEV2, … | TICKETLIFECYCLE §9.2 |
| `implement "CORR: @agent-dev"` | resolves every correction the owner left in a file, as written | CLAUDE.md |
| `merge request <FROM> <TO> <NAME> following roadmap <GOAL>` | Transfers one dependency ticket from OSp FROM to OSp TO (`pixi run xos transfer`), then, where TO's line owner agreed, writes its DevPlanTicket in TO following roadmap GOAL and updates GOAL's row; commits nothing | .localSpec/MetaDevSpace.md §3 |

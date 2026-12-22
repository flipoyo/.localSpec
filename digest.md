# Digest — every MUST/NEVER rule in MetaDevSpace's spec tree, one line each

*Created: 2026-09-25*

## Abstract — read this first

**What this document is.** The binding rules of MetaDevSpace's spec tree (repository protoTw), one
line each, with a citation back to its source. No rationale and no example: those stay in the
source, on purpose. **`MetaDevSpace.md` comes first**, because it says what this tree *is*: every
Operating Space of the HT-BETA line in one place, the members on their own `HT-BETA`, written by
`xos` only. Every other rule is about working in that tree.

**Why it exists.** A rule correctly stated but two hops behind a pointer, read once, loses against a
fresh instruction one token away. This file is loaded in full at the start of every session
(`CLAUDE.md` says so), so the rule sits next to the work.

**What you will find.** One bulleted list per topic, each line ending in a citation
`` `File.md` §N ``. Every spec of [AgenticManifest.md](AgenticManifest.md) not marked exempt is cited
at least once. protoTw has no `check-spectree`: the citations are checked by hand, in the change that
moves a source.

**Who it is for.** Any agent, at the start of any session in protoTw, before a commit message, a
version bump, a ticket or a write in a member.

**What you need to do with it.** Read it in full. When a line and its source disagree, the source
wins; fix this file in the same change that noticed it.

```mermaid
graph LR
    S["the specs<br/>MetaDevSpace.md, CLAUDE.md,<br/>MetaDevSpace-dev.md, AgentConduct, ..."] -->|"one line per MUST/NEVER,<br/>with a citation"| D["digest.md<br/>YOU ARE HERE"]
    D -->|"loaded in full,<br/>every session"| A["agent"]

    classDef here fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class D here;
```

---

## What MetaDevSpace is

- protoTw is the project MetaDevSpace on `HT-BETA`: a light root (its `.cgs`, pixi files, `.gitignore`, `README.md`), no product; its own branches are `MetaDevSpace_HT-BETA` (`.dev`, `.localSpec`, `.claude`, `.omniscience`) and `ComplexGitSync_MetaDevSpace_HT-BETA` (the memory). — `MetaDevSpace.md` §1
- Never switch a branch and never merge: every member stays on its own `HT-BETA`, every MetaDevSpace mount on its branch, every shared mount on `main`. — `MetaDevSpace.md` §1, §2; `CLAUDE.md` §The boundary
- A member is read-only for cgitsync and written only by `pixi run xos commit <member>` and `pixi run xos members` (`status`, `pull`, `push`; `commit -m` is kept one minor, then removed), which refuses any member not on `HT-BETA`; cawaqsviz has no `HT-BETA` and is never written; ht-synthcase-1 is a member on `HT-BETA` since 2026-12-22, its tickets still hosted. — `MetaDevSpace.md` §1, §2
- A member is written in this order: `xos members pull`, the change, `xos commit <member>`, `members pull --rebase`, then `members push` on the owner's word; the push stays direct (no merge, no pull request), `push` refuses a member origin is ahead of, and a conflict is aborted and left to the owner, never resolved by xos. — `MetaDevSpace.md` §2
- Another OSp's planning (`<project>_HT-BETA`) is written only in an `.xos/` worktree opened by `pixi run xos open`, and only for what `merge request` or an owner's word names; a session ends with no uncommitted worktree it did not report. — `MetaDevSpace.md` §2, §5
- The receiving OSp of a `dependencies/<folder>` is read from `scripts/xos.toml`, never guessed from the folder's name; a folder in neither table is asked of the owner. — `MetaDevSpace.md` §1
- A diff outside MetaDevSpace's mounts and `.xos/` worktrees, a member on any branch but `HT-BETA`, or another OSp's planning no owner command named, is a blocking defect. — `MetaDevSpace.md` §2
- A member's version bump, CHANGELOG release entry and release tag are made in its own OSp, never from protoTw; the level it owes is reported. — `MetaDevSpace.md` §5; `MetaDevSpace-dev.md` §Before committing, step 4
- A plan written by `merge request` lives in its OSp; MetaDevSpace's `.dev` holds only its own tickets and those of hosted members. — `MetaDevSpace.md` §5
- `merge request` stops after the transfer unless the receiving line owner has a standing agreement (§1's table) or gave it for this ticket; where the receiver's rules and MetaDevSpace's disagree, the receiver's win for its tickets. — `MetaDevSpace.md` §3, §4
- Python work goes through pixi, never bare `pip`, `python -m pip` or `venv`. — `DevSpecs.md` §Python Environment and Package Management
- A CLI follows one grammar: a subcommand is a plain word, a `--name` is only an option, and a hyphen never glues a command to its subcommand; `xos` follows it. — `DevSpecs.md` §CLI Grammar

## The two levels

- Every agentic topic has one shared pattern and at most one local fill-in; a fill-in opens with a `*Fills in:*` line naming its pattern and states only the project's choices, names and exceptions. — `SpecTree.md` §2
- A rule goes in the digest, and a mount, spec file or owner command in the manifest, in the same change that adds it. — `SpecTree.md` §3–§5; `AgenticManifest.md`
- `pixi run agentic --help` lists every owner command from the manifest's *Owner commands* table; each listed command has its orders in `CLAUDE.md` and the reverse, and `pixi run agentic --check` fails when they differ. — `SpecTree.md` §8; `AgenticManifest.md` §Owner commands
- `update agent` fast-forwards only the shared mounts that moved and re-derives fill-ins, digest lines, orders and manifest from their diff alone; it never edits a shared mount, a script of `.dev/scripts/` or a member, never bumps, and asks every choice the pattern leaves open. — `SpecTree.md` §7; `CLAUDE.md` §When the owner says `update agent`
- `.agent/` is a plain directory and never itself a mounted repository. — `AgenticManifest.md` §Mounts
- An open ticket is cited by name, never by path, because finishing it renames it. — `TICKETLIFECYCLE.md` §2.2

## Attribution and commits

- An agent is never credited on a commit, merge or pull request, in any repository, MetaDevSpace's or a member's: no co-authorship trailer, no "generated with" line. — `AgentConduct.md` §3; `MetaDevSpace-dev.md` §Whose data this is
- A self-history record never reaches a public repository, and nothing in it is copied into one or into a member. — `AgentConduct.md` §3; `MetaDevSpace-dev.md` §Whose data this is
- Never commit or push without being asked; deliver the messages and let the owner decide, each time. — `AgentConduct.md` §1
- One commit message per Operating Space touched, used unchanged in each of its repositories: MetaDevSpace's starts `MetaDevSpace-<version>` (never `protoTw-`), a member's starts with its own name and current version; three lines at most, plain English. — `AgentConduct.md` §2; `MetaDevSpace-dev.md` §Before committing, step 8
- A commit message holds no apostrophe, no double quote, no backtick and no `$`, because the owner commits it from a shell; check it before delivering it. — `AgentConduct.md` §2
- `transfer ticket` delivers one message for both sides, starting with the sending project's name and version; `merge request` delivers one for the transfer, one for the plan, one for the roadmap. — `AgentConduct.md` §4.4; `MetaDevSpace.md` §3

## Before a task is finished

- In a member, its own lint, tests and checks pass (`pixi run -m <member> ...`), and its own rules win for its files; MetaDevSpace's scripts pass their compile and dry runs; `pixi run agentic --check` passes after any change to `CLAUDE.md` or the manifest. — `MetaDevSpace-dev.md` §Before committing, step 1
- `pixi run cgitsync status`, from protoTw's root, shows `errors=0`, and `pixi run xos members status` shows every member on `HT-BETA`. — `MetaDevSpace-dev.md` §Before committing, step 3
- CI never writes a version: a bump is a release decision made by a reader. — `Versioning.md` (dev-sync)
- MetaDevSpace's version moves only with its public interface (the tree, `merge request`, `xos`), by `pixi run bump-version`, never by hand. — `Versioning.md` (.dev) §1, §3; `MetaDevSpace-dev.md` §Before committing, step 4
- `tree_integrity.py` runs in every repository touched before any commit message, and a refusal blocks the message; `xos commit` runs it itself in each dirty repository and refuses on failure. — `AgentConduct.md` §4.5; `MetaDevSpace-dev.md` §Before committing, step 8
- What MetaDevSpace does, or who writes where, changes `MetaDevSpace.md` in the same change; a new `xos` command goes in the root README's *Commands* table. — `MetaDevSpace-dev.md` §Before committing, steps 6, 7

## Implementing a ticket

- Implementing a ticket takes a worker and an independent orchestrator; the owner saying `implement <ticket>` is the explicit request to launch the orchestrator with the Agent tool, in the foreground. — `CLAUDE.md` §When the owner says `implement <ticket>`
- A ticket's Decisions for the owner are asked before the first edit; a recommendation is never taken as the answer. — `AgentConduct.md` §4.1
- The worker never runs `bump-version` (MetaDevSpace's or a member's), writes a self-history record or scores its own work; the orchestrator does, and re-quotes after every fix. — `AgentConduct.md` §4.1; `CLAUDE.md` §When the owner says `implement <ticket>`
- Lanes run at once without `isolation`, in the main tree, each owning files no other lane touches; two lanes that would edit one file are one lane; the lead never writes a lane's files; one orchestrator quotes each lane, then the whole, and makes the release call once. — `AgentConduct.md` §4.3; `MetaDevSpace-dev.md` §The pair rule; `CLAUDE.md` §When the owner says `implement <ticket>`
- An agent writes only inside the MetaDevSpace it was launched in; work for another OSp's planning becomes a short ticket in `DevTickets/dependencies/<OSp>/`, and every launch prompt repeats it. — `AgentConduct.md` §4.4; `TICKETLIFECYCLE.md` §1.2; `CLAUDE.md` §When the owner says `implement <ticket>`
- `implement "CORR: @agent-dev"` resolves every such correction in MetaDevSpace's own repositories, each as written, header and note removed; one touching a member's code or a `.dev` script follows the `implement` orders. — `CLAUDE.md` §When the owner says `implement "CORR: @agent-dev"`
- `write DevPlanTicket <object>` gives the object a file, reads the whole pile, asks what changes the plan's shape, writes a plan with a Lanes section always, and archives the object in the same change; `plan <goal>` never invents people. — `TICKETLIFECYCLE.md` §9.1, §9.2; `CLAUDE.md` §When the owner says `write DevPlanTicket <object>`
- A planning ticket archived on or after 2026-10-09 needs an orchestrator's self-history record naming it, unless it opens with the owner's `> **Dropped — ` banner; `cgitsync commit --private` refuses it otherwise. — `AgentConduct.md` §4.2; `MetaDevSpace-dev.md` §The pair rule
- A planning ticket's filename branch prefix (`HT-BETA_`) and its `*Branch:*` line agree. — `TICKETLIFECYCLE.md` §2.3
- A short ticket is stamped and moved to `archive/.closedUserTicket/` in the change that satisfies it, and never edited afterwards. — `TICKETLIFECYCLE.md` §6
- Archiving a planning ticket writes its history copy in `archive/` and an immutable copy in `archive/.deepArchive/`, in one change. — `TICKETLIFECYCLE.md` §4.1
- A ticket on a roadmap carries its role (`ORX`, `DEV1`, `DEV2`), is read against that roadmap first, and its archiving recolors the roadmap's node; a roadmap in another OSp is written only in its worktree when the ticket names it. — `TICKETLIFECYCLE.md` §2.4, §8; `CLAUDE.md` §When the owner says `implement <ticket>`
- One concern per commit across agents: a `DELETE`/`MOVE`/`CHANGE` by one role is never bundled with another role's change. — `AGENT.md` (dev-sync) §Handoff rules

## Documents

- Every Markdown document opens with an abstract carrying a mermaid graph; the one exception is protoTw's root `README.md`, the owner's front page. — `DOCSTYLE.md` §1; `CLAUDE.md` §Document conventions
- There is one authoritative file per purpose. — `DOCSTYLE.md` §7
- Documents and finishing reports are plain English. — `DOCSTYLE.md` §5
- Documents never carry dated "recent improvements" blocks that rot. — `DOCSTYLE.md` §6

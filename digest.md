# Digest — every MUST/NEVER rule of atCGS's spec tree, one line each

*Created: 2026-12-01*

## Abstract — read this first

**What this document is.** The binding rules of this project's spec tree, one line each, with
the source each comes from. No rationale: that stays in the source.

**Why it exists.** A rule two hops behind a pointer loses against an instruction one line
away. This file is loaded in full at the start of every session (`CLAUDE.md`), so the rule is
in view.

**Who it is for.** Any agent, before drafting a change, a commit message, a version bump or a
ticket.

**What you need to do with it.** Read it in full. When a line and its source disagree, the
source wins: fix this file in the same change.

```mermaid
graph LR
    S["the specs"] -->|"one line per rule"| D["digest.md<br/>YOU ARE HERE"]
    D -->|"loaded every session"| A["agent"]

    classDef here fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class D here;
```

---

## What this package is

- One package, `atcgs`, one command, `cgs` (`pixi run cgs`); ComplexGitSync owns every tree invariant and atCGS never re-implements a `cgitsync` operation. — `AdditionalSpecs.md` §1
- ComplexGitSync comes from `pyproject.toml` on `HT-BETA`, pinned by `pixi.lock`; the `./ComplexGitSync` mount is read-only and never installed. — `AdditionalSpecs.md` §6
- The UniversalKey is `~/.cgs/.ukey/<uid>.ukey` or `$ATCGS_UKEYS/<uid>.ukey`, shared with genkey; the name GLYPH is never used again, except inside the frozen bytes `atCGS/glyph/v1`. — `AdditionalSpecs.md` §3, §5
- The UniversalKey's bytes (`atCGS/glyph/v1`, `CGSG`, version, nonce, tag, level sizes), C1's salt and Argon2id costs, and the journal formats never change; a new value is a new version and the old one stays readable. — `AdditionalSpecs.md` §5
- A change to the contract with sshKeyGen (C1, C2, C6, U1–U3) is a `MAJOR` of both. — `AdditionalSpecs.md` §3
- Python work goes through `pixi`: never bare `pip`, `python -m pip` or `venv`, in code, docs or CI. — `DevSpecs.md` §Python Environment and Package Management

## Security

- A login or password is asked with `getpass` only: never an argument, an environment value, a log line or an exception text (S1). — `AdditionalSpecs.md` §4
- Private ssh keys live only in the UniversalKey and in memory; a session uses a private ssh-agent and never `~/.ssh` (S2, S3). — `AdditionalSpecs.md` §4
- A register line is trusted only under the pinned OPX key; `ATCGS_AUTHORIZE` is never read from the request and never elevates `USR` or `PUB` (S4, S5). — `AdditionalSpecs.md` §4
- A UniversalKey is never published or committed; the access journal stays private (S6, S7). — `AdditionalSpecs.md` §4
- A plan lists its problems before the `y`; a refused run writes nothing (S8). — `AdditionalSpecs.md` §4
- Tests use the `test` KDF profile and temporary `ATCGS_UKEYS`, `ATCGS_REGISTER`, `ATCGS_TREES`, and never read or move the real `~/.cgs` (S9). — `AdditionalSpecs.md` §4

## Code shape (frozen for DevSpecConformity, 2.0.0)

- Never log, at any level, in a message, an argument or an exception text: a login, a password, an IDSEED, a private ssh key, UniversalKey bytes, a signature or an environment dictionary; a log line carries UIDs, public keys, fingerprints, paths, repositories, roles and counts only. — `AdditionalSpecs.md` §8.5, §4 (S1, S2)
- `logging.getLogger(__name__)` in every module and handlers configured by `cli.py` only; `--quiet` drops `INFO` but never `WARNING`, `ERROR` or the `atcgs.audit` events; no log file; `print` only in `cli.py` and `prompter.py`. — `AdditionalSpecs.md` §8.5, `DevSpecs.md` §Logging
- A password never crosses the Python API: `Gate` asks it through an injected `Prompter`, and its methods return the dict the command prints. — `AdditionalSpecs.md` §8.3, §4 (S1)
- The command line is built with `argparse` from `Gate.ACTIONS` and `Gate.ALLOWED`, follows the CLI grammar (a layer or a command has subcommands or acts, never both), mirrors the `Gate` methods one-to-one, and an old spelling is refused with a one-line pointer, never aliased. — `AdditionalSpecs.md` §8.3, §8.4, `DevSpecs.md` §CLI Grammar
- Code is class-first: `__all__` in every module, at most three behaviour classes per file, no module-level function that writes a file, and a lane imports only the names frozen in `AdditionalSpecs.md` §8.2; `pixi run check-oo` may never grow. — `AdditionalSpecs.md` §8.2, §8.6, `DevSpecs.md` §Object-Oriented Design
- Tests live in `tests/unit/` (no subprocess, network, ssh or real `~/.cgs`) or `tests/integration/`; `pixi run test` runs both and `pixi run test-unit` the first. — `AdditionalSpecs.md` §8.6, `DevSpecs.md` §Testing

## The two levels of the spec tree

- Every agentic topic has one shared pattern and at most one local fill-in, which opens with a `*Fills in:*` line and states only this project's choices. — `SpecTree.md` §2
- A rule goes in this digest, and a mount or spec file in the manifest, in the same change that adds it; `pixi run check-spectree` passes. — `SpecTree.md` §3–§5

## Attribution and commits

- An agent is never credited on a commit, merge or pull request: no co-authorship trailer, no "generated with" line, in any repository of the tree. — `AgentConduct.md` §3
- In the public repository, an example that needs an agent's vendor or model writes `vendor-name` and `model-name`; README's *LLM assistance* section names none. — `atcgs-dev.md` §Attribution
- A self-history record never reaches a public repository. — `AgentConduct.md` §3
- Never push without being asked; deliver the commit message and let the owner commit. — `AgentConduct.md` §1
- A commit message starts with `cgs-<version>` (or `atcgs-<version>`), is one message for every repository the change touched, plain English, three lines at most, with no apostrophe, no double quote, no backtick and no `$`, checked before it is delivered. — `AgentConduct.md` §2, `atcgs-dev.md` step 8

## Before a task is finished

- `pixi run lint` and `pixi run test` both pass; `check-spectree` and `contract-inspect` pass when what they check changed. — `atcgs-dev.md` §Before committing, steps 1, 2, 7
- `cgitsync status`, from the tree's root, shows `errors=0`. — `atcgs-dev.md` §Before committing, step 3
- A released change is bumped with `pixi run bump-version`, `patch` at least, with its CHANGELOG entry, in the same change; a break is a `MAJOR` from 1.14.0 on. — `.agent/.local/.dev/Versioning.md` §The scheme, shared Versioning §3
- CI never writes a version, and a version field is never edited by hand. — `.agent/.distant/dev-sync/Versioning.md` §2, §6
- A new verb, login operation, module, script or `.cgs` file gets its row in REFERENCE.md in the same change (`tests/unit/test_docs.py`); the README stays a short front page. — `atcgs-dev.md` §Before committing, step 5

## Tickets

- `implement <ticket>` is the request to launch an orchestrator with the Agent tool; the worker asks the ticket's open decisions first, never runs `bump-version`, never writes a record, never scores itself. — `CLAUDE.md` §When the owner says implement, `AgentConduct.md` §4.1
- A ticket with lanes is implemented by one worker per lane, all ready lanes launched at once, each in its own worktree on the atCGS files it owns, after the orchestrator has frozen the shared interfaces; one orchestrator quotes each lane, then the merged whole, and makes one release call; the lead merges a lane only once it is passed. — `AgentConduct.md` §4.3, `CLAUDE.md` §When the owner says implement
- A planning ticket archived in `archive/` on or after 2026-10-09 needs an orchestrator's record naming it, or `cgitsync commit` refuses; a dropped one opens with `> **Dropped — YYYY-MM-DD, owner's decision.**`. — `atcgs-dev.md` §The pair rule
- An open ticket is `HT-BETA_<priority>-<rank>_<Name>_DevPlanTicket.md` with a matching `*Branch: HT-BETA*` line, and is cited by name in prose. — `.agent/.local/.dev/DevTickets/README.md` §2, `TICKETLIFECYCLE.md` §2, §3
- Archiving writes the history ticket in `archive/` and its never-edited copy in `archive/.deepArchive/`, in the change that finishes the work; `archive/.beforeHT-BETA/` is read only. — `TICKETLIFECYCLE.md` §4.1, §5, `DevTickets/README.md` §1
- A short ticket is stamped and moved to `archive/.closedUserTicket/` in the change that satisfies it, and never edited afterwards. — `TICKETLIFECYCLE.md` §6
- Nobody writes outside this Operating Space, lead, worker or orchestrator: work another one must do becomes a short ticket in `.agent/.local/.dev/DevTickets/dependencies/<name>/`, carried over only by the owner command `transfer ticket`; a diff outside the tree is a blocking defect, and every launch prompt repeats it. — `AgentConduct.md` §4.4, `TICKETLIFECYCLE.md` §1.2, `CLAUDE.md` §When the owner says implement
- `write DevPlanTicket <object>` writes a plan that always has a Lanes section and archives its object in the same change; `plan <goal>` writes a roadmap and never invents the people who hold ORX and DEV; both launch nobody and ask first. — `TICKETLIFECYCLE.md` §9, `CLAUDE.md`
- One concern per commit across agents. — `.agent/.distant/dev-sync/AGENT.md` §Handoff rules

## Keeping up with the shared patterns

- `update agent` (the owner's command) fast-forwards the shared mounts under `.agent/.distant/` that are behind, reads their diff, and re-derives only what it reaches: fill-ins, digest lines, the orders in `CLAUDE.md`, the manifest; it asks every open choice, never edits a shared mount, never changes `atcgs/`, and releases, commits or pushes nothing unless asked. — `SpecTree.md` §7, `CLAUDE.md` §When the owner says update agent

- Every owner command is listed in the manifest and has its orders in `CLAUDE.md`, and the reverse; `pixi run agentic --help` prints them and `pixi run agentic --check` (run by `check-spectree`) fails otherwise. — `SpecTree.md` §5.6, §8

## Documents

- Every Markdown document opens with an abstract and a mermaid graph, except the root `README.md`. — `DOCSTYLE.md` §1, `CLAUDE.md` §Document conventions
- One authoritative file per purpose; plain English; no dated "recent improvements" blocks. — `DOCSTYLE.md` §5–§7

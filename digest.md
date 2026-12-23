# Digest — every MUST/NEVER rule in the spec tree, one line each

*Created: 2026-12-09*

## Abstract — read this first

**What this document is.** The binding rules of HydrologicalTwinBetaSeries's
spec tree, compressed to one line each, with a citation back to its source.
No rationale and no example: those stay in the source.

**Why it exists.** A rule correctly stated but two hops behind a pointer,
read once, competes badly against an instruction sitting next to where it
must win. This file is what a session loads in full, every time
(`CLAUDE.md`).

**What you will find.** One bulleted list, grouped by topic, each line
ending in a source citation. HTBS has no `check-spectree` task yet
(`audit.md` #3), so keeping every citation true is this file's own
editorial upkeep.

**Who it is for.** Any agent, at the start of any session in this
repository, before drafting a commit, a version bump or a ticket.

**What you need to do with it.** Read it in full. When a line and its
source disagree, the source wins; fix this file in the same change.

```mermaid
graph LR
    S["the specs<br/>DevSpecs, AdditionalSpecs, CLAUDE.md,<br/>AgentConduct, htbs-dev, ..."] -->|"one line per MUST/NEVER,<br/>with a citation"| D["digest.md<br/>YOU ARE HERE"]
    D -->|"loaded in full,<br/>every session"| A["agent"]

    classDef here fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class D here;
```

---

## What this package is

- The project is one self-contained deliverable: no plugins, adapters or loosely coupled extension points. — `DevSpecs.md` §Monolithic Canonical API
- Domain concepts are classes that own their validation and lifecycle; no free-standing function mutates shared state. — `DevSpecs.md` §Object-Oriented Design
- Every exported symbol appears in its module's `__all__` and is documented. — `DevSpecs.md` §Object-Oriented Design
- Python work goes through `pixi`, never bare `pip`, `python -m pip` or `venv`, in code, docs or CI. — `DevSpecs.md` §Python Environment and Package Management
- A space never writes into another project: HTAS, CaWaQS, its libraries and the invariant DATA are never committed, pushed or tagged from HTBS. — `AdditionalSpecs.md` §3
- Secrets never enter a `.cgs`. — `AdditionalSpecs.md` §3
- `.dev`, `.localSpec` and `.claude` hold HTBS content only; another project's tickets or specs never sit there. — `AdditionalSpecs.md` §3

## The command htbs and the twin

- `htbs` runs genkey and ssh through its `Runner`, never through a shell; only when interactive it also imports sshKeyGen (`create`, in its process) inside the function, and never reads adminSys-secrets nor imports adminSys; it never runs asys, and never runs cgitsync on the host; on X it runs `git clone` (https, the public twin) and, once served, `cgitsync bootstrap` only. — `AdditionalSpecs.md` §6
- ComplexGitSync is used on X only as a library, to check a received STATE: `integrity_mismatches()` empty and `gittree_root` equal to the answer's `merkle_root`. — `AdditionalSpecs.md` §6
- A bad answer I2 or a bad Merkle root exits 5 and writes nothing in the local space. — `AdditionalSpecs.md` §6
- `htbs` never opens `~/.cgs/.ukey/`, never reads a secret and never reads adminSys-secrets; the KYC and X's public lines come through genkey. — `AdditionalSpecs.md` §6
- The GATE is a bare ssh alias, never an address, and `htbs` sends it nothing but `tw-connect NAME`. — `AdditionalSpecs.md` §6
- `tw-connect` exits 0 served, 2 a problem on X, 3 registration needed, 4 transferred (no GATE for X), 5 the GATE refused, timed out or answered badly. — `AdditionalSpecs.md` §4.1
- The KYC comes before any GATE and asks no password: no ukey, or no adminSys-secrets key and no GATE given, and htbs asks no GATE and transfers the twin to `transfer/PREFIX-NAME`. — `AdditionalSpecs.md` §5
- The `pixi.toml` the GATE transmits holds one task and no other: `htas` for a USRX, `htas-dev` for a DEVX; htbs refuses any other with exit 5 and never overwrites a `pixi.toml` with other bytes. — `AdditionalSpecs.md` §6
- `git clone` of the public twin never asks a password on the terminal; a repository that asks one is private, and htbs answers `Private twin only, you must present a ukey.`, then `ukey create` with no ukey, `ukey passwd` with one. — `AdditionalSpecs.md` §5
- htbs never reveals an address or a uid: what other programs print goes through `whois.redact`, and no printed command carries the GATE address. — `AdditionalSpecs.md` §5
- `ssh-copy-id` runs only on a terminal, for the key of the `Host` of the GATE, after the key is made and once after a refusal; the login on the GATE is never the e-mail. — `AdditionalSpecs.md` §5, §6
- `htbs` asks questions only on a terminal and never the master password: genkey asks it. — `AdditionalSpecs.md` §6
- `__init__.py` exports `__version__` alone and imports no module; every subprocess goes through a `Runner` that tests replace. — `AdditionalSpecs.md` §4.2
- Every HTBS document is TOML, never JSON or YAML; a class that reads one carries `from_dict`, `to_dict` and its TOML reader, and what htbs writes is rendered by `LocalSpace`. — `AdditionalSpecs.md` §4.3
- `i` only grows: htbs reads it from the answer and never makes, sets or lowers it. — `AdditionalSpecs.md` §5
- A release tag is made by cgitsync only, for a release; the pipeline record's `state` is that tag, `""` until the first release. — `AdditionalSpecs.md` §5
- One local space per machine: with several `$HOME/.cgs/htbs-<TS>`, htbs refuses and names them. — `AdditionalSpecs.md` §5
- A STATE file in the local space is read-only (0400) and never rewritten; the same name with other bytes is refused. — `AdditionalSpecs.md` §5
- The local space holds no secret and no e-mail, and a served write is all or nothing. — `AdditionalSpecs.md` §5

## The two levels

- Every agentic topic has one shared pattern and at most one local fill-in; a fill-in opens with a `*Fills in:*` line and states only the project's choices, never the pattern again. — `SpecTree.md` §2
- A rule goes in this digest, and a mount or spec file in `AgenticManifest.md`, in the same change that adds it. — `SpecTree.md` §3–§5
- Never write in `.agent/.distant/`, `cawaqs/` (with its libraries) or the packages under `.pixi/` from this tree: all are read-only here. — `AgenticManifest.md` §Mounts, `AdditionalSpecs.md` §3
- An open ticket is cited by name, never by path, because finishing it renames it. — `TICKETLIFECYCLE.md` §2.2
- An agent never writes a ticket in another Operating Space; it writes it in `DevTickets/dependencies/<OSp>/`, and only the owner's `transfer ticket` moves it. — `TICKETLIFECYCLE.md` §1.2
- Every owner command `pixi run agentic --help` lists has its orders in `CLAUDE.md`, and the reverse; `pixi run agentic --check` fails otherwise. — `SpecTree.md` §5.6, §8
- `update agent` never edits, merges into or pushes a shared mount, never changes `src/`, and never bumps, commits or pushes unless the owner asks; a choice a changed pattern leaves to the project is asked before it is written. — `SpecTree.md` §7

## Attribution and commits

- An agent is never credited on a commit, merge or pull request: no co-authorship trailer, no "generated with" line, in any repository of the tree. — `AgentConduct.md` §3
- In the public front (`HydrologicalTwinBetaSeries`), an example that needs an agent's vendor or model writes `vendor-name` and `model-name`. — `htbs-dev.md` §Attribution
- In private repositories, specs, tickets and records keep the real vendor and model. — `htbs-dev.md` §Attribution
- A self-history record never reaches a public repository, and nothing in it is copied into one. — `AgentConduct.md` §3
- Never push to a remote without being asked; deliver the commit message and let the owner decide whether to commit. — `AgentConduct.md` §1
- A commit message starts with `HydrologicalTwinBetaSeries-<version>`, is one message reused in every repository the change touched, plain English, three lines at most. — `AgentConduct.md` §2, `htbs-dev.md` step 8
- A commit message holds no apostrophe, double quote, backtick or `$`. — `AgentConduct.md` §2

## Before a task is finished

- `pixi run lint` and `pixi run test` must both pass; lint shows no new error. — `htbs-dev.md` step 1
- There is no CI: the local gate, run before every commit and push, replaces it. — `htbs-dev.md` §Commands
- Every change updates, in the same change, each document the doc-impact map names for it. — `htbs-dev.md` step 7
- `src/` is the reference: a document never names a path, module, class, task or command that the repository lacks. — `htbs-dev.md` step 7
- `cgitsync status`, run from the tree's own root, must show `errors=0`. — `htbs-dev.md` step 3
- No commit message is delivered while `tree_integrity.py` refuses a touched repository; it is installed as a `pre-commit` hook in every repository of the tree, once per clone. — `AgentConduct.md` §4.5, `htbs-dev.md` §Bootstrapping
- CI never writes a version; a bump is a release decision made by the orchestrator or the owner. — `Versioning.md` (dev-sync)
- The version is SemVer, read from `pixi.toml`; its four copies (`pixi.toml`, `pyproject.toml`, `__version__`, the README title) change together, and `test_version.py` holds them equal. — `Versioning.md` (.dev) §Where the version lives
- Every change under `src/` bumps the version, `patch` at least, by the orchestrator under `implement`. — `Versioning.md` (.dev) §Who bumps what
- A bump is never tagged on its own: no agent runs or proposes `cgitsync release freeze` unless the owner asks for a release. — `Versioning.md` (.dev) §The release tag
- When a responsibility moves between components, `AdditionalSpecs.md` is updated in the same change. — `htbs-dev.md` step 6

## Implementing a ticket

- `implement <ticket>` is the explicit request to launch the orchestrator with the Agent tool, in the foreground, and needs no further permission. — `CLAUDE.md` §When the owner says implement
- A ticket's Decisions for the owner are asked with `AskUserQuestion` before the first edit; a recommendation is never the answer. — `AgentConduct.md` §4.1
- The worker never bumps the version, writes a self-history record or scores its own work; the orchestrator does, and re-quotes after every fix. — `AgentConduct.md` §4.1
- The orchestrator's quote carries a *Docs touched* line; a document the doc-impact map names and the diff leaves stale is a blocking defect. — `AGENT.md` (.localSpec) §The orchestrator's quote
- A planning ticket's filename prefix (`HT-BETA_`) and its `*Branch:*` line must agree. — `TICKETLIFECYCLE.md` §2.3
- A short ticket is stamped and moved to `archive/.closedUserTicket/` in the change that satisfies it, and never edited afterwards. — `TICKETLIFECYCLE.md` §6
- Archiving a planning ticket writes the history ticket in `archive/` and an immutable copy in `archive/.deepArchive/`, in one change. — `TICKETLIFECYCLE.md` §4.1
- Nobody in an `implement` run, lead, worker or orchestrator, writes outside this Operating Space; a diff that touches a path outside the tree is a blocking defect. — `AgentConduct.md` §4.4
- A ticket with lanes runs one worker per lane, each in its own isolated working copy, under one orchestrator; never two lanes on the same file, and never a merge of a lane the orchestrator has not passed. — `AgentConduct.md` §4.3
- A lane owns only root-repository files; the lead makes the `.agent/` and ticket edits after the merge. — `CLAUDE.md` §When the owner says implement
- A merged lane's working copy and branch are removed before the orchestrator quotes the merged whole. — `AgentConduct.md` §4.5
- Every plan `write DevPlanTicket` writes has a Lanes section; a single lane says which file two lanes would both edit. — `TICKETLIFECYCLE.md` §9.1
- A ticket on a roadmap carries its role in its name, and archiving it updates the roadmap in the same change; otherwise only ORX edits a roadmap. — `TICKETLIFECYCLE.md` §2.4, §8
- `plan` never invents people: the roles and who holds them are asked of the owner. — `TICKETLIFECYCLE.md` §9.2
- One concern per commit across agents: a `DELETE`/`MOVE`/`CHANGE` by one role is never bundled with another role's change. — `.agent/.distant/dev-sync/AGENT.md` §Handoff rules

## Documents

- Every Markdown document opens with an abstract carrying a mermaid graph; the one exception is the root `README.md`, the user's front page. — `DOCSTYLE.md` §1, `CLAUDE.md` §Document conventions
- The root `README.md` is user-facing only, at most 250 lines, with no method or command table. — `htbs-dev.md` step 7
- There is one authoritative file per purpose. — `DOCSTYLE.md` §7
- Documents and finishing reports are plain English. — `DOCSTYLE.md` §5
- Documents never carry dated "recent improvements" blocks that rot. — `DOCSTYLE.md` §6

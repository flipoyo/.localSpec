# Digest — every MUST/NEVER rule in the spec tree, one line each

*Created: 2026-09-25*

## Abstract — read this first

**What this document is.** The binding rules of this project's spec tree,
compressed to one line each, with a citation back to its source. No
rationale, no abstract, no example — that stays in the source, on purpose.
**`DevSpecs.md` comes first**, because it states what the package *is* —
one monolithic package, domain logic in classes, one CLI as the only way
in — and every other rule is a rule about changing that thing.

**Why it exists.** `main_1-7_SpecTree_DevPlanTicket.md` §1: a rule that is
correctly stated but two hops behind a pointer, read once, competes badly
against a freshly-repeated instruction sitting one token away from where
it needs to win. This file is what a session loads in full, every time,
so the rule is adjacent instead of buried — see `CLAUDE.md`'s own
pointer to this file for the instruction to do so.

**What you will find.** One bulleted list, grouped by topic, each line
ending in a source citation `` `File.md` §N ``. `scripts/spec_tree.py
--check-digest` verifies every citation still resolves inside the spec
tree, **and that every declared spec is cited by at least one line** — a
spec that states rules and is never cited is the gap this file once had
(it held no line from `DevSpecs.md` at all). A spec that genuinely states
no rule is named in `spec_tree.py`'s `DIGEST_EXEMPT`, with its reason. The
check cannot verify a line still says what its source currently says —
that is this file's own editorial upkeep, not a graph property.

**Who it is for.** Any agent, at the start of any session in this
repository, before drafting a commit, a push, a version bump, or a
ticket.

**What you need to do with it.** Read it in full — it is short by
design. When a line and its source disagree, the source wins; fix this
file to match, in the same change that noticed the drift.

```mermaid
graph LR
    S["the specs<br/>DevSpecs, AdditionalSpecs, CLAUDE.md,<br/>AgentConduct, DevTickets README, ..."] -->|"one line per MUST/NEVER,<br/>with a citation"| D["digest.md<br/>YOU ARE HERE"]
    D -->|"loaded in full,<br/>every session"| A["agent"]
    C["spec_tree.py --check-digest"] -->|"every citation resolves,<br/>every spec is cited"| D

    classDef here fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class D here;
```

---

## What this package is

- The project is one self-contained deliverable: no plugins, adapters, or loosely coupled extension points unless the project's purpose is to be a framework. — `DevSpecs.md` §Monolithic Canonical API
- Domain concepts are classes that own their own validation, serialisation and lifecycle; no free-standing function mutates shared state. — `DevSpecs.md` §Object-Oriented Design
- Every `.py` has one clear major class that gives the module its name, and at most two or three classes in all. — `AdditionalSpecs.md` §Module shape
- A source file that passes 2000 lines and holds more than one class becomes a directory of that name, split so each file keeps one major class; a file holding a single class is recorded at its size and never grows without the owner's raise. — `AdditionalSpecs.md` §Module shape
- `tree/memory/` and the ledger are class-based: no domain concept there lives in module-level functions. — `AdditionalSpecs.md` §Module shape
- `cli/` is the one exemption from the class rules: it is derived from client methods implemented elsewhere, and it collects arguments and prints. — `AdditionalSpecs.md` §Module shape
- Every entry point shares one implementation — no hidden forks — and CLI behaviour mirrors the Python API one-to-one. — `DevSpecs.md` §Monolithic Canonical API
- A capability exists in both layers or in neither: a `ComplexGitSyncClient` method carries the semantics, `cli/` only collects arguments and prints. — `AdditionalSpecs.md` §Responsibility boundaries
- A CLI follows one grammar: a subcommand is a plain word, a `--name` is only an option (it changes how, never which, action runs), and a `-x` is only the short form of a `--name`. — `DevSpecs.md` §CLI Grammar
- A hyphen never glues a command to its subcommand (`close-branch` is spelled `branch close`), and a command either has subcommands or acts itself, never both. — `DevSpecs.md` §CLI Grammar
- Every exported symbol appears in its module's `__all__` and is documented. — `DevSpecs.md` §Object-Oriented Design
- The module shape is measured by `check_oo_conformance.py` against a baseline that only shrinks; never add a module to one of its lists to make the check pass. — `AdditionalSpecs.md` §Module shape
- A released `.gts` integrity schema is immutable: any change to what a State's name hashes, or how, is a new `integrity_schema` with the old one still verifiable. — `MerkleCore.md` §1 The principle
- Every hash the project records or compares is `MerkleRoot`'s, the release root included: no other module computes one, the tree is never materialised, and a hash added later takes a new domain tag, so no existing digest moves. — `MerkleCore.md` §1 The principle
- The release root `H_RELEASE` is computed only by `MerkleRoot.release_root`, seeded by the project's `os_id`, over each repository's commit with its path from the project's root; nothing else enters it, it is never typed in a `.cgs` and appears only in a release tag body, never in every State. — `MerkleCore.md` §3 The release root
- A nested project that carries a verified `pinned_root` is one component of its parent's release root (its own `H_RELEASE` in place of a commit, under its own domain tag), never its repositories flattened. — `MerkleCore.md` §3 The release root
- A release tag keeps its name `<project>-M.m.p` and holds `release_schema` and `release_root` in the root repository's annotated body only; the other repositories' tags stay lightweight, and no `GitRunner` method is added for it. — `MerkleCore.md` §3 The release root
- `release load` refuses by name, before anything moves, a release whose commits do not hash to its root, and a pinned project is verified after its clone and refused by name on a mismatch; a pinned tag with no root installs `READY` with a named `unverified` warning, and one a `.gts` recorded a root for is never accepted without it. — `MerkleCore.md` §3 The release root
- `pinned_root` is derived from hashed commits and is never hashed itself: `GtsDocument.repo_leaf` does not read it, no State hash moves, and a `.gts` carrying it is schema 1.4, refused by name by an older build. — `MerkleCore.md` §3 The release root
- A lane never edits the interfaces `MerkleCore.md` §4 freezes; it stops and reports. — `MerkleCore.md` §4 Frozen interfaces
- A memory is never merged file by file: a tree-wide merge fast-forwards a memory that is only behind, else keeps the target's memory whole and records the source's as history, and two branches with no common commit are refused by name, never offered `--resolve`. — `AdditionalSpecs.md` §Responsibility boundaries
- Configuration and state are exchanged as structured data, never raw string manipulation; every document class carries `to_*`/`from_*` helpers. — `DevSpecs.md` §Interface Conventions
- Python work goes through `pixi` — never bare `pip`, `python -m pip`, or `venv`, in code, docs, or CI. — `DevSpecs.md` §Python Environment and Package Management
- That includes the route a user installs by: no `pipx`, no `pip install`, no other installer, because one consistent tool per project means Pixi end to end. — `DevSpecs.md` §Python Environment and Package Management

## The two levels

- Every agentic topic has one shared pattern and at most one local fill-in; a fill-in opens with a `*Fills in:*` line naming its pattern and states only the project's choices, names and exceptions — it never restates the pattern. — `SpecTree.md` §2
- A rule goes in the digest, and a mount or spec file in the manifest, in the same change that adds it; `pixi run check-spectree` fails on drift. — `SpecTree.md` §3–§5
- `update agent` fast-forwards only the shared mounts that moved, with `git -C .agent/.distant/<mount> pull --ff-only`, and re-derives the fill-ins, digest lines, orders and manifest from their diff alone; it never edits, merges into or pushes a shared mount, never changes `src/`, never bumps a version, and asks every choice the pattern leaves open before writing it. — `SpecTree.md` §7; `CLAUDE.md` §When the owner says `update agent`
- The user install (`install.cgs`, at the public repository's root) mounts no private repository; the developer install (`<project-name>4dev.cgs`, or the file its fill-in names, never one named for a level) adds every agentic mount and the project's memory. — `DevSpecs.md` §Two installs
- An open ticket is cited by name, never by path, because finishing it renames it. — `TICKETLIFECYCLE.md` §2.2
- `pixi run check-ceilings` fails on a dead `.agent/` path cited in `src/`, `scripts/` or (for `DevTickets/`) `tests/`, on an open ticket cited by path, and on a broken link inside an open ticket; a mount that is not checked out is skipped. — `AdditionalSpecs.md` §Spec tree

## Attribution and commits

- An agent is never credited on a commit, merge, or pull request — no co-authorship trailer, no "generated with" line, in any repository of the tree. — `AgentConduct.md` §3
- In the public front (the `project`-scope repositories, `ComplexGitSync` and `DocComplexGitSync`), an example that needs an agent's vendor or model uses the placeholders `vendor-name` and `model-name`; the agent is named publicly only in README's *LLM assistance* section. — `cgitsync-dev.md` §Whose data this is, and attribution
- In private repositories (`private/local`, `private/distant`) specs, tickets and records keep the real vendor and model: that is where the parameters get their values, and they are never replaced by placeholders. — `cgitsync-dev.md` §Whose data this is, and attribution
- A self-history/accounting record of an agent's work must never reach a public repository, and nothing in it may be copied into one. — `AgentConduct.md` §3
- Never push to a remote without being asked; deliver the commit message and let the owner decide whether to commit. — `AgentConduct.md` §1
- A commit message starts with `<project-name>-<version>` (this project writes `cgitsync-<version>`), is one message reused for every repository the change touched, plain English, three lines at most. — `AgentConduct.md` §2
- `cgitsync commit` refuses a message that breaks that rule — wrong prefix, more than three lines, a backtick, a `$(`, or an agent-credit trailer — in a tree that adopts DevSpec, naming the rule it broke. — `cgitsync-dev.md` §Before committing, step 8

- ComplexGitSync rewrites nothing: no command, `autofix` included, amends, rebases, squashes, filters or force-pushes, and none changes a commit message once made, even when handed a corrected one. — `AdditionalSpecs.md` §The hard prohibitions
- `autofix` eases merges and repairs only by adding a commit; for a bad commit message it names the commit and the rule, proposes ways to extract the message intact, and does nothing else. — `AdditionalSpecs.md` §The hard prohibitions
- A ticket that asks ComplexGitSync to rewrite history is wrong: do not build it, send it back to the owner. — `AdditionalSpecs.md` §The hard prohibitions
- A path the CLI prints for the user to paste (`export CGSHOME=`) is written with `/` on every platform, and `~` is `$HOME` to the shell and to the tool, decided only in `Settings.home_directory`. — `AdditionalSpecs.md` §Windows: bash only, and the paths it prints
- A checkout removes an untracked file only when the target ref holds the same content as Git would store it (same blob id; a CRLF copy under `core.autocrlf` counts), and puts it back if the checkout still fails; any other untracked file is Git's refusal, unchanged. — `AdditionalSpecs.md` §The hard prohibitions
- `branch close` keeps what a branch alone holds on `ancestors` and records the move before renaming; `ancestors` is never closed, deleted or forced, and `branch delete` deletes nothing until every repository is `safe` or `recorded`. — `AdditionalSpecs.md` §The hard prohibitions

## Before a task is finished

- CI never writes a version: a bump is a release decision made by a reader, through `pixi run bump-version`. — `.agent/.distant/dev-sync/Versioning.md`
- `pixi run lint` and `pixi run test` must both pass before any task is considered closed. — `cgitsync-dev.md` §Before committing, step 1
- Run `pixi run bump-build` for any change under `src/`. — `cgitsync-dev.md` §Before committing, step 2
- Every `bump-build` is followed by `pixi run bump-version`, at `patch` at least, in the same change — even for a follow-up fix to a version not yet committed; a change outside `src/` that changes what a script or command does is released at `patch` too; "patch" from the owner means this. — `.agent/.distant/dev-sync/Versioning.md`
- `cgitsync version diagnose|init|bump` work in a DEV or OPX tree only; `bump` runs each modified repository's own `bump-version` task (Pixi's bump only for plain SemVer nothing else copies), leaf first and the root last, refuses before any write when a modified one is not ready, checks the root moved by the level asked, never passes a non-SemVer version to Pixi, never versions another project's tool, and commits, pushes and tags nothing; CI never calls it. — `Versioning.md` (.dev) §`cgitsync version` — the same bump, across the tree
- `cgitsync status`, run from the tree's own root, must show `errors=0` before a task is finished. — `cgitsync-dev.md` §Before committing, step 3
- Never hand-edit a version field; run `pixi run bump-version` — the one command that syncs all of them. — `cgitsync-dev.md` §Before committing, step 4
- Document any new CLI command in `docs/Text/user_guide.tex` and its client method in the API docs — never in `README.md`. — `cgitsync-dev.md` §Before committing, step 7
- The root `README.md` is a short user front page: what the tool is for, install, how `--help` reaches every command, the use cases with their tutorials; never a command table, an option list or internals. — `cgitsync-dev.md` §Before committing, step 7

## Implementing a ticket

- Implementing a ticket takes a worker agent and an independent orchestrator agent; the owner saying `implement <ticket>` is the explicit request to launch the orchestrator with the Agent tool, in the foreground, and needs no further permission. — `CLAUDE.md` §When the owner says implement
- `implement "CORR: @agent-dev"` resolves, in the current Operating Space, every file whose first line is `CORR:` or `CORRection:` followed by `@agent-dev` (or `@dev-agent`): each as written, header and note removed so the file is valid again, a resolution touching `src/` following the `implement` orders, each listed in the report. — CLAUDE.md §When the owner says `implement "CORR: @agent-dev"`
- A ticket's Decisions for the owner are asked before the first edit; a recommendation is never taken as the answer. — `AgentConduct.md` §4.1
- The worker never runs `bump-version`, writes a self-history record, or scores its own work; the orchestrator does, and re-quotes after every fix. — `AgentConduct.md` §4.1
- A ticket that names lanes gets one worker per lane, all launched at once with `isolation: "worktree"`, each owning root-repository files only and never a file another lane edits, under one orchestrator that freezes the shared interfaces first, quotes each lane and then the merged whole, and makes the release call once; the lead never writes a lane's code, never merges a lane not passed, and removes each merged lane's working copy and branch before the merged whole is quoted. — `AgentConduct.md` §4.3; `CLAUDE.md` §When the owner says implement, step 7
- No working copy enters a commit: `.claude/worktrees/` is ignored, and before every commit message, for every change, `tree_integrity.py` runs in every repository touched and a refusal (an undeclared gitlink, an untracked nested repository, a worktree inside the tree) blocks the message; it is also installed as a `pre-commit` hook once per clone. — `AgentConduct.md` §4.5; `cgitsync-dev.md` §Before committing, step 8
- An agent writes only inside the Operating Space it was launched in; work for another becomes a short ticket in `DevTickets/dependencies/<that-space>/` and nothing else, the launch prompt of every worker and of the orchestrator repeats it, and a diff touching a path outside it is a blocking defect. — `AgentConduct.md` §4.4; `TICKETLIFECYCLE.md` §1.2; `CLAUDE.md` §When the owner says implement
- `transfer ticket` is the one write into another Operating Space: it copies each ticket unchanged to the target's `shortTickets/`, writes nothing else there, closes the original in `archive/.closedUserTicket/`, and is never part of an `implement` run. — `AgentConduct.md` §4.4; `CLAUDE.md` §When the owner says `transfer ticket`
- `write DevPlanTicket <object>` gives the object a file, reads the whole pile, asks what changes the plan's shape, writes a plan with a Lanes section always, archives the object in the same change, and writes nothing outside this tree; `plan <goal>` asks the roles and who holds them and never invents people. — `TICKETLIFECYCLE.md` §9.1, §9.2; `CLAUDE.md` §When the owner says `write DevPlanTicket <object>`
- `pixi run agentic --help` lists every owner command, from the *Owner commands* table of `AgenticManifest.md`; each listed command has its orders in `CLAUDE.md` and each ordered command is listed, and `pixi run check-spectree` fails when they differ. — `SpecTree.md` §5, §8; `AgenticManifest.md`
- A commit message holds no apostrophe, no double quote, no backtick and no `$`, because the owner commits it from a shell; an agent checks it before it delivers it. — `AgentConduct.md` §2
- A planning ticket archived on or after 2026-10-09 needs an orchestrator's self-history record naming it, unless it opens with the owner's `> **Dropped — ` banner: `pixi run check-tickets` fails without one, and `cgitsync commit` refuses to add it. — `AdditionalSpecs.md` §Responsibility boundaries
- A conformity score is out of 100 (33 spec respect, 33 gating, 34 quality), its total is the plain sum, and it is always shown with its maxima. — `AdditionalSpecs.md` §The conformity score
- A planning ticket's filename branch prefix and its own `*Branch:*` line must agree. — `TICKETLIFECYCLE.md` §2.3
- A short ticket is stamped and moved to `archive/.closedUserTicket/` in the same change that satisfies it, and never edited afterwards. — `TICKETLIFECYCLE.md` §6
- Archiving a planning ticket writes two copies in one change: the history ticket in `archive/`, whose only allowed edit is a corrected link, and an immutable deep-archived copy in `archive/.deepArchive/`, never edited at all. — `TICKETLIFECYCLE.md` §4.1
- A ticket a `DevTickets/Roadmap/` plan lists carries its role (`ORX`, `DEV1`, `DEV2`) in its filename, is read against that roadmap before it is implemented, and its archiving recolors the roadmap's graph (done, ready, waiting) and sets its status in the same change. — `TICKETLIFECYCLE.md` §2.4, §8
- One concern per commit across agents: a `DELETE`/`MOVE`/`CHANGE` by one role is never bundled with another role's change. — `.agent/.distant/dev-sync/AGENT.md` §Handoff rules

## Documents

- Every Markdown document opens with an abstract carrying a mermaid graph. — `DOCSTYLE.md` §1
- The one exception is the project's root `README.md`, the user's front page; every other document, every other `README.md` included, opens with its abstract and graph. — `CLAUDE.md` §Document conventions
- There is one authoritative file per purpose. — `DOCSTYLE.md` §7
- Documents and finishing reports are plain English. — `DOCSTYLE.md` §5
- A standalone LaTeX document under `docs/` keeps `\date{\today}` on its title page. — `AdditionalSpecs.md` §Document Formats
- Documents never carry dated "recent improvements" blocks that rot. — `DOCSTYLE.md` §6

## Architecture — single-implementation rules

- Every mount under `.agent/` that `.config/cgitsync-alpha.cgs` declares is named in `AgenticManifest.md`, and every spec file in it is listed there; `pixi run check-spectree` fails when they disagree. — `AgenticManifest.md`
- A memory the `.cgs` does not declare is created locally by ComplexGitSync and never pushed, even with a remote added by hand; only `memory adopt` opts in. — `AdditionalSpecs.md` §Architectural Overview
- `initialise` is the nested install and `bootstrap` the standalone one; each refuses the other's job by name before touching the disk. — `AdditionalSpecs.md` §The install frontier
- `initialise` takes a `.cgs` only: a `.gts` is refused by name, naming `bootstrap <.gts>` and `release load <State hash>`; a State named by its hash is loaded only when its content still hashes to that name, and a tag never falls back to a checkout. — `AdditionalSpecs.md` §The install frontier
- A standalone tree's `.memory` is filed on `ComplexGitSync_<project>`, the nested tree's on `<project>`; the use case decides once, at install, and afterwards the branch the memory is on is the only record, except on its fallback base, where the State's recorded target answers; only `.self-history`, which the memory nests, follows it; no other private repository is a twin. — `AdditionalSpecs.md` §The install frontier
- A new project or branch name holding `_` is refused by name where it is created, and a memory branch whose name exists here or on the remote is never created again; an existing name is never renamed. — `AdditionalSpecs.md` §The install frontier
- In a DEV tree, every private, writable repository left on a fallback branch is reported, with the command that creates the branch when there is one, and a nested `.cgs` it lacks for that reason no longer stops the install, which ends `READY`; a nested `.cgs` missing on the branch really targeted is still refused; such a repository, clean, level and with its branch known nowhere, is only a warning to `commit` and `push`, while one holding a change, and every other operation, is still refused. — `AdditionalSpecs.md` §The install frontier
- A tree holding any private repository is DEV and its memory is synced; one holding none is USER and its memory never leaves the disk; `WorkingGitTree.profile` is the only place that rule lives, and a DEV tree with no declared memory is offered one or warned, never refused. — `AdditionalSpecs.md` §The tree profile
- `.gts` prevails over `.cgs`: a hand-edited `.cgs` must never widen write access behind an attested snapshot. — `AdditionalSpecs.md` §Architectural Overview
- `.agent/` is a plain directory and never itself a mounted repository: `propagate_privacy` caps a nested repository's writability at its parent's, and no parent is both writable and distant. — `AgenticManifest.md` §Mounts
- A release is tagged `<project-name>-<suffix>`: `--force-tag`'s name, else the root `pixi.toml` version as written, else the next number; a tag any repository already holds is refused before anything moves. — `AdditionalSpecs.md` §Responsibility boundaries
- A release tag never carries a private repository: only the root's tag is annotated, and it holds the project-scope State. — `AdditionalSpecs.md` §Responsibility boundaries
- `checkout` refuses, by name and before anything moves, to leave a detached commit that no branch, remote-tracking branch or tag names; `branch create` then `checkout` of the new name keeps it. — `AdditionalSpecs.md` §Responsibility boundaries
- `branch close` and `branch delete` are refused in a USER tree, by `WorkingGitTree.require_dev`, before any repository is touched; it is an accident guard, not a lock, and has no override flag. — `AdditionalSpecs.md` §The tree profile
- A `.cgs` is a request and the `.gts` may refuse it: a nested request for a different repository at a used path, for a repository already held on the same branch, or for a `relative_path` already used is denied before cloning, printed and written to the run log, never to the `.gts`; the State has one schema (1) and never changes shape to fit a request. — `AdditionalSpecs.md` §A `.cgs` asks, the `.gts` may refuse (IntegrityMount)
- The client's writing methods (`WRITING_METHODS`, `verify` with `repair`) and `fetch` enter through `Op` (internal from G, external from GX4G); `isPoE(OP)` returns `OP*` (the operation, `*NAME`, `SHA256(G.MerkleRoot)`, never a branch, message or path), bounded by a four-bit PoE vector with `.PUBLIC = {1,1,1,1}` invariant; the origin never changes `OP*`; `Op` adds no command, calls no provider and writes nothing to the register. — `AdditionalSpecs.md` §OP, the boundary of G
- A `.cgs` named `yyyy-xxx.cgs` (`xxx` exactly three characters, `yyyy` its own `project.name`) must say `project = { name = "yyyy", default_branch = "xxx", fallback_branch = "CGS-ALPHA" }` or is refused by name before cloning; the clone chain is target, `project.fallback_branch`, then `main`. `Op` emits a level's command (`OPX`, `DEV`, `USR`, `PUB`; `.cgs` the only way in) and never runs it, and `Op.is_poe(beta=)` compares leaves by hash and exposes only the verdict. — `AdditionalSpecs.md` §Format ownership, §OP, the boundary of G
- A private/local repository a nested Parent's spec declares is on `<Parent>_<Project>[_<X>]`, composed only by `git_branch.private_local_branch(owner=)`. — `AdditionalSpecs.md` §A `.cgs` asks, the `.gts` may refuse
- While a root waits on its fallback, every derived branch comes from the level it waits for, never from the fallback; ComplexGitSync mounted by another project, in any tree, is on `<project>_<branch>` (its own `main` on `main`), decided only by `git_branch.behind_gate`. — `AdditionalSpecs.md` §Format ownership
- Only the root is on the project's bare branch: every other repository that is not private (a library, a nested Parent and what its `.cgs` declares, a same-project split, ComplexGitSync mounted by another project), in a DEV or a USER tree, is on `<tree project>_<D>`, never the bare branch two projects would share and never doubled, except that `main` is shared and never prefixed (D is the `default_branch` its entry types, else its parent's D, else the tree's branch; `<project>_main` exists nowhere); the key `branch` is refused on an entry, two different typed `default_branch` values for one repository are refused by name, and a local `<project>` branch holding commits `main` lacks is reported and never renamed; the fallback is never silent: reported at install and by `status` with the command that creates the branch from the bare branch's tip, nothing renamed, nothing pushed; what the tree only reads under a nested read-only Parent is the one exception, named at that Parent's scale (next lines). — `AdditionalSpecs.md` §A `.cgs` asks, the `.gts` may refuse (RootBareBranch)
- What this tree writes is named at the tree's scale; what it only reads under a nested read-only Parent (a scale Parent: not the root, a nested `.cgs` of another project, `effective_private` and not `effective_writable`, no tag pins it) is named by `ParentScale` at that Parent's scale, as its own install gives it (`cawaqs_4X`), through `resolve_propagated_ref` called once more and no second derivation, after the tag check and before every other rule; a tag wins outright. — `AdditionalSpecs.md` §Parent scale (ParentScaleBranch)
- A followed entry is never moved or written (`checkout`, `branch create`, `merge`, `push`, `commit` leave it alone; a plain `pull` fast-forwards it, `pull --private` never reaches it); a missing Parent line takes the existing fallback, reported with the Parent's own command and never a deviation or a `missing_branches` row; the `.gts` records it by commit and `scale_project` (schema 1.5, not hashed, no State hash moves, refused by name by an older build); the freeze is a hint (`tag = "<tag>"`) and never a command. — `AdditionalSpecs.md` §Parent scale (ParentScaleBranch)
- A variable's value is the first of: `cgitsync mount NAME=PATH` (`.cgitsync/local-variables.toml`), the environment `CGS<NAME>`, the `.cgs` default, and `"."` for `DATA` only; `LocalVariables.from_document` is the only reader of the environment and `tree/local_variables.py` the only module holding the feature's code, which takes no ceiling raise. — `AdditionalSpecs.md` §Local variables (LocalVariables)
- A variable value is relative to CGSHOME and never absolute; a `$NAME` or `${NAME}` stands only as the first segment of a non-root `relative_path`, never in the root entry, `data.service.path`, another key or a nested `.cgs`; a literal `..` out of the root is refused, and a place leaves CGSHOME only through a variable. — `AdditionalSpecs.md` §Local variables (LocalVariables)
- A `.cgs`, a `.gts` and a State keep the template `$NAME/...` as written and never an install's value, so a State hash is the same on every host; the `.gts` records the recipe's names and defaults in the optional top-level table `[local_variables]`, outside every hash, schema `1.5` unchanged, and writes none for a tree without variables. — `AdditionalSpecs.md` §Local variables (LocalVariables)
- `.cgitsync/local-variables.toml` (mode `0600`, one table `[values]`) is never in a `.gts`, a State, a memory record or a push; `mount NAME=PATH` writes it, prints each repository whose place moved and moves, clones and deletes nothing. — `AdditionalSpecs.md` §Local variables (LocalVariables)
- A derived branch a repository lacks begins at the tip of the bare branch it holds (local, else its remote's), with no upstream, and is reported; a branch the tree only landed on is a record and never a pin, which only the `.cgs` types, and a derived `default_branch` marks an entry the tool owns. — `AdditionalSpecs.md` §A `.cgs` asks, the `.gts` may refuse (CheckoutBareTip)
- `checkout` refuses, before anything moves, a name no repository holds that is close to one the tree has, naming it and the `branch create` line; `branch create` is how a new name is made, and any other new name is still created. — `AdditionalSpecs.md` §A `.cgs` asks, the `.gts` may refuse (CheckoutBareTip)
- A file in clear under a git-crypt path is refused by `commit`, `push` and `release freeze`, with no override, and `cgitsync` never unlocks a repository, never handles a key and never runs `git-crypt`; `merge --resolve` names a conflicting git-crypt file, locked or unlocked, opens no merge tool for it and says how to choose a side. — `AdditionalSpecs.md` §Responsibility boundaries
- An anonymous project's alias replaces its name wherever a shared repository is named or written (branches, States, the memory, the omniscience record), is chosen against the claim file of each alias branch, is outside the State's hash apart from the name, and a `project` table key `validate` does not know is refused. — `AdditionalSpecs.md` §Responsibility boundaries
- `initialise` never deletes, re-clones or moves the ComplexGitSync that is running it: a declared entry that holds it is adopted in place, its origin checked (a clone of another repository is refused by name before anything is deleted), its branch and commit recorded, and a branch other than the derived one reported, never moved. — `AdditionalSpecs.md` §The install frontier
- `nested_config = "auto"` reads only a `*.cgs` at the root of a repository and its meaning never changes; a repository it resolved to a plain leaf while `.config/*.cgs` exists, and a root `.cgs` it grafted, are named at install, and the leaf also in `status`. — `AdditionalSpecs.md` §The install frontier
- A change to the branch-naming rule (which branch each repository is derived onto, stated once in the user guide's "The branch-naming contract") is a breaking change: a MAJOR bump, announced in `CHANGELOG.md`. — `Versioning.md` (.dev) §The scheme, and the public interface
- A dead or dying project branch is found and handed over (`status`, `branch list`, `--json`, `branch_findings()`), never recorded: `cgitsync` writes no finding to the Omniscience register and calls no provider; gx4g records it. — `AdditionalSpecs.md` §Dead branches (BranchProtection M5)
- `autofix` reads a tip commit only when the log holds no failing command, judges only the repository's own `user.email`'s commits, and writes nothing. — `AdditionalSpecs.md` §Responsibility boundaries
- `tree/version_scheme.py` (`VersionScheme`) is the one class of a project's version: the only reader of it and the only interpreter of its shape and of how far one version moved from another; the release tag, the commit prefix and `cgitsync version` all use it. — `AdditionalSpecs.md` §Responsibility boundaries
- A registration's hash covers its committed fields only; `recorded_at`, `contributor`, addressing (`remote_locator`, URL aliases, credentials), publication rows and access status stay outside it, and a change to anything hashed in the register is a new `GLOBAL_SCHEMA`, never an edit. — `AdditionalSpecs.md` §The Omniscience register
- `omniscience mount`, `register` and `observe` are refused by name in a USER tree before anything is touched, and `mount` and `record` never write to the register. — `AdditionalSpecs.md` §The Omniscience register
- Everything that writes to the Omniscience register is an append pushed fast-forward only, retried from the new tip when another contributor won the race and never forced; a rewritten, forked or broken checkpoint chain is reported and never repaired, and a record or observation is never removed or edited. — `AdditionalSpecs.md` §Appending to the register (OmniscienceAppend)
- A file added to the register by hand is proposed, and enters `H_GLOBAL` only when it validates; an observation is evidence beside the register, never a leaf, and `DELETION_CONFIRMED` is only the owner's signed note, never inferred from a failed read. — `AdditionalSpecs.md` §Appending to the register (OmniscienceAppend)
- Everything that queries the Omniscience register only reads: it fetches into remote-tracking refs, clones a registered `.memory` into a temporary directory that it removes, and writes nothing to the register, a memory or the tree; `cgitsync` adds no check of who may ask, the provider does. — `AdditionalSpecs.md` §Asking the register (OmniscienceQuery)
- A commit log the pre-6.8.1 fold deleted whole, on an entry that build wrote, is `COMMIT_LOG_LOST` and the history `incomplete`, never `corrupt` and never repaired; a partial or later loss stays `COMMIT_LOG_MISMATCH`. — `AdditionalSpecs.md` §The hash-chained ledger
- A query answers `verified`, `invalid`, `unavailable`, `unauthorized` or `not_registered`; a proof of registration never says a repository is available, a failed or unauthorized read is never turned into "deleted", and a rewritten or contradicted register is reported and never repaired. — `AdditionalSpecs.md` §Asking the register (OmniscienceQuery)
- A record counts as registered only at a checkpoint that names it and whose stated root recomputes over exactly the records it names; a file no checkpoint accepts is proposed, never registered. — `AdditionalSpecs.md` §Asking the register (OmniscienceQuery)
- `parse_repo_id()` in `tree/cgs_format.py` is the only repo-identifier parser in the codebase. — `AdditionalSpecs.md` §Responsibility boundaries
- A call to a Git host's API (`gh`, `glab`, `tea`, read or write) is gx4g's privilege: `cgitsync` adds none, and the existing `repo create` and sign-in probe leave once gx4g offers them; Git itself stays `cgitsync`'s. — `AdditionalSpecs.md` §Responsibility boundaries
- A tree-wide `tag` or `release freeze` that fails part-way raises `TreePartialFailure`, naming the repositories that completed, the one that failed and those never tried (keyed by `repo_id`), writes no State and no ledger entry, and never forces or rolls back; a tag is judged by what it points at, and a release is complete when its root's annotated tag exists. — `AdditionalSpecs.md` §How a tree-wide write fails
- A `push` tries every planned repository and counts as pushed only those whose remote moved; one skipped or failed ends the run `PushNotComplete`, naming each, with no State and no ledger entry, never forced. — `AdditionalSpecs.md` §The pair gate's bypass, a merge strategy, a true push and branch drift (PairGateOwnerBypass)
- `commit --human [REASON]` (HumanOverride, replacing `--owner-override`, no alias) skips only the pair gate, keeps its reason (default `human override of the agentic`) in the run log and the ledger and never in the commit message; an agent never passes `--human`, and the gate's refusal never suggests it. — `AdditionalSpecs.md` §The pair gate's bypass, a merge strategy, a true push and branch drift (PairGateOwnerBypass)
- A repository checked out on a branch other than the one its snapshot records is `BRANCH_DRIFT`, and `commit`, `push`, `merge`, `tag` and `release freeze` refuse the tree through `BranchDrift.guard` before anything moves; `cgitsync branch adopt` shows the plan and `--apply` takes the live branches into the `.gts`, running no `checkout`, `merge` or `push`. — `AdditionalSpecs.md` §The pair gate's bypass, a merge strategy, a true push and branch drift (PairGateOwnerBypass)
- Omniscience is gx4g's, all of it (writes and reads); the other registers (ledger, memory, self-history) stay in the project and `cgitsync` runs with no gx4g. `cgitsync` produces records and findings, adds no write path and no read, and keeps its existing `omniscience` commands other than `record` only until ProviderMigration. — `AdditionalSpecs.md` §Responsibility boundaries
- Every CLI command has a client method, and a client method may have no command (the mirror runs one way); no CLI command or public client method is added without a row in Minimalism's map naming the ring interface it lands on; every hash is `MerkleRoot`'s (`merkle/merkle_root.py`; the only code that imports `hashlib` bar two local uses), the Merkle tree is never materialised, an audit path counts as a node and is never shown, and a hash is held to LEFT = RIGHT bit for bit. — `AdditionalSpecs.md` §Responsibility boundaries
- `GitTree.project_name` is the only source of a project's name, set once and changed only by `_rename_project`; `OperatingSpace` alone asks for `os_id` and `H_GITTREE` from the tree (`MerkleRoot` computes them), every document must agree with it, and it runs every git operation on a READY tree. — `AdditionalSpecs.md` §Responsibility boundaries
- `git_repo/git_branch.py` is the only implementation of the `.cgs` branch fallback chain and the privacy rule. — `AdditionalSpecs.md` §Responsibility boundaries
- `add` (without paths), `commit` and `release freeze` refuse, before anything is staged, a repository nested in another that no `.gitmodules` declares (an undeclared gitlink, or an untracked repository or worktree `git add --all` would record as one), with no exception for a repository the `.cgs` declares and no skip by `--human`; `status` only warns, `push` does not check, and `StrayRepositoryGuard` is its one implementation. — `AdditionalSpecs.md` §Stray repository guard, the frozen interface
- `git_repo/git_runner.py` is the sole module allowed `import subprocess`. — `AdditionalSpecs.md` §Responsibility boundaries
- `universal_clock.py` is the sole reader of the real wall clock, PID, or entropy source; every other module takes an injected `ClockProtocol`. — `AdditionalSpecs.md` §Responsibility boundaries

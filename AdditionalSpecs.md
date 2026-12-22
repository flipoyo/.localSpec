# AdditionalSpecs — ComplexGitSync-Specific Constraints

*Created: 2026-05-13*

## Abstract — read this first

**The one-line version.** Everything that is true of ComplexGitSync in
particular, on top of the general `DevSpecs.md`: its architecture and
rings, its formats, its memory and ledger, its prohibitions, its
and the way it is built and tested, which lives next door in `.dev`.

**What this document is.** This file documents project-specific constraints and refinements that apply
**on top of** the general [DevSpecs](../../.distant/dev-sync/DevSpecs.md). Every rule in `DevSpecs.md`
applies here; this file only adds or tightens rules for `ComplexGitSync`.

**Planning lives next door.** `.agent/.local/.dev/DevTickets/` holds every planning
ticket for this project — the owner's short tickets, the ranked open plans,
and the archive — and [its README](../.dev/DevTickets/README.md) explains the loop
they move through. It is in this private repository, not in the public
`ComplexGitSync` one, so that installing the tool never ships the workshop:
the same PROJECT/private separation the tool itself implements. This file
stays the authoritative *specification*; a ticket only plans a change to it.

**Why it exists.** `DevSpecs.md` is shared by every project that adopts
it, so it cannot say anything specific to this one. A rule this project
adds or tightens has to live somewhere a reader of this project will
find it, and this is that place.

**What you will find.** The architectural overview and module
responsibilities, the install frontier and the tree profile, the ring
model and import rules, format ownership, module shape, document
formats, the lifecycle contract, the memory, ledger and self-history
designs. Testing, branches and ticket topics, and versioning are process,
not product, and moved to `.dev` (see the last section). The
binding MUST/NEVER lines are also in `digest.md`, one line each.

**Who it is for.** Anyone changing this project's code, specs or
tickets, human or agent. A user of `cgitsync` never needs it.

**What you need to do with it.** Read the section that governs what you
are changing before you change it, and update that section in the same
change when the change moves a responsibility or a rule.

```mermaid
graph TD
    DS["DevSpecs.md<br/>(shared, every project)"] --> AS["AdditionalSpecs.md<br/>YOU ARE HERE"]
    AS -->|"MUST/NEVER, one line each"| DG["digest.md"]
    AS -->|"plans a change to it"| TK["DevTickets/"]
    CL["CLAUDE.md"] -->|"points here for the full why"| AS

    classDef here fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class AS here;
```

---

## Architectural Overview

The design is split into three explicit tiers.  Every class belongs to exactly
one tier; dependencies only flow **downward** (API → Actions → Core).

```
┌─────────────────────────────────────────────────────┐
│  Tier 3 — Client / API                              │
│  ComplexGitSyncClient  ·  Orchestre  ·  CLI         │
│  Exposes class methods gated by TreeLifecycleState  │
└────────────────────────┬────────────────────────────┘
                         │ calls (state-gated)
┌────────────────────────▼────────────────────────────┐
│  Tier 2 — Actions                                   │
│  initialise · load · pull · clone                   │
│  checkout · add · commit · push · tag · freeze      │
│  Each action is only accessible from VALID states   │
└────────────────────────┬────────────────────────────┘
                         │ reads / mutates
┌────────────────────────▼────────────────────────────┐
│  Tier 1 — Core Data (information processing)        │
│  GitTree · GitRepo · WorkingGitTree · WorkingRepo   │
│  RepoAddress                                        │
│  Centred on reference and working tree structures   │
└─────────────────────────────────────────────────────┘
```

### Architectural positioning (T37)

ComplexGitSync is not a replacement for Git, monorepos, or submodule metadata.
It is a deterministic synchronization layer that coordinates multiple Git
repositories as one workspace contract.

The model explicitly combines:

- **Git DAG**: each repository keeps its own commit graph and remote semantics.
- **GitTree DAG**: the workspace-level parent/leaf dependency graph used for
  propagation and execution ordering.

Operational consequences:

- workspace state propagation uses ordered graph traversal (parent-first for
  branch targeting and restore preparation; leaf-first for mutation actions),
- `.gts` is the canonical deterministic workspace checkpoint (schema + hash),
- `.lgr` is the local identity and replay layer (stable snapshot ids + ledger),
- cross-declared nested references may form a local declaration tangle, but
  runtime expansion is normalized to a DAG by `fix_circularities`.

### Tier 1 — Core Data

The reference model is centred on **`GitTree`**, which owns canonical
**`GitRepo`** identities. **`WorkingGitTree`** extends it with the parent-leaf
runtime graph of mutable **`WorkingRepo`** nodes.

```
GitTree
  ├── project identity  (GitRepo)
  └── dependency identities (GitRepo, ...)

WorkingGitTree
  └── root       (WorkingRepo, NodeType = ROOT)
        ├── dep  (WorkingRepo, NodeType = PARENT)
        │     └── sub  (WorkingRepo, NodeType = LEAF)
        └── lib  (WorkingRepo, NodeType = LEAF)
```

Key classes and their role in information processing:

| Class | Role |
|---|---|
| `GitRepo` | Canonical reference identity of one repository (provider, namespace, project name, protocol, SHA) |
| `GitTree` | Reference-tree structure containing `GitRepo` objects and format-adapter metadata |
| `WorkingGitTree` | Authoritative runtime graph; maps repo IDs to mutable `WorkingRepo` records |
| `WorkingRepo` | One mutable runtime node — canonical identity plus tree and synchronization state |
| `RepoAddress` | Derives the remote URL from a `GitRepo`; no side-effects |
| `RepoNode` | Immutable snapshot of a node's tree position for read-only traversal |
| `ProjectTreeState` | Frozen snapshot of overall tree readiness (returned by the Client to callers) |

`GitRepo` construction is side-effect free. Remote branch and tag availability
is resolved explicitly by `GitRunner` during runtime clone/resolution steps;
`.cgs` parsing and validation never query a remote.

Supporting enumerations:

| Enum | Values |
|---|---|
| `NodeType` | ROOT / PARENT / LEAF |
| `TreeLifecycleState` | user-facing: LOADED → PENDING → READY; implementation retains internal readiness states |
| `RepoLifecycleState` | DECLARED → PENDING → READY / FALLBACK_READY; side: MISSING, ERROR |
| `SyncState` | ALIGNED / FALLBACK_APPLIED / DIRTY / AHEAD / BEHIND / DIVERGED / ERROR / PENDING |
| `DiscoveryState` | PENDING / RESOLVED / DISABLED / MISSING |
| `RefKind` | AUTO / BRANCH / TAG / DETACHED / UNKNOWN |
| `GitProvider` | github / gitlab / codeberg / custom |
| `AccessProtocol` | ssh / https |

### Tier 2 — Actions

Actions are operations that read or mutate the Core tier.  Each action is
implemented as a method on `ComplexGitSyncClient` or a free function called by
the client.  **Every action is gated by the current `TreeLifecycleState`**:

| Action | Minimum required state | Produces state |
|---|---|---|
| `initialise(.cgs)` | none | `.gts READY` (clone) |
| `bootstrap(.gts)` | none | `.gts READY` (restore, standalone) |
| `load_release(<version, tag or State hash>)` | READY | the release's or State's commits, detached |
| `load(.cgs)` | none | `.gts DECLARED` |
| `load(.gts)` | none | `.gts READY` (direct) |
| `expand(.cgs)` | none | `.gts PENDING`; runs nested discovery + `fix_circularities` (SCC + hash-compatibility) |
| `fix_circularities()` | any (after load/expand) | two-phase cycle-breaking engine; removes back-edge duplicates; state unchanged |
| `pull(.cgs)` | none | `.gts READY` |
| `pull(.gts)` | none | `.gts READY` |
| `checkout(.gts)` | `READY` | `READY` |
| `add` | `READY` | `READY` |
| `git(tree, "commit", msg)` | `READY` | `READY` |
| `git(tree, "push")` | `READY` | `READY` + updated hash |
| `git(tree, "tag", name)` | `READY` | `READY` + updated tag |
| `freeze` | `READY` | next `.gts` id |

Actions that **must reject** a non-READY tree:
`add`, `git("commit")`, `git("push")`, `git("tag")`, `freeze`.

CLI dry-run mode (T36): `add`, `commit`, `push`, `tag`, and `freeze` accept
`--dry-run` to print a non-mutating execution plan (`plan_actions`,
`plan_order`) without dispatching write operations.

Workspace preflight invariants:
- `commit`, `push`, `tag`, and `freeze` all run a workspace preflight engine before mutation.
- The engine checks dirty worktrees, detached HEADs, missing remotes, branch divergence,
  unresolved merges, and stale recorded `commit_sha` values.
- Diagnostics are severity-based: warnings are emitted for actionable-but-allowed states
  (for example ahead branches, dirty trees on `commit`/`freeze`, or stale snapshot SHAs),
  while blocking errors stop the operation.
- `tag` must still reject dirty worktrees and pre-existing tags.
- Tag creation is always non-forcing (`git tag <name>`); replacing an existing tag is not allowed.

### Branch Topology Propagation Rules (T35)

`validate_branch_topology(registry, git_runner) → BranchTopologyReport` is the
authoritative inspection function for workspace branch coherence.  It formalises
the propagation rules used by `checkout_tree`, `commit_tree`, `push_tree`,
`tag_tree`, and `freeze_release_tree`.

**Propagation rules (deterministic and inspectable):**

1. **Reference branch**: The root repository's current branch is the canonical
   reference.  All other repositories must match it.

2. **Leaf-to-root inheritance direction**: Branch targeting flows root-first
   (parent to children) via `propagate_global_branch` and
   `create_global_branch`.  `validate_branch_topology` verifies that the
   on-disk state is coherent with this rule without issuing any git writes.

3. **Allowed divergence**: Repositories whose `resolved_ref_kind` is `TAG` are
   flagged as `tag_divergence` but do **not** make the topology incoherent —
   they represent frozen (released) state.

4. **Incoherent (blocking) states**:
   - `misaligned_branch`: repo is on a different branch than root.
   - `detached_head`: repo is in detached HEAD state without a tag reference.

**`BranchTopologyReport` fields:**

| Field | Type | Description |
|---|---|---|
| `reference_branch` | `str \| None` | Root's active branch (reference for all repos) |
| `is_coherent` | `bool` | `True` when no blocking conflicts are present |
| `conflicts` | `list[BranchTopologyConflict]` | One entry per problematic repo |
| `repo_branches` | `dict[str, str \| None]` | `{repo_name: current_branch}` |

**`BranchTopologyConflict.conflict_kind` values:**

| Kind | Blocking | Description |
|---|---|---|
| `misaligned_branch` | ✓ | Repo is on a different branch than root |
| `detached_head` | ✓ | Repo is in detached HEAD without a tag |
| `tag_divergence` | — | Repo is on a tag (allowed divergence) |
| `missing_root` | ✓ | Registry has no root entry |

**Python API:**

```python
from ComplexGitSync import ComplexGitSyncClient

client = ComplexGitSyncClient()
client.load_gts("project.gts")
report = client.validate_branch_topology()
print(report.format())           # human-readable summary
assert report.is_coherent        # True if all repos are aligned
```

**CLI:**

```bash
cgitsync validate-topology --gts project.gts
# exits 0 if coherent, 1 if not
```

Actions that **must produce READY** or fail explicitly:
`initialise(.cgs)`, `bootstrap(.cgs)`, `bootstrap(.gts)`, `pull(.cgs)`, `pull(.gts)`, `checkout(.gts)`.

When `.cgs` entries declare `branch` or `tag`, format validation checks only
their static document representation. Runtime resolution selects the declared
target (`tag` takes precedence when both are present) and verifies its remote
availability through `GitRunner`.

### Tier 3 — Client / API

`ComplexGitSyncClient` is the single public facade.  It:

- Holds references to `Orchestre`, `GitRunner`, `RuntimeStateStore`, and the
  live `WorkingGitTree`.
- Computes the current `TreeLifecycleState` on demand and gates every action
  against it.
- Emits structured log events for every state transition, action start/end,
  fallback decision, and `.gts` write/load.
- Exposes both rich tree rendering (`format_project_tree`) and minimalist
  repo-outline rendering (`format_repo_tree`).
- Exposes terminal observability views: `view_tree` (topology + branch/local/sync)
  and `view_operation` (tabular runtime state).

`Orchestre` is the coordination layer between the Client and the tree models.
The CLI (`cli.py`) collects arguments or interactive prompt values and delegates
them to the non-interactive `ComplexGitSyncClient.configure()` Python API.
That facade delegates format semantics to `tree/cgs_format.py`; runtime commands
remain separate Client operations.

### Tier and Ring are two different groupings of the same modules

The sections below (moved here from `audit.md`, which used to
carry them alongside its actual audit findings) describe the same module
set through a second, orthogonal lens: **Ring**, an *import-direction/
I/O-boundary* grouping, mechanically checked by
`scripts/check_module_ceilings.py`, as opposed to Tier's *lifecycle-role*
grouping above. The two do not collapse 1:1 — see
`docs/DevGuide/architecture.md` §1 for the full Tier↔Ring reconciliation
table; that document remains the place to look when the mapping between a
Tier and a Ring needs spelling out precisely.

## The install frontier

*Added 2026-09-30 (InstallFrontier).* `initialise` is the **nested install**
and `bootstrap` the **standalone install**, and that line is enforced, not
advised. Which one applies is a fact about where the running ComplexGitSync
sits relative to the workspace, not a choice between two ways of doing the
same thing.

| | `initialise` — nested | `bootstrap` — standalone |
|---|---|---|
| Running ComplexGitSync | Inside the workspace; `settings.resolve_use_case(CGSHOME)` is `NESTED` | Outside it; `STANDALONE` |
| Install name | None — the workspace is already there | Optional; the `[project] name` the `.cgs`/`.gts` declares unless one is given (`PathResolver.resolve_source_project_name`) |
| CGSHOME | `$CGSPATH/<project name>` | `$HOME/.cgs/<name>-<timestamp>`; `DIR/<name>` with `--cgs-path DIR` (BootstrapLanding, 2026-10-07) |
| Root repository | Already checked out; never cloned, never deleted | Cloned with everything else |
| Input | A `.cgs` (branch tips) only: branch-based | A `.cgs`, or a `.gts` (recorded commits): tag-based |
| Refuses, before touching the disk, when | CGSHOME is not a Git checkout (a detached `HEAD` is fine), or the installation is not inside it — naming `bootstrap` | The target is not empty — naming `initialise` when it is a checkout |

Consequences: the two commands never fall back into each other
(`InstallFrontierError`); `settings.UseCase` is *obeyed* by these two commands and
observed by every other; a standalone install can administer a workspace that
holds a nested ComplexGitSync, which is one repository of the tree to it, and
neither writes into the other. The suite injects the nested case at the one
place the installer asks (`Installer._use_case_of`) — never a flag a user can
pass.

**A State is restored tag-based, never by `initialise`.** *EnvConnect D1,
owner 2026-10-26: removed at 7.0.0, not deprecated.* `initialise <.gts>` is
refused by name before anything is read (`Installer.refuse_snapshot_source`),
naming `bootstrap <.gts>` (a new workspace) and `release load <State hash>`
(in place). `release load` takes a release's version or tag, or, when no
release has that name, a State's full hash (EnvConnect D2): the State is found
in `.cgitsync/state/`, then in any chapter the memory reaches
(`MemoryChapters.find_state`, EnvConnect D4), and is loaded only when its
content still hashes to that name; a State nobody holds, or a file whose
content names another State, is refused by name before anything moves. A tag
never falls back to a checkout. Both restore through the existing paths
(`_load_in_place`, `bootstrap`), so there is no second restore code.

**One clone path.** `Installer._clone_pending` serves all three entry points
(`initialise_cgs`, `clone_cgs`, the `.gts` bootstrap); they
differ only in how CGSHOME is derived and whether the root is cloned. From a
`.gts` each repository is cloned on the branch the snapshot resolved and put
back on the recorded commit (`git checkout -B`), and the entry is restored to
what the snapshot said so the rebuilt tree carries the same State name. A
commit no remote holds any more is refused, listing every repository, before
anything is cloned (`GitRunner.remote_holds_commit`); the tip of a branch is
never substituted, because that would be a different State.

**One branch rule, before the first clone.** A `private, writable` repository
targets `git_branch.private_local_branch(<tree's project>, <tree's branch>)`
when the tree loads (`GitTreeBranches.declare_targets`, after privacy
propagates) and when it is first cloned (`client._select_private_local_ref`:
computed branch, then the entry's `fallback_branch`, then the remote's own
active branch — that branch is created lazily by a private commit, so on a
first install it is usually absent). A typed `default_branch` on such an entry
that is neither the computed name nor the project's own default is a
`ConfigValidationError`.

**Whose memory: the Project or its twin.** *Added 2026-10-26 (EnvConnect).*
The install frontier also decides who a tree's `.memory` belongs to, so a
Project and the standalone twin ComplexGitSync keeps of it never share a
memory branch:

| | `initialise` — nested | `bootstrap` — standalone |
|---|---|---|
| `.memory` belongs to | the Project | ComplexGitSync: the Project's **twin** |
| Its branch | `private_local_branch(<project>, <branch>)`: `<Project>`, `<Project>_<branch>` | `ComplexGitSync_<Project>` |

Only `.memory` is concerned (EnvConnect D8, owner 2026-10-26), with what it
nests: `.self-history`, which sits inside it, follows the memory's twin branch
(owner, 2026-10-26, on the orchestrator's B2), so a later install mounts the
self-history the set-up wrote (`GitTreeBranches.in_memory`). The
configuration repositories (`.claude`, `.localSpec`, `.dev`) describe how to
work, which is the same for both, and keep `<Project>`. The tool's own
project is no exception: a standalone ComplexGitSync's memory is
`ComplexGitSync_ComplexGitSync`. A project branch `X` gives
`ComplexGitSync_<Project>_X`.

**Install decides, Git remembers** (owner, 2026-10-26). `settings.UseCase` is
re-derived on every run, and a standalone gx4g tree mounts ComplexGitSync's
source, so running that inner copy would make the same tree NESTED. The use
case therefore decides only once, when an install first installs the memory
(`Installer._mark_twin`, from `clone_cgs` and the `.gts` bootstrap); afterwards
the branch the memory is on is the record
(`GitTreeBranches.settle_memory_twin`, at every `.cgs` and `.gts` load), and
`WorkingGitTree.memory_twin` holds it for the run. Nothing else is stored. The
one exception is a memory left on its fallback base (`main`, because the twin's
branch did not exist yet): that branch says nothing about whose memory it is, so
the target the State recorded answers instead (MemoryMount, 2026-11-04), and
`memory branch` creates the twin's branch the State expects. A private
repository waiting that way — on its fallback base, clean, level with its
upstream, its own branch known neither here nor on origin — does not stop a
`commit` or a `push`: the preflight warns (`Preflight._waits_for_branch`),
since neither would write anything to the base. One holding a change is still
refused, and so is every other operation (`merge`, `pull --private`, `tag`,
`release freeze`). `.omniscience` is the usual case before its first `omniscience
register`, which appends to the derived branch by name and then checks it out,
so the register never writes onto `main` either. A
`.gts` recorded in a nested tree loses its memory pin in a standalone
bootstrap: the memory is cloned on the twin's branch, not on the Project's
commit. `git_branch.private_local_branch(..., twin=True)` stays the one place
the name is composed, and `is_twin_branch` reads it back.

**`_` prevails over `-`.** *Added 2026-10-26 (EnvConnect).* `_` is the
only structural separator in a branch name, and `-` belongs inside names.
A project or branch name may contain `-` (`memory-dev`, `CaWaQS-Viz`) and
never `_`, so `ComplexGitSync_P_X` reads one way only: twin of `P`, branch
`X`. The one reading left ambiguous, `ComplexGitSync_<name>`, is prevented
at creation: a memory branch whose name already exists is never created
again (`memory branch` refuses a name that exists here or on the remote), and
a project or branch name containing `_` is refused by name where it is
created (`configure`, `branch create`; `git_branch.structural_name_problem`).
Existing names are never renamed, and `OperatingSpace.problem_of` (the
`os_id` rule) is unchanged, so no existing name stops working. A
collision-proof scheme is deferred to industrialisation.

**A DEV install whose private branch does not exist yet** (EnvConnect C7). In
a DEV tree, a private, writable repository that fell back because its branch
for this project is missing, and whose nested `.cgs` is missing *for that
reason* (`discovery_state` `MISSING` on the fallback branch), is reported, not
raised: `_assert_nested_discovery_complete` records it in
`ComplexGitSyncClient.missing_branches` (logged as `branch_missing`, with its `scope`) and the install ends `READY`.
Every other writable private repository the DEV install left on a fallback
branch is reported the same way, nested config or not, since committing to it
there would write to the fallback branch.
The CLI names it, warns that it must not be committed to on the fallback
branch, and prints the command that creates it: the tree-wide
`branch create <X> && checkout <X>` for every repository but the memory,
and, in a terminal, offers to run the memory's own,
`memory branch --project-branch <branch>`, which
also writes `config-memory.cgs` and adopts `.self-history` on the new branch,
checking every precondition of that set-up first so a refusal creates nothing.
A nested `.cgs` missing on the branch a repository really targets is still
refused.

**A State is a `.gts`.** Nothing writes a `.cgs` into `state/` or
`.cgitsync/.cgs/`. `memory reboot` still exports one into the mount's `.cgs/`,
on purpose; leftovers already pushed stay, and `verify` ignores them.

## A `.cgs` asks, the `.gts` may refuse (IntegrityMount)

cgitsync's one mission is the GitTree's integrity, and the GitTree (the `.gts`) is the one reference.
A `.cgs`, and each nested `.cgs`, is a **request** for mounts; the `.gts` is the operable result, and it
may refuse a request (owner, 2026-10-28). It never changes shape to make a request fit: one State schema
(1), one leaf per clone, keyed by `relative_path`.

**Integrity is one repository on one branch, once, under one key.** A nested request is denied, before
anything is cloned for it, when it would make the tree hold:

1. a **different repository at a path the tree already uses** (`MountGuard.clash`, ring 1, applied by discovery);
2. a repository the tree already holds **on the same branch**, at another path (`MountDenial.deny`, ring 2);
3. two leaves on **one `relative_path`**, the schema-1 key, even on distinct branches (`MountDenial.deny`).

Denials 2 and 3 compare the branch `GitTreeBranches.target` gives, so they run in `tree/mount_denial.py` (ring 2),
which the client calls right after discovery (`DiscoveryCommands.discover_nested_configs`), once privacy has
propagated. The request **farther from the trunk** loses; at one distance, the one discovered later (discovery
handles the shallowest pending entries first). A mount already in the tree is never displaced: when a holder is
cloned late (missing on an earlier pass), its request meets a deeper mount kept before, and it is the later
request that is denied. A denied request never enters the registry: nothing is cloned and
nothing is written on disk for it. The client prints `denied: <repo_id>: <why>` and writes a
`mount_denied` event to the run log; the `.gts` never mentions it, so `status` does not list it.

**A nested Parent's private repository has a branch of its own.** The same repository on two distinct
branches is two states, so the Project's private repository and a nested Parent's must not meet on one
branch. A private/local repository declared by a nested Parent's spec (ComplexGitSync under gx4g) is on
**`<Parent>_<Project>`** (`<Parent>_<Project>_<X>` on project branch `X`): `MountGuard.owner` names the
Parent, read from the tree and never from the entry's own `source_cgs_path` (promotion overwrites it): an entry the
root's spec declared has none; otherwise its parent declared it when that parent holds a nested spec in its own
directory or shares its spec, and the Parent is that parent if it is a project repository, or the parent's own Parent
if it is private (a nested memory's `.self-history` follows its memory; this tree's stays on `ComplexGitSync`), and `git_branch.private_local_branch(..., owner=)` composes the name,
the twin's memory being the same rule with ComplexGitSync as owner. `GitTreeBranches.target` (which `checkout`, `merge`, `merge --into`,
`merge --resolve` and `pull --private` all ask) and the dead-branch findings read it there. A tree opened before this rule keeps its
private repositories on the old branch until the new one is created: the existing fallback applies, nothing
is renamed for it.

**Only the root is on the project's bare branch (RootBareBranch, owner 2026-11-23, which generalises ParentBranch).** A
repository that is not private and is not the root is shared with every project that mounts it, so it never takes a
project's bare branch, which two projects on `dev` would share. **`main` is the exception, and the only one (SharedMainBranch,
owner 2026-12-02, which reverses Q1 of RootBareBranch and Q3 of ProjectBranch4Parent):** the line every project that uses the
repository shares is never prefixed, so on the project's `main` the repository is on its own `main`, and `<project>_main`
exists nowhere. Its branch is computed from one name D: the `default_branch` the entry types (E), else the D its parent
repository passes down, else the tree's branch. It is `main` when D is `main` and `private_local_branch(<tree project>, D)`,
`<project>_D`, otherwise. What is passed down is a name, never a computed branch, so `<project>_` is applied once. The key `branch`
is no longer an entry's key: `default_branch` is the one, and a `.cgs` that writes `branch` is refused by name. A repository declared
with two different typed `default_branch` values by two `.cgs` is refused by name (`BranchClash`). The old line, a local branch
named `<project>` holding commits that the repository's `main` lacks, is reported by `status` with the `git` command that merges
it, and never renamed, merged or deleted (`OldMainLine`). This holds for a library, a nested Parent
(`MountGuard.is_parent`: a nested `.cgs` that discovery read in its own directory, naming another project), what a Parent's
`.cgs` declares, a repository whose nested `.cgs` names the tree's own project, one with
`nested_config = "disabled"`, and ComplexGitSync mounted by another project, in every tree and in a USER tree as in a DEV
one. The base is always the **tree's** project, never the Parent's and never a chain, so a Parent inside a Parent is on
`P_X`, never `Q_P_X`. The rule is `git_branch.behind_gate` (not private), which `GitTreeBranches.guest` asks after ruling
out the root and a tag. A `default_branch` a `.cgs` types on a repository's entry is that entry's E (`resolve_propagated_ref`'s
*pinnable*: a name that is neither the tree's default, nor the default a nested `.cgs` fills in, nor the bare project name or in `<project>_...`, which an older tool wrote back, CheckoutBareTip), and a tag wins outright. A Parent keeps the
D the Project asked for when its own `.cgs` redeclares it (`discovery.py`). The branch is only known once the Parent's
`.cgs` is read, so a Parent cloned by this run is cloned again on its own branch (`Installer._reaim_parents`); one already on
disk is never moved. **No fallback is silent:** the clone chain is the target, `fallback_branch`, then `main`, with no link for
`X`; every repository that landed on it is in `missing_branches` with `cgitsync branch create <X> && cgitsync checkout
<X>` (root on `X` or not), which starts `<project>_X` at the tip of `X`, so no work is left behind. The run log records each
as `branch_missing` (`scope` `project` or `private/local`, `root` for the root waiting on its level; `private_branch_missing`
before BranchMissingEventName), and the install ends with one block grouped by command, adding `&& cgitsync push` in a DEV
tree. `status` reports a repository on any other branch as off its target and names the same command once, and `commit` and `push` refuse it as a branch
misalignment (a USER tree never commits, so it is told with one `info:` line). The `SCOPE` column stays `project` for such a
repository, and the legend says only the root is on the project's branch. Nothing is renamed or pushed, the `.gts` keeps
schema 1, and a bare branch a repository holds from before is never touched.

**Where a derived branch begins, and a name nothing holds (CheckoutBareTip, owner 2026-11-27).** `BranchOperation.create_global_branch`
creates each repository's branch through `NewBranch.start`: a branch the clone knows from its remote is that branch
(CheckoutForkGuard), and a derived `<project>_X` the repository lacks begins at the tip of the bare `X` it holds, locally or
on its remote, **with no upstream**, so a push creates `<project>_X` and never writes to `X`; with no bare `X` it begins at
`HEAD`, as before. This is what RootBareBranch's `branch create X && checkout X` always said. Each such branch is returned
and reported (one line per repository, the run log's `branch_started_at_bare_tip`). **A landed name is a record, never a pin.**
`declare_targets` writes the derived name into a shared repository's `default_branch`, so while that is a derived name the tool
owns the entry, and the ref beside it (what an older tool or a typo made the tree land on) is not read as typed; only a
`default_branch` or `branch` the `.cgs` typed pins, as before, and the `.gts` keeps its shape. `checkout` of a name no
repository holds, **after** one fetch of each repository for the refs a fresh install lacks, is refused before anything moves
when `BranchSpelling` (Ring 0) finds it close to a branch the tree has (two edits, one for a name of five characters or fewer,
a swap of neighbours one edit, case ignored, the tree's own `<owner>_` prefixes stripped, numbered siblings never a slip). `checkout` of any
other new name still creates it, and `branch create`, the way to make a name on purpose, never asks. The `checkout` warning that the root is now another
ComplexGitSync (`build_installed_from`) reads the branch from `origin/<branch>` when the root holds it only from its remote.

**Who leads inside a Parent (NestedAgentMaster §7, Q1–Q6, kept by IntegrityMount D6).** The PROJECT's orchestrator leads under `initialise`, and the Parent's
agent works as its worker, reading the PROJECT's tickets (the master's `.dev`) and the same shared specs. Inside the Parent's
own source its own `CLAUDE.md` checklist binds (lint, ceilings, `bump-build`, its own release); the PROJECT's rules apply where
the two meet: the commit message and the shared release. What a level may do is computed from the State, read-only, through
the outputs that exist (`status --json`, the `.gts`: private, writable, branch, fallback, `nested_config`), never
declared by the level. This is this project's rule for now; lifting it into `DevSpec` as a pattern is a separate upstream ticket.

**The running tool in a nested tree, and a spec in `.config/` (NestedInstall, owner 2026-11-27).** `initialise` deletes and
re-clones every dependency whose folder holds files, so a `.cgs` declaring the ComplexGitSync that runs it would delete the
tool. `RunningInstall` (`orchestre/`) sets such an entry aside before `_guard_clone_destinations` and the clone: its `origin`
must be the declared repository (`owner/repo`, whatever the protocol), else the run is refused by name with nothing deleted;
its branch, commit and state are recorded as a clone's would be, so the State pins the tool; and a branch other than the
tree's derived one is reported, with the `git checkout` line to run afterwards, and never moved, since checking out the code
that is running half-switches the tool. `bootstrap`, where the tool is outside the tree, is unchanged. `nested_config = "auto"`
keeps its meaning, a `*.cgs` at the root of the repository and nothing else, so no existing tree changes; `NestedHint` makes
its silence audible: an `auto` entry that resolved to a leaf while `.config/*.cgs` exists is warned about at install and in
`status`, and a root `.cgs` that `auto` grafts is named with its repository count. `environment_root` is a label, recorded and
checked against the configured repositories, and it does not change where manifests are read.

## The tree profile

*Added 2026-09-30 (UserDevProfile).* A loaded tree is **USER** or **DEV**,
read off what it holds and never configured. This is the one statement of
the rule; everything else points here.

- **DEV** when at least one repository is effectively private
  (`WorkingRepo.effective_private`, after `propagate_privacy`), read-only or
  writable alike; **USER** otherwise. `WorkingGitTree.profile` in
  `tree/git_tree.py` is the only code that answers it. `install.cgs` mounts no
  private repository, so a user install is USER; this project's developer
  spec is DEV. A memory entry is itself private, so a tree that declares a
  memory is DEV by construction.
- **Every memory is local first.** Both profiles record into `.cgitsync/`
  and fold into `.cgitsync/.memory`. Only a DEV memory is synced, and only to
  the remote its `.cgs` declares; a USER memory never leaves the disk
  (`default_memory.py`).
- **`branch close` and `branch delete` are DEV-only** (DevOnlyClosure,
  2026-10-13): `WorkingGitTree.require_dev` refuses them in a USER tree before
  any repository is touched. It is an **accident guard, not a permission**: the
  profile comes from the `.cgs` the user holds and `git push --delete` needs no
  `cgitsync`; only the provider's branch protection is a lock. Every caller of
  `GitRunner.delete_remote_branch` is named in
  `tests/integration/test_dev_only_closure.py`, so a new one fails a test until
  it is gated or shown to act on a memory a USER tree never publishes.
- **A DEV tree that declares no memory is offered one, never refused.** The
  work is still recorded in a local default memory. On the first command
  that records a State, a terminal is asked for the provider (default
  `github`), the owner (the most frequent owner among the private
  repositories; on none or a tie, the root repository's owner; else asked)
  and the name (default `.memory`), and shown the creation command
  (`gh`, `glab` or `tea`). Accepting runs `memory setup`: create the
  repository with the provider's tool, add the entry to the `.cgs` with its
  comments kept, adopt the local memory — stopping at the first step that
  fails. The `.cgs` edited is the one the tree was built from, even when a
  `bootstrap` left it outside the workspace (owner, 2026-09-30); its path is
  shown before asking, and `--cgs` names another. Declining — or answering
  so that nothing can be created — is remembered in
  `.cgitsync/memory-setup-declined`, so it is asked once. With no terminal (`--json`, CI, a Python caller), after a
  refusal or after a failed step, it only warns that the work has no memory
  back-up and no global ledger record, and names the command that fixes it;
  a Python caller gets it as `MemorySetupWarning`. `memory status` says the
  same on such a tree.
- **The one command a developer runs, at any time: `cgitsync memory setup
  [--provider P] [--owner O] [--name N] [--cgs FILE]`** (client:
  `memory_setup`). It needs no offer and ignores an earlier "no": run it
  whenever a DEV tree has no memory declared, and it creates the repository,
  declares it in the `.cgs` and adopts the local memory, stopping at the
  first step that fails. On a tree that already declares a memory, or a USER
  tree, it says there is nothing to set up. `tutorials/06_memory.md` §2 is
  where a reader meets it.
- `status` prints `profile=user|dev` on its summary line and `status --json`
  carries a `profile` field (additive).

This is a second axis, independent of the install frontier: `UseCase` says
where the running ComplexGitSync sits, the profile says what the workspace
holds. Two developers on one project branch share one `.memory` branch;
divergence is `autofix`'s job and the per-developer question is Omniscience's.

## Source layout (SrcLayout)

`src/ComplexGitSync/` is five folders and the few modules above them. A folder is
not a ring: each module keeps its `Ring:` header.

| Folder | Holds | What it may import |
|---|---|---|
| `git_repo/` | A repository's identity and states, the branch fallback chain, the one `subprocess` runner, the clone guard, the provider table. **The dependency gx4g will share.** | **Nothing else from `ComplexGitSync`.** A test reads every file in the folder and fails on one such import. The two things the runner would have imported arrive as arguments (below). |
| `merkle/` | `MerkleRoot` and its proofs. | Nothing, not even `git_repo/`. |
| `tree/` | The GitTree `cgitsync` mounts and operates: `.cgs` and `.gts` documents, tree structures, the registry, `memory/`, `operations/`, `autofix/`, and the runner as cgitsync wires it. | `git_repo/`, `merkle/`, `errors`, `universal_clock`. |
| `operating_space/` | `OperatingSpace`, the interface between the file tree (ring 1) and the Git actions (ring 2). | Everything below it. |
| `omniscience/` | The register: records, global index, and the commands that append to and read it. gx4g's (Minimalism D7), so the folder leaves when ProviderMigration hands the register over. | `tree/`, `git_repo/`, `merkle/`, `operating_space/`. |
| above | `cli/`, `orchestre/`, `errors`, `universal_clock`, `json_render`, `status_render`, `legacy_paths`. | Any folder. |

**How `git_repo/` stays free of the rest.** `git_repo/git_runner.py` raised `GitSyncError` and
scratched through `SystemClock`, two things it cannot import. `GitRunner` now takes `error` (the
exception type every failed command raises; a bare runner raises `GitRepoError`) and `scratch` (the
throwaway directory a probe runs in) as arguments. `tree/git_runner.py` is the runner cgitsync uses:
the same class with `GitSyncError` and the clock's directory filled in, and it is the one the client,
`ComplexGitSync.GitRunner` and `orchestre.GitRunner` name.

**The old paths.** `legacy_paths.py` answers `import ComplexGitSync.memory.store` (and the other 41
moved names) with the module now at `ComplexGitSync.tree.memory.store`: the same object, so a name
patched through one path is patched through both. It lasts one release (owner, SrcLayout D3); the
release after deletes the module and the line in `__init__.py` that installs it.

## Responsibility boundaries

Rewritten 2026-08-30 against the post-isolation-Wave-2 module set
(`.agent/.local/.dev/DevTickets/archive/20260828_Isolation_DevPlanTicket.md`) — `orchestre.py` used to
carry most of this table's Tier 2/3 responsibility directly; it now
delegates each to its own module. See each module's own docstring header
(`Ring:`/`Contract:`/`Imports:`, `.agent/.local/.dev/DevTickets/archive/20260828_Isolation_DevPlanTicket.md` §3.2) for the
authoritative, machine-cross-checked version of this table — this is the
human-readable summary.

| Module | Ring | Responsibility |
|---|---|---|
| `errors.py` | 0 | The package's public exception hierarchy. |
| `legacy_paths.py` | 0 | The import paths SrcLayout moved, answering for one release with the module now at the new path. Nothing in the package imports through it. |
| `tree/cgs_format.py` | 0 | `.cgs` TOML parsing/authoring grammar, normalization, static validation, `CgsDocument`, serialization. Deterministic and offline at its core — no `subprocess`, no Git, no remote calls; its `ConfigDocumentIOMixin`-derived file I/O is the one explicit Ring-1 exception. |
| `tree/environment_spec.py` | 0 | Pure Environment record/Drift values and canonical digest, plus `.cgs` requirements and validation: `environment_root`, tools, compilers, system libraries, services, and extra manifest patterns. |
| `git_repo/git_repo.py` | 0 | Canonical repository identity, provider registry, remote URL construction, per-repository runtime state. Owns `RepoScope`: which repositories a tree-wide command may write. `private` = a repository that configures the project rather than being it, read-only unless the entry adds `writable = true`; `--private` targets the writable ones. Scope reads the *effective* flags — `git_tree.propagate_privacy` pushes a parent's privacy onto everything nested inside it. |
| `git_repo/provider.py` | 0 | **Which command-line tool creates a repository on which host, and with what arguments.** Runs nothing: `git_runner.run_tool` does that, for the same reason `tree/toolchain.py` asks it for a version. Holds no credential, reads none and sends none — `gh`, `glab` and `tea` each keep their own, under their own `auth login`. The owner or group comes from `parse_repo_id` and from nowhere else. |
| `git_repo/git_branch.py` | 0 | The only implementation of the `.cgs` branch fallback chain (target: `default_branch` → `project.default_branch` → `DEFAULT_BRANCH`; fallback: `fallback_branch` → `DEFAULT_BRANCH`, or for a private/local entry its own `default_branch`) and of the privacy rule — including the private/local naming rule (`private_local_branch`): `<project name>` on `main`, `<project name>_<branch>` otherwise, used by a private/local repository and, for every branch but `main`, by a shared one (SharedMainBranch: a shared repository's `main` is its own), and for a twin tree's memory `ComplexGitSync_<project name>[_<branch>]` (`twin=True`, read back by `is_twin_branch`). Its separator constant never leaves this module, and `structural_name_problem` refuses a new project or branch name holding it. Also owns the closed-branch naming rule: `closed_branch_name` (`closed/<branch>`, a `/` that can never collide with `private_local_branch`'s `_`) and `closeable` (false for the project's own default branch and for `ANCESTORS_BRANCH`, the permanent branch that keeps what closed branches alone held). Ring 0 — pure, offline; a resolver, not a registry: it holds no tree and no privacy state (`tree/git_tree_branch.py` holds the tree's branch state and asks this module for every rule). Do not write a second copy of that chain anywhere. `targets_tag(entry)` is the one predicate for a pinned entry (`bool(entry.pinned_tag)`); `resolve_propagated_ref` returns the tag for it before any branch rule (TagPin F1). |
| `tree/git_tree_branch.py` | 2 | The tree's branch *state*, where `git_repo/git_branch.py` owns the *rule*: which branch the tree is on (the root's — printed by `status` as `cgitsync_branch`), which branch each repository targets when the tree moves, which branch it is actually on, and where those two disagree. Also owns `tree_project_name`. It restates no rule — every answer comes from `git_repo/git_branch.py` — and it is the only place that reads the root's branch to speak for the tree. An instance caches what Git said, so build a new one after a checkout or a pull. `declare_targets()` gives a not-yet-cloned private/local repository its computed branch at load. `memory` is the tree's own `.cgitsync/.memory` entry, and `settle_memory_twin()` reads back from the branch it is on whether the tree is a twin (`WorkingGitTree.memory_twin`). `project_branches()` lists the project's own branches — the root's, local and on origin — with the repositories that hold or lack each (`branch --list`). |
| `git_repo/branch_spelling.py` | 0 | `BranchSpelling` (CheckoutBareTip CD3): whether a branch name nothing holds is a misspelling of one the tree has. Pure. A name is close to another at two edits, one for a name of five characters or fewer, a swap of two neighbouring letters counting as one; case is ignored, only the tree's own `<owner>_` prefixes (its project, `ComplexGitSync` for a twin's memory, a nested Parent) are stripped from the known names, so a legacy `release_1` keeps its underscore, and two names that differ only in digits are numbered siblings, never a slip. `held` says a known branch, derived or bare, is the name as a user types it. |
| `tree/entry_tag.py` | 2 | `EntryTag` (PinToolVersion P1, lifted by TagPin T5): once refused a `tag` on an entry other than the root; `problems` now always returns `[]` and the class stays only as `CgsDocument.validate`'s call. A `tag` is valid on every entry: a fixed, detached pin that `checkout` and `fetch` never move. What a pin is, what the `.gts` records for it and how a nested project's tag is inherited: *Tagged entries (TagPin)*. |
| `tree/old_main_line.py` | 2 | `OldMainLine` (SharedMainBranch S5): the shared repositories that still hold a local branch named after the project, the old line of `main`, with commits their `main` lacks. It says so, with the `git` command that merges it, and touches nothing. `status` prints it. |
| `tree/branch_clash.py` | 2 | `BranchClash` (SharedMainBranch SD3): a nested `.cgs` that declares a repository the tree already holds with a different typed `default_branch` is refused by name, naming both files, before anything is cloned. Called by discovery. |
| `tree/operations/new_branch.py` | 2 | `NewBranch` (CheckoutBareTip): where a branch the tree creates begins, and the check of its name. `start` creates one repository's branch: a branch the clone knows from its remote is that branch (CheckoutForkGuard), and a derived `<project>_<branch>` it lacks begins at the tip of the bare `<branch>` it holds, locally or on its remote, with no upstream, and is returned as a `Start` so `checkout` and `branch create` say so (`branch_started_at_bare_tip` in the run log, a warning to the caller); else at `HEAD`. `refuse_misspelt` refuses, before anything moves, a name no repository holds that `BranchSpelling` finds close to one the tree does, after one fetch of each repository for the refs a fresh install lacks. `branch create` never runs it: it is how a new name is made on purpose. |
| `operating_space/operating_space.py` | 2 | `OperatingSpace`: a `WorkingGitTree` in action, the tree being the only reference. It reads the project's name from `GitTree.project_name`, computes `os_id = SHA256(UTF8(NFC(project_name)))`, and computes `H_GITTREE` (`gittree_root`) from the tree with the same `RegistryTranslator.repo_state_dict` and `GtsDocument.repo_leaf` a `.gts` is written and hashed with, so tree and document cannot disagree; `inclusion_proof(repo_id)` proves one repository is in that root from the same leaves. It runs every git operation on a READY tree (checkout, branch, branch list/close, pull of private repositories, add, rm, commit, merge in its three forms, push, tag, release), refusing any other tree through `Preflight.assert_ready`; clone and pull, which make a tree READY, stay on `GitTree.git`. It holds no lifecycle and reimplements none of the tree's machinery. A rejected name (empty, edge whitespace, control character) is never repaired: `os_id` is `None`, `problem` names the rule, `validate` warns. A root repository whose provider name differs from the project's is warned about at load. Neither the id nor the rules are in `integrity_schema = 1`; `tests/unit/test_operating_space.py` freezes the id and `tests/integration/test_operating_space_integrity.py` checks that every document agrees with the tree. |
| `tree/git_tree.py` | 1 | Tree structures (`GitTree`/`WorkingGitTree`), traversal, lifecycle state; `GitTree.project_name`, the one source of the project's name, read-only, set once when the tree is built (the root entry names it) and changed only by the internal `_rename_project`; `GitTree.git` keeps only clone and pull, the operations that make a tree READY; `to_cgs()` only delegates to `tree/cgs_format.py`. Also maintains `.gitignore` across the tree (`sync_gitignore`) — filesystem-only, no Git/subprocess. Owns privacy state: `propagate_privacy` makes a parent's `private`/`writable` cover everything nested inside it. `WorkingGitTree.profile` is the only answer to USER or DEV: DEV when any repository is effectively private (`AdditionalSpecs.md`, *The tree profile*); `require_dev(command)` refuses a command in a USER tree. |
| `merkle/merkle_root.py` | 0 | `MerkleRoot`: the one class every hash goes through (MerkleRoot, owner 2026-10-27): the State's three levels (`integrity_schema = 1`: `repo_leaf_hash`, `gittree_root`, `state_hash`), the Omniscience register's hashes (`GLOBAL_SCHEMA = 1`: `os_state_hash`, `record_hash`, `leaf_digest`, `global_root`, `checkpoint_hash`, `observation_hash`), the content hashes of a ledger entry, a commit log, an Environment, an agent contract and a self-history record (`digest`, `prefixed`), a file's (`content_digest`, `stream_digest`) and the ledger chain's `GENESIS_PREV`; and the two proofs, `InclusionProof` and `GlobalInclusionProof`, which say *verified* or *invalid* and keep their audit path private (an audit path is an inner node, never shown). Pure, domain-tagged SHA-256, and **imports nothing of the package**, not even `GitRepo` (answer A): it takes plain values, so it can become a repository of its own. Which fields make a repository's identity is the adapter's (`GtsDocument.repo_leaf`, `GtsDocument.checked`), pinned by a field-set test. Pinned by golden vectors that CI runs on Linux, macOS and Windows; a released schema is immutable. Replaces `gts_integrity.py`, `global_integrity.py` and `inclusion_proof.py`. Specified in [MerkleCore.md](MerkleCore.md), which also holds the release root. |
| `omniscience/omniscience_record.py` | 0 | `OmniscienceRecord`: one registration, what of it is committed (the preimage) and what is a claim, addressing or evidence; `H_OS_STATE`, the record hash that names its file, its global leaf, and its TOML table. Pure: it does not check that `os_id` is the id of `project`; `OperatingSpace` does. |
| `omniscience/omniscience_observation.py` | 0 | `Observation`, `ObservationStatus`: one finding about one registered repository, how Git's words about a failed read are sorted into a status, and the observation's name (`CGS:OBSERVATION:v1`). Evidence beside the register, never a leaf. See *Appending to the register*. |
| `omniscience/omniscience_completeness.py` | 0 | `CompletenessReport`: the latest finding per target and the verdict; `NOT_FOUND` is a warning, a permanent failure only when repeated for 7 days (`PERMANENT_AFTER`, `PERMANENT_AFTER_COUNT`). |
| `omniscience/global_index.py` | 0 | `GlobalIndex`: the accepted records as ordered unique leaves, `H_GLOBAL`, and the checkpoint body and name. Reading and writing the `_global` branch is `GlobalCheckpoints`'. |
| `omniscience/omniscience_repository.py` | 1 | `OmniscienceRepository`: the `.cgs` entry that mounts the shared private `omniscience` repository at `.omniscience` (writable only for a contributor), a project branch's branch of it, and the reserved `_global` branch. Runs no Git. |
| `omniscience/omniscience_answer.py` | 0 | `Answer`, `OmniscienceStatus` (`verified`, `invalid`, `unavailable`, `unauthorized`, `not_registered`), `MemoryDetail` (`remote_unavailable`, `commit_unreachable`, `invalid_proof`, `ledger_corrupt`) and `Stop`: what every query answers with, as one flat table. See *Asking the register*. |
| `tree/gts_document.py` | 0 | `.gts` runtime state-snapshot parsing/validation; the one builder of each repository's canonical leaf, which it hands to `MerkleRoot` (`merkle/merkle_root.py`). The State hash **names the State** (`.cgitsync/state/<hash>.gts`), so it holds only what the workspace *is*: tree-relative paths, refs, commits, who each repository is. No absolute path, no `source_cgs_path`, no toolchain version — those say where a tree was materialised or what observed it, and hashing them gave one tree two names on two machines. `document.integrity_schema` says which hash contract a document was written under. A stamped document without it predates schema 1, and one declaring a higher schema came from a newer build; both are refused by name (`UnsupportedSnapshotFormatError`) before any hash is computed — never recomputed under today's rules and reported as a false mismatch. See [MerkleCore.md](MerkleCore.md) §2. |
| `git_repo/git_runner.py` | 2 | Git subprocess wrapper — the sole `import subprocess` module, and the sole owner of how Git's output is decoded (`errors="replace"` at both wrappers; `_query_bytes` for callers that must search raw bytes) and of the environment Git runs in: `_non_interactive_git_env()` stops Git prompting for credentials *and* pins its message locale to English, because this project reads Git's prose and a translated message costs a non-English user the `--force-protocol` hint. Every question goes through `_query`/`_query_bytes`, so neither policy can be bypassed. `merge`/`fetch`/`mergetool` are operations; `can_merge_cleanly`/`branch_known`/`configured_merge_tool` are read-only questions that never touch a worktree, which is what lets a preflight ask about every repo before acting on any. `can_merge_cleanly` returns the conflicting paths, not a verdict, and counts a binary conflict — which prints no marker and is named on stderr — as a conflict. Read-only questions `is_repository_root`, `remote_head_branch`, `remote_holds_commit`; `checkout_commit` pins a clone. `checkout` and `checkout_commit` are also the one place a worktree file is removed for a checkout: when Git refuses over untracked files and every one it names holds the same content as Git would store it (the same blob id by `hash-object --path` and `rev-parse`, so a CRLF copy counts), they are set aside and the checkout retried, and a failed retry puts every one back; any other refusal is Git's, unchanged (improve-tuto: `bootstrap`'s root `.gitignore`, which a protected `main` never receives). |
| `tree/git_runner.py` | 2 | The `GitRunner` cgitsync uses: the `git_repo/` runner with `error=GitSyncError` and `scratch=SystemClock.scratch_directory` filled in. No `subprocess` of its own. |
| `git_repo/clone_guard.py` | 2 | `CloneGuard`: whether a directory `initialise` is about to delete and re-clone holds work that exists nowhere else: a dirty worktree, or commits no remote has. Read-only and worktree-free, so `orchestre.py` can ask about every pending repository before deleting any — a refusal leaves the whole tree on disk. Asks "which commits does no remote hold?", not "is this branch ahead of its upstream", so a detached `HEAD` on a pinned submodule commit does not block. Says nothing about whether a mount point is owned outright. A commit that a tag the remote also holds reaches counts as held (`RemoteTags`, TagPin T2); a local tag never pushed does not. |
| `git_repo/remote_tags.py` | 1 | `RemoteTags` (TagPin F4): `refs(runner, repo_path, remote)` returns the `refs/tags/<name>` of each local tag the remote holds under the same name and object id (`ls-remote --tags` against `for-each-ref`, read through `runner._query`); `[]` when the remote cannot be asked. `GitRunner.local_only_commit_count` passes it to `rev-list --not`, so `CloneGuard` and `commits_force_pull_would_drop` count a commit held by a pushed tag as published. Read-only; it never imports the runner. |
| `git_repo/same_name_remote.py` | 2 | `SameNameRemote`: the remote branch of the same name, which stands in for an upstream a branch does not name. A local branch with no upstream next to `<remote>/<branch>` is measured against it by `status` (`UPSTREAM_BRANCH` shows `(same name)`), refused by `push` when behind or diverged — naming `cgitsync pull`, or the `git -C <path> merge` to run — and made to track it by `checkout` and `pull`; `no-upstream` is said only when the remote holds no such branch. Reads refs the clone already holds (`fetch` refreshes them), writes only `branch.<b>.remote`/`merge`, moves no commit. |
| `git_repo/git_crypt.py` | 2 | `GitCrypt`: git-crypt as Git shows it (EncryptedRepos). Reads the `filter` attribute of a path (`git check-attr`), whether the clone has `filter.git-crypt.clean` configured (`unlocked`) or not (`locked`), and the first bytes of a blob (`\0GITCRYPT`); `staged_plaintext` reads the index, `pushed_plaintext` every commit the upstream lacks (or no remote holds). The filter name is the one constant `GitCrypt.FILTER`. Never unlocks, never touches a key, never runs `git-crypt`, writes nothing; a git failure is never a refusal. |
| `git_repo/project_alias.py` | 0 | `ProjectAlias` (AnonymousProject): the alias candidates of an anonymous project, from the digest of its real name and its mode (`"hash"`: six hex digits then `-1`, `-2`; `"sequence"`: `anonymous-1`, `anonymous-2`), the claim file name (`.cgitsync-alias`) and `looks_like_alias`, which `validate` uses to reserve those names. Pure; the digest is the `os_id`, computed where hashes are made (`OperatingSpace.id_of`). |
| `tree/operations/` | 2 | A package, one class per operation family — `Preflight`, `BranchOperation`, `RestartOperation`, `CommitOperation`, `RemovalOperation`, `MergeOperation`, `MemoryMergeOperation`, `MergeTarget`, `VersionOperation`, `PushOperation`, `FetchOperation` and the `RepoOutcome` every write returns — each operation a static method; `tree/operations/__init__.py` re-exports every name it always exported (`merge_tree = MergeOperation.merge_tree`), so no caller changed. Leaf/parent-first Git operations over a `WorkingGitTree` + `GitRunner`. Preflight checks only the repositories the operation's `RepoScope` selects, and measures a private repo against its own declared branch. `MemoryMergeOperation` (`tree/operations/memory_merge.py`) is the one place that decides what a tree-wide `merge`, `merge --into`, `merge --resolve` and `pull --private` do to the memory and to a repository with no commit in common: the memory is **kept**, never merged file by file (its own side stays whole, the source becomes a second parent), and unrelated histories are refused by name (`UnrelatedHistoryMerge`); `memory merge` is the same operation with a chosen side. `VersionOperation` (`version.py`) is `version diagnose`, `init` and `bump`: it reads each repository's `pixi.toml`, installs a version with Pixi where there is none, and runs each modified repository's own `bump-version` task, from `[tasks]` or a `[feature.<f>.tasks]` (run with `-e <environment>` when the default environment lacks it; a script under a declared repository that is not checked out is `not mounted`) (Pixi's own bump only for plain SemVer nothing else copies), leaf first and the root last, checking the root moved by the level asked; refused in a USER tree before anything is read, it writes no State, no ledger entry and no commit, never passes a non-SemVer version to Pixi, and never versions another project's tool (`git_branch.foreign_tool`; `TreeVersion`). Every branch a tree-wide `merge`, `merge --into` or `merge --resolve` merges comes from `MergeOperation.merge_source_ref`, which asks `GitTreeBranches.target` and composes none itself, so a twin's memory and what it nests (`.self-history`) are named by the twin rule like in `checkout`, and the dry run and the merge cannot derive different names (`TwinMemoryMerge`). A memory whose target is behind its source fast-forwards (`tree_status(fast_forward=True)`; `pull --private` keeps its own side), one with commits of its own keeps its side whole. `MergeTarget` (`merge_target.py`) decides and words the refusals of `merge --into` about its target, and the memory that has no branch to follow the project on (`memory-cannot-follow`, refused before anything moves, unless it is already on the target or on its fallback base): a target typed with its remote's prefix (`origin/main`) is refused with the word to type, and a target only the remote holds is `no-local-target`, refused with the `git branch` command that creates it, never read as an unrelated history and never created by the command (`MergeIntoLocalTarget`). `merge_tree` checks the whole scope before merging any of it, so a conflict anywhere leaves nothing merged; `merge_tree_one_at_a_time` (`merge --resolve`) gives that up on purpose, stopping at the first conflict so a merge tool has a conflicted worktree to open. `merge_status` is the single place a repository's fate is decided, so the dry run and the merge cannot disagree. `add_tree`/`commit_tree`/`push_tree`/`remove_paths` return one `RepoOutcome` per repository visited — what changed, or why nothing did — so "nothing happened" is reportable rather than silent. `remove_paths` is the one scoped operation given its paths instead of sweeping for them, so its scope is a *filter*: a path owned by a repository outside the scope is refused by name, and nothing is removed anywhere. `close_branch` renames a branch to `git_branch.closed_branch_name`'s name, tree-wide leaf-first, never deletes, and refuses before touching any repository when the branch is the project's own default or any repository in scope is currently checked out on it (`assert_closeable`). `AncestorOperation` (`ancestors.py`) says what deleting a branch would lose, keeps it on `ancestors` with a keep-tree merge that only adds a commit, says whether a recorded relocation resolves, and deletes a closed branch only once nothing it holds can be lost. |
| `tree/release_link.py` | 0 | `ReleaseLink` (MerkleRelease): the release table's two keys (`table`, `has_root`, `short`), the components of a release from `[[repo_state]]`-shaped rows (`components`, one collapse rule for a nested pin root, shared by `release freeze`, `OperatingSpace.release_root` and `PinVerifier`) and the lines saying why a root does not hold (`problems`). Reads no Git and no file; imports `merkle` only. The formulas, the nested-root rule and every text are `MerkleCore.md` §3 and §4. |
| `orchestre/pin_verifier.py` | 3 | `PinVerifier` (MerkleRelease, F7): after a clone and before `READY`, checks each pin root's commits against the release root its tag carries, or the one the `.gts` recorded, refuses a mismatch by name, warns when a tag has no root, and sets `WorkingRepo.pinned_root`. One class, no force, writes no file. |
| `tree/registry.py` | 2 | `RegistryTranslator`: translates `.cgs`/`.gts` documents to/from `WorkingGitTree`. **The `.gts` prevails over the `.cgs`** — a snapshot is the attested state, and a hand-edited `.cgs` must never be able to widen write access behind it. A pinned entry (`WorkingRepo.pinned_tag`) is written with `ref = tag:<name>`, `commit_sha` and `pinned_tag`, and no `default_branch`, `fallback_branch` or derived name; the `.gts` is schema `1.3` (TagPin F2). |
| `tree/mount_guard.py` | 1 | `MountGuard`: which repository a mount names, its distance from the trunk, denial 1 (a different repository at a used path, applied by discovery), and the nested Parent a private repository belongs to (`owner`, `base`). Reads the registry only (IntegrityMount). |
| `tree/mount_denial.py` | 2 | `MountDenial.deny`: denials 2 and 3 (a repository already held on the same branch; a `relative_path` already used), over what one discovery added, before any clone. Writes nothing; the client says each denial and logs `mount_denied`. |
| `tree/autofix/` | 2 | Diagnoses and repairs a git situation, starting from the error `cgitsync` already produced (`cgitsync autofix`, `ComplexGitSyncClient.autofix`). **Its purpose is easing the merge procedure, and it rewrites nothing**: it repairs only by adding a commit, never by amending, rebasing or force-pushing (`AdditionalSpecs.md`, *The hard prohibitions*). When a merge error comes from a bad commit message, it names the commit and the rule it breaks and proposes ways to extract the message intact (`git show -s --format=%B <sha>`), and does nothing else. One `repair_*.py` module per repair purpose, each with its own class implementing `base.Repair` (`matches`/`repair`) — growth is one new module and one line in `repair_from_cli.FromCliRepair._REGISTRY`, never a branch inside an existing class, so the package does not become a melting pot as incidents accumulate. `repair_from_cli.py` is the dispatcher `cgitsync autofix` calls: `find_last_error` reads the most recent `.cgitsync/logs/*.log`'s failing command, so a caller never has to retype what just failed. `repair_divergent_user.py` is the first repair — a private repository whose branch diverged because two machines each wrote to it independently, where the content has a sequencing invariant a plain merge cannot see (`.memory`'s hash-chained `lgr/`, per `base.CHAIN_SHAPED_REPOS`); it re-sequences both sides' new entries in `recorded_at` order and verifies the result before ever committing, refusing outright rather than guessing if the two sides are not disjoint. `repair_merge_conflict.py` is the second, and the one that only ever *diagnoses*: a tree-wide merge that refused, re-checked against Git (`can_merge_cleanly`, read-only) rather than trusted from the log line, then reported with the repositories, the paths and the `merge --resolve` that opens them. It resolves nothing on purpose — which side of a content conflict is right is a person's call — and that is still the whole gain, because the answer it replaces was "no failing command found in the run log". `repair_commit_message.py` is the third, and the first with a second source of trouble: `Situation` carries a `commit`, a `commit_message` and the tree's `CommitMessagePolicy` beside `source_error`, and `FromCliRepair.inspect_tip_commits` fills them when the log holds no failing command, reading the tip commit of each writable repository through `GitRunner.tip_commit`. It judges only a commit authored under the repository's own `user.email`, reports a message that breaks `CommitMessagePolicy` or shows suspected shell damage (two spaces in a row, a space before punctuation that is followed by whitespace, so a dotted name like `.cgs` is not flagged; every writable repository is judged, private mounts included, against the root's project prefix), gives the commands that extract the message intact, and writes nothing. A peer of `operations.py`, not part of `tree/memory/`: it orchestrates `git_repo/git_runner.py` for the Git half and `tree/memory/` for the chain half, and — like every module here — never imports `subprocess` itself. |
| `tree/settings.py` | 1 | `Settings`: where workspaces live (`$CGSPATH`, else `$HOME/.cgs`; `home_directory` is the one place `~` is decided: `$HOME` first on every platform, a Git Bash `/c/Users/x` read as `C:/Users/x`, `Path.home()` only when `HOME` is unset, and `tree/paths.py` asks it rather than keep a copy; WindowsCompatibility D3), the default workspace a command falls back to when discovery finds nothing — created once, recorded in `$HOME/.cgs/default`, holding an empty but valid `.gts` that never claims to be `READY` — the other workspaces the CLI offers as a hint, and the `STANDALONE`/`NESTED` use case, derived from whether the running installation sits inside the resolved CGSHOME. Answers all of it before a workspace is open, which `tree/master.py` cannot. `UseCase` is obeyed by `initialise`, which refuses `STANDALONE` and names `bootstrap`, and read once by a standalone install to file its memory as a twin's (EnvConnect C8); never re-read for that afterwards. |
| `tree/paths.py`, `state_store.py`, `tree/discovery.py`, `status_render.py`, `tree/snapshot_resolver.py` | 0, 1 | Path/CGSHOME resolution (`PathResolver` — the one owner of the `$HOME`/`$CGSTREE` markers; `tree/registry.py` no longer keeps a copy), state-directory allocation, nested-config/`.gitmodules` discovery, pure status-table rendering (including the `SCOPE` column's user-facing wording: `project` / `private/local` / `private/distant` for project / private+writable / private read-only), and default-`.gts`-snapshot resolution — each extracted from `orchestre.py`/`cli/` during the isolation work (`.agent/.local/.dev/DevTickets/archive/20260828_Isolation_DevPlanTicket.md`). `tree/snapshot_resolver.py`'s `describe_*` functions also carry *which input* chose the workspace (`--search-dir` > `$CGSHOME` > current directory) so `cli/` can print it and warn when the resolved CGSHOME does not contain the current directory; the module itself never prints. |
| `tree/operations/partial_failure.py` | 2 | `TreeSweep`: the one loop every `PARTIAL_REPORT_REQUIRED` write (`push`, `tag`, `release freeze`) runs through, stopping at the first `GitSyncError`; and `TreePartialFailure`, the `GitSyncError` it raises, carrying what completed, what failed and what was never tried, keyed by `repo_id`, and the command to run again. Runs no Git itself. See *How a tree-wide write fails*. |
| `tree/operations/encryption_guard.py` | 2 | `EncryptionGuard` (EncryptedRepos E1): refuses a `commit` whose staged blob, or a `push` whose commits, hold a file in clear under a git-crypt path; `release freeze` is checked as both. Called by `CommitOperation.commit_tree` and `PushOperation` after their own preflight; one refusal moves nothing. No bypass. It imports `Preflight` for the diagnostic and the message format, so `Preflight` cannot call it. |
| `tree/operations/stray_repository_guard.py` | 2 | `StrayRepositoryGuard` (CommitIntegrity C1): refuses a `commit` or a `release freeze` that would record a repository nested in another that its `.gitmodules` does not declare: a gitlink (mode `160000`) in the index, or, when everything is about to be staged, an untracked, not-ignored directory holding a `.git`, a worktree included. A repository the `.cgs` declares is no exception (CD2). Called by `CommitOperation.commit_tree` and `PushOperation._prepare_release` before `git_runner.stage_all`, on every commit, `--human` included; `push` does not call it (CD1). Reads git only through `git_runner._query`, adds no `GitRunner` method, writes nothing, has no bypass. `status` prints its findings as warnings through `diagnostics` (CD3). Frozen interface: *Stray repository guard, the frozen interface* below. |
| `tree/nested_hint.py` | 1 | `NestedHint` (NestedInstall N2): what `nested_config = "auto"` did when it did less than a project keeping its spec in `.config/` meant. `auto` still reads only a root `*.cgs`; `warn_leaf` (install) and `status_lines` (`status`, from `discovery_state`, since a State does not record `nested_config`) name the `.config/*.cgs` files and the `nested_config = ".config/<file>.cgs"` spelling when a repository resolved to a plain leaf, and `warn_graft` names a root `.cgs` that `auto` did graft with its repository count. It changes no rule, so no mounted tree and no State changes. |
| `tree/operations/encrypted_conflict.py` | 2 | `EncryptedConflict` (EncryptedMerge): `paths` names, among the files a `merge --resolve` stopped on, those a `.gitattributes` asks git-crypt to encrypt, read through `GitCrypt` and never from the content, since an unlocked clone shows one side decrypted with no conflict markers; they join `ResolveOutcome.binary_paths` (no merge tool is opened) and `encrypted_paths`. `notes` is what the CLI prints for each: how to choose a side with `git checkout --ours`/`--theirs`, `git add`, then `merge --resolve` again. Runs no `git-crypt`, installs no merge driver. |
| `tree/operations/project_claim.py` | 2 | `ProjectClaim.stamp`: after `branch create` or `memory branch` makes an alias branch in a shared repository, commit `.cgitsync-alias` (the SHA-256 of the real name) at its root and put the repository back on its branch. Only when `GitTree.anonymous`. |
| `tree/workspace_lock.py` | 1 | `WorkspaceLock`: the one advisory lock per workspace (StateLocking). A file `.cgitsync/.lock` made with `O_CREAT \| O_EXCL`, holding a process id, a start moment and a command and nothing that names a person or a machine, taken for the whole of one writing command and removed at its end; re-entrant within a process. A second taker is refused with `WorkspaceBusyError`, naming the workspace, the holder and the age; a lock whose process is gone is stale and refuses too, and only `clear` (`cgitsync unlock`) removes it. Reads the clock and PID only through `ClockProtocol` (`os.kill(pid, 0)` asks about *another* process, which the clock seam does not cover). Runs no Git. See *The workspace lock*. |
| `universal_clock.py` | 1 | The sole reader of the real wall clock, high-resolution counter, PID and entropy source anywhere in `src/`. Defines `ClockProtocol` — the injectable interface every dated fact this project writes goes through — and `SystemClock`, the one real implementation. Every other module accepts a `clock: ClockProtocol` rather than reading `datetime`/`time`/`os`/`secrets` itself, checked unconditionally by `pixi run check-ceilings` the same way `subprocess` confinement is. `tree/memory/ledger_entry.py` (Ring 0) keeps a structurally identical `ClockProtocol` of its own rather than importing this (Ring 1) module's — Ring 0 must be self-contained — and Python's structural typing makes the two interchangeable at every call site regardless. |
| `tree/memory/` | 1 | Everything a workspace remembers, including `repository.py`: what it takes for a memory to *be* a repository — the `.cgs` entry mounting it at `.cgitsync`, which branch of the shared `.memory` repository this project uses, the message its own commit carries — while still running no Git itself. A State records exactly one machine path, the tree's own root; everything else is written against the tree as `$CGSTREE/...`, because a memory gets pushed. The rest of the package: States (`states.py`), content-addressed Environment records (`environment.py`), the hash-chained ledger (`ledger_entry.py`, `ledger_store.py`; an entry's additive `relocations` record what a branch kept on `ancestors`), commit/publish evidence (`commit_log.py`), verification (`integrity.py`), and the legacy register reader (`store.py`). Every command that writes a State appends an entry carrying its toolchain and Environment reference. **Class-based throughout** (ClassFirstPackage): `LedgerStore` is the one door to the ledger, `PendingMemory` reads folded and pending as one, `MemoryRepository`, `CommitLog`, `EnvironmentStore`, `MemoryStates` (the State files and their name grammar), `ChainVerifier`, and the records — `LedgerEntry`, `SelfHistoryRecord`, `AgentContractRecord` — write and read themselves; `conformity.py` holds the score a self-history record carries and `conformity_scale.py` the scale it is read against (maxima 33/33/34, total 100, always rendered with its maxima); `as_of.py` selects the ledger entry recorded at or before a moment, in chain order (`memory as-of`). **Nothing here runs Git.** |
| `tree/toolchain.py` | 2 | `Toolchain`: the five version strings a ledger entry records, read at most once per process and reported as `none` when a tool is not installed. Asks `git_runner.tool_version`, so no second module imports `subprocess`. Versions are provenance, never identity: they never enter a State's name. |
| `tree/version_scheme.py` | 1 | `VersionScheme`: the one class of a project's version. `read` gives the version a project's root `pixi.toml` declares, as written (`[workspace]`, then `[project]`), or `None`; `classify` tells what shape a version has (`semver`, `semver-pre`, `calendar`, `other`, `none`); `next` is the version Pixi's own bump gives; `moved_by` is the level one version moved from another by, on `MAJOR.MINOR.PATCH` alone. The only reader and the only interpreter of a project's version: a release tag (`release_commands.py`), the commit prefix (`tree/commit_message.py`) and `cgitsync version` all use it, so they cannot disagree. It absorbed `ProjectVersion` (`TreeVersion`), so a project's version is read and judged in one place. |
| `tree/commit_message.py` | 1 | `CommitMessagePolicy`: whether a hand-written commit message keeps `AgentConduct.md` §2's shape — `<project-name>-<version>` prefix (ReleaseCommand), three lines at most, no backtick, no `$(`, no agent-credit trailer — and which rule it broke. Ring 1: reads the tree's `pyproject.toml` for the name stems and `VersionScheme` for the version (`pyproject.toml`'s only when `pixi.toml` declares none), runs no Git, never rewrites a message. **Binds only a tree that has adopted DevSpec** (its root holds `AgentConduct.md` and a `pyproject.toml`); any other tree gets `None` and commits as before. Called by `ComplexGitSyncClient.commit`, and so by `freeze_release`; messages ComplexGitSync writes for itself never reach it. Cannot see damage a shell already did: substituted text is ordinary prose. Nothing in ComplexGitSync ever rewrites a message once committed (`AdditionalSpecs.md`, *The hard prohibitions*); a damaged one is reported, never amended. |
| `tree/ticket_gate.py` | 1 | `TicketGate`: the pair rule's gate (PairRuleGate). It fails closed: a record it cannot read refuses, naming the file. A planning ticket archived on or after 2026-10-09 (`CUTOFF`) at the top of `DevTickets/archive/` needs a self-history record, pending or folded, that names it and whose orchestrator's role is `Orchestration` and differs from its worker's; a ticket whose first thirty lines hold the line `> **Dropped — ` (the owner dropped it unbuilt, DroppedTicketGate) needs none. Ring 1: reads the archive and the self-history, runs no Git; the caller hands it what `git status --porcelain` says a commit adds. **Binds only a tree that adopted DevSpec** and keeps a `DevTickets/archive` in an `.agent/.local` mount; any other tree gets `None`. Called by `ComplexGitSyncClient.commit`, on the tickets that commit adds, in the deepest repository in scope that holds the archive, and by `scripts/ticket_gate.py` (`pixi run check-tickets`) over the whole archive. Cannot prove the two agents were separate: it turns "forgot" into "refused". |
| `tree/human_override.py` | 1 | `HUMAN_REASON = "human override of the agentic"`, the one place the default reason of `commit --human` is written (HumanOverride). One constant, no imports, no I/O; read by `cli/write_options.py`, and by a Python caller who wants the default. |
| `tree/tree_env.py` | 2 | `TreeObserver`: observes and content-hashes secret-free machine, tool, authentication and manifest facts, and compares them with `.cgs` requirements. Environment metadata never enters a State hash. |
| `orchestre/` | 3 | A package. `orchestre/client.py` is the `ComplexGitSyncClient` facade: it holds the client's state and the private helpers shared by several collaborators, and each of its public methods delegates to the collaborator that owns it — `Installer`, `DocumentLoader`, `TreeCommands`, `MemoryCommands`, `ReleaseCommands`, `DiscoveryCommands`, `Reporting`, `EnvironmentCommands`, `GitignoreSync` — which reach the client's methods and state *through the client*, so a caller that patches a client method is still obeyed. `Orchestre` (`orchestre/orchestre.py`) survives as the small holder of the one `GitTree` (`client.orchestre.git_tree`); it stays because callers reach the tree that way, and it is no longer described as a coordination layer. Read-only helpers live in `GitProbes`, `AuthFailureHints`, `MemoryFacts` and `MemoryChapters` (a memory chapter or State read from Git: its branch, its closed name, or the copy `ancestors` keeps); `DefaultMemory` (`default_memory.py`) makes, recognises and describes the local memory a workspace gets when its `.cgs` declares none: created lazily before the first State is written, no remote, on `MemoryRepository.branch`'s name, marked by a file inside the mount's own `.git`; `memory push` folds and commits into it but never pushes it (not even with a remote added by hand), and `memory adopt` is the only opt-in. `MemorySetup` (`memory_setup.py`) is its DEV counterpart: a DEV tree with no declared memory is flagged before each State, offered `memory setup` (create with the provider's tool, declare in the `.cgs`, adopt — stopping at the first failure), and warned when it cannot be asked; it never prompts itself. `workspace_locking.py` (`locks_writes`, `WRITING_METHODS`, `WRITING_WHEN`, `unlock_workspace`) wraps each writing client method in `WorkspaceLock` (and `verify`, only when `repair` is true), which is how the CLI and a Python caller share one lock. `CommandRunLogger`, `RuntimeStateStore` and the report values have files of their own. `orchestre/__init__.py` re-exports every name it always exported. `Installer` is the frontier: `initialise` is the nested install and `bootstrap` the standalone one (`AdditionalSpecs.md`, *The install frontier*), `initialise` taking a `.cgs` only and `bootstrap` a `.cgs` or a `.gts`, through one `_clone_pending`; `Installer._mark_twin` decides, once per install, whether the memory is a twin's (EnvConnect C8). Delegates to every module above rather than re-implementing them; still owns run logging and the `.lgr` register/sync ledger directly. A run's log no longer depends on that run writing a State: `CommandRunLogger.ensure_log_file` binds one on its own, which is what lets a *refused* command — a conflicting merge, which by definition writes no State — leave the record `autofix` later reads. `write_gts_snapshot` was the sole binder before, so the failing run was precisely the one that left no trace. Every command that moves `HEAD` writes a State, `merge` included: it reads the branch it is merging into once, up front, from `tree/git_tree_branch.py` (`merge b` is `merge b --into <the tree's branch>`), so the State and the log can both say what merged into what. `ReleaseCommands` (`release_commands.py`, ReleaseCommand) owns `release freeze`, `list` and `load`: it names the tag `<project-name>-<suffix>` (`--force-tag`'s name, else `VersionScheme.read`, else the next number), refuses a tag any writable repository holds before anything moves, has the root tagged last with an annotated tag whose subject carries the freeze message and whose body is one TOML document, the `[cgitsync_release]` table followed by the tables of the State of `project_tree(registry)` (the tree without its private repositories), written as a `.gts` writes them (`parse_release` also reads the 6.0.1 layout, the State as one string inside the table), lists releases from the ledger and the root's tags (fetching only `<project>-*` tags, nothing else), and loads one, or a State named by its full hash (EnvConnect D2), in place (a repository the tree lacks is cloned by `Installer.clone_recorded`, the pinned clone path; every recorded repository is then detached at its commit, through `BranchOperation.refresh_repo_after_checkout`; a tracked change refuses) or through `bootstrap` into a new workspace. A tree left detached, by a load or by `checkout <tag>`, leaves it by `checkout <branch>` or by `branch create <name>` then `checkout <name>`; `BranchOperation.refuse_unnamed_commits` makes `checkout` refuse, by name and before anything moves, to leave a commit made while detached that no branch, remote-tracking branch or tag names (`GitRunner.unnamed_head_commits`). `omniscience_commands.py` (`OmniscienceCommands`): `omniscience mount` (declare the shared repository in the `.cgs`, clone this project's branch or the index branch; refused in a USER tree) and `omniscience record` (build, from the committed memory, the record a State would register; writes nothing). Everything that writes to the register is a collaborator of its own, each a class, none forcing: `RegisterReader` (`omniscience_reader.py`, reads the register's branches from the mount's Git objects, never the worktree), `RegisterAppender` (`omniscience_appender.py`, the one fast-forward-only append with its retry), `GlobalCheckpoints` (`omniscience_checkpoints.py`, accepted records and the `_global` chain), `IntegrityControl` (`omniscience_control.py`, `omniscience register`) and `OmniscienceObserver` (`omniscience_observer.py`, `omniscience observe`). The query side only reads, and is a collaborator of its own: `Omniscience` (`omniscience.py`, the public API, `ComplexGitSyncClient.omniscience_get`/`branches`/`history`/`state`/`proof`/`verify`/`status`/`report`/`memory` mirror it one to one), with `RegisterView` (`omniscience_view.py`: the fetched register, its chain walked, a checkpoint's records and proofs, the register's own state) and `MemoryReading` (`omniscience_memory.py`: a registered `.memory` cloned to a temporary directory under `.cgitsync/`, checked against the record, removed). |
| `orchestre/op_boundary.py` | 3 | `Op`, the boundary of G: runs a routed client operation (writes, `fetch`) for an `internal` or `external` origin and returns `OP*` (`OpStar`), bounded by the level's four-bit PoE vector (`PoE`); `RoutedClient` is how the CLI enters it. No provider, no register write (OpBoundary). |
| `tree/config_document.py` / `tree/config_document_io.py` | 0, 1 | Format-neutral `ConfigDocument` base (pure) and its file-I/O mixin (Ring 1), shared by `CgsDocument`/`GtsDocument`. |
| `tree/master.py` | 1 | Workspace-local Git identity (`MasterConfig`) for ComplexGitSync's own automated commits; defaults to local git config, overridable/persisted per `CGSHOME` via `.cgitsync/master.toml` — not part of the `.cgs`/`.gts` project spec. |
| `json_render.py` | 0 | `JsonRender`: the shape of every machine-readable answer (`status --json`, `verify check --json`, and the error object a JSON-capable command prints when it fails), plus `SCHEMA_VERSION` and the serialiser. Defined once for all commands, never in `cli/`. Kept apart from `status_render.py` because a table column may be reworded and a JSON field may not — something is parsing it. Additive only: fields may be added, never repurposed or removed. |
| `cli/` | 4 | Argument/prompt collection only, including `exit_codes.py`; delegates all semantics downstream. `_shared.py` holds cross-command helpers; `minimalist.py`, `expert.py`, `configuration.py`, and `environment.py` own command groups; `memory_prompt.py` owns `memory setup` and the terminal-only offer after a recording command; `memory_asof.py` owns `memory as-of`; `branch_command.py` and `fetch_command.py` handle `branch` and `fetch`, registered from `expert.py`; `help_text.py` holds every help sentence and example, and `help_format.py` lays the help out and owns `cgitsync help [--all]` — help text is never added to a command module; `suggest.py` offers typo hints without rewriting arguments; `__init__.py` assembles the parser. `unlock.py` registers `unlock` (clears a stale workspace lock; loads no tree) and is listed under the Expert heading of `cgitsync help`; `omniscience_command.py` registers the `omniscience` group (`mount`, `record`, `register`, `observe`, and the nine query subcommands `get`, `branches`, `history`, `state`, `proof`, `verify`, `status`, `report`, `memory`, each with `--json`). `cgshome_guard.py` (`CgshomeGuard`) is the one thing here that decides rather than collects, because only the CLI knows where `CGSHOME` came from: a writing command (`WRITING_COMMANDS`, the client's `WRITING_METHODS` as the CLI spells them) is refused when `$CGSHOME` alone chose the workspace and the current directory is not inside it; `--search-dir`, an explicit snapshot and `unset CGSHOME` are never refused, and the Python API is unchanged. |
| `cli/encryption_notice.py` | 4 | After `bootstrap` or `initialise`, one line on stderr naming the repositories that are encrypted and locked (EncryptedRepos E2). `orchestre/status_crypt.py` is the `CRYPT` column of `status` as text, added only when a repository is encrypted, so the table of a tree with none is unchanged. |
| `orchestre/anonymous_install.py` | 3 | `AnonymousInstall`: the one place a `.cgs` becomes a tree (`registry`), so an anonymous project is named by its alias; `resolve` picks the first alias that is free or this project's in every shared (private, writable) remote, by `ls-remote` and one shallow fetch into a scratch directory, and `label` is what a shared register may call the workspace. `bootstrap`/`initialise` resolve; a plain load takes the first candidate. The tree's real root names stay in memory (they are its address) and `RegistryTranslator` writes the alias in a State; `GitTree.anonymous` and `claim` are recorded in the State's `[project]`, with `root_absolute_path` as `$CGSTREE` and no `source_cgs_path`. `orchestre/anonymise.py` (`Anonymise`, `cli/anonymise_command.py`) is the migration: alias branches at the same commits with their claim, pushed; old ones deleted only on `--delete-old` and a confirmation per branch. |
| `orchestre/running_install.py` | 3 | `RunningInstall` (NestedInstall N1): a declared entry that holds the running ComplexGitSync, found by the package's own directory lying inside the entry's destination, is adopted by `initialise` and never deleted, re-cloned or moved. `adopt` takes the entries `_clone_pending` is about to clone and returns the rest: it checks the clone's `origin` against the declared repository by `owner/repo` (`tail`, however it is spelled), refuses a different one by name before anything is deleted, records its branch, commit and state like a clone would, logs `running_installation_adopted`, and warns with the `git checkout` line when its branch is not the one the tree derives. It writes nothing to the disk. An entry pinned to a tag (`targets_tag`) is measured by commit: on target when HEAD is the commit `entry.pinned_tag` peels to (READY), otherwise FALLBACK_READY with `git checkout <tag>` in the warning (TagPin T4). |

### Stray repository guard, the frozen interface

*Frozen 2026-12-04 by the CommitIntegrity orchestrator (wave W0), before lanes GUARD and STATUS start. A change to it is the
orchestrator's, never a lane's.*

```python
# tree/operations/stray_repository_guard.py        Ring 2, shaped like EncryptionGuard and AddressGuard
class StrayRepositoryGuard:
    @staticmethod
    def assert_no_stray_repository(
        tree: WorkingGitTree, git_runner: GitRunner, *,
        operation_name: str,             # "commit" or "freeze_release"
        scope: RepoScope = RepoScope.ALL,
        staging: bool,                   # True: about to run git_runner.stage_all (cases 1 and 2); False: --no-stage (case 1 only)
    ) -> None: ...                       # raises GitSyncError(Preflight._format_preflight_error(operation_name, blocking, []))

    @staticmethod
    def diagnostics(
        tree: WorkingGitTree, git_runner: GitRunner, *, scope: RepoScope,
    ) -> list[PreflightDiagnostic]: ...  # staging is always assumed True: the report is what a full commit would refuse

    @staticmethod
    def status_lines(client: Any) -> list[str]: ...  # one 'warning: stray repository in <repo_name>: <message>' per finding; [] on GitSyncError
```

*Amended 2026-12-04 (owner decisions after W1).* `status_lines(client)` lives in the guard module and `reporting.py`
only calls it (`lines.extend(StrayRepositoryGuard.status_lines(self.client))`), so `reporting.py` stays at its ceiling. The
guard also runs in `CommitOperation.add_tree` when `paths is None`, with `operation_name="add"` and `staging=True`,
before `git_runner.stage_all`, so `release freeze` refuses before staging anything. The owner raised two ceilings and no
other: `tree/operations/commit.py` loc 151, `tree/operations/push.py` loc 297.

- **Findings.** For each repository of `iter_tree_leaf_first(tree, scope)`, in that order, one `PreflightDiagnostic` per
  stray path, `repo_name = repo.name`. Case 1: an index entry of mode `160000` whose path the repository's own `.gitmodules`
  does not declare. Case 2 (only when staging, and always in `diagnostics`): an untracked, not-ignored directory holding a
  `.git` (file or directory). A directory that is a declared submodule, and a path inside another stray one, is not
  reported twice. Reads through `git_runner._query` only (`ls-files --stage`, `ls-files --others --exclude-standard
  --directory`, `config --file .gitmodules --get-regexp path`); a `_query` that fails is a refusal, as in `AddressGuard`.
- **Severity.** Always `PreflightSeverity.BLOCKING_ERROR`, in `assert_no_stray_repository` and in `diagnostics`. `status`
  does not take the severity: it prints every finding as a warning (below), and `errors` never counts it (CD3).
- **Operations.** `assert_no_stray_repository` runs on every `commit`, `--human` included, and in `release freeze`
  (`PushOperation._prepare_release`) and in `CommitOperation.add_tree` (`operation_name="add"`, only when `paths is None`), before `git_runner.stage_all`, so a refusal stages and commits nothing in any
  repository. `push` never calls it (CD1). It has no parameter, option or environment variable that skips it.
- **Wording of a finding** (`message`, one sentence group, no quote character other than the single quotes around the
  command, as `EncryptionGuard` does; `<path>` is relative to the repository, with `/`):

  | Case | Message |
  |---|---|
  | gitlink, not declared | `<path> is recorded as a repository (gitlink) in <repo>, but its .gitmodules does not declare it. Run 'git rm --cached <path>' in <repo>, then ignore the path or remove the directory.` |
  | gitlink, a repository the `.cgs` declares | `<path> is recorded as a repository (gitlink) in <repo>, but the .cgs declares it as a nested repository: <repo>'s .gitignore lacks the line '/<path>/'. Run 'git rm --cached <path>' in <repo>, then add '/<path>/' to its .gitignore.` |
  | untracked repository | `<path> holds a repository that git add --all would record as a gitlink in <repo>. Ignore it: add '/<path>/' to <repo>'s .gitignore; or move it out.` |
  | untracked worktree (the `.git` is a file starting `gitdir:` into a `worktrees/` directory) | `<path> is a git worktree inside <repo>, and git add --all would record it as a gitlink. Run 'git worktree remove <path>' in <repo>.` |

  A message names the repository, the path and the command that settles it, and never a bypass (no `--human`, no
  `--force`, no option). The error is `Preflight._format_preflight_error(operation_name, blocking, [])`, as the other guards
  raise it.
- **How `status` prints it** (STATUS lane, `orchestre/reporting.py`, `ReportRenderer.status`). After the branch findings and
  `NestedHint.status_lines` and before the `PendingSelfHistory` note, one line per finding:
  `warning: stray repository in <repo_name>: <message>`, produced by `StrayRepositoryGuard.status_lines(self.client)`
  (which calls `diagnostics(..., scope=RepoScope.ALL)` once and ignores the severity). A `GitSyncError` or an empty tree gives no line, as `_findings` does. `summary
  ... errors=` is unchanged: the lines are not rows and do not enter `counts`. STATUS imports the guard and owns none of
  it; while GUARD is unmerged, its worktree stubs `status_lines`.


`__init__.py` and `__main__.py` are out of scope for this audit (public
re-exports and the module entry-point shim respectively) — they carry no
`.cgs`/provider/runtime boundary logic of their own. `L0.py` no longer
exists — its TIME-L0 anchor generation was absorbed into `ledger_entry.py`
with an injectable clock (Wave 1).

The `.cgs` dependency path is:

```text
CLI values --------> ComplexGitSyncClient.configure() <-------- Python caller
              \                   |
               \-----------> tree/master.py
                                  |
.cgs TOML ----------------> tree/cgs_format.py <----> tree/config_document.py / tree/config_document_io.py
                                  |          \---> git_repo/git_branch.py (Ring 0: which branch,
                                  |                 and why -- the only fallback chain)
                              CgsDocument
                                  |
                                GitTree
                                  |
                              orchestre/ ---------> tree/registry.py (Ring 2: .cgs/.gts <-> WorkingGitTree)
                                  |            \---> tree/operations/ (Ring 2: Tier 2 actions)
                                  |            \---> tree/git_tree_branch.py (Ring 2: which branch the
                                  |                  tree is on, and who follows it -- asks
                                  |                  git_repo/git_branch.py for every rule)
                                  |            \---> tree/discovery.py, tree/paths.py, tree/memory/,
                                  |                  tree/settings.py, status_render.py
                                  |                  (Ring 1/0: delegated concerns)
                                  |            \---> git_repo/git_branch.py (Ring 0: the same resolver
                                  |                  registry/operations/discovery/git_tree call)
                                  |
                        GitRepo / git_repo/git_runner.py (Ring 2: the sole subprocess boundary)
```

`tree/cgs_format.py` is deterministic and offline at its Ring-0 core. It does not
import `subprocess`, run Git, resolve remote references, or check repository
existence. Constructing a `GitRepo`, `RepoAddress`, `GitTree`, or
`CgsDocument` has no remote side effects. (Its `ConfigDocumentIOMixin`-derived
`from_toml`/`to_toml` methods do real file I/O — that boundary is now
explicit via the Ring-1-adapter co-location noted in the table above, not
implicit in an otherwise "pure" module.)

### Architecture rules that bind every change

Update this section's responsibility table and dependency-path diagram
whenever a task adds, removes, or moves module responsibility (new module,
changed delegation, changed boundary) — before committing, as part of that
task's change, not as a separate follow-up. Which ring a module sits in is
the table in *Ring model and import rules*, below.

Data flow: `CLI / Python caller → ComplexGitSyncClient.configure() → tree/cgs_format.py → CgsDocument → GitTree → orchestre/ → tree/registry.py / tree/operations/ → GitRepo / git_repo/git_runner.py`.

`parse_repo_id()` in `tree/cgs_format.py` is the *only* repo-identifier parser —
don't add another one in `cli/`, `tree/git_tree.py`, `git_repo/git_repo.py`, or
`orchestre.py`. The same rule holds for branches: `git_repo/git_branch.py` is the
*only* implementation of the `.cgs` branch fallback chain and of the
privacy rule — it was six private copies across five modules before that
module existed. And for a project's identity: `GitTree.project_name` is the
*only* source of its name (never a repository's own `project_name`, never a
document's field read on its own), and `OperatingSpace` is the *only* place
`os_id` and a tree's `H_GITTREE` are asked for (`MerkleRoot` computes them) and the only home of a git
operation on a READY tree. Keep parsing/validation offline-safe; only explicit runtime
Git operations may touch the network.

**The CLI mirrors the Python API, one way** (owner, 2026-10-27, Minimalism D2).
Every CLI command has a `ComplexGitSyncClient` method carrying all its semantics:
implement the method, then wire a thin `_handle_*` → `_execute_*` pair in the
owning `cli/<group>.py` module (per the Minimalist/Expert/Configuration grouping
`cgitsync --help` and the user guide show) that collects arguments, calls that one
method, and prints. A command with logic of its own, or with no client method,
breaks the mirror. The reverse is not required: a client method may have no command,
and is then the surface of a Python caller or of gx4g, not of an end user (the CLI is
attack surface, and is kept to the minimum). `cli/` must never touch `subprocess`/Git or parse repository
identifiers. Every new command follows `DevSpecs.md`'s *CLI Grammar*
(subcommands are plain words, `--` is only an option), which
`tests/unit/test_cli_grammar.py` checks on the real parser.

**The minimal surface (owner, short ticket `minimalism`, 2026-10-27).** The
CLI is attack surface, and it is kept to the minimum that sits at the
interfaces between rings. In the owner's model:
- gx4g is the universal API gate, the outer ring;
- `cgitsync` is the tree operator, an executor;
- `ComplexGitSyncClient` is the gate of GitTree;
- `WorkingGitTree` is the Operating Space;
- `.cgs` is the API of USER (ring 3 ↔ 4), `.gts` the API of DEV (ring 2 ↔ 3),
  and `OperatingSpace` the API of OPX, the operating system (owner, 2026-10-27): the
  interface between the file tree (ring 1) and the Git actions (ring 2). The code
  consumes it from ring 3 today, a deviation SrcLayout and CliReduction correct;
- *(short ticket `gitRepo`)* `GitRepo` is the dependency, "a specific Graph
  for GX4G", that provides Graph and GitRepo. `cgitsync` mounts it as a
  GitTree, protected through the Merkle tree that is never exposed.
  Omniscience synthesises it with hash256(MerkleRoot), and gx4g holds the
  register and the provider API. The SrcLayout ticket splits `src/` into
  `GitRepo/`, `Merkle/`, `Tree/` and `OperatingSpace/`, and `GitRepo/`
  imports nothing back.

The Minimalism ticket maps every class, method and command against that
model. Four rules bind every change from now on:
- **A call to a Git host's API is gx4g's privilege**, read or write.
  `cgitsync` adds none. The existing ones are the `repo create` that
  `provider.creation_plan` builds (which `memory setup` reuses) and
  `TreeObserver`'s sign-in probe. They are listed for ProviderMigration and
  leave once gx4g offers each. Git itself (clone, fetch, push) stays
  `cgitsync`'s: that is executing.
- **Omniscience is gx4g's, all of it** *(`gitRepo`; Minimalism D7, owner,
  2026-10-27)*. *The gate owns only Omniscience; the other registers stay in the
  protected project.* gx4g holds the register: it writes it and answers every read.
  `cgitsync` produces what is written (a State's record, a dead-branch finding), adds
  no write path and no read, and its existing `omniscience` commands other than
  `record` (*Appending to the register*, *Asking the register*) stay only until
  ProviderMigration.
- **`cgitsync` runs with no gx4g, and keeps its own registers.** The ledger, the
  memory and the self-history are the project's, local first. A command stays when
  `cgitsync` needs it to run standalone (`memory *`, `branch create`, `release *`),
  and only what gx4g owns leaves (Minimalism D1, *the autonomous rule*).
- **No command or public client method is added without a row in
  Minimalism's map** that says which ring interface it lands on.
- **The Merkle tree is never materialised, and every hash is its door's**
  *(Minimalism D3, D4, owner, 2026-10-27)*. Every hash is computed by one class,
  `MerkleRoot` (`merkle/merkle_root.py`, landed 8.0.1): the State hashes, the ledger
  chain and the content hashes of the commit log, the Environment, the agent contract
  and the self-history. It hands out roots and verdicts, never an inner node, and an
  audit path counts as a node: an `InclusionProof` keeps its path private (it is not a
  dataclass, has `__slots__` and no `__dict__`, so `asdict` refuses it) and
  `omniscience proof` no longer prints one. Hashes are immaterial frontiers held to
  the test **LEFT = RIGHT** bit for bit (the hash computed from the structure in
  memory equals the one recomputed from its materialised form: `.gts`, disk,
  remote), in `tests/unit/test_merkle_root.py`. The `merkle/` folder imports nothing
  of the package. Two local hashes stay outside it because they name and prove
  nothing recorded: a tie-break among candidate paths (`git_tree`) and a cache key
  (`orchestre/runtime_state_store`); a test names them, so a third fails.

## Ring model and import rules

Added by `.agent/.local/.dev/DevTickets/archive/20260828_Isolation_DevPlanTicket.md` (P6) once the
isolation work gave the package enough real modules for these rules to be
checkable rather than aspirational. See `.agent/.local/.dev/DevTickets/archive/20260828_Isolation_DevPlanTicket.md` for
the full design rationale; this section is the enforced-in-practice
summary, and the authoritative source the rest of the docs (`CLAUDE.md`,
`docs/DevGuide/architecture.md`) point back to.

### The ring table

Imports flow downward only — a module may import from a lower-numbered
ring, never a higher one.

| Ring | Modules |
|---|---|
| 4 — ADAPTER | `cli/` package (`_shared.py`, `minimalist.py`, `expert.py`, `configuration.py`, `environment.py`, `suggest.py`, `__init__.py` assembling them) |
| 3 — ORCHESTRATION | `orchestre/` package (`client.py`: `ComplexGitSyncClient`; the collaborators it delegates to; `orchestre.py`: `Orchestre`) |
| 2 — GIT PROCESS | `git_repo/git_runner.py` (sole `subprocess` importer), `tree/mount_denial.py`, `git_repo/clone_guard.py`, `git_repo/same_name_remote.py`, `git_repo/git_crypt.py`, `tree/git_tree_branch.py`, `operating_space/operating_space.py`, `tree/operations/`, `tree/autofix/`, `tree/registry.py`, `tree/toolchain.py`, `tree/tree_env.py` |
| 1 — FILESYSTEM | `omniscience/omniscience_repository.py`, `tree/nested_hint.py`, `tree/mount_guard.py`, `tree/paths.py`, `tree/commit_message.py` (reads `pyproject.toml`; the commit-message rule), `tree/version_scheme.py` (reads `pixi.toml`; the project's version), `tree/ticket_gate.py` (reads `DevTickets/archive/` and self-history; the pair rule's gate), `tree/human_override.py` (one constant), `universal_clock.py` (sole reader of the real wall clock/PID/entropy source — see `.agent/.local/.dev/DevTickets/archive/20260920_UniversalClock_DevPlanTicket.md`), `tree/memory/` (`states`, `environment`, `agent_contract`, `self_history`, `ledger_entry`, `ledger_store`, `commit_log`, `integrity`, `store`, `repository`), `tree/settings.py`, `tree/snapshot_resolver.py`, `tree/discovery.py`, `tree/master.py`, `tree/git_tree.py` (`.gitignore` writes) |
| 0 — PURE / OFFLINE | `errors.py`, `omniscience/omniscience_answer.py`, `git_repo/git_repo.py`, `git_repo/git_branch.py`, `git_repo/branch_spelling.py`, `git_repo/provider.py`, `tree/environment_spec.py`, `ledger_entry.py`, `integrity.py`, `merkle/` (`merkle_root.py`), `omniscience/omniscience_record.py`, `omniscience/omniscience_observation.py`, `omniscience/omniscience_completeness.py`, `omniscience/global_index.py`, `json_render.py`, `status_render.py`, plus the Ring-0 core of `tree/config_document.py`/`tree/cgs_format.py`/`tree/gts_document.py` (each also carries a Ring-1 I/O adapter for real call-site compatibility — see those modules' own docstrings) |

### The five import rules (machine-checked)

1. **No upward imports.** Ring *n* imports from rings `< n` only.
2. **`import subprocess` appears in exactly one module** — `git_repo/git_runner.py`.
3. **Ring 0 performs no I/O at all** — no `subprocess`, no `open()`, no
   `pathlib` writes, no `os.environ`, no clock reads. Enforced for modules
   listed in `scripts/ceiling_baseline.json`'s `ring0_modules` by
   `pixi run check-ceilings`; extend that list as more modules earn it.
4. **Ring 1 performs no `subprocess`.** Filesystem only.
5. **`datetime.now`/`datetime.utcnow`/`time.time_ns`/`os.getpid`/
   `secrets.token_hex` appear in exactly one module** — `universal_clock.py`
   (Ring 1), which defines `ClockProtocol` and `SystemClock`, the real
   implementation. Every other module injects a `ClockProtocol` rather than
   reading the wall clock, PID or entropy source itself — the same shape as
   rule 2, and enforced the same way, unconditionally, by
   `pixi run check-ceilings` (not tied to a declared subset the way rule 3
   is). `tree/memory/ledger_entry.py` keeps a structurally identical
   `ClockProtocol` of its own — Ring 0 must be self-contained, so it cannot
   import Ring 1's — which Python's structural typing makes interchangeable
   with the canonical one at every call site. See
   `.agent/.local/.dev/DevTickets/archive/20260920_UniversalClock_DevPlanTicket.md`.

### Ceilings

`scripts/check_module_ceilings.py` (`pixi run check-ceilings`) enforces a
**ratchet, not a fixed number**: a module may never grow past its recorded
baseline in `scripts/ceiling_baseline.json`; it may always shrink one.

**Raising a baseline is the owner's call, never the implementer's.** When a
change genuinely needs room, report that and ask — do not contort code to
fit, and do not raise the number quietly. The owner granted such a raise on
2026-09-06, with a standing allowance of roughly 1000 LOC per module where a
change needs it, on the grounds that the project is already held by many
other invariants. That allowance is a ceiling to ask against, not a target
to fill: the ratchet still tightens automatically every time a module
shrinks, and `--write-baseline` records both directions at once. On 2026-09-30 the owner also approved the internal-import raises
UserDevProfile needed (`orchestre/client.py` 57, `cli/expert.py` 33,
`orchestre/memory_commands.py` 50, `cli/_shared.py` 23): import counts are
not covered by the standing allowance and are asked for each time. On 2026-12-02 the owner approved SharedMainBranch's raises, each to its measured value, with no import or public-symbol change: `git_repo/git_branch.py` 491 → 500 (D and the shared rule), `tree/git_tree_branch.py` 446 → 469 (D passed down the parents, the nested `.cgs`'s default), `orchestre/reporting.py` 304 → 306 and `tree/discovery.py` 241 → 242; the rest is in the new modules `tree/old_main_line.py` and `tree/branch_clash.py`. On 2026-11-27 the owner approved MergeDataEncrypt's raises, each to its measured value, where the `data-encrypt` line and `HT-BETA` both grew the same files: `orchestre/client.py` 1423, `orchestre/installer.py` 746, `orchestre/reporting.py` 297, `tree/cgs_format.py` 686 and `tree/registry.py` 475. On 2026-11-11 the owner approved TreeVersion's raises: +11 LOC in `orchestre/client.py` (1418), +4 LOC in `cli/__init__.py` (97), and one public symbol in `git_repo/git_branch.py` (21, `foreign_tool`), and the `run_tool` site of `tree/operations/version.py` in the Minimalism map's provider snapshot (`pixi`, a tool, never a provider). On 2026-11-11 the owner approved LinkAtCGS §8's raise: +2 LOC in `cli/__init__.py` (99), the call of `ConsoleEncoding` (`cli/console.py`) at the console-script entry point. On 2026-10-13 the owner approved DroppedTicketGate's raise: +17 LOC in `tree/ticket_gate.py`; no import-count or public-symbol change. On 2026-10-13 the owner approved AutofixBlindSpot's raises: +7 LOC in `tree/autofix/base.py`, +33 in `tree/autofix/repair_from_cli.py` and +16 in `git_repo/git_runner.py`, and the new module `tree/autofix/repair_commit_message.py` (56 lines, one public symbol); and the import counts `tree/autofix/repair_from_cli.py` 9 → 12 and `tree/autofix/base.py` 2 → 3 (the second approved after a hand-check missed it), 3 for the new module. On 2026-10-13 the owner also approved DevOnlyClosure's raises: +14 LOC in `tree/git_tree.py` (`require_dev`), +2 in `cli/expert.py` and +2 in `orchestre/tree_commands.py`; no import-count or public-symbol change. On 2026-10-13 the owner approved ReleaseErgonomy's raises, inside the standing allowance: +33 LOC and one public symbol (`ReleaseLoad`) in `orchestre/release_commands.py`, +20 in `orchestre/installer.py` (`clone_recorded`), +17 in `tree/operations/branch.py` (`refuse_unnamed_commits`), +19 in `cli/release_command.py`, +9 in `git_repo/git_runner.py` (`unnamed_head_commits`), +6 in `cli/_shared.py` (`_print_workspace_instructions`) and +1 in `orchestre/client.py`; and, approved after the orchestrator found them (the owner had been told there would be none), the import counts `cli/release_command.py` 8 → 11, `cli/minimalist.py` 15 → 16 and `orchestre/client.py` 62 → 63. On 2026-10-09 the owner approved ReleaseCommand's LOC raises: `git_repo/git_runner.py`, `tree/operations/push.py`, `orchestre/client.py`, `cli/help_text.py`, `tree/commit_message.py`, `tree/git_tree.py` and `cli/suggest.py`, by what the release command adds, with `orchestre/memory_commands.py` and `cli/minimalist.py` locked at their new, lower size. On 2026-10-01 the owner also approved +1 import for each of `cli/expert.py`, `cli/minimalist.py`, `cli/environment.py`, `cli/memory_prompt.py` and `cli/__init__.py` (HelpErgonomy: the shared help text and the help layout). Also on 2026-10-01: +1 import for `orchestre/memory_commands.py` (`tree/memory/as_of.py`) and for `cli/expert.py` (`cli/memory_asof.py`) (AsOfRetrieval). Also on 2026-10-01, on the condition that the change keeps to the class-only domain logic behind one universal CLI (it does): the owner approved the baseline raise `branch --list` needed (BranchList) — roughly +9 LOC in `git_repo/git_runner.py` and `tree/git_tree.py`, +28 in `tree/operations/branch.py`, +4 in `tree/operations/__init__.py` and `orchestre/client.py`, +11 in `orchestre/tree_commands.py`, and one public symbol each in `tree/operations/branch.py` and `tree/operations/__init__.py` (`RepoBranches`). The CLI half went into its own `cli/branch_command.py`, which took `branch` out of `cli/expert.py` and shrank it. Also on 2026-10-02 the owner approved the baseline raise ProjectBranchList needed: roughly +85 LOC and one public symbol (`ProjectBranch`) in `tree/git_tree_branch.py`, +10 LOC and one public symbol (`closed_branch_origin`) in `git_repo/git_branch.py`, +14 in `git_repo/git_runner.py`, +33 in `cli/branch_command.py`, +9 in `orchestre/tree_commands.py`, +3 in `orchestre/client.py` and +5 in `cli/expert.py`. The same day the owner approved +3 in `orchestre/client.py` and +5 in `orchestre/tree_commands.py` for `tree_branch_label()`, the client method that lets `branch --list` print `cgitsync_branch=detached`. Also approved: +1 LOC and one public symbol in `status_render.py`, `_tree_branch_label` made public as `tree_branch_label` so `orchestre/tree_commands.py` no longer imports a private name. Also on 2026-10-02 the owner approved the raise TreeFetch needed for `cgitsync fetch`: +8 LOC in `cli/expert.py`, +12 in `git_repo/git_runner.py` (the `prune` flag), +6 LOC and one public symbol (`fetch_tree`) in `tree/operations/__init__.py`, +9 in `orchestre/tree_commands.py`, +3 in `orchestre/client.py` and +1 in `cli/help_text.py`; the rest is in the new `tree/operations/fetch.py` and `cli/fetch_command.py`. The import counts that raise needed were approved the same day: `cli/expert.py` 36 → 37 (`cli/fetch_command.py`), `tree/operations/__init__.py` 17 → 18 (`tree/operations/fetch.py`) and `orchestre/tree_commands.py` 26 → 28 (`fetch_tree` and `RepoOutcome`). The same day, folding the review's three fetch findings into 3.14.0 (a `failed` flag on `RepoOutcome` instead of matching message text, a one-line failure reason, and a raised error so a failed fetch leaves a run log), the owner approved +3 LOC in `cli/fetch_command.py`, +1 in `tree/operations/fetch.py` and +4 in `tree/operations/outcome.py`. Also on 2026-10-02, for RuleConformity B1 and B2, the owner approved +19 LOC in `git_repo/git_runner.py` (`merge`'s `allow_unrelated` and identity, `remove_remote`, the `scratch_directory` seam), +3 in `tree/memory/ledger_store.py`, +5 in `universal_clock.py`, +8 in `orchestre/default_memory.py` and +61 in `orchestre/memory_commands.py` (adopt keeps the local history, joins by merge and rolls back a refused adoption). Also on 2026-10-02, for TmpBranchClosure WP2 (`close-branch` closes a project branch per repository), the owner approved +18 LOC in `tree/operations/branch.py`. Also on 2026-10-02, for CliGrammar (the CLI grammar respelling), the owner approved +22 LOC in `cli/expert.py`, +9 in `cli/help_text.py`, +20 LOC and one public symbol (`subcommands_line`) in `cli/suggest.py`, and +1 in `cli/environment.py`. Also on 2026-10-02, for TmpBranchClosure WP5 (the `pull-force` guard and the stash), the owner approved +27 LOC in `git_repo/git_runner.py` (`commits_force_pull_would_drop`, the guard and the stash in `force_pull`, net of removing `reset_hard`) and +32 in `tree/operations/restart.py` (the whole-tree check before any change, and the warning). Also on 2026-10-02, for BranchAncestors, the owner approved the LOC raise it needed, inside the standing allowance: +105 in `git_repo/git_runner.py` (the `ancestors` primitives: `create_root_commit`, `commit_keeping_tree`, `update_branch`, `delete_local_branch`, `exclusive_commits` and their kin), +157 in `orchestre/tree_commands.py`, +62 in `orchestre/memory_commands.py`, +62 in `cli/branch_command.py`, +47 in `cli/expert.py`, +32 in `tree/memory/ledger_entry.py`, +23 in `tree/operations/branch.py`, +22 in `tree/memory/integrity.py`, +14 in `orchestre/client.py`, and under +10 each in `tree/autofix/repair_divergent_user.py`, `cli/help_text.py`, `cli/memory_asof.py`, `git_repo/git_branch.py`, `tree/memory/__init__.py`, `tree/memory/ledger_store.py`, `tree/operations/__init__.py` and `orchestre/document_loader.py`; one public symbol each in `git_repo/git_branch.py` (`ANCESTORS_BRANCH`), `tree/memory/ledger_entry.py` (`Relocation`) and `cli/branch_command.py` (`print_ancestry`); and the two new modules `tree/operations/ancestors.py` and `orchestre/memory_chapters.py`. The same day the owner approved the import counts it needed: `orchestre/tree_commands.py` 28 → 35, `orchestre/memory_commands.py` 51 → 54, `tree/operations/__init__.py` 18 → 20, `tree/operations/branch.py` 17 → 19, `orchestre/client.py` 59 → 61, `cli/branch_command.py` 6 → 8, and +1 each in `cli/expert.py`, `tree/memory/__init__.py`, `tree/memory/integrity.py`, `tree/memory/ledger_store.py`, `orchestre/document_loader.py` and `tree/autofix/repair_divergent_user.py`; 12 for `tree/operations/ancestors.py` and 7 for `orchestre/memory_chapters.py`. After the independent review the same day, the owner approved the follow-up fixes' raise: +40 LOC in `orchestre/memory_chapters.py` (resolving a chapter by the ledger's recorded `to` address), +15 in `tree/operations/ancestors.py` (origin re-checked before a delete), +8 in `git_repo/git_runner.py` (`remote_branch_sha`) and +4 in `cli/branch_command.py`; imports `orchestre/memory_chapters.py` 7 → 10 and `cli/branch_command.py` 8 → 9. On 2026-10-07 the owner approved the raise BootstrapLanding needed, inside the standing allowance: +22 LOC in `tree/paths.py` (`resolve_source_project_name`, the one-segment name check), +7 in `orchestre/installer.py` and +1 in `orchestre/client.py`; no import or public-symbol increase. The same day the owner approved the raise DiscoverWriteRoot needed: +3 LOC in `orchestre/discovery_commands.py` (a relative `--write` resolved inside ROOT) and +4 in `orchestre/reports.py` (`DiscoverReport.written_to`); no import or public-symbol increase. Also on 2026-10-07, for FallbackMain's follow-up, the owner approved +3 LOC in `tree/cgs_format.py` and +1 in `git_repo/git_branch.py` (code no longer squeezed to fit, and the chain drawn as a target chain and a fallback chain); no import or public-symbol increase. On 2026-10-16 the owner approved improve-tuto's raise: +31 LOC in `git_repo/git_runner.py` (+30, then +1 for the orchestrator's `git show` exit-code check) (`_checkout_past_twins`); no import-count or public-symbol change. On 2026-11-23 the owner approved RootBareBranch's raise: +1 LOC in `tree/operations/branch.py` (609 → 610, `validate_branch_topology` measures a project repository against its own derived branch) and +1 LOC in `cli/memory_prompt.py` (141 → 142, `info:` instead of `warning:` in a USER tree); no import-count or public-symbol change. On 2026-11-23 the owner approved ParentBranch's LOC raises: `git_repo/git_branch.py` 469 → 491, `orchestre/installer.py` 715 → 745, `tree/git_tree_branch.py` 439 → 446, `orchestre/reporting.py` 288 → 291, `tree/discovery.py` 236 → 239 and `orchestre/client.py` 1418 → 1419 and `orchestre/gitignore_sync.py` 162 → 171 (a Parent on its fallback is not committed to by `--commit-gitignore`); no import-count or public-symbol change. On 2026-11-04 the owner approved BehindGate's raises: `git_repo/git_branch.py` 445 → 469 LOC and 18 → 20 public symbols (`LEVEL_FALLBACK`, `behind_gate`), `tree/git_tree_branch.py` 413 → 439, `tree/operations/restart.py` 309 → 313, `cli/memory_prompt.py` 138 → 141, `orchestre/client.py` 1404 → 1407 and `tree/operations/branch.py` 608 → 609; no import-count change. On 2026-10-16 the owner approved WindowsCompatibility's raises: +9 LOC in `tree/settings.py` (`home_directory`), +1 LOC and one import (6 → 7, `tree/settings.py`) in `tree/paths.py`, which drops its own copy of the `~/.cgs` rule, and +2 LOC in `orchestre/client.py` (`os` and `stat`, for a read-only-aware `rmtree`); no public-symbol change, and none in `git_repo/git_runner.py`.
Directional targets, for context: ≤500 LOC hard / ≤350 target per module,
≤7 public symbols, ≤6 internal imports. Cyclomatic complexity is enforced
separately and absolutely via `ruff`'s `C90` selector (`pyproject.toml`,
max 12) — a handful of pre-existing functions carry a documented
`# noqa: C901` (search the codebase for "Pre-existing complexity debt");
new code has no such exemption. On 2026-10-28 the owner approved IntegrityMount's raise, so that no line is joined to fit: `orchestre/discovery_commands.py` 671 → 678, `orchestre/tree_commands.py` 1071 → 1075, `tree/discovery.py` 231 → 236, `tree/git_tree_branch.py` 411 → 413, `tree/operations/merge.py` 513 → 514. On 2026-10-29 the owner approved OpBoundary's raise: `cli/_shared.py` 611 → 612, `omniscience/omniscience_record.py` 183 → 188. On 2026-10-29 the owner approved LinkAtCGS's raise: `git_repo/git_branch.py` 444 → 445.

### Docstring contracts

Every module in `src/ComplexGitSync/` should open with:

```python
"""module_name — one-line summary.

Ring: <0-4> (why, if not obvious)
Contract: what this module guarantees, in one or two sentences.
Imports: comma-separated internal modules, or "none"
"""
```

`scripts/check_module_ceilings.py` cross-checks the declared `Imports:`
list against the module's real `from .x import ...` statements when both
are non-trivial — keep them in sync rather than let the header rot.

### Spec tree

The rule — the two levels, the digest, the manifest and the check — is
[SpecTree.md](../../.distant/dev-sync/SpecTree.md), in `DevSpec`. This
section says only how this project's script applies it.

`scripts/spec_tree.py` (`pixi run check-spectree`, and folded into
`pixi run test` via `tests/unit/test_spec_tree.py` the same way
`check_module_ceilings.py` is) applies the ceiling ratchet's own idea —
"checked in CI, not trusted by eye" — to the spec documents themselves
rather than to `src/`:

- **The graph.** Nodes are `DECLARED_SPEC_FILES`, read from
  [AgenticManifest.md](AgenticManifest.md) — the one hand-written list of
  the mounts under `.agent/` and their spec documents — not a glob over every
  `.md` under `.agent/` (that would pull in a mounted documentation
  repository's own theme docs and every planning ticket). Edges are markdown
  links, resolved relative to the linking file, plus backtick-quoted bare
  filenames resolved only against a same-directory sibling (the real gap the
  SpecTree ticket found: `CLAUDE.md`'s own `AGENT.md` mention has no
  markdown link at all).
- **`--check`.** Fails on a broken link whose *source* this project can
  edit; on any declared spec unreachable from `CLAUDE.md` by any chain of
  edges (an orphan); on a manifest that disagrees with the developer
  `.cgs`'s mounts; and on a local spec whose level in the manifest
  contradicts its `*Fills in:*` line (or the missing one). A broken link
  sourced from `.agent/.distant/` (shared, read-only) is reported, never a
  failure: this project cannot fix another repository's own prose.
- **`--check-digest`.** Verifies every citation in `digest.md`
  (`.agent/.local/.localSpec/digest.md`) still resolves inside the reachable
  graph, and that every declared spec is cited or exempt with a reason. It
  cannot verify a line still says what its source currently says, which
  stays that file's own editorial upkeep.
- **`pixi run check-ceilings`** also checks every `.agent/` path cited in
  `src/` and `scripts/` and every `DevTickets/` path cited in `tests/`: a
  path that does not exist, or an open ticket cited by path, fails, and a
  mount that is not checked out is skipped. It also checks the relative
  links inside the open tickets and `DevTickets/README.md`.

### Commit discipline

One concern per commit — `DELETE`/`MOVE`/`CHANGE` never mixed in the same
commit. This is the same discipline
`.agent/.local/.dev/DevTickets/archive/20260826_Deletion_DevPlanTicket.md` and
`.agent/.local/.dev/DevTickets/archive/20260828_CleanupPass2_DevPlanTicket.md` used successfully; the isolation
work continues it. A commit that both deletes duplicated code from
`orchestre.py`/`cli/` and authors a brand-new module is two concerns —
split it.

### The hard prohibitions

> **Never hand-edit anything under `.cgitsync/`.** If a workspace's state
> looks wrong, fix it by running the normal lifecycle commands again, or —
> once wired into real use — `cgitsync verify repair`, which only ever
> repairs the `HEAD` cache and never rewrites or deletes a ledger entry.
> An agent that corrupts `.cgitsync/` by hand and doesn't notice is the
> realistic worst case in this workflow.

> **ComplexGitSync rewrites nothing** (owner, 2026-10-02, in force until
> the owner lifts it). No command, `autofix` included, changes a commit
> that already exists: not its message, content, author or place in
> history. That rules out `git commit --amend`, rebase, squash,
> cherry-picking to replace, `filter-branch`/`filter-repo`, and resetting
> a pushed branch to drop commits. It never force-pushes. A commit
> message is a security and integrity record: once made, only its author
> changes it, by hand, outside ComplexGitSync. This holds even when the
> owner hands over a corrected message, and even for a commit no remote
> has seen. An agent must not plan, build or run such a step, and a
> ticket that asks for one is wrong and goes back to the owner.

**What `autofix` is for.** It eases the merge procedure, which is always
the complex one: it reads the error a failed merge or pull left, says
which repositories and paths are in the way, and repairs only by *adding*
a commit. That means a merge commit, or `DivergentUserRepair`'s
re-sequenced ledger, which is verified before it is committed. When the
cause is a bad commit message (malformed against `AgentConduct.md` §2,
or text a shell swallowed), `autofix` names the commit and the rule it
breaks. It then proposes ways to extract the message intact, for example
`git show -s --format=%B <sha> > message.txt`, or `git cat-file commit
<sha>` for the raw object, and does nothing else.

**Commands that move a branch, or delete work, and how the rule treats
each** (TmpBranchClosure WP5, 2026-10-02):

| Command | Ruling |
|---|---|
| `branch close` | Allowed. It renames, never forces, and refuses when a local branch lacks commits its remote holds. Before renaming it keeps what the branch alone holds on `ancestors` and records the move (BranchAncestors), so **a closed branch is one any tool may delete**: plain Git or the provider's page loses no commit. |
| `branch delete` | Allowed (BranchAncestors). Only a closed branch, and only once `branch check` would call every repository `safe` or `recorded`: it keeps and records what is not yet kept, verifies the ledger, then deletes on origin and locally; the local delete is `update-ref -d` against the checked commit. Nothing becomes unreachable. |
| `ancestors` | Never closed, never deleted, never forced. It gains one keep-tree merge (`commit-tree`, the same commit `merge -s ours --no-ff --allow-unrelated-histories` makes, written without a checkout) per branch it keeps, pushed as a fast-forward. |
| `memory reboot` | Allowed. The old branch is kept as `<branch>.archived-<date>`; the branch name then carries unrelated history. |
| `memory adopt` | Allowed. It keeps the local memory's commits and joins the remote's history by a merge commit (RuleConformity B2). |
| `pull --force` | Allowed only while no commit would be left on no branch. It ends in `GitRunner.force_pull`, which refuses (`commits_force_pull_would_drop`), and the tree-wide path asks first, so a refusal changes nothing. Uncommitted changes and untracked files are set aside with `git stash push -u`, not discarded (owner, 2026-10-02), and `pull-force` warns per repository. |
| `freeze-release-force`, `--force-gitignore-sync` | **Removed** (GitLikeCli WP2). Both only reached `force_pull`; run `pull --force`, then `release freeze`. |
| `freeze-release` | **Removed** (ReleaseCommand D4, 6.0.0): it is `release freeze`, and typing the old name says so. |
| `--force-reclone`, `clean-init`, `purge` | **Removed** (GitLikeCli WP1; owner, 2026-10-02: "I think we can eliminate force-reclone"). Each deleted clones holding commits no remote has, and `purge` asked no `CloneGuard` question at all. `initialise` now always refuses such a clone (`CloneGuard`): commit and push, or move the directory aside yourself. |
| `GitRunner.reset_hard` | Removed. No command called it. |
| install pin (`checkout -B <b> <sha>`) | Allowed. It pins a fresh clone, which has nothing local to lose. |
| `checkout` / `release load` past an untracked twin | Allowed (improve-tuto, 2026-10-16). An untracked file is removed only when the target ref holds the same content as Git would store it (same blob id; a CRLF copy under `core.autocrlf` counts), which the checkout writes back; any other file is Git's refusal, unchanged, and a failed retry puts every twin back. |

## The CLI grammar, as this project applies it

`DevSpecs.md`'s *CLI Grammar* is followed by every `cgitsync` command, and
`tests/unit/test_cli_grammar.py` checks rules 1, 3, 4 and 5 on the real
parser. The respelling that brought the CLI in line (CliGrammar, 4.1.0):

| Before | Now |
|---|---|
| `branch <name>` | `branch create <name>` |
| `branch --list [--per-repo]` | `branch list [--per-repo]` |
| `close-branch <b>` | `branch close <b>` |
| `pull-force` | `pull --force` |
| `verify`, `verify --repair` | `verify check`, `verify repair` |
| `import-submodules [--apply]`, `init-from-submodules` | `submodules import --dry-run`, `submodules import --now`, `submodules init` |
| `env`, `env check` | `env show`, `env check` |
| `memory self-history` | `self-history list` |

Typing an old spelling prints its new form and runs nothing
(`cli/suggest.py`, `RESPELLED`), two-word ones included (`branch --list`,
`verify --repair`, `memory self-history`). A group run without one of its
subcommands (`branch feature-x`, `verify --json`, `env`) is refused and
names the subcommands it takes. No alias is kept. Run logs and `autofix`
keep hyphenated internal names (`branch-close`, `pull-force`,
`verify-check`); they are identifiers, not syntax a user types. The Python
client keeps its method names, since `src/` is not a public interface.

**Ruled as conforming:** `--all` means "both halves" on `add`, `commit`,
`merge` and `push`, and "every command" on `help`. It is read as one meaning
under rule 6, "everything this command can cover", and the two never meet on
one command. `view-tree` and `self-history` are single names (rule 4):
neither half is a command of its own. `freeze-release` was ruled the same
way, and is now `release freeze` (ReleaseCommand).

### Windows: bash only, and the paths it prints (WindowsCompatibility, 2026-10-16)

The CLI is Linux-like and the documented shell is bash, which on Windows is
Git Bash; another shell is covered by a table in `tutorials/README.md`, not
by a second CLI (owner, D1). A path the CLI prints for the user to paste into
that shell, the `export CGSHOME=` and `CGSHOME=... pixi run` lines, is
written with `/` (`Path.as_posix()`), because `C:\Users\you` pasted into bash
loses its backslashes. `~` means `$HOME` to the shell and to the tool
(`Settings.home_directory`). Generated text a repository commits (the root
`.gitignore`) is written with LF on every platform, and a checkout compares
an untracked twin by Git's blob id, not by bytes, so `core.autocrlf` cannot
make a twin look different. There is no Windows job in CI (owner, D4): the
check is a run of Tutorials 1 and 2 on a Windows machine, until Windows users
report concrete bugs.

## Format ownership

**A `.cgs` named `yyyy-xxx.cgs`** (`tree/named_cgs.py`, LinkAtCGS §7): when `xxx` is exactly three characters and `yyyy`
(any length, cut at the last `-`) is the file's own `project.name`, its project line must be `project = { name = "yyyy",
default_branch = "xxx", fallback_branch = "CGS-ALPHA" }`, or `CgsDocument.from_toml` refuses the file by name before anything is
cloned. `project.fallback_branch` is the default every repository's `fallback_branch` takes (`git_branch.apply_declared_defaults`);
the clone chain is the target, that fallback, then `main`. No other file is concerned, a `memory reboot` export `<project>-v<N>.cgs` included (`v10` to `v99` name a version).

**The branches of a level tree** (BehindGate, owner 2026-11-04). A root whose `xxx` exists nowhere yet falls back and
*waits*: the State keeps its target and `fallback_applied`. While it waits, every derived branch comes from the level, never
from the fallback (`GitTreeBranches.level`, `level_of`), so the State's `default_branch` and `target_ref` agree (`cgs_opx`,
the twin memory `ComplexGitSync_cgs_opx`). `pull` keeps that record, and `checkout` ends the wait. ComplexGitSync mounted as a
project repository of another project (`git_branch.behind_gate`, as is every project repository but the root since RootBareBranch) is
the tool behind that project's gate. It is on `<project>_<branch>`, `cgs_opx`, composed by
`private_local_branch`, so no two projects share one branch of the tool (and on its own `main` when the project is on `main`, SharedMainBranch). The root keeps `xxx`. The install report
names `cgitsync branch create <xxx> && cgitsync checkout <xxx>`, which makes every one of them locally, and the memory's
`memory branch --project-branch <xxx>`.

`tree/cgs_format.py` contains the only implementation of `parse_repo_id()` and the
only repository-authoring regexes (`_PROVIDER_RE` and
`_REPOSITORY_SEGMENT_RE`). Both `.cgs` input and repeatable CLI `--repo` values
flow through `CgsDocument` normalization. The public
`ComplexGitSyncClient.configure()` facade delegates to that boundary without
parsing identifiers itself. No parser exists in `cli/`, `tree/git_tree.py`,
`git_repo/git_repo.py`, or `orchestre.py`.

**The same rule applies to branches.** `git_repo/git_branch.py` contains the only
implementation of the `.cgs` branch fallback chain (target:
`default_branch` → `project.default_branch` → `DEFAULT_BRANCH`; fallback:
`fallback_branch` → `DEFAULT_BRANCH`) and of the privacy rule. An entry that
declares no `fallback_branch` falls back to `DEFAULT_BRANCH`, no longer to its
own `default_branch` — a private/local entry excepted, which falls back to its own `default_branch`
(FallbackMain, 2026-10-07: the owner's `['lMOLO', 'lMOLO']` report was a
target and a fallback collapsed into one branch). Before it, that chain was written
out by hand in six places across five modules, none of which read
`DEFAULT_BRANCH` — each was a private copy stopping at a different link, so
changing the constant moved only one of them. Do not add a second one:
`tree/cgs_format.py`, `tree/discovery.py`, `tree/registry.py`, `operations.py`,
`tree/git_tree.py` and `orchestre.py` all call the resolver. Four sites in the
source still spell the literal `"main"`; each is a *different* decision
(Git's own `.gitmodules` default, a bare-path last resort, a frozen
snapshot-hash input), each carries a comment saying so, and
`tests/unit/test_git_branch.py` counts them and fails when a new one
appears.

The supported authoring grammar is:

```text
provider:owner/repository
```

Minimal TOML is the standard serialized form. Exceptional configuration uses
inline repository tables. `GitTree.to_cgs()` delegates conversion to
`CgsDocument.from_git_tree()`; TOML formatting and minimization remain in
`tree/cgs_format.py`. The required round trip is semantic, not byte-for-byte.

## Provider contract

| Provider | Canonical host | SSH and HTTPS | Validation |
|---|---|---|---|
| `github` | `github.com` | deterministic | owner and repository required |
| `gitlab` | `gitlab.com` | deterministic | group/owner and repository required |
| `codeberg` | `codeberg.org` | deterministic | owner and repository required |
| `custom` | none | derived from explicit URL | `gitprovider_url` required; no host guessing |

The provider registry is defined once in `git_repo/git_repo.py`, next to remote
construction. `tree/cgs_format.py` uses that registry for static document validation
without performing Git or network operations.

---

## Object Model — Class Grouping by Tier

### Tier 1: Core Data

```
git_repo/git_repo.py   GitRepo, WorkingRepo, RepoAddress, RepoNode,
              provider registry and repository-level enums
tree/git_tree.py   GitTree, WorkingGitTree, ProjectTreeState,
              TreeLifecycleState, traversal and tree-state helpers
```

### Tier 2: Actions

```
operations.py            propagate_global_branch, create_global_branch
                         checkout_tree, commit_tree, push_tree
                         tag_tree, freeze_release_tree
orchestre.py             registry builders, nested discovery, runtime
                         documents and orchestration services
```

### Tier 3: Client / API

```
orchestre.py             Orchestre, ComplexGitSyncClient, GitRunner,
                         CommandRunLogger, RuntimeStateStore
tree/master.py                MasterConfig — workspace-local Git identity for
                         ComplexGitSync-authored commits (not project spec)
cli.py                   argument/prompt collection, build_parser, main
```

### Document layer (cross-cutting, read by Tier 2)

```
tree/config_document.py       ConfigDocument  (shared format-neutral base)
tree/cgs_format.py            CgsDocument and the complete .cgs boundary
orchestre.py             GtsDocument runtime document
errors.py                exception hierarchy
```

---

## Module shape

*Added 2026-09-30 by the AgentGuardrails ticket, from the owner's rules
stated in conversation. `DevSpecs.md` §Object-Oriented Design says domain
concepts are classes; this section is how this project reads it, and what
`digest.md` cites.*

- **One major class names the module.** Every `.py` has one clear major
  class that gives the module its file name, and at most two or three
  classes in all. A second or third class is a subsidiary of the first.
- **Only behaviour counts against that cap.** A *behaviour class* has
  methods of its own beyond dunders. Enums, exception types and
  method-less value objects ride with the class they describe and are not
  counted — `git_repo/git_repo.py` is eight enums around `GitRepo`, `RepoAddress`
  and `WorkingRepo`, and conforms.
- **Over 2000 lines, a module with more than one class becomes a
  directory** of its own name, split so each file keeps one major class.
  `orchestre/` and `tree/operations/` are the two that did (ModulePackagisation).
  The rule splits a file along its classes, so a module holding a **single**
  behaviour class has nothing to split along: it may pass the line, is
  recorded at its size, and may not grow without the owner's deliberate
  baseline raise (`cli/expert.py` is recorded this way;
  `orchestre/memory_commands.py`, one class, may be when it passes the
  line; `UnrelatedHistoryMerge`, 3.4).
- **`tree/memory/` and the ledger are class-based.** No domain concept there
  lives in module-level functions, and none writes to disk from one: a
  writer is a method on the thing it writes.
- **`cli/` is the one exemption.** It is derived from client methods
  implemented elsewhere, collects arguments and prints, and holds no
  domain concept to name a module after. It is exempt from the class
  rules, not from the 2000-line rule's spirit — `cli/expert.py` is held at
  its current size by the ceiling ratchet.

**Checked, not trusted.** `scripts/check_oo_conformance.py`
(`pixi run check-oo`, and `tests/unit/test_oo_conformance.py` inside `pixi run
test`) measures five lists — modules with no behaviour class, modules over
the class cap, modules over 2000 lines, modules whose `__all__` is missing or
incomplete, and module-level functions that write to disk — against
`scripts/oo_conformance_baseline.json`. A list may shrink and never grow.
`tests/unit/test_cli_mirrors_client.py` checks the CLI half: every CLI
command calls a client method, and every public client method is reached from
`cli/` or named, with its reason, as not being.

Where the code does not yet conform, the baseline says by how much and the
ModulePackagisation ticket corrects the rest; this section states the rule,
not the current state of `src/`.

---

## Monolithic Package

The package is `ComplexGitSync`, exposed through the `cgitsync` CLI entrypoint.
Do **not** split it into plugins or separate packages.

---

## Python Tooling

`DevSpecs.md` allows Python projects to standardise on either `uv` or `pixi`.
`ComplexGitSync` standardises on `pixi` for contributor and CI workflows.

- Local bootstrap, dependency installation, and command execution use `pixi`.
- Repository instructions must not prescribe direct `pip` / `venv` workflows.

---

## Document Formats

| Document type | Extension | Format |
|---|---|---|
| Local authoring spec | `.cgs` | TOML |
| Generated Git Tree State snapshot | `.gts` | TOML |
| Local Git Register | `.lgr` | TOML |

- A standalone LaTeX document under `docs/` (one with its own
  `\documentclass`) carries `\date{\today}` on its title page; keep it on any
  new one.
- TOML read uses stdlib `tomllib`; TOML write uses `tomli-w`.
- YAML support is optional and guarded by a soft import of `PyYAML`.
- Every document class must expose `to_toml`, `to_json`, `to_yaml`,
  `from_toml`, `from_json`, and `from_yaml`.

### `.cgs` authoring contract

The preferred TOML form contains `project = "<name>"` and a `repos` array of
`provider:owner/repository` identifiers. Loading is explicitly
`PARSE -> NORMALIZE -> VALIDATE`: normalization produces the complete
canonical `CgsDocument` used by `GitTree`, supplies `main`, `ssh`, automatic
nested discovery, and deterministic relative paths, and infers `.` for one
unambiguous project-name repository. Inline or legacy repository tables remain
available for explicit overrides. Authoring syntax is not the internal
representation.

An author may also identify the repository where the working environment is
installed and declare requirements that observation alone cannot infer:

```toml
environment_root = "my-project"

[environment]
tools = { git = "2.43", pixi = "0.66" }
compilers = ["cc"]
system_libraries = ["libssl"]
services = ["postgresql"]
manifests = ["Cargo.lock"]
```

The root must name a configured repository (or `root`). Dependency values are
minimum versions when supplied. Manifest entries extend the fixed discovery
list; Environment records keep their tree-relative paths and digests, never
their contents. `initialise` and `pull` only warn about drift, while the
explicit `cgitsync env check` command returns non-zero for missing or older
requirements and never installs anything.

A top-level `local_var = { NAME = "relative/default" }` table declares install-local variables, and a non-root `relative_path` may start with
`$NAME/` (`$DATA` is built in): the template is kept as written, and *Local variables (LocalVariables)* L1 is the contract, word for word.

`tree/cgs_format.py` is the unique, bidirectional `.cgs` boundary. Its parse,
normalize, validate, tree-projection, minimize, and serialize paths are offline
and deterministic. `GitTree.to_cgs()` is only a delegation point. Serializing
and parsing again must preserve canonical semantics, although byte equality is
not required.

### `.gts` formal snapshot contract

`.gts` snapshots are canonical workspace checkpoints with deterministic hashing.

- `document.format_version` tracks the broad `.gts` compatibility family (`1.0` today).
- `document.schema_version` identifies the concrete `.gts` field-level contract (current: `1.3`; `1.1` is a document without the key) used by validation and canonical hashing logic.
- `document.hash_algorithm` is `sha256`.
- `document.integrity_schema` is the hash contract (current: `1`);
  `document.snapshot_hash` is the State hash over `project`, `tree_state`,
  the freeze manifest and `[tree_integrity].merkle_root`, which is the
  Merkle root over each `repo_state`'s own `repo_hash`. Volatile metadata
  (`generated_at`, `command_origin`) is never hashed. See *What a State's
  name is computed from*.
- freeze snapshots (`document.command_origin` in `freeze`, `freeze_release`,
  `freeze_state`) must include `[freeze_manifest]` with invariant markers:
  immutable snapshot, validated workspace, synchronized tag reference,
  ledger checkpoint, and restore operation `launch_state`.
- Canonical ordering is deterministic: repositories are ordered by
  `relative_path` (POSIX, `.` for the root) compared as UTF-8 bytes, which
  must be unique within a State; non-root entries must include
  `parent_absolute_path`.
- A tree with variables adds one optional top-level table `[local_variables]` (names and `.cgs` defaults, never an install's value), outside
  every hash and with the schema still `1.5`; a tree without them writes none (*Local variables (LocalVariables)* L5). A `repo_state`'s
  `relative_path` is the template, so a State's hash is the same on every host.
- READY/FALLBACK_READY repositories must include `commit_sha`; every repo state
  must include at least one resolved/current/target ref name.

Why these fields are required:

- `format_version` allows compatibility grouping across long-lived document families.
- `schema_version` allows strict parser/validator behavior to evolve while preserving explicit backward intent.
- `snapshot_hash` gives deterministic identity for workspace state, enabling integrity checks on load and stable `.lgr` snapshot deduplication.

---

## Lifecycle Contract

The canonical user-facing lifecycle contract is:

1. `initialise(.cgs)` → clone all repos → `.gts READY`  *(new project)*
   - `client.initialise("install.cgs")`
   
   OR `bootstrap(.gts)` → restore from snapshot → `.gts READY`  *(existing project)*
   - `client.bootstrap(".cgitsync/state/<hash>.gts", "name")`, or
     `client.load_release("<hash>")` in place
   - Before the tree is confirmed ready, every repo with children (root or
     any nested repo that itself has further nested children) is safely
     pulled (parent-first) and has its `.gitignore` updated with the
     relative path of each immediate child — nested repos are plain
     independent clones, not gitlinks, so without this a parent's `git
     status`/`git add` would otherwise see a child's working tree as
     ordinary untracked content. If the safe pull for one of these repos
     fails, `initialise` raises immediately and nothing is written — no
     forcing is attempted on the caller's behalf. (`--force-gitignore-sync`,
     which fell back to `pull-force`, was removed in GitLikeCli: run
     `pull --force` yourself if a pull cannot sync.)
     By default nothing is staged, committed, or pushed by this step; it
     only writes the file and prints what changed
     (`.gitignore updated (not committed): ...`). Passing
     `--commit-gitignore` is explicit approval to also stage (only
     `.gitignore`, never `git add --all`), commit — with a message listing
     exactly which children were added — and push each changed repo; the
     printed report then reads `committed and pushed` instead. The CLI logs
     this as the `GT-GITIGNORE` phase, after `GT-CLONE`. The commit identity
     defaults to whatever `git config user.name`/`user.email` already
     resolves to locally — nothing extra is passed to `git commit` unless an
     override is configured. `--git-user-name`/`--git-user-email` set that
     override via `MasterConfig` (`tree/master.py`) and persist it to
     `CGSHOME/.cgitsync/master.toml`, a workspace-local file that is not part
     of the `.cgs`/`.gts` project spec and is not generated clone state.
     `MasterConfig.load()` reads any previously persisted override at the
     start of `initialise`/`pull`, so it applies to every subsequent invocation on
     that workspace without repeating the flags.

2. `pull(.cgs/.gts)` → resync an existing tree → `READY`
   - `client.pull("install.cgs")`
   - `.gts` input is loaded as the starting registry, then the tree is pulled
     in parent-first order: `ROOT -> PARENT -> LEAF`. Every repository — root,
     parent, and leaf alike — is a plain independent clone and receives its
     own `git pull`.
   - If the safe fast-forward pull fails because local files would be
     overwritten, the CLI suggests `cgitsync autofix` first and names what
     `pull --force` would discard.
   - `pull --force` (`pull-force` before 4.1.0) is the destructive recovery
     variant: every repository runs `git fetch`, sets uncommitted and
     untracked work aside with `git stash push -u`, then
     `git checkout -B <branch> FETCH_HEAD` and `git clean`, in
     `ROOT -> PARENT -> LEAF` order, and the whole tree is refused first while any commit exists that no
     remote holds.
   - `pull` (`.cgs` source) also runs the same `.gitignore` sync described
     under `initialise` above, once the tree-wide pull completes.
     `pull --force` does not — it is a destructive recovery command, not a
     lifecycle path this sync is wired into.

3. Global git operations driven by a GitTree instance; same command for all
   GitRepos from leaves to parents to the root project repository:
   - `client.checkout("feature/my-branch")`
   - `client.add()`
   - `client.git(registry, "commit", "message CGS#VERSION")`
   - `client.git(registry, "push")`  — updates hash in GitTree
   - `client.git(registry, "tag", "v1.2.3")`  — updates tag in GitTree

4. `freeze` → emit the next `.gts` id
   - `client.freeze("release-2026.05")`
   - freeze snapshots include deterministic `freeze_manifest` invariants and are
     restored through `launch_state(<snapshot.gts>)`

Python API power users:

- `load(.cgs)` — smart load: parses spec, runs expand+validate pipeline, writes `.gts`
- `load(.gts)` — direct load of a saved snapshot

Additional guidance:

- **`READY`** means the dependency-tree registry is complete and synchronised —
  not that worktrees are clean.
- `initialise` is the canonical entry point; `clone` remains available for direct use.
- `git(tree, command, ...)` is the unified interface for git operations; individual
  `commit`, `push`, and `tag` methods remain available.
- `load`, `expand`, `validate` are internal implementation steps; users do not need
  to call them directly.

---

## Cycle Breaking Engine

`fix_circularities` is the authoritative algorithm for resolving cyclic
cross-references in the dependency registry.  It operates in two phases.

### Phase 1 — SCC detection (Tarjan's algorithm)

A directed dependency graph is built from the registry (function
`_build_path_graph`): each node is an absolute path; each edge goes from the
parent's absolute path to the child's absolute path.

`find_strongly_connected_components(graph)` runs Tarjan's algorithm on this
graph and returns all SCCs.  Any SCC with more than one node represents a
genuine cycle (e.g., A→B→A where A and B are physical repository paths).

For each non-trivial SCC, `_select_scc_anchor` selects an *Anchor* path using
three heuristics applied in order:

1. **Most external incoming edges** — the node with the most edges from
   outside the SCC is the most externally referenced and is preferred.
2. **Closest to project root** — fewest `:`-separated segments in `repo_id`.
3. **Smallest SHA-256 hash** — deterministic tie-breaker on the path string.

All registry entries that resolve to the anchor's path *and* whose parent
belongs to a non-anchor SCC node are *back-edge* entries.  These are flagged
`is_external_reference = True` then removed from the registry.

The `is_external_reference` flag on `WorkingRepo` marks a repository
reference that must **not** be cloned recursively.  It represents a
SYNC_DEPENDENCY edge that has been downgraded to an EXTERNAL_REFERENCE to
break the cycle.

### Phase 2 — Hash-compatibility deduplication

After cycle breaking, entries are grouped by resolved absolute path.  Residual
duplicates (entries not caught by Phase 1) are removed when compatible with
the canonical entry (same lifecycle/sync state, no conflicting commit SHA or
worktree marker).

### Sync stack

`clone_cgs` maintains a `sync_stack: set[Path]` — the set of absolute paths
already entered into the clone pipeline during the current run.
`_pending_clone_entries` excludes:
- entries whose `repo_lifecycle_state` is not `DECLARED`,
- entries whose `is_external_reference` is `True`,
- entries whose `absolute_path` is already in the sync stack.

This provides defence-in-depth against infinite-recursion scenarios where a
residual back-reference escapes the registry cleanup phase.

### Topological sort

`topological_sort(registry)` uses Kahn's algorithm (BFS-based) to return
registry entries in **parent-first** order, which is the safe sequential order
for clone/pull operations.  It is also exported from the public package API.

---

## Memory vocabulary

The words below are fixed (`MemoryArchitecture`, §1) and mean one thing each
everywhere in the code, the specs and the docs. The word **register** is the
one that used to mean three things; it now means only the legacy file.

| Word | What it is | Where it lives |
|---|---|---|
| **State** | One `.gts` snapshot: what the tree contained at one moment, named by the hash of its content | `.cgitsync/state/<hash>.gts` |
| **Ledger** | The ordered, hash-chained record of when each State was seen, by which tool versions, and what Environment it ran in. Older text calls it *the hash-chained register*; it is the same thing | `.cgitsync/lgr/` |
| **Commit log** | What one State's commits said, and whether each was published | `.cgitsync/commit-logs/` |
| **Environment** | What machine and tools a State was observed on, content-addressed, beside the State it names | `.cgitsync/env/` |
| **Memory** | One project's States, Ledger, Commit logs and Environments — everything `.cgitsync/` holds, folded into a repository | `.cgitsync/` (pending) and `.cgitsync/.memory` (the repository) |
| **Journal** | The distant record where the memories of every registered project and developer meet: Omniscience, the global `.memory` MerkleGitTree, addressed by project name through `os_id = SHA256(canonical project_name)`, and holding commitments and `.memory` descriptors, never copies. Built by `Omniscience`'s milestone tickets (*The Omniscience register*, below) | one private repository, `omniscience`, mounted at `.omniscience` |
| **Register** | Only the legacy single-file `<project>.lgr` (next section), read but no longer written | the workspace root or `.cgitsync/` |

**Pending and folded.** Every command writes into `.cgitsync/` (*pending*).
`memory push` folds the pending content one level down into `.cgitsync/.memory`
and commits it there (*folded*); `PendingMemory` reads both as one. Only the
fold ever writes into `.memory`'s worktree, which is why `merge` and `checkout`
can treat it like any other private/local repository.

These two words are the vocabulary, and `.cgitsync` stays the directory's name
(WorkingAreaRename D1, 2026-10-27: renaming it to `.working` would migrate
every workspace for a name users rarely type, and *folded* and *pending* say
which half is which better than `.working` does). `memory status` prints
`folded=` and `pending=` entry counts, and answers `pending_entries`; any new
prose, output or error text that means one half says *folded* or *pending*, and
never the bare directory name.

**Local first, for everyone.** A memory is always a local repository before it
is anything else. A `.cgs` that declares no memory gets one made locally
(`orchestre/default_memory.py`), which is never pushed; a memory the `.cgs`
declares is pushed to the remote it names. A memory holds no absolute path and
no user name: paths are written against the tree as `$CGSTREE/...`, and commit
messages travel exactly as written (`MemoryArchitecture`, D5).

## Memory architecture

What a workspace remembers, how it survives the machine, and what the memory
system refuses to be. This section is the reference the MemoryArchitecture
ticket used to be (archived 2026-09-30); the words it uses are fixed in
*Memory vocabulary* above.

**Three layers.**

1. **Local.** Every command writes States, ledger entries, Environment
   records, commit logs and run logs into `.cgitsync/` on the machine it runs
   on; the run logs never go further than that folder. This is complete on its own: a machine with no network keeps a valid,
   verifiable memory.
2. **Memory repository.** `memory push` folds the pending content into
   `.cgitsync/.memory`, a local git repository, and commits it there. When
   the `.cgs` declares that repository — `github:<owner>/.memory`, private and
   writable, one branch per project named by the private/local rule in
   `git_repo/git_branch.py` — the commit is also pushed. When it does not, the tool
   makes the repository itself and never pushes it (`default_memory.py`).
3. **Journal.** Where the memories of every registered project, branch
   and developer meet without being merged: Omniscience, one private
   repository holding content-addressed registrations and one global Merkle
   root, `H_GLOBAL`, over them. A registration commits to a State, its
   GitTree root and the `.memory` commit that holds it; it never copies a
   State or a private repository. Built across the Omniscience tickets
   (*The Omniscience register*, below): it adds a schema next to schema 1 and
   changes no existing hash.

**Local first, and only a developer's memory is synced.** Every memory is a
local repository before it is anything else. A tree holding no private
repository is a USER tree, and its memory never leaves the disk; a tree
holding at least one is a DEV tree, and its memory is synced to the remote
its `.cgs` names (owner direction, 2026-09-30). The rule is stated once, in
*The tree profile*.

**The owner's decisions** (MemoryArchitecture §3, all answered):

| D | Question | Answer |
|---|---|---|
| D1 | What a push sends | The ledger, States, Environment records and commit logs. Run logs stay local: never folded, never pushed, the last 200 kept (`LocalRunLogs`, landed 2026-10-01). Run logs an older version already pushed are left where they are on the branches that hold them; only a `memory reboot` leaves them off its fresh branch |
| D2 | One memory repository per project, or one for all | One for all, `flipoyo/.memory`, one branch per project. Cost, kept on record: a reader of `.memory` can read every project's branch |
| D3 | How a memory repository is addressed | Declared in the `.cgs` like any private entry; its branch forks and merges with the project's. ComplexGitSync holds no credential and calls no provider API: when a memory repository must be created, it runs the provider's own tool (`gh`, `glab`, `tea`) — `cgitsync repo create`, or all three steps at once with `cgitsync memory setup` (*Creating a repository*, *The tree profile*). Corrected 2026-10-01: this row used to say ComplexGitSync never creates a repository on a provider, which stopped being true when `repo create` landed |
| D4 | When a sync happens | On `memory push`, and before `push`, `tag` and `freeze`, which fold and send the memory first; a failed send only warns. Never in the background, and never for a USER memory |
| D5 | What a memory may contain | No absolute path except the tree's own root, no user name, no credential; arguments scrubbed before hashing; commit messages exactly as written |
| D6 | How much toolchain an entry carries | All five versions (cgitsync, git, pixi, dvc, git-lfs) on every entry, `none` when a tool is absent, each asked at most once per command |

**What it refuses to do.** It is not a backup of the working tree: restoring
means re-cloning from a State. It is not a sync service: no daemon, no
scheduler, every network operation is a command someone typed. It works
offline. It does not merge chains: a local memory is a strict chain, and a
divergence between two machines is re-sequenced by `autofix`
(`repair_divergent_user`), never merged silently.

## How a tree-wide write fails (Robustness)

*Landed 2026-10-27 (Robustness, D1–D5).* CGS cannot roll back a push a remote
has accepted, so the guarantee is not atomicity across remotes. It is five
promises, in order:

| Moment | Guarantee |
|---|---|
| before mutation | everything detectable without mutating is checked for the whole tree (`Preflight`) |
| during mutation | the only copy of work is never destroyed; nothing is ever forced |
| after partial mutation | the command fails and says what completed, what failed and what was never tried |
| on retry | it converges, is a no-op, or refuses explicitly |
| after a crash | a persistent memory inconsistency is named by an existing `Finding`; a live Git divergence is read from the tree and never invents a finding (RobustnessCrash) |

**The report.** `tag` and `release freeze` (and `push` before its loop, which
is whole-tree; its loop reports as F3 says) run their per-repository
loop through one class, `TreeSweep` (`tree/operations/partial_failure.py`), which
stops at the first `GitSyncError` and raises `TreePartialFailure`, a
`GitSyncError` (so it exits 1 and a caller that only knows `GitSyncError`
still works). It carries, keyed by `repo_id`, because a name is not an
identity:
- `completed`: `(repo_id, RepoOutcome)`, in visit order;
- `failed`: the one `(repo_id, RepoOutcome(failed=True))`, where it stopped;
- `not_attempted`: every `repo_id` this run never touched;
- the cause, and the command to run again.

The CLI prints it on stderr, and the lines are stable so a process that reads
them (gx4g) can: `<command> stopped part-way: <cause>`, then
`completed: <name (path)>, …`, `failed: <name (path)>`,
`not attempted: <name (path)>, …`, then the retry sentence. No State and no
ledger entry is written for a failed sweep, so the ledger never records an
attempt; the tree Git now holds is real and the next successful command
records it. `RepoOutcome` itself is not widened.

**A tag is judged by what it points at, not by existing** (D5). `Preflight`
refuses a tag that points at another commit than the repository's `HEAD`,
naming both. A tag already at `HEAD` is an earlier run of the same operation,
cut short: the sweep keeps it (`acted=False`, `already tagged`) and pushes it
again, which is a no-op. A tag that only the remote holds, on another commit,
is rejected by the push and becomes the `failed` outcome; it is never forced.
So `tag` retried after a fixed failure converges, and retried after success
changes nothing.

**`release freeze` resumes by its root tag** (owner, 2026-10-27). The root's
annotated tag is made last, so it says the release is complete.
`ReleaseCommands._refuse_taken` refuses before anything moves when the root
holds the tag (a finished release is never recorded twice), or when a
repository's tag points elsewhere, or when a repository holding the tag still
has work to commit (the commit would move `HEAD` off it). Any other tag at its
`HEAD` is resumed. The State and the ledger's `release` row are written only
after the whole sweep, so an interrupted release leaves neither.

**The operation matrix** (read from the source at `cgitsync-7.3.0`; each row is
a failpoint candidate, `tests/support/failpoints.py` names the ones the suite
uses). *Class* is what the operation owes:
`PARTIAL_REPORT_REQUIRED` (mutates repository after repository and can stop
half-way), `PREMUTATION_REFUSAL_SUFFICIENT` (decides everything in preflight),
`SINGLE_MUTATION`, or `CRASH_ONLY` (its only partial outcome is a killed
process).

| Operation | Ordered mutating calls | Class |
|---|---|---|
| `push` | preflight; every repo's branch decided; per repo leaf-first `push`; State and ledger entry (one, after the loop) | `PARTIAL_REPORT_REQUIRED`, **done** |
| `tag` | preflight (incl. tag meaning); per repo `create_tag`, `push` of the tag; State | `PARTIAL_REPORT_REQUIRED`, **done** |
| `release freeze` (`freeze_release_tree`) | `add`, `commit`, `pull`, `push` (tree-wide); per repo `stage_all`, `commit`, `create_tag`, branch `push`, tag `push`; the root last: `create_annotated_tag`, `push`; State and ledger `release` row | `PARTIAL_REPORT_REQUIRED`, **done** |
| `pull --force` | preflight; `restart` per repo | `PARTIAL_REPORT_REQUIRED`, not built: the sweep restarts clones, and a partial result is the tree itself (RobustnessCrash) |
| `checkout` | refuse unnamed commits; propagate target ref; create the branch where missing; per repo `checkout` and refresh | `PARTIAL_REPORT_REQUIRED`, not built (follow-up) |
| `merge`, `merge --into` | preflight; per repo status; per repo merge or keep-the-memory | `PARTIAL_REPORT_REQUIRED`, not built (follow-up); a conflict is already a refusal before any merge |
| `branch close`, `branch delete` | refuse a corrupt ledger; per repo keep on `ancestors` then rename or delete; State and ledger entry | `PARTIAL_REPORT_REQUIRED`, not built (follow-up); the keep-before-rename order means no commit is lost |
| `memory push` | `_fold_memory_pending` (moves `lgr`, `state`, `env`, commit logs into the mount); `stage_all`; `commit`; `push` | `SINGLE_MUTATION` (one repository); a half-fold is RobustnessCrash |
| `memory reboot` | `push_ref_as(archived)`; `delete_remote_branch(current)`; `rename_branch`; `create_orphan_branch`; clear; State; fold; commit; push | `CRASH_ONLY`; no resume yet (RobustnessCrash D7) |

**What a failure test may claim.** A fault in the suite is injected from
`tests/support/` only: nothing in `src/` can fail on request. `raise` mode
raises at the nth call of a named method in the same process; `kill` mode runs
the command in a child that calls `os._exit(137)`. A `raise` test never claims
to cover a crash window. A killed command leaves its workspace lock behind
(StateLocking), which the next writing command names as stale.

## The pair gate's bypass, a merge strategy, a true push and branch drift (PairGateOwnerBypass)

Six interfaces are shared by the lanes of this change. They are frozen here,
before any lane codes: a lane codes against them, never against another
lane's work in progress, and a change to one is made in this section first.
Names are exact; a parameter not named here is not added.

### F1. The gate says why (`tree/ticket_gate.py`, `tree/memory/self_history.py`)

- `SelfHistoryRecord.gate_problem() -> str | None`: `None` when the record
  counts for the gate, else the test it fails, as the clause the refusal
  prints: `its orchestrator role is <role>, not Orchestration`, or
  `its worker role and its orchestrator role are both <role>`. It is the
  only implementation of the role test; `TicketGate` calls it.
- `SelfHistoryRecord.write` raises `ValueError` before writing anything when
  the worker's role equals the orchestrator's: `self-history record refused,
  nothing written: its worker role and its orchestrator role are both <role>,
  so the pair-rule gate would not count it. Name the worker's role and the
  orchestrator's apart ("Orchestration" for the orchestrator).` The test
  lives in `write`, never in `__post_init__`: `TicketGate` reads every record
  through `from_dict` and fails closed, so a record already written must keep
  reading.
- `TicketGate.findings(paths=None) -> list[GateFinding]`, with
  `GateFinding(ticket: str, record: str | None, problem: str | None)` in
  `tree/gate_finding.py` (Ring 1, re-exported by `ticket_gate.py`) and
  `GateFinding.line() -> str`, the refusal's line for one ticket:
  `record` is the first 12 hex characters of the first record (by file name)
  that names the ticket, `problem` its `gate_problem()`; both `None` when no
  record names the ticket. A ticket with any counting record has no finding.
  `unrecorded` keeps its signature and answers from `findings`.
- `TicketGate.require(paths=None) -> None` keeps its signature and raises
  `GitSyncError`. The first two lines and `  - <Name>` for a ticket no
  record names are today's text, unchanged. A ticket a record names but
  fails is `  - <Name> (record <12 hex> names it, but <problem>)`. The last
  paragraph says "Launch the orchestrator, let it quote the work and write the
  record with 'cgitsync self-history add --ticket <Name>', then commit again."
  when at least one ticket has no record, and, for the others, "Add a record
  whose orchestrator role is Orchestration and whose worker role is another,
  with 'cgitsync self-history add --ticket <Name>', then commit again."; both
  when both apply. The refusal never mentions `--human`.
- The caller skips the gate; the gate has no bypass parameter.
  `TreeCommands.commit(..., human: str | None = None)` and
  `ComplexGitSyncClient.commit(..., human: str | None = None)` (HumanOverride,
  replacing `owner_override`): `None` runs the gate; a non-blank string skips
  `gate.require` and nothing else, prints
  `pair gate skipped by a human: <reason>`, and logs the reason in the
  `commit_start` run-log event under the key `human`. A blank string
  raises `GitSyncError("--human needs a reason or none")` before anything is
  read. The reason is never in the commit message. The ledger entry of the
  commit keeps it through its `argv` (the command line as typed, flag and
  reason included, or the flag alone); a test proves that. A new ledger field
  is a new ledger schema and is not added.

**HumanOverride (frozen interface, W0, 2026-12-03).** `commit --human [REASON]`
replaces `commit --owner-override "<reason>"` of 9.1.0; the old flag is
removed, argparse refuses it, and there is no alias (owner; a MINOR 9.2.0 by a
second owner exception to "a removed documented flag is MAJOR").

- The constant: `HUMAN_REASON = "human override of the agentic"`, in
  `tree/human_override.py` (new, one constant, no I/O, no import). It is the
  only place the text is written; the CLI and the API import it, and a Python
  caller who wants the default imports it.
- CLI, `cli/write_options.py` `add_human_override(parser)`, replacing
  `add_owner_override`: `--human`, `nargs="?"`, `const=HUMAN_REASON`,
  `default=None`, `dest="human"`. `--human` alone passes `HUMAN_REASON`;
  `--human "x"` passes `x`; absent passes `None`.
- A reason that is given and blank (`--human " "`) is refused with
  `--human needs a reason or none` before anything is read; the check stays
  where the blank `--owner-override` was refused.
- Printed line: `pair gate skipped by a human: <reason>`. Run-log key on
  `commit_start`: `human`; a typed reason and the default are logged alike,
  with no marker (D3).
- `--help` still prints (`--hum` is argparse prefix matching, accepted).
- Ceilings: this renames and removes; `cli/expert.py`,
  `orchestre/tree_commands.py` and `orchestre/client.py` must not grow, and a
  new import (the constant) that raises an import count is reported to the
  orchestrator, never raised by the worker.

### F2. A strategy for `merge`, and what `merge --into` leaves behind (`tree/operations/merge.py`, `git_repo/git_runner.py`)

- `GitRunner.merge(..., strategy_option: Literal["ours", "theirs"] | None = None)`,
  in the protocol and the implementation: it adds `-X <value>` after `merge`.
  `GitRunner.can_merge_cleanly(..., strategy_option=None)` takes the same
  keyword and answers for the same merge: `is_clean` is true for a conflict
  `-X` settles, false for one it cannot (modify/delete, binary). These two
  signatures and their one argument each are the only change to
  `git_runner.py`, which stays under 2000 lines or the lane stops and says so.
- `MergeOperation.merge_status`, `merge_tree`, `merge_into_status` and
  `merge_into_tree` take `strategy_option: Literal["ours", "theirs"] | None = None`
  (keyword) and pass it to both calls above. `merge_tree_one_at_a_time` does
  not take it: `merge --resolve` stays for the files one side does not fit.
  `MergeIntoPlan` gains a last field `strategy_option: str | None = None`, set
  on every plan of a run that has one; a plan with `strategy_option` set and
  status `conflicts` is one `-X` cannot settle.
- `LeftBehind` (`tree/operations/merge_left_behind.py`, Ring 2) holds the
  rule and the wording: `LeftBehind.names(tree, acts) -> tuple[str, ...]` and
  `LeftBehind.note(names, source_branch, target_branch) -> str`. The two
  `MergeOperation` methods below delegate to it.
- `MergeOperation.left_behind(tree, git_runner, source_branch, target_branch) -> tuple[str, ...]`:
  the `name` of each writable private/local repository (`RepoScope.PRIVATE`)
  whose own `merge_into_status` for the two names is in `MERGE_INTO_ACTS`,
  leaf-first. It reads nothing else and writes nothing. It is empty when the
  run's scope already holds them.
- `MergeOperation.left_behind_note(names, source_branch, target_branch) -> str`:
  `note: private/local repositories still on their <source> line: <n1>, <n2>.
  Finish them with: cgitsync merge <source> --into <target> --private
  (or pass --all next time).` WIRE prints it after the plain `merge --into`
  and after its dry run when `left_behind` is not empty, and never when
  `--private` or `--all` was given. Behaviour is otherwise unchanged (D4).

### F3. A push that says what it did (`tree/operations/push.py`, `tree/operations/push_outcome.py`)

- `PushOutcome(RepoOutcome)`, frozen, in the new `push_outcome.py`; the added
  fields all have defaults: `repo_id: str = ""`, `branch: str | None = None`,
  `remote: str = "origin"`, `result: Literal["pushed", "up-to-date", "skipped", "failed"] = "pushed"`,
  `reason: str = ""`. `acted` is true exactly when `result == "pushed"`;
  `failed` exactly when `result == "failed"`; `detail` keeps today's text.
- `result` is `pushed` only when the remote-tracking ref of the pushed
  branch (`GitRunner.ref_sha` of `refs/remotes/<remote>/<branch>`) differs
  after the push from before it, or the branch had none; `up-to-date` when it
  does not move; `skipped` when the repository is not pushed because the
  branch recorded is not the branch checked out (`reason`: `recorded branch
  '<r>' is not the checked-out branch '<c>'`); `failed` when Git or the data
  guard refused (`reason` is the cause's message).
- `PushOperation.push_tree(...) -> tuple[PushOutcome, ...]` pushes every
  planned repository: a `GitSyncError` in one repository ends that
  repository's outcome as `failed` and the loop goes on (D6). After the loop,
  when any outcome is `skipped` or `failed`, it raises
  `PushNotComplete(GitSyncError)` (same module as `PushOutcome`) with
  `outcomes: tuple[PushOutcome, ...]` (every repository, in order), and the
  message: `push finished with repositories not pushed (<n> of <m>
  planned):` then one line `  - <name> (<relative_path>): <result>: <reason>`
  for each, then `pushed: <k>. Fix the cause and run 'cgitsync push' again:
  what was pushed is not repeated.` Every refusal that happens before the
  loop (preflight, encryption, address, data) is unchanged and whole-tree.
  `tag` and `release freeze` keep `TreeSweep` and `TreePartialFailure`.
- WIRE logs one `push_repo` run-log event per outcome (`repo`, `branch`,
  `remote`, `result`, `reason`), `push_end` with `pushed` = the outcomes whose
  `result == "pushed"`, writes no State on `PushNotComplete`, and exits 1.

### F4. Branch drift (`tree/branch_drift.py`, `git_repo/git_repo.py`, `tree/registry.py`, `tree/gts_document.py`)

- `SyncState.BRANCH_DRIFT = "BRANCH_DRIFT"`. `WorkingGitTree.is_ready` is
  false while any repository holds it. `status` shows
  `[BRANCH-DRIFT] br=<recorded>, checked out <live>` (`checked out (detached
  at <sha7>)` when detached), the text of `BranchDrift.describe`.
- A repository is recorded on a branch when its `resolved_ref_kind` is
  `RefKind.BRANCH`, and the branch is its `resolved_ref_name`; a recorded tag
  or commit is never a drift.
- `Drift`, frozen: `repo: WorkingRepo`, `recorded: str`, `live: str | None`
  (`None` when detached), `commit: str | None` (the live `HEAD`),
  `live_on_remote: bool` (the remote-tracking ref of `live` exists).
- `BranchDrift`, static methods only:
  - `nodes(tree, git_runner, *, scope=RepoScope.ALL, ignore_unreadable=False) -> list[Drift]`,
    leaf-first, reading the live branch through `GitTreeBranches.observed`;
  - `from_branches(tree, branches, git_runner, *, scope=RepoScope.ALL, ignore_unreadable=False) -> list[Drift]`:
    `nodes` over a `GitTreeBranches` the command already holds, so `status`
    reads no branch twice; `nodes` is built on it;
  - `annotate(tree, branches, git_runner, entries, rows) -> list[tuple[str, ...]]`:
    the rows of `status` with `[BRANCH-DRIFT] <describe>` appended to the SYNC
    cell (index 6) of a drifted node; it marks the tree too, and `status` calls
    it once instead of `nodes` and `mark`;
  - `mark(tree, drifts) -> None`: sets `BRANCH_DRIFT` on each drifted
    repository, puts a repository that holds it and no longer drifts back to
    `ALIGNED`, and calls `tree.recompute_tree_state()`;
  - `describe(drift) -> str`: the text above after the bracket;
  - `refuse(drifts, command) -> None`: raises `GitSyncError`, `<command>
    refused, nothing was touched: these repositories are not on the branch
    the snapshot records:` then `  - <name> (<relative_path>): <describe>`
    each, then `A branch was changed outside cgitsync. Take the live branches
    back with 'cgitsync branch adopt' ('--apply' writes it), or check the
    recorded ones out again with 'cgitsync checkout <branch>'.` `command` is
    `commit`, `push`, `merge`, `merge --into`, `tag` or `release freeze`;
  - `guard(tree, git_runner, command) -> None`: `nodes`, then `mark`, then
    `refuse` when any. It is the one call a write command makes, before
    `Preflight.assert_ready` and before anything touches a repository; no
    command reads drift any other way. WIRE calls it in `commit`, `push`,
    `merge`, `merge_into`, `tag` and `freeze_release`; `add` and `status` do
    not. `status` calls `nodes` and `mark`.
- `SnapshotSchema` (`tree/snapshot_schema.py`) is the one reader of the schema
  number and of a stored sync state: `CURRENT = "1.3"`, `UNVERSIONED = "1.1"` (a
  document without the key), `check(document) -> None` (called by
  `GtsDocument.validate` and the registry loader) and `sync_state(raw) -> SyncState`;
  both refuse by name with `UnsupportedSnapshotFormatError`.
  `GtsDocument.CURRENT_SCHEMA_VERSION` is `SnapshotSchema.CURRENT`.
- The `.gts` is `1.4` (`1.2` added branch drift, `1.3` the pinned tag of *Tagged entries (TagPin)*, `1.4` the release root of a verified pin, `MerkleCore.md` §3.5). `SnapshotSchema.CURRENT = "1.4"` and
  `RegistryTranslator.to_gts_document` writes it as `document.schema_version`
  (outside the State's hash, as the whole `document` table is); a document
  with no such key is `1.1`. A `1.1` or `1.2` document loads unchanged. A document
  whose `schema_version` is above `1.4`, or whose `sync_state` this build does
  not know, raises `UnsupportedSnapshotFormatError` naming the version or
  the state and "written by a newer ComplexGitSync"; the bare `ValueError` of
  `SyncState(...)` in `registry.py` is gone. The integrity schema does not
  change: `sync_state` is hashed already, a drifted node simply holds a value
  no earlier node held, and no earlier State's hash moves.

### F5. Taking the live branches back (`tree/operations/branch_adopt.py`)

- `AdoptRow`, frozen: `drift: Drift`, `taken: bool`, `reason: str` (empty
  when taken; `detached HEAD` or `branch '<live>' is not on the remote`
  otherwise). `AdoptPlan`, frozen: `rows: tuple[AdoptRow, ...]`, properties
  `taken -> tuple[Drift, ...]` and `refused -> tuple[AdoptRow, ...]`, and
  `apply(tree) -> int`: for each taken drift sets the repository's current and
  resolved ref to `BRANCH`/`live`, its `commit_sha` to `drift.commit` and its
  `sync_state` to `ALIGNED`, then `tree.recompute_tree_state()`; it returns
  the number of nodes changed and runs no Git.
- `BranchAdopt.plan(tree, git_runner, *, scope=RepoScope.ALL) -> AdoptPlan`
  reads through `BranchDrift.nodes` and never calls `Preflight.assert_ready`
  or `BranchDrift.guard`: it must work on the tree the guard refuses.
- WIRE: `ComplexGitSyncClient.branch_adopt(*, apply: bool = False) -> AdoptPlan`
  and `cgitsync branch adopt [--apply]`. Without `--apply` nothing is written.
  With it, after `apply`, WIRE writes the `.gts` with
  `write_gts_snapshot(command_origin="branch-adopt")` and logs `branch_adopt`
  with `source="working-tree"`, `taken` and `refused`. A plan with a refused
  row ends the run in error naming each, whatever `--apply` says. Nothing
  here runs `checkout`, `merge` or `push`.

### F6. Pending self-history records (`tree/memory/pending_self_history.py`)

- `PendingSelfHistory(cgitsync_dir: Path)`, frozen:
  - `count() -> int`: the records in `.cgitsync/.self-history`, the pending
    half (`SelfHistoryRecord.dirs(...)[1]`);
  - `declared() -> bool`: the self-history repository is adopted, that is
    `.cgitsync/.memory/.self-history/.git` exists;
  - `fold() -> int`: moves each pending record into that mount, removes the
    empty pending directory, returns the number moved, and `0` when not
    declared. It is the move `memory_commands._push_self_history` already
    makes, which now calls it.
  - `note() -> str | None`: `None` when `count() == 0` or `declared()`, else
    `note: <n> self-history record(s) exist only in this Operating Space; no
    .self-history repository is adopted, so they are not pushed. Adopt it with
    'cgitsync self-history adopt'.`
- `push` already folds a declared self-history through `memory push`;
  nothing new is folded by WIRE. WIRE adds
  `ComplexGitSyncClient.pending_self_history_note() -> str | None` and prints
  it after `push`; `status` prints it from `orchestre/reporting.py`, both from
  `note()`.

### What each lane may touch

One file belongs to one lane. A lane never edits `tree/operations/__init__.py`,
`operating_space/operating_space.py`, `scripts/ceiling_baseline.json` or
`CHANGELOG.md`: WIRE does, last. A lane imports another lane's module by its
module path; if it is not in its worktree yet, the lane writes a throwaway
stub with the frozen names, runs its tests, and leaves the stub out of what it
delivers. A new test goes in a new file named after the module it tests.

## Tagged entries (TagPin)

*Frozen 2026-12-04 by the orchestrator, wave W0, before any lane starts. Ticket
`HT-BETA_1-4_DEV2_TagPin_DevPlanTicket.md`. A lane that needs one of these changed stops and reports; it never edits this section.*

### F1. The one predicate (`git_repo/git_branch.py`, lane CHECKOUT) and the field it reads (`git_repo/git_repo.py`, lane STATE)

*Re-frozen 2026-12-04 after CHECKOUT found the first F1 wrong: `release load` (`checkout <tag> --ref-kind tag`,
`tree/operations/branch.py`) writes `target_ref_kind = TAG` and `target_ref_name = <tag>` into every writable entry, so a
predicate on the target made every entry "pinned" after a release load and the next `checkout main` never left it. A tag the
last MOVE wrote is a position, not a pin.*

**The pin is its own field.** `WorkingRepo` gains `pinned_tag: str | None = None` (STATE adds it): the tag this entry
**declares**. It is set only by the three declared routes and by nothing that moves a tree:

1. a `tag` typed in a `.cgs` entry (root document: `registry.py`; nested: `discovery.py`);
2. the inherited tag of F3 (`discovery.py`);
3. the `.gts` loader, from the `pinned_tag` key of a `[[repo_state]]` (F2).

```python
def targets_tag(entry: WorkingRepo) -> bool:
    """True when *entry* declares a tag (``entry.pinned_tag`` is set); a tag only a move wrote into its target is not one."""
```

- Invariant: when `pinned_tag` is set, `target_ref_kind is RefKind.TAG` and `target_ref_name == pinned_tag`. Nothing that moves
  a tree changes them: **a tree-wide tag move (`release load`) skips an entry with `targets_tag`**, as it already skips a
  read-only repository (`tree/operations/branch.py`, STATE: the entry joins the list that is left as it is, with the same
  kind of warning). An entry that is not pinned behaves exactly as today, including after a `release load`.
- Nobody tests `target_ref_kind is RefKind.TAG` or `"tag" in repo` to ask "is this pinned"; PUBLISHED, STATE, RUNNING and
  CHECKOUT all call `git_branch.targets_tag`, and read the tag's **name** from `entry.pinned_tag`, never from `target_ref_name`.
  (A raw `.cgs` mapping, before an entry exists, still asks `resolve_declared_ref(repo, ...).kind is RefKind.TAG`.)
- Exported in `__all__`; one public symbol (21 to 22). CHECKOUT switches its delivered predicate from the target to
  `bool(entry.pinned_tag)`; until STATE's field is merged, CHECKOUT and the others use `getattr(entry, "pinned_tag", None)`
  in a throwaway stub and leave the stub out of what they deliver.
- **CHECKOUT's contract** (T3, T6): `resolve_propagated_ref` and `GitTreeBranches.target`/`declare_targets` return, for an
  entry with `targets_tag(entry)` and `ref_kind is RefKind.BRANCH`, `BranchResolution(name=entry.pinned_tag, kind=RefKind.TAG,
  source=BranchSource.TAG)`, **before** the private and guest branches. A move to a **tag** (`ref_kind is RefKind.TAG`) is not
  decided here: the operation skips the pinned entry (above). `status` reports a pinned entry whose current ref is not its
  tag (the `git fetch` case) as off target, not `errors`.

### F2. What a `.gts` records for a tagged entry (lane STATE; CHECKOUT and RUNNING read it)

For an entry with `targets_tag(entry)`, `RegistryTranslator` (STATE) writes the `[[repo_state]]` with:

| Field | Value |
|---|---|
| `ref` (or `current_ref`/`target_ref`/`resolved_ref` when they differ) | `tag:<name>`, the compact token that exists today |
| `pinned_tag` | `<name>`: **new**, written only for a pinned entry; it is what tells a pin from an entry a `release load` merely moved onto a tag (both carry `ref = tag:<name>`) |
| `commit_sha` | the commit the tag peels to, as for any READY repository |
| `default_branch` | **absent**, whatever `entry.default_branch` holds |
| `fallback_branch` | **absent**, whatever `entry.fallback_branch` holds |
| `fallback_applied` | absent (false); a tagged entry never takes a fallback |
| any derived branch name (`<project>_<branch>`, `main`, the nested project's line) | never written, anywhere |

Reading is the other half: for an entry whose `[[repo_state]]` has `pinned_tag`, the loader sets `pinned_tag`, and
`default_branch = None` and `fallback_branch = None`. An entry that has **no** `pinned_tag` is not pinned, whatever its ref
token says: a `1.2` snapshot, and a snapshot written after a `release load`, record such an entry with `ref = tag:<name>`,
its `default_branch` (written today whenever it differs from the target) and no `pinned_tag`, and load as today, so
`checkout main` after a `release load` still leaves the tag. A tagged entry of a `1.2` snapshot is therefore **not** adopted
as a pin: pins come only from a `.cgs` that declares them (the first `1.3` snapshot written after a bootstrap records them). A
consumer asked for the branch of a tagged entry gets `None` and must not substitute one: it tests `targets_tag` first
(T6: `bootstrap`/`initialise`, `checkout`, `branch create`, `merge`, `push`, `branch_drift`, `status`, `commit` skip the
entry as they skip a detached release load, and measure it by tag and commit only). The canonical leaf of the State
(`GtsDocument.repo_leaf`) is not edited and does not hash `pinned_tag` (like `private`/`writable`: it says what is declared, not what state the tree is in), so no State hash of any existing snapshot moves: its hashed `fallback_branch` default `"main"` stays a frozen literal, so a tagged
entry's leaf hashes as an entry with no `fallback_branch` key does today.

**The schema moves to `1.3`**, by the same rule that moved it to `1.2` (BranchDrift): a `1.2` build reading a tagged
entry that has no `default_branch` would derive one from the tag's name and then re-aim the entry on a branch with that
name, silently, which is the loss this ticket removes. So `pinned_tag` is the reason for it: `SnapshotSchema.CURRENT = "1.3"`, written by every snapshot
this build writes (`document.schema_version`, outside the State's hash, so no State's hash moves); `UNVERSIONED` stays
`"1.1"`; a `1.0`, `1.1` and `1.2` snapshot loads unchanged (a `1.2` tagged entry keeps loading, its branch fields
dropped as above); a build that reads up to `1.2` refuses a `1.3` by name through `SnapshotSchema.check`, "written by a
newer ComplexGitSync". `release freeze` snapshots are written `1.3` too. Tests of the schema number are STATE's.

### F3. An inherited tag reaches what a nested `.cgs` declares (lane STATE)

The mechanism, in `tree/discovery.py` (`discover_nested_configs`, the loop over `nested_document.repos`):

1. `entry` is the mount whose nested `.cgs` is being read. If `git_branch.targets_tag(entry)` (its `pinned_tag`) **and** the declared
   repository does not type its own `tag`, the child is registered with `target_ref_kind = RefKind.TAG` and
   `target_ref_name = pinned_tag = entry.pinned_tag`, in place of `resolve_declared_ref(...)`'s answer. It then has
   `default_branch = None` and `fallback_branch = None` (F2). A `default_branch` the nested `.cgs` types for it is
   ignored: a tag wins outright, as `resolve_declared_ref` already says.
2. A repository that types its own `tag` keeps it, and its own `pinned_tag` is that tag (TD5).
3. The nested document's own root spec (the mount re-declared with `relative_path = "."`) must not move the mount off its
   tag: the existing `declared_by_project` restore at `_is_root_repo_spec` keeps `entry`'s target and `pinned_tag`, and also does so
   when the nested root types a `default_branch` (the CaWaQS line `cawaqs_4X`). STATE tests it.
4. The rule is recursive by construction: a child that now `targets_tag` and has a nested `.cgs` of its own passes the
   same tag down. TD5 names "every repository `cawaqs.cgs` declares"; the grandchildren are the same rule applied again
   (an ambiguity the orchestrator reports to the lead).
5. The check that a library holds the tag is in `orchestre/discovery_commands.py` (`DiscoveryCommands.discover_nested_configs`,
   STATE owns that file for this ticket), after `discover_nested_configs(registry)` and before it returns, so it runs before
   the installer's next clone: for each newly `discovered:` child with `targets_tag`, whose `absolute_path` does not exist,
   `client.git_runner.remote_tag_exists(client._build_remote_url(child), tag)`; false raises `GitSyncError` (the install
   stops with nothing cloned for it). A child already on disk is checked with `git_runner.tag_exists(path, tag)` instead
   (no network). A library whose remote cannot be asked is refused too, with the same sentence plus the git message.

**The refusal, verbatim** (one `GitSyncError`, one sentence per repository, all of them in one error; `{...}` is filled):

```
{name} ({provider}:{owner}/{repo}) does not hold the tag '{tag}' that {mount} pins every repository its .cgs declares
to. Nothing was cloned for it and nothing was touched: create the tag '{tag}' in {name}, or type its own tag for it in
{nested_cgs_path}.
```

(`{mount}` is the entry that carries the tag, `{nested_cgs_path}` the nested `.cgs` that declares the library.)

### F4. What T2 reads (`git_repo/remote_tags.py`, lane PUBLISHED)

`local_only_commit_count` keeps its signature. A **new** module `git_repo/remote_tags.py`, one class
`RemoteTags` (Ring 1, no import of `git_runner`), has `refs(runner, repo_path, remote="origin") -> list[str]`: the
`refs/tags/<name>` of every tag the **remote holds under the same name and the same object id** as the local one
(`ls-remote --tags` against `for-each-ref refs/tags`, read through `runner._query` as `StrayRepositoryGuard` does). A
local tag the remote lacks, or holds elsewhere, is not in it: it is not published. A remote that cannot be asked gives
`[]`, so the guard stays as strict as today. `local_only_commit_count` becomes `rev-list --count <ref> --not --remotes
*RemoteTags.refs(self, repo_path)`. `CloneGuard` and `commits_force_pull_would_drop` both reach it through
`local_only_commit_count` and change nowhere else.

### F5. The three predicates the other lanes call, and where each stops

- PUBLISHED, T1: `Installer._reaim_parents` skips an entry with `git_branch.targets_tag(entry)` (no re-aim, it stays
  `fresh`).
- RUNNING, T4: `RunningInstall._record` with `targets_tag(entry)`: `on_target` is `HEAD`'s commit equal to the commit the
  tag peels to (`rev-parse <entry.pinned_tag>^{commit}` through the runner), recorded as `current_ref_kind = RefKind.TAG` and
  `current_ref_name = entry.pinned_tag` when so, a branch name or `None` (detached elsewhere) otherwise; never a name derived from the
  tag. On target: `READY`/`ALIGNED`; off it: `FALLBACK_READY`, warned, with the command `git checkout <tag>`.
- LIFT, T5, last: `EntryTag.problems` returns `[]`; its docstring and tests are rewritten, the user guide says so.

### F6. Ceilings, measured 2026-12-04 (`scripts/ceiling_baseline.json`, owner's call to raise)

`git_repo/git_runner.py` is **1988 lines** (the 2000-line rule) and loc 1590, imports 3, public 4. T2 as frozen in F4 adds
**5 lines at most** to it (one import line, one changed `rev-list` line, three of docstring), so it ends at **1993**:
under 2000, and **no directory split**. It still needs, from the owner, `loc` 1590 → about 1594 and `internal_imports`
3 → 4 (the import of `RemoteTags`). If the worker finds it needs more than 12 lines, it stops and reports before writing it.

| Lane | Modules likely touched | Raise to ask (estimate) |
|---|---|---|
| CHECKOUT | `git_repo/git_branch.py` (loc 500, public 21), `tree/git_tree_branch.py` (loc 469) | git_branch: +10 loc, +1 public symbol (`targets_tag`); git_tree_branch: +8 loc |
| PUBLISHED | `git_repo/git_runner.py`, `orchestre/installer.py` (loc 753), new `git_repo/remote_tags.py` | runner as above; installer +2 loc, one more internal import (25 → 26, `git_branch`) if not already imported there |
| RUNNING | `orchestre/running_install.py` (not in the baseline: a new-file check applies, 108 lines) | none expected; +1 internal import if it imports `git_branch` |
| STATE | `tree/discovery.py` (loc 242, imports 21), `tree/registry.py` (loc 475, imports 43), `tree/snapshot_schema.py`, `tree/gts_document.py` (loc 382), `orchestre/discovery_commands.py` (loc 678, imports 19), `tree/branch_drift.py`, `tree/operations/branch.py` (loc 610), `merge.py` (514), `push.py` (297, raised 2026-12-04) | discovery +12 loc, +1 import (`git_branch`); registry +10 loc; discovery_commands +20 loc, +1 import (`git_branch`); branch.py/merge.py/push.py/branch_drift +3 to +6 each, +1 import each if they do not yet import `git_branch` |
| STATE (also) | `git_repo/git_repo.py` (the `pinned_tag` field), `tree/operations/branch.py` (the tag move skips a pinned entry) | git_repo.py +2 loc; branch.py +4 loc more than above |
| LIFT | `tree/entry_tag.py` | none (it shrinks) |

A lane never raises a baseline: it reports the measured number, and the lead asks the owner before the merge.

### F7. A pin is verified against the release root (MerkleRelease, 9.5.0)

`orchestre/pin_verifier.py` (`PinVerifier`, ring 3, one class, no force, writes no file) runs after the clones and before the
tree is `READY`, from `initialise_cgs_document`, `clone_cgs` and `_clone_gts`. For each pin root, deepest first, it reads the root
repository's annotated tag body (`GitRunner.tag_records`, `ReleaseCommands.parse_release`) and asks `ReleaseLink.problems` whether
the commits held hash to its `release_root`, seeded by the pinned project's own name. A tag with no root installs with the
unverified warning; a mismatch refuses by name. A verified pin root gets `WorkingRepo.pinned_root`, which `registry.py` writes
beside `pinned_tag` (schema `1.4`) and which is not hashed; a second `bootstrap` from that `.gts` checks the commits the tag peels
to against the recorded root and ignores the body's. A clone at a tag brings its annotated tag object (proven by a test), so no
`fetch_tags` is needed. The rule, the nested-root collapse and every text are `MerkleCore.md` §3 and §4.

## Parent scale (ParentScaleBranch)

*Frozen 2026-12-09 by the orchestrator, wave W0, before any lane starts. Ticket
`HT-BETA_2-13_ParentScaleBranch_DevPlanTicket.md`. A lane that needs one of these changed stops and reports; it never edits this section.
The owner's answers: PD1 a new `.gts` field `scale_project`, not hashed, schema `1.5`; PD2 a plain `pull` fast-forwards a followed
line; PD3 the freeze is a hint only, no new command; PD4 a Parent's own memory inside its subtree sits on the Parent's nested Project
branch, never a twin; PD5 a missing branch takes the existing fallback chain, reported with the Parent's own command; W3 the rule
applies by default, no opt-in key, released MINOR by the owner's fifth exception.*

### P0. The rule in one paragraph

What this tree writes is named at the tree's scale; what it only reads under a nested Parent is named at that Parent's scale.
A **scale Parent** is read through `ParentScale`, whose answer feeds `GitTreeBranches.target` **after** the tag check and **before**
every other rule. It is `resolve_propagated_ref` called once more, with the Parent's name, branch, root and declared privacy, and
nothing else: no second derivation of a branch name exists.

### P1. The interfaces (RULE owns them; RECORD and REPORT code against the stubs below)

```python
# git_repo/git_repo.py (lane RECORD): one field, after pinned_root
scale_project: str | None = None   # the project of the scale Parent this entry is read at; None for every other entry

# git_repo/git_branch.py (lane RULE): one enum member, and its reason in _SOURCE_REASONS
BranchSource.PARENT_SCALE = "parent_scale"   # reason: "read-only under a nested Parent, so it is named at that Parent's scale"

# tree/parent_scale.py (lane RULE, new, Ring 2, one behaviour class and one value, __all__ lists both)
@dataclass(frozen=True, slots=True)
class ScaleParent:
    repo_id: str     # the Parent's repo_id in the tree
    project: str     # the project its own nested .cgs names: what an entry's scale_project holds
    branch: str      # the BARE branch its subtree is read on (the D of the Parent's own install): "4X", never "cawaqs_4X"

class ParentScale:
    @staticmethod
    def of(tree: WorkingGitTree, entry: WorkingRepo) -> ScaleParent | None: ...
        # the NEAREST scale Parent strictly above `entry`, or None. A Parent itself is never in its own subtree.
    @staticmethod
    def resolve(tree: WorkingGitTree, entry: WorkingRepo, scale: ScaleParent) -> BranchResolution: ...
        # resolve_propagated_ref(...) at the Parent's scale, source replaced by BranchSource.PARENT_SCALE
```

`tree/mount_guard.py` (lane RULE) gains `MountGuard.is_scale_parent(registry, entry) -> bool` and a public `MountGuard.spec_project(spec)`
(the existing `_spec_project`, kept for `is_parent`). `tree/git_tree_branch.py` (lane RULE) imports `parent_scale` (its `Imports:` line
gains it); no public symbol is added there.

**Stubs.** Until the merge, RECORD, RULE and REPORT read the field as `getattr(entry, "scale_project", None)`. REPORT calls
`ParentScale.of(tree, entry)` against a throwaway stub returning `ScaleParent(repo_id=..., project=..., branch=...)` or `None`, and a
stub `BranchSource.PARENT_SCALE` as the string `"parent_scale"`. No stub is delivered.

### P2. When an entry is read at a Parent's scale (RULE; ticket section 2, points 1 and 6)

`MountGuard.is_scale_parent(registry, parent)` is true when **all** hold:

1. `parent` is not the root;
2. `parent.source_cgs_path` is set, is not the root's spec, lies inside `parent.absolute_path` (a nested `.cgs` discovery read in its
   own directory), and `MountGuard.spec_project(spec)` is not `None` and is not `registry.project_name`;
3. this tree does not write it: `parent.effective_private and not parent.effective_writable`;
4. no tag pins it: `not targets_tag(parent)` (the predicate of TagPin F1, **not** `target_ref_kind is RefKind.TAG`, which a
   `release load` also writes: `is_parent`'s own test is left as it is, for the public Parent).

`ParentScale.of(tree, entry)` walks `parent_id` upward from `entry`, nearest first, once per entry (a `seen` set, as `_inherited`
does), and returns the first ancestor that `is_scale_parent`. It returns `None` for the root, for an entry that `targets_tag`,
and for a Parent itself: **the Parent resolves as it does today** (its declared `default_branch`, `4X`). The nearest scale Parent wins,
so a scale Parent inside another resolves its own subtree and is itself resolved by the outer one. Its `project` is
`MountGuard.spec_project(spec)`; its `branch` is the **bare** D it is read on, never a derived name: the declared `default_branch`
of an outermost Parent (it is never written back, because the Parent is neither a guest nor private/local writable here), and, for
a Parent nested in another scale Parent, the `declared` of its own resolution at the outer scale, else the outer `branch`
(otherwise `cawaqs_4X` would compound to `p_cawaqs_4X`).

### P3. The resolution (RULE; ticket section 2, point 2)

`ParentScale.resolve` calls `resolve_propagated_ref(view, scale.branch, ref_kind=BRANCH, project_name=scale.project, twin=False,
owner=<scale owner>, guest=<scale guest>, pinnable=<scale guest>, tree_default=<the Parent's spec default_branch>,
nested_default=<MountGuard.spec_default_branch(entry.source_cgs_path)>, inherited=<D passed down below the Parent>)`, and returns the
result with `source` replaced by `BranchSource.PARENT_SCALE` (`name`, `kind` and `declared` unchanged: `kind` is `None` for a
private entry, so a move never rewrites it). It is a thin pass, with three things read at the Parent's scale and not the tree's:

- **`view`** is the entry with the privacy the Parent's own spec declares: the root-first rule of `propagate_privacy`
  (`tree/git_tree.py`) run from the Parent as a non-private root, over the chain of entries between the Parent and `entry`, on the
  **declared** `private`/`writable` of each. It is handed in `propagated_private`/`propagated_writable` of a copy
  (`dataclasses.replace`), so `effective_private`/`effective_writable` answer at the Parent's scale and the live entry is never
  touched. The rule is **not** written a second time: `propagate_privacy`'s per-entry step becomes one function of `git_tree.py`
  (`propagated_flags(declared, parent)`), called by both. `tree/git_tree.py` is therefore RULE's too, for that one extraction.
- **`owner`** is the nearest nested Parent strictly between the scale Parent and `entry` that is a Parent at that scale (its private
  repositories are filed under `<that Parent>_<project>`, as `MountGuard.owner` does), and `None` when the walk reaches the scale
  Parent: its own declared mounts are the Parent's own, with no `<Parent>_` base. `twin` is always `False` (PD4).
- **`inherited`** is the D the nearest ancestor below the Parent declares, walked as `_inherited` walks, but stopping at the scale
  Parent, not the root. `ParentScale.resolve` walks it, recursing once per ancestor below the Parent (amended at G1, 2026-12-09: `GitTreeBranches._inherited` takes no `stop` argument).

The table of ticket section 2, point 2 is the consequence, and the acceptance reproduces it: for `cawaqs` on `4X`, a public library
`cawaqs_4X`, a private/local agentic mount `cawaqs_4X` (`private_local_branch("cawaqs", "4X")`), a private/distant mount its declared
`default_branch`, `cawaqs` itself `4X`.

`GitTreeBranches.target(repo, ref_name, *, ref_kind, level)` order, frozen:

1. `targets_tag(repo)` with `ref_kind is RefKind.BRANCH`: the tag, as `resolve_propagated_ref` returns it today;
2. `ref_kind is RefKind.BRANCH` and `ParentScale.of(self._tree, repo)` is not `None`: `ParentScale.resolve(...)`. **`ref_name` and
   `level` are ignored**: a scale entry never follows the tree's branch;
3. every other rule, unchanged (a move to a tag, the root, a guest, private/local, private/distant).

(Amended at G1: `declare_targets` leaves `default_branch` as typed when the resolution carries a `declared` value, as for `REPO_DEFAULT`.)
`declare_targets()` adds one disjunct to its test, `or ParentScale.of(self._tree, repo) is not None`, writes `target_ref_name` and (unless
the source is `REPO_DEFAULT`) `default_branch` as for any entry, and sets `repo.scale_project = scale.project`. It sets the field for
**every** entry `ParentScale.of` answers for, whether it resolves to a derived or a declared branch.

### P4. It stays read-only (ticket section 2, point 3)

Nothing new is written to stop a command: a scale entry is `effective_private and not effective_writable`, which every command already
leaves alone (`branch create`, `checkout`, `merge`, `push`, `commit`, `pull --private`, `GitTreeBranches.project_branches`' `followers`,
`NewBranch`). The tests of RULE and REPORT prove it, and a new test fails if one of them starts to touch it.
`Installer._reaim_parents` skips it (`branches.guest(entry)` is false for a private entry). `ComplexGitSyncClient._assert_nested_discovery_complete` (`orchestre/client.py`, which builds `missing_branches`) leaves it out
(`fell_back` needs `effective_writable`, `waits` needs `guest`), so **no `missing_branches` block, and no `branch create` line, offers
anything for it**: that file is not touched.

**A line the Parent lacks (PD5).** The existing fallback chain lands the entry on its `fallback_branch`, then `main`, `fallback_applied`
is recorded, and the install goes on. Such an entry is **waiting**, not deviating: `GitTreeBranches.deviations` does not list an entry with
`scale_project` set, `fallback_applied`, and an observed branch equal to its `fallback_branch` or `DEFAULT_BRANCH`, so neither `status`'s
"split across branches" warning nor `Preflight._collect_branch_alignment_diagnostics` (a blocking error for `checkout`) names it.
The fallback notice of P7 reports it instead. (RULE, in `git_tree_branch.py`.)

### P5. What a `.gts` records (RECORD; ticket section 2, point 4, PD1)

| Item | Value |
|---|---|
| `[[repo_state]]` key | `scale_project = "<project>"`, written by `RegistryTranslator.repo_state_dict` **only when `entry.scale_project` is set**; absent otherwise |
| the hash | **not hashed**: `GtsDocument.repo_leaf` is untouched, like `private`/`writable`/`pinned_tag`, so no State hash of any snapshot moves |
| `ref`, `commit_sha`, `default_branch`, `fallback_branch` | as today. The commit is the truth; the branch name is where discovery looks (the owner's ".gts philosophy") |
| the loader | `RegistryTranslator.from_gts_document` in `tree/registry.py` (not `gts_document.py`, which holds no entry loader: it is left untouched unless the lane finds it needs it) sets `entry.scale_project = _as_optional_str(repo_state.get("scale_project"))`; a `1.4` `.gts` has no key and loads unchanged |
| the schema | `SnapshotSchema.CURRENT = "1.5"` (`tree/snapshot_schema.py`), written by every snapshot this build writes (`document.schema_version`, outside the State's hash); `UNVERSIONED` stays `"1.1"`; a `1.0` to `1.4` snapshot loads unchanged; a build whose `CURRENT` is `1.4` refuses a `1.5` by name through `SnapshotSchema.check`, "written by a newer ComplexGitSync" (the sentence that exists today) |

The reason for `1.5`, as for `1.3`: a `1.4` build reading such an entry would re-derive the bare `4X` at the tree's scale and re-aim
it silently. `bootstrap <.gts>`, `release freeze` and `release load` restore and verify the entry by its **commit** through the paths
that exist (`_pins_for`, `_apply_pin`, `ReleaseLink`): `_pins_for` aims each entry at its recorded `resolved_ref_name`, so a branch
re-derived at the tree's scale is never used. Tests of the schema number are RECORD's.

### P6. The pull (PD2)

`pull` (`RestartOperation`, scope `ALL`) already runs `git pull --ff-only` on each repository's `target_ref_name`. A scale entry's target
is the Parent's line, so a plain `pull` fast-forwards a followed line to the Parent's tip and does no more. It is read-only: nothing
is merged, forced or written beyond the fast-forward, and a followed line that cannot fast-forward is reported by the existing refusal
and left alone. `pull --private` (`RepoScope.PRIVATE`) never reaches it. No code is expected for it: the lane that proves it is REPORT,
by a test in `tests/integration/test_parent_scale_report.py`.

### P7. The words (REPORT owns the code; the texts are frozen here, word for word)

REPORT adds, to `orchestre/reporting.py`, the lines for a tree and, to `orchestre/installer.py`, the install's call of them at the three
sites that end an install (the same sites as `PinVerifier(...).verify`). `status` appends them after the `NestedHint` lines. Each is
printed **once per Parent**, and every `{...}` is filled. `{parent}` is the Parent's entry `name`, `{project}` the `ScaleParent.project`,
`{branch}` the `ScaleParent.branch`, `{count}` the number of entries `ParentScale.of` places under it, `{example}` the sorted-first
target branch among them, `{path}` the Parent's absolute path.

**The report line** (`info`, at the install's end and in `status`, once per Parent that has followed entries):

```
info: {parent} is read here, not written: its {count} nested repositories are read at the scale of {project}, on the branches its own install gives them for {branch} (for example {example}). Nothing in this tree moves or writes them.
```

**The fallback notice** (`warning`, once per Parent, when at least one of its entries has `fallback_applied`; `{names}` is the entries,
comma-separated; `{wanted}` their `target_ref_name`; `{landed}` their `resolved_ref_name`; for entries that differ, one clause per
`(wanted, landed)` pair, joined by `; `). The Parent's own command is the pair that `_assert_nested_discovery_complete` builds for a tree,
spelled for the Parent's `{branch}`:

```
warning: {names} of {parent} have no branch {wanted} yet, so each was cloned on its fallback branch {landed}. This tree only reads {parent}, so it is for {project} to create it: in {path}, run
  cgitsync branch create {branch} && cgitsync checkout {branch}
```

**The freeze hint** (`hint`, once per Parent, only when `GitRunner.tag_records(parent_path, "*")` names at least one tag that
`GitRunner.ref_sha(parent_path, tag)` (it peels, `^{commit}`) shows equal to the Parent entry's `commit_sha`; `{tag}` is the **last**
such name in sorted order; `{sha12}` is the commit's first twelve characters). It reads through the two existing queries, **no new
`GitRunner` method**, and says nothing when no tag peels to the commit, or the Parent has no `commit_sha`:

```
hint: the commit of {parent} followed here, {sha12}, is held by its tag {tag}. To freeze the follow into a pin, type tag = "{tag}" on the {parent} entry of the .cgs: a tag is checked against its release root and never moves.
```

A pinned Parent prints none of the three (it is not a scale Parent). `--json`'s `status` payload is unchanged by REPORT (RECORD's field
is not added to it) unless the lane reports that it needs to.

### P8. What does not change

Every derivation of the existing tests (guest, private/local, twin, `<Parent>_<Project>`, tag, a Parent of a public tree); this
project's developer `.cgs`, where every entry has its branch today; a tree with no read-only nested Parent, whose `.gts` differs only by
`schema_version`; any State hash; the path of FinalHTBSReady, where a typed tag wins outright.

### P9. Ceilings, measured 2026-12-09 (`scripts/ceiling_baseline.json`, owner's call to raise)

The check ratchets **loc** and **public symbols** per module; an import count is not ratcheted, only the `Imports:` header line must agree.
A module with no baseline entry (`tree/mount_guard.py`, `tree/snapshot_schema.py`) is only held to the 500-line hard ceiling when new.
A lane never raises a baseline: it reports the measured number.

| Lane | Module | Baseline loc / public | Estimated raise |
|---|---|---|---|
| RULE | `tree/parent_scale.py` (new) | none | about 150 loc, 2 public (`ScaleParent`, `ParentScale`), under the 500-line hard ceiling |
| RULE | `tree/git_tree_branch.py` | 470 / 4 | +30 loc (target, `declare_targets`, `deviations`, the `_inherited` stop) to about 500; no public symbol; header `Imports:` gains `parent_scale` |
| RULE | `git_repo/git_branch.py` | 506 / 22 | +3 loc to 509 (the member, its docstring, its reason line); no public symbol |
| RULE | `tree/git_tree.py` | 1211 / 27 | +4 loc (the extracted `propagated_flags`); one public symbol only if exported (27 to 28), else none |
| RULE | `tree/mount_guard.py` | none | +20 loc, no ratchet; header `Imports:` gains `git_branch` |
| RECORD | `git_repo/git_repo.py` | 409 / 15 | none: measured 399, the field fits inside the baseline |
| RECORD | `tree/registry.py` | 482 / 1 | +5 loc to 487 |
| RECORD | `tree/snapshot_schema.py`, `tree/gts_document.py` | none, 382 / 1 | none (a constant; `gts_document.py` untouched) |
| REPORT | `orchestre/reporting.py` | 306 / 1 | +30 loc to 336, as a method of `Reporting` and one private helper class, no public symbol |
| REPORT | `orchestre/installer.py` | 758 / 1 | +12 loc to 770 |

The ticket's PD6 names `mount_guard.py` and `gts_document.py`: neither has a baseline to raise. `orchestre/client.py`, `restart.py`, `branch.py`,
`preflight.py` and `git_runner.py` are untouched, so none is raised.

## Local variables (LocalVariables)

*Frozen 2026-12-22 by the orchestrator, wave F0, before any lane starts. Ticket
`HT-BETA_1-1_DEV3_LocalVariables_DevPlanTicket`. A lane that needs one of these changed stops and reports; it never edits this section.
The owner's answers: D1 (a) mount, then `CGS<NAME>`, then the `.cgs` default, then `"."` for `DATA` only; D2 (a) a value is relative to
CGSHOME, an absolute value is refused; D3 (a) a reference only as the first segment of a non-root `relative_path`; D4 (a) `mount NAME=PATH`
after a clone writes the value, names every repository whose place moved and moves nothing; D5 `mount` is in the Minimalist tier of `--help`;
D6 (a) a new optional `.gts` table, schema `1.5` unchanged, byte for byte for a tree without variables; D7 all new code in
`tree/local_variables.py`, no ceiling raised; D8 (a) only the dev recipe declares `$DATA` entries, nothing is coded for two trees on one `DATA`.*

In this section `NAME` is a placeholder for a variable's name (`DATA` is the one built in); `$NAME` and `${NAME}` are its two spellings.

### L0. The rule in one paragraph

A `.cgs` may place a repository below a variable: `relative_path = "$DATA/ht-synthcase-1/gis"`. The `.cgs` and the State keep the template as
written, so one recipe and one State (one hash) serve every host; only the install that holds the clone knows where `$DATA` lands, and it
learns it from its own `mount`, its environment or the recipe's default. A place is `CGSHOME / value / rest`; a variable is the only way a
place leaves CGSHOME. `LocalVariables` is the one class that reads a value, and `tree/local_variables.py` the one module that holds the code
of the feature: the other files take a call to it and nothing else.

### L1. The `.cgs` authoring contract (lane PARSE)

```toml
local_var = { DATA = "../../data/twin" }       # a top-level table, before the first [table] header, as `project` is

repos = [
    { repository = "gitlab:cawaqs/gtest/testcase-coupled-data-gis", relative_path = "$DATA/ht-synthcase-1/gis", private = true },
]
```

| Item | Rule |
|---|---|
| the table | `local_var`, optional, top level. A key is a name, a value its default. An unknown top-level key is still not a refusal; `local_var` is now a known one. |
| a name | `^[A-Z][A-Z0-9_]*$`. `HOME` and `PATH` are refused by name (`CGSHOME` and `CGSPATH` exist). |
| a default | a string, a path **relative to CGSHOME**, written with `/`. Refused, naming the entry: a `$`, an absolute path (leading `/`, a drive letter, `~`), an empty string. `..` is allowed: it is how a place leaves the root. |
| `DATA` | built in. A `.cgs` may write `$DATA` without declaring it, and the default is then `"."`. Every other name must be declared, with a default. |
| a reference | `$NAME` or `${NAME}`, as the **first segment** of a non-root `relative_path`, followed by `/` and a rest (`$DATA` alone is refused: it would place a repository on the variable's own folder). |
| refused | an undeclared name; a reference in any other segment, in the root entry (`.`), in `data.service.path` or in any other key; a malformed reference (`$`, `${`, `${NAME`); a variable inside a variable. `CgsDocument.validate` names the entry. |
| a nested `.cgs` | variables belong to the install's own `.cgs`. A nested `.cgs` that declares `local_var` or writes a `$` in a `relative_path` is refused by name at discovery (`tree/discovery.py` calls `CgsDocument.local_variable_problems`). |
| the round trip | `to_authoring_dict` and `to_toml` keep `local_var` and every `$NAME/...` as written (the existing pass-through of an unknown top-level key already does it). A value of source 1 or 2 never enters a `.cgs` that cgitsync writes. |

**`CgsDocument.local_variables -> dict[str, str]`** (a property, lane PARSE): the declared names and defaults, in the document's order, with
`DATA` **added as `"."` when no `local_var` declares it and any entry references `$DATA`**; `{}` when the document has no `local_var` and no
`$` in a `relative_path`. It is what `LocalVariables.from_document` and the `.gts` table read, and the only reader of the `local_var` key.
**`repos[i]["relative_path"]` keeps the template**, in the normalized and the canonical document alike; the normalization that turns a
`relative_path` into a POSIX path leaves the `$` of the first segment alone, and no code outside `LocalVariables` ever replaces it.
`CgsDocument.local_variable_problems(self) -> list[str]` is what `validate` and discovery both call; it delegates to
`LocalVariables.problems`'s pure helpers and holds no rule of its own (D7: the rules live in `local_variables.py`).

### L2. The class and its file (lane LV; every other lane codes against this stub)

`tree/local_variables.py`, Ring 0 (pure: no Git, no subprocess; the file functions are the only I/O and take a `Path`). One major class,
two value classes, `__all__` lists them and `parse_assignment`:

```python
@dataclass(frozen=True, slots=True)
class VariableRow:
    name: str
    value: str                                   # the winning value, relative to CGSHOME, as written
    source: Literal["mount", "env", "cgs", "default"]
    place: Path                                  # CGSHOME / value, normalized (resolve())

@dataclass(frozen=True, slots=True)
class MovedPlace:
    repo_id: str
    template: str                                # "$DATA/ht-synthcase-1/gis"
    old: Path
    new: Path

@dataclass(frozen=True, slots=True)
class MountReport:
    rows: tuple[VariableRow, ...]                # every variable after the call, in declaration order
    written: tuple[str, ...]                     # the names this call gave a new value
    unchanged: tuple[str, ...]                   # the names whose mounted value was already the one given
    moved: tuple[MovedPlace, ...]                # every template entry whose clone sits at its old place; nothing was moved
    file: Path                                   # CGSHOME / ".cgitsync" / "local-variables.toml"

class LocalVariables:
    FILE_NAME: ClassVar[str] = "local-variables.toml"          # under CGSHOME / ".cgitsync"
    RESERVED: ClassVar[frozenset[str]] = frozenset({"HOME", "PATH"})
    @classmethod
    def from_document(cls, document: CgsDocument, cgshome: Path, environ: Mapping[str, str]) -> LocalVariables: ...
    def value(self, name: str) -> str                          # the winning value, L3
    def source(self, name: str) -> Literal["mount", "env", "cgs", "default"]
    def resolve(self, relative_path: str) -> Path              # CGSHOME / value / rest, resolve()d; a path with no `$` is returned as CGSHOME / relative_path
    def is_outside(self, relative_path: str) -> bool           # the resolved place is not inside CGSHOME
    def with_mounted(self, name: str, value: str) -> LocalVariables   # a copy with source 1 set; refuses what `problems` refuses
    def problems(self) -> list[str]                            # undeclared, bad name, bad value: one sentence each, naming the name
    def rows(self) -> tuple[VariableRow, ...]
    def moved(self, previous: LocalVariables, templates: Mapping[str, str]) -> tuple[MovedPlace, ...]   # repo_id -> template; pure, no existence test
    def to_file(self, path: Path) -> None                      # the mounted values, [values], mode 0600, atomic replace
    @classmethod
    def from_file(cls, path: Path) -> dict[str, str]           # {} when the file is absent; a malformed file is refused by name
    @staticmethod
    def has_reference(relative_path: str) -> bool              # the first segment holds a `$`
    @staticmethod
    def template_name(relative_path: str) -> str | None        # "DATA" for "$DATA/x" and "${DATA}/x"; None when there is no reference

def parse_assignment(text: str) -> tuple[str, str]
```

- **The environment is read in one place**, `from_document`, from the *environ* it is given (the caller passes `os.environ`, a test passes a
  dict). Nothing else in the package reads `CGS<NAME>`. An empty `CGS<NAME>` is not a value and is skipped.
- **`parse_assignment("NAME=PATH") -> (name, value)`** splits at the **first** `=`; the name is checked against the name rule of L1, the value
  against its value rule; it raises `ConfigValidationError` with the sentence the CLI prints (`"NAME=PATH expected, got 'x'"`,
  `"'name' is not a variable name: capitals, digits and _ only"`, `"DATA must be relative to CGSHOME, got '/data/twin'"`). It does not read a
  document: whether the name is declared is `LocalVariables.problems`'s. `mount` and `bootstrap` and `initialise` call this one function.
  A trailing `/` of the value is dropped; the value is otherwise kept as written.
- **The file** `CGSHOME/.cgitsync/local-variables.toml` holds one table and nothing else:

```toml
[values]
DATA = "../../data/twin"
```

  mode `0600`, listed in the `.gitignore` the install writes for `.cgitsync/` (the existing `.cgitsync/` line already covers it; no new line),
  never in a `.gts`, a State, a memory record, a ledger entry or a push. It holds only source 1; `to_file` of an empty mapping removes the file.
  The `.cgitsync/` directory of a standalone install is created by the install; `to_file` creates it when it is missing.

### L3. The value, per install

For each name, the first source that exists wins (D1):

| # | Source | `LocalVariables.source` | Where it lives |
|---|---|---|---|
| 1 | `cgitsync mount NAME=PATH` (and `bootstrap`/`initialise ... NAME=PATH`) | `"mount"` | `.cgitsync/local-variables.toml` of this install |
| 2 | the environment value `CGS<NAME>` (`CGSDATA` for `DATA`) | `"env"` | the caller's environment |
| 3 | the `.cgs` default | `"cgs"` | `local_var` of the root `.cgs` |
| 4 | `"."` | `"default"` | built in, `DATA` only |

A name that is neither declared nor `DATA` has no value: `value` raises `ConfigValidationError` naming it. A place is
`(CGSHOME / value / rest).resolve()`. **Outside the root**: a resolved place may leave CGSHOME **only through a variable**; a literal `..`
in a `relative_path` that climbs out of the root is refused by `validate` (new, it was silent), and so is a `rest` that climbs out of the
variable's place. `.cgitsync` and the root stay below CGSHOME: a variable cannot place them (D3).

### L4. What the tree and the State do (lane TREE)

| Where | Rule |
|---|---|
| `registry.py` `from_cgs_document` and `tree/discovery.py` | `absolute_path` of an entry whose `relative_path` has a reference is `LocalVariables.resolve(template)`; the entry's `relative_path` stays the template; its `repo_id` is built from the template (`make_repo_id`), so it is the same on every host. The tree carries one `LocalVariables` (`WorkingGitTree.local_variables`, `None` for a tree with no variables), set once when the tree is built. |
| a nested repository under a `$DATA/x` entry | its `relative_path` is relative to its parent as today; its place follows its parent's. Nothing about it changes. |
| restore (`from_gts_document`) | an entry whose recorded `relative_path` has a reference is placed by `resolve` with the **restoring install's own value**; the `absolute_path` the `.gts` records for it is information, ignored on load. Children are placed from the resolved parent, never from a recorded path. |
| `WorkingGitTree.local_variable_entries()` | `{repo_id: template}` for every entry whose `relative_path` has a reference (hook in `git_tree.py`, one method). `LocalVariables.moved` and `MountReport.moved` read it. |
| `.gitignore` sync (`orchestre/gitignore_sync.py`) | writes no line for an entry whose resolved place is outside its parent's work tree. |
| `MountGuard.clash` and the stray-repository guard | check the entry's own resolved place, as for any mount. |
| a destructive command (`clean`, `release load`) | names the resolved place outside the root before it acts, and asks. |
| D8 | only the dev recipe declares `$DATA` entries: `validate` says nothing of a recipe that has none, and no code adopts a clone another tree holds. |

### L5. What a `.gts` records (D6; lane TREE)

| Item | Value |
|---|---|
| the key | a new top-level table **`[local_variables]`**, one key per declared name, its value the `.cgs` default: `DATA = "../../data/twin"` (`DATA = "."` when it is built in and referenced). Names in the document's order. |
| when | written by `RegistryTranslator.to_gts_document` **only when `registry.local_variables` is set** (the `.cgs` declares `local_var`, or an entry references `$DATA`); **absent otherwise**, so a tree without variables writes the same `.gts` byte for byte as 9.6.0 |
| the hash | **not hashed**: `GtsDocument._state_payload` and `GtsDocument.repo_leaf` are untouched (the payload names `project`, `tree_state`, `gittree_root` and `freeze_manifest` only), so no State hash of any snapshot moves, and a State frozen with `DATA = A` and one with `DATA = B` have the same hash (row 4). Each `repo_state.relative_path` is the template, which `repo_leaf` hashes as it is today. |
| the value of source 1 and 2 | never recorded. `[local_variables]` holds the recipe's defaults, never an install's value |
| the schema | **`SnapshotSchema.CURRENT = "1.5"` unchanged**; `document.schema_version` is untouched. A build without this feature reads the `.gts` and ignores the table (a `GtsDocument` keeps unknown top-level tables), and places a `$DATA/x` entry as a literal folder: that is the cost of D6 (a), and why the table is the only record |
| the loader | `RegistryTranslator.from_gts_document` sets `registry.local_variables` from the table (`{}` -> `None`); a `.gts` with no table loads unchanged |
| `status`, `view-tree`, `--json` | print the template and, beside it, the resolved place (`place=...`), only for an entry whose `relative_path` has a reference; every other line is as in 9.6.0 |

### L6. The command (lane CLI)

```
cgitsync mount                                   list each variable
cgitsync mount NAME=PATH [NAME=PATH ...]         set each for this install
cgitsync bootstrap SOURCE [NAME] NAME=PATH ...   hold the value for the whole install, write it after the root is in place
cgitsync initialise SOURCE NAME=PATH ...         the same, nested
```

- `mount` is a plain word and `NAME=PATH` a positional argument (`DevSpecs.md` *CLI Grammar*): `mount` has no subcommand and no option. It is in the
  **Minimalist** tier of `cgitsync --help`: `cli/help_format.py` adds `**mount_command.COMMANDS` to the Minimalist group, as it does for
  `version_command.COMMANDS` (**`cli/help_format.py` is therefore a CLI lane file**).
- It mirrors one client method, defined next. The CLI parses each `NAME=PATH` with `parse_assignment`, builds `dict[str, str]` and prints what the
  client returns; it holds no rule of its own and imports no `tree/` class but `parse_assignment`.
- **`bootstrap` and `initialise` take trailing `NAME=PATH` arguments** (`nargs="*"`, a word holding `=` and no `/` before it is an assignment;
  `bootstrap`'s optional `NAME` positional is the project name, which holds no `=`). They are validated before anything is cloned and held in memory
  for the whole run, so every `$NAME` entry resolves with them; **written to the file once the root is in place** and before the first `$NAME` entry is
  cloned (the root may be cloned into CGSHOME itself, so the file cannot exist earlier). They are source 1 from then on.
- `mount` writes nothing but `.cgitsync/local-variables.toml`; it changes no `.cgs`, no `.gts`, no repository.

**`ComplexGitSyncClient.mount_variables(assignments: dict[str, str]) -> MountReport`** (lane CLI; `{}` lists, writes nothing):

1. Load the document and tree as `status` does (the root `.cgs` named by the `.gts` or the install). No document: refuse by name, `no .cgs found: run mount in an installed tree`.
2. Each name must be declared or be `DATA`; otherwise refuse before anything is written: `unknown variable NAME: this install's .cgs declares D1, D2` (`declares no variable` when none).
3. For each assignment whose value differs from the mounted one: `with_mounted`, then `to_file`. `written` holds those names, `unchanged` the others.
4. `moved` is `new.moved(previous, tree.local_variable_entries())` **filtered by the client to the places that hold a clone at `old`** (a `.git` there); nothing is moved, created or deleted.
5. Return the `MountReport`. A raised error leaves the file as it was.

**The lines printed, word for word** (`cli/mount_command.py` prints; the client returns the data only). `NAME`, `VALUE`, `SRC`, `PLACE` are the
fields of a `VariableRow`; `TEMPLATE`, `OLD`, `NEW` those of a `MovedPlace`; the separator is two spaces:

```
no argument, one line per variable, declaration order:      NAME=VALUE  source=SRC  place=PLACE

per name in report.written, argument order:                 mounted NAME=VALUE
per name in report.unchanged, argument order:               NAME=VALUE is already mounted
per entry in report.moved:                                  place changed: TEMPLATE  OLD -> NEW
when report.moved is not empty, once, after those lines:    nothing was moved: move each repository by hand to its new place, or mount the old value again
when something was written and report.moved is empty:      no cloned repository changes place
```

Exit code 0 on success; a refusal exits as every `ConfigValidationError` does today (`cli/exit_codes.py`).

### L7. The Minimalism map's row (the ring interface it lands on)

| New surface | Ring interface | Verdict |
|---|---|---|
| `cgitsync mount` (and `NAME=PATH` of `bootstrap` and `initialise`) | `.cgs` is the API of USER (ring 3 to 4), and `local_var` its one declaration; the value is the install's own (ring 3), written to a file the State never sees | stays: executing, needed to run standalone (autonomous rule); no provider call, no hash |
| `ComplexGitSyncClient.mount_variables` | the client is the gate of GitTree; it only reads and writes one install-local file | stays: the one mirror of `mount` |
| `LocalVariables`, `parse_assignment` | Ring 0, `tree/local_variables.py`; imports no Git, hashes nothing (no `MerkleRoot` use) | stays |
| the `.gts` table `[local_variables]` | `.gts` is the API of DEV (ring 2 to 3); a record of the recipe's defaults, outside every hash | stays |

### L8. Lanes, files and the ceilings (what F0 found in `src/`)

Lane files, as frozen (the ticket's list, corrected where F0 found the code elsewhere):

| Lane | Owns |
|---|---|
| LV | new `tree/local_variables.py`, new `tests/unit/test_local_variables.py` |
| PARSE | `tree/cgs_format.py`, `tree/discovery.py` (the nested-`.cgs` refusal, one call), new `tests/unit/test_local_var_format.py` |
| TREE | `tree/git_tree.py`, `tree/registry.py` (the entry's place, the `.gts` table, the loader; **added to the ticket's list**), `tree/gts_document.py` (only if a `validate` hook proves necessary: the table needs none), `tree/mount_guard.py`, `orchestre/gitignore_sync.py`, `orchestre/installer.py`, `tests/unit/test_gts_document.py`, `tests/unit/test_mount_guard.py`, new `tests/unit/test_local_var_tree.py`, one new test under `tests/integration/` |
| CLI | new `cli/mount_command.py`, `cli/__init__.py`, `cli/help_format.py` (**added**), `cli/help_text.py`, `cli/minimalist.py`, `cli/cgshome_guard.py` (**added**: `mount` joins `WRITING_COMMANDS`), `orchestre/client.py` (`mount_variables` only), new `tests/unit/test_mount_command.py`, `tests/unit/test_cli_grammar.py` |
| DOC | `README.md` (a paragraph on `$DATA` and where `--help` shows `mount`; **no command row**, `README.md` holds no command table), `tutorials/09_local_variables.md` (new), `tutorials/README.md` (its index row) |

**The tutorial is `tutorials/09_local_variables.md`**, titled *Tutorial 9: one recipe, a data folder of each install*.

**Ceilings, measured 2026-12-22** (`pixi run check-ceilings`, equal to `scripts/ceiling_baseline.json`, so **no headroom**): `orchestre/client.py` 1447,
`orchestre/installer.py` 761, `cli/minimalist.py` 437, `cli/__init__.py` 99, `tree/gts_document.py` 382, `tree/registry.py` 489 and
`orchestre/gitignore_sync.py` 171 LOC are all at their baseline; `tree/cgs_format.py` has 4 LOC, `tree/git_tree.py` 12 and `cli/help_text.py` 2.
D7 raises no ceiling, so a lane puts every new line it can in `tree/local_variables.py`, `cli/mount_command.py` (new) and a new test, and leaves
the shared files a call each. A lane that cannot stop under its baseline **stops and reports** to the orchestrator, which asks the owner for that
one raise at Gate A; it never raises one itself (`scripts/ceiling_baseline.json` belongs to no lane).

### L9. Guards that stand aside, and the limits (found at the round-2 quote, owner-accepted)

- **The "not under its parent path" guard is skipped for any entry below a variable**, a nested child of a variable entry included
  (`client._clone_registry_entry` and `RestartOperation` test `tree.local_template(entry) is None` first). A child of `$DATA/CGSil2` that its
  nested `.cgs` writes as `../CGSih1` shows in `status` as the template `$DATA/CGSil2/../CGSih1`, placed beside its parent: that is the nested
  file's own text, kept as written, not a defect.
- **`pull --force` loads its source twice**: the confirmation must precede the reset, and avoiding the second load needs a hook in `tree_commands.py`.
- **`release load` in place confirms against the current tree's outside places**, not the release's own (its registry is built inside
  `load_release`); the two agree while the release comes from the same recipe.
- **`bootstrap` asks nothing**: it builds a new workspace; `CloneGuard` still refuses a destination that holds unpushed work, and a clean clone
  already at an outside place is cloned again.
- **`mount` lists the entries whose own `relative_path` holds the variable** (`local_variable_entries`); a child that moves with its parent
  (the nested `CGSih1` above) is not named in `place changed`.
- **The environment value is read at every command**: a tree installed with `CGSDATA=...` needs it exported again, or a value mounted, for
  `status` to find the places.

## Dead branches (BranchProtection M5)

`tree/branch_findings.py` (`BranchWatch`, `BranchFinding`) finds a project branch that ended outside
`cgitsync` or is ending badly, and `status`, `branch list` and their `--json` hand it over. It writes
nothing: the Omniscience register is gx4g's, so gx4g records the finding (short ticket `gitRepo`).

| Kind | Severity | What Git and the ledger say |
|---|---|---|
| `vanished` | error | The commit logs record a push of the root branch; it is absent from origin (as of the last fetch) and from `closed/`; the ledger holds no relocation of it and no `branch delete` entry names it (a safe branch is deleted with nothing to keep, so it leaves no relocation). A branch closed by plain Git is this, with that fact in its evidence |
| `half-closed` | warning | `closed/B` in some repositories that follow the project, live `B` in others |
| `split` | warning | Live `B` in some, in none of the others (a branch each repository would be on under it, per `GitTreeBranches.target`) |
| `orphaned-private` | warning | A private/local branch `<P>_B` (or a twin's `ComplexGitSync_<P>_B`) survives with no project branch `B` |
| `closed` | info | `closed/B` in the repositories, none live: the healthy end |

**No answer is not dead.** A root with no remote-tracking branch has never been fetched, so it is judged
by nothing; a fetch that fails leaves the old refs, so nothing becomes `vanished` by it. The tag, the
default branch, `ancestors` and `<name>.archived-<date>` (`memory reboot`) are never judged. A finding is
content-addressed: its `name` is the hash of everything it says, and it is **not** hashed into `H_GLOBAL`.
No provider is called, and no command is added: it is read through `branch list`, `status` and the client
(`branch_findings()`, `branch_list_json()`).

## OP, the boundary of G (OpBoundary)

A project is a graph `G{NAME, NODE, EDGE, OP}`. The operations on G the owner named at OpBoundary Q2, the ones
that write or reach outside the tree, enter `cgitsync` through one class, `Op` (`orchestre/op_boundary.py`, ring 3, a wrapper of the client): asked by
G itself (`internal`: the CLI enters through `RoutedClient`) or by GX4G (`external`, through the Python API). The
routed set is `WRITING_METHODS`, `verify` with `repair`, and `fetch`; reads stay direct, and no command is added.
The install (`initialise`, `bootstrap`), `repo_create`, `unlock`, `memory_init`, `memory_clone` and the `omniscience`
methods are outside that set and still go direct.

- **`Op.run()`** is the result on the GitTree, refusal included (IntegrityMount). It logs `op` (operation, origin)
  to the run log.
- **`Op.is_poe()` is `isPoE(OP)`, and returns `OP*`** (`OpStar`): the operation's name, `*NAME` (`*` then the
  project's name, a name of its own: the `*` signals the PoE, which is never written) and `SHA256(G.MerkleRoot)`
  (`MerkleRoot.content_digest` of the tree's `gittree_root`). Never a branch, a commit message or a path.
- **The level bounds it: four bits, `.PUBLIC = {1,1,1,1}` the invariant.** `.USER {1,1,0,0}`, `.DEV {1,0,0,0}`,
  `.OPX {0,0,0,0}`. `NAME` exposes `*NAME` and the hash, `NODE` the repositories, `EDGE` the mounts between them,
  `OP` the operation carried on those edges: `*NAME{NODE, EDGE*} = G{NAME, NODE, EDGE, OP*}`, and
  `*G.poe = OP*.poe`. Until MemoryMount records the level at install, it is read from the tree's profile (USER is
  `.USER`, DEV is `.DEV`).
- **The origin never enters `OP*`**, so an external request is never exposed more than the same internal one.
- **Sigma in the register.** `OmniscienceRecord.sigma`, the number of parts a `*G`'s level exposes, is shown in the
  record's `[record]` table and committed only when present, like `published_state_id`: a record without it keeps
  its hash and `GLOBAL_SCHEMA` stays 1. `omniscience register` is not restricted to PoE graphs yet; that refusal
  comes with ProviderMigration (LinkAtCGS §3b).
- `Op` calls no provider and writes nothing to the register itself.
- **The levels have a code** (`orchestre/op_levels.py`): `OPX`, `DEV`, `USR`, `PUB`, three letters, case-sensitive (`USR` is
  `USER`'s). They inherit: `OPX` ⊃ `DEV` ⊃ `USR` ⊃ `PUB`. `.cgs` is the only way in: `LevelCommand.of(project, code)` is the
  command a level calls for (`cgitsync bootstrap yyyy-opx.cgs`, `bootstrap yyyy-dev.cgs`, `initialise ../install.cgs`; none for
  `PUB`), emitted and never run by `Op`, since a node may be another machine. The code comes from the caller (a
  GX4G node), never from `Op`.
- **GitRepo-ALPHA == GitRepo-BETA** (`Leaves`): `Op.is_poe(beta=)` adds `leaves` to `OP*` at the levels that expose nodes: per
  leaf, `equal`, `different`, `absent-beta`, `absent-alpha`, or `unverified` without a BETA side. Leaves are compared by their
  schema-1 hash (`repo_hash`), and only the verdict leaves. The BETA side is a registered State (`Leaves.of_state`); reading
  it from `.omniscience` is the BETA tool's, to come (LinkAtCGS FD1).

## The workspace lock (StateLocking)

*Landed 2026-10-27 (StateLocking D1-D4, owner).* Two `cgitsync` commands writing
one workspace at once used to be stopped by nothing: a ledger entry could be
dropped with only a line in a run log, two tree-wide Git commands could meet
`index.lock` halfway through a tree, and a fold could run while a command
wrote into the directories it moves.

- **One lock per workspace, on one machine, no daemon.** `.cgitsync/.lock`
  (`tree/workspace_lock.py`). It is local like `.cgitsync/logs/`: it sits beside the
  `.memory` mount, never inside it, so the fold never moves it and a push never
  carries it.
- **The client takes it (D1).** `orchestre/workspace_locking.py` wraps each method
  in `WRITING_METHODS`, so the CLI and a Python caller are covered by the same
  code and the lock is taken before any repository is touched. Adding a client
  method that writes means adding its name there; `test_state_locking.py` fails
  when a name in the list does not exist. A workspace with no `.cgitsync` yet
  (`initialise`, `bootstrap`) has nothing to protect and runs unlocked.
- **Refusing, not waiting.** The second command exits `1` naming the workspace,
  the holder's command and process and the lock's age. The read-only commands
  (`status`, `view-tree`, `verify check`, `memory status|list|show|explore`) never take it.
  `verify repair` does: `verify(repair=True)` rewrites the `HEAD` cache, so `WRITING_WHEN` locks `verify` only when its `repair` argument is true.
  `autofix` does: the CLI command always repairs, and the client has no
  diagnosis-only method to leave out (StateLocking §4 listed its diagnosis as
  read-only; there is none to list).
- **A killed process (D4).** The holder is judged dead when its process id no
  longer exists on this machine. The lock is then *stale*: it still refuses,
  and `cgitsync unlock` (D2) removes it: the command only calls the client's
  `unlock(cgshome, force=False)`. `unlock` refuses a live holder unless
  `--force`. Age alone never clears a lock, because a long run is alive.
- **A refused ledger append is no longer quiet (D3).** `_append_ledger_entry` still
  logs `ledger_append_failed` and lets the command succeed (its State exists and
  its Git work is done), and now also emits a `UserWarning` the person sees.
- **What it does not cover.** Two machines are never in one lock's reach: that is
  `autofix`'s `repair_divergent_user` and Omniscience. The temporary name
  `MemoryStates.write_atomically` shares (`.<name>.tmp`) is only a risk between
  two writers of one workspace, which the lock now keeps apart.

## Local Git Register and Sync Ledger (`.lgr`)

Each project maintains a project-local register file named `<Project_name>.lgr`.
The file is a TOML document with three sections:

| Section | Purpose |
|---|---|
| `[register]` | Current snapshot pointer (id, hash, path) |
| `[[snapshots]]` | Stable `gts-XXXXXX` identifiers, deduplicated by SHA-256 hash |
| `[[ledger]]` | Append-only DAG of sync operation events |

### Register and Snapshots

The `.lgr` register is responsible for:

- assigning one local id to each generated `.gts`
- tracking the current snapshot associated with the project
- staying in sync with the project-local lifecycle state

`print(.gts)` and `pull(.gts)` are available. Snapshot writes update the
project-local `.lgr` register and keep the current snapshot pointer aligned.

### Sync Ledger (`[[ledger]]`)

Every synchronisation operation that produces a `.gts` snapshot is recorded as
an immutable event appended to the `[[ledger]]` array.  Events form a directed
acyclic graph (DAG) via `parent_sync_ids`, enabling full reconstruction of
workspace evolution history.

**Event schema:**

```toml
[[ledger]]
sync_id         = "lgr-000001"      # sequential, lgr-XXXXXX format
parent_sync_ids = []                 # list of parent sync_ids (DAG links)
operation       = "clone"            # command_origin that produced the snapshot
timestamp       = "2026-05-20T19:48:50.159Z"
actor           = "username"         # OS user detected at event time
workspace_hash  = "<sha256>"         # document.snapshot_hash of the .gts file
gts_snapshot_id = "gts-000001"       # links to [[snapshots]] entry
affected_repos  = ["demo", "dep-a"]  # sorted list of repo names in registry
```

**Guarantees:**

- Events are **append-only** — past events are never modified.
- `workspace_hash` is the canonical SHA-256 digest (`GtsDocument.snapshot_hash`)
  linking each ledger event directly to the immutable workspace state.
- `parent_sync_ids` chains events into a DAG; the first event always has an
  empty list.
- `SyncLedger.history()` and `SyncLedger.replay()` return events in topological
  order (parents before children), enabling deterministic replay.

**Python API:**

```python
from ComplexGitSync import SyncLedger

# Direct ledger access
ledger = SyncLedger("project/demo.lgr")
history = ledger.history()   # topological order
replay  = ledger.replay()    # alias for history()

# Via ComplexGitSyncClient
client.get_ledger_history("project/demo.lgr")
client.replay_ledger("project/demo.lgr")
```

---

## What a State's name is computed from

A **State** is one `.gts` snapshot, written at `.cgitsync/state/<hash>.gts`.
The hash is the document's own content digest, so the same tree yields the
same file name on any machine — which is what makes a memory portable, and
what lets two writes over an unchanged workspace produce one State instead
of two.

**A State is named by what it contains; the ledger is ordered by time.**
Those are the two halves, and each keeps out of the other's business: a
State says *what* a workspace held, an entry in the ledger says *when* it
was seen and by what. Being seen twice is two entries pointing at one
name, which is why nothing counts occurrences in a file name any more.

### The hashes, the levels and the proofs moved to `MerkleCore.md`

The three levels (`H_REPO`, `H_GITTREE`, `H_STATE`, `integrity_schema` 1 and 2), the inclusion proof, the rule that a
released integrity schema is immutable, and the rule that a reader meeting a higher version refuses by name are
specified in [MerkleCore.md](MerkleCore.md) §2, word for word as they stood here (MerkleRelease M0, 2026-12-05). So are the
release root and its link to a tag `<project>-M.m.p`, which are new there. This section keeps what sits beside the
hash: what is identity and what is metadata, and the files next to a State.

### Identity, or metadata

The rule: **identity is what the workspace *is*; metadata is what was
observed about it on one machine.** Only identity is hashed.

| Hashed — identity | Not hashed — metadata |
|---|---|
| `project.name` | `project.root_absolute_path` — where this tree was materialised |
| Each repository's `relative_path`, and the tree order that follows from it | Each repository's `absolute_path` and `parent_absolute_path` |
| `name`, `node_type`, provider, owner, repo name, group, provider URL | `source_cgs_path` — where the `.cgs` happened to sit |
| `commit_sha`, the three refs, `fallback_branch` and why it applied | `access_protocol` — ssh or https is a transport preference |
| `repo_lifecycle_state`, `sync_state`, `discovery_state`, `worktree_state`, `is_reachable` | `private` / `writable` — what commands may touch a repository, not what it is |
| `tree_state` and the `freeze_manifest` | `generated_at`, `command_origin` — facts about the run |
| | **Toolchain versions** — cgitsync, git, pixi, dvc, git-lfs |
| | **Environment records** — machine, Python and tool versions, credential facts and manifest digests |

**Toolchain versions are the one worth stating twice.** They belong to the
ledger entry, never to a State: hashing them would give one tree two names
on two machines running different git versions, and a version bump would
rename every State in a workspace.

**The tool's own version once leaked in exactly this way**
(`memory-dev_1-2_StateVersionLeak_DevPlanTicket.md`): an earlier
canonicalisation hashed the running package's `CGS_VERSION`, so two builds
named the identical tree twice. An earlier one still hashed the three path
rows above and ordered repositories by absolute path — a location, not an
identity. Schema 1 hashes neither.

### What sits beside a State

| Path | What it is |
|---|---|
| `.cgitsync/state/<hash>.gts` | The State |
| `.cgitsync/state/<hash>.cgs` | The spec it was built from — part of what that State was |
| `.cgitsync/env/<hash>.toml` | The content-addressed Environment record observed when a ledger entry was written; metadata only, never part of the State hash |
| `.cgitsync/<project>.lgr` | The register, at one path. It used to be copied into every state directory before each write |
| `.cgitsync/logs/<command>-<timestamp>.log` | A record of a run, named for the run. Two runs leaving the tree identical share one State and keep their own logs. **Local only**: never folded into the memory repository and never pushed, and only the 200 most recent are kept (`CommandRunLogger.MAX_RUN_LOGS`, deleted oldest-first by whichever writer creates a new one, never the one just written). `autofix` reads this folder, which is why it must stay out of the fold |
| `.cgitsync/.cgs/<project>-<branch-slug>.cgs` | The stable copy of the hand-authored spec the tree was last built from — one file, overwritten on every write |
| `.cgitsync/.memory/.cgs/<project>-v<N>.cgs` | **Not** the stable copy above, and never overwritten: `memory reboot`'s export of the tree's *current shape* (`to_cgs()` against the loaded `.gts`, not a hand-authored file), one file per reboot, `N` incrementing from the implicit, never-written `v1`. A permanent, ordered record of every shape this project's memory has ever described — the one thing a reboot's own "clear this branch's tracked content" step does not clear (`memory-dev_1-4_MemoryReboot_DevPlanTicket.md` §1.4, §2) |

Writing a State goes through a temporary file in the same directory and one
rename, so a reader never sees a half-written snapshot.

---

## The Omniscience register

*Added by OmniscienceRegister (owner's answers D1 to D5, 2026-10-21). The
architecture is `Omniscience` (`DevTickets`); this section freezes what is
hashed, because whatever is frozen here is hashed for ever. A change to
anything in it is `GLOBAL_SCHEMA = 2` with schema 1 still verifiable.*

One private repository, `github:flipoyo/omniscience`, mounted at
`.omniscience` (private/distant and read-only to inspect, private/local and
writable to contribute; `omniscience mount`). It holds one branch per project
branch (`<project>` for `main`, `<project>_<branch>`: the private/local rule)
holding **records**, and one reserved branch, `_global`, holding the **index**.
A project named `_global`, or any branch that would be filed on `_global`, is
refused when registering and its records are never accepted. OmniscienceRegister
defined the formats and computed them; OmniscienceAppend writes to the register
(*Appending to the register*, below).

### The record

`register/<record_hash>.toml`, canonical TOML (`omniscience/omniscience_record.py`,
`OmniscienceRecord`). Its hash is taken over **canonical JSON** of the committed
fields (sorted keys, no whitespace, UTF-8, as `.gts` does), so the file's own
layout never matters.

```toml
[record]                      # claims: not committed
schema = 1
project = "ComplexGitSync"    # committed
recorded_at = "2026-10-21T10:00:00Z"
contributor = "dev@example.org"          # a claim; a Git signature is the evidence

[operating_space]             # committed, except os_state_hash (derived)
os_id = "<64 hex>"
project_branch = "main"
state_id = "state(<64 hex>)"
gittree_root = "<64 hex>"
local_ledger_tip = "sha256:<64 hex>"
local_memory_git_commit = "<40 or 64 hex>"
os_state_hash = "<64 hex>"

[memory_repo]                 # committed, except remote_locator (addressing)
repository = "github:owner/.memory"      # canonical identifier, never a credential
mount = ".cgitsync/.memory"
ref = "refs/heads/ComplexGitSync"
commit = "<immutable commit>"
remote_locator = "..."                   # optional, not committed

[published_state]             # id committed; the rows are evidence, checkable against it
id = "sha256:<64 hex>"                   # the digest the ledger already uses for the rows
[[published_state.repo]]                 # repository, ref, commit, and the remote's witness
```

- **Committed** (the preimage): `schema`, `project`, the `operating_space`
  fields, the `memory_repo` fields but `remote_locator`, and `published_state.id`
  when there is publication evidence. Nothing else.
- **Not committed**: `recorded_at` and `contributor` (so the same registration
  made twice is one file), `remote_locator` and every URL alias or credential,
  the individual publication rows (they verify against `id`), every access
  status, and the lag fields of the time reference (empty: owner's D4). The
  owner's illustrative `[local]` table is dropped: each of its fields is already
  committed in `operating_space` or `memory_repo`.
- `os_id` is `SHA256(UTF8(NFC(project)))` (`OperatingSpace.id_of`). That it is
  the id of `project` is checked where the id is computed, not in the pure
  record module.
- `commit` is the **immutable commit** that defines the historical read; a
  mutable ref moving afterwards is not evidence of corruption. A record is
  built only from the **committed** memory: the State folded into the mount,
  the mount clean and its `HEAD` on its remote (`omniscience record`).

### The hashes (`merkle/merkle_root.py`, `GLOBAL_SCHEMA = 1`)

Every tag differs from schema 1's, so a global digest is never a State, tree or
repository digest. The tree shape (RFC 9162 §2.1.1, split at the largest power of
two below N) and the empty root (SHA-256 of the empty string) are the ones
schema 1 uses, in the same class; its inner node uses the global tag.

```
H_OS_STATE  = SHA256( b"CGS:OSSTATE:v1\x00"    || canonical_json({os_id, project_branch, state_id,
                      gittree_root, local_ledger_tip, local_memory_git_commit,
                      memory_repo: {repository, ref, commit}}) )
record_hash = SHA256( b"CGS:RECORD:v1\x00"     || canonical_json(preimage) )     -> the file name
leaf        = SHA256( b"CGS:GLEAF:v1\x00"      || canonical_json({os_id, project_branch, state_id,
                      os_state_hash, record_hash}) )
H_NODE      = SHA256( b"CGS:GNODE:v1\x00"      || raw(left) || raw(right) )
checkpoint  = SHA256( b"CGS:CHECKPOINT:v1\x00" || canonical_json(body) )         -> the file name
```

`H_OS_STATE` leaves out `memory_repo.mount` (reconstruction context, not a
commitment) and the publication evidence.

### The global index (`omniscience/global_index.py`, `GlobalIndex`)

- **A leaf is one registration**: one branch head and one State commitment,
  never `os_id` alone, so one branch or one moment cannot overwrite another.
- **Order**: the UTF-8 bytes of `os_id`, `project_branch`, `state_id`, then
  `record_hash`, in that order.
- **Duplicates**: the same record twice is one leaf, because a registration is
  idempotent. Two different records for one State are two leaves, ordered by
  record hash; whether a second is *accepted* is OmniscienceAppend's.
- **The empty index** has the empty root.
- **`H_GLOBAL`** is the root over the ordered leaves.
- **Proofs**: a global proof is a `GlobalInclusionProof`: it dispatches on the
  global schema, uses this section's tags, and shows its schema, leaf index,
  tree size and root, never its path (MerkleRoot, owner, 2026-10-27).
- **Checkpoints**, in `checkpoints/<hash>.toml` on `_global`: a body of
  `schema`, `parent` (the previous checkpoint's name, empty for the first),
  `global_root` and the sorted `records` hashes it covers. A checkpoint's name
  is the hash of its body, which never contains its own name, so a checkpoint
  is never hashed while it is being built. The index is derived only from
  **accepted** records.

### Who may claim a project (D5)

The first accepted registration of an `os_id` records its contributor; a later
one from a contributor without push right on that project's branch is refused
by the provider, which refuses the push. `cgitsync` records only the
`contributor` claim and does not rank two contributors of one project.

### Appending to the register (OmniscienceAppend)

*Added 2026-10-21 (owner's answers: signing recommended and not required; a
deletion is confirmed only by the owner's signed note; observations only when
typed; a missing repository is a warning that becomes a permanent failure when
repeated for long).* Everything that writes to the register is an **append**:
a commit on top of the remote's tip, pushed fast-forward only. Nothing is
forced, rebased, merged, amended or deleted, here or by any command.

- **`omniscience register [--state S]`** (`omniscience/omniscience_control.py`,
  `IntegrityControl`; DEV trees only, refused by name in a USER tree before
  anything is touched; needs the mount writable and clean). It builds the
  record of `omniscience record`, refuses one that does not validate, appends
  it to the project's branch, then extends the checkpoint. **Validation**: the
  `os_id` is the id of the project's name; `H_STATE` and `H_GITTREE` are what
  the State on disk recomputes to; `memory_commit` is held by the memory's
  remote. Push right is the provider's to answer.
- **One append primitive** (`omniscience/omniscience_appender.py`). The commit is
  made on a detached `HEAD` on the branch's tip, so a failed attempt moves no
  branch of the mount and a crash between commit and push leaves only an
  unreferenced commit. A push refused because another contributor appended is
  retried from their tip, the writer asked again what to write (after their
  append the answer may be nothing, or a checkpoint that now covers their
  record too); six attempts, then the caller is told to try again. A push
  refused for any other reason is raised unchanged. A failed commit resets the
  scratch worktree, so nothing stays staged. A file the tip already holds
  with **other** content is refused before anything is written
  (`RegisterAppender._refuse_rewrites`, Omniscience §10 item 8, 2026-10-27).
  Every register file is named by its content, so that is a collision or a
  register edited by hand, and it is never overwritten. The same bytes again
  are no change.
- **Idempotence**: a record is the file `register/<record_hash>.toml`; if the
  tip holds it, nothing is written. The same registration twice, or after a
  crash, is one record.
- **Proposed and accepted** (`omniscience/omniscience_checkpoints.py`,
  `GlobalCheckpoints`). A file added with plain `git` is *proposed*. It is
  *accepted* only if it parses, is named by its own hash, is filed on the branch
  its project and branch name, carries the `os_id` of its project, is not for a
  reserved name, and its memory commit can be fetched from the memory
  repository it names. A record that cannot be checked from here (its memory
  cannot be read) is unaccepted and tried again at the next checkpoint. The
  rest stay where they are, are printed as unaccepted with the reason, and never
  enter `H_GLOBAL`. Acceptance is sticky: a record an earlier checkpoint
  covered is only required to still be present.
- **Checkpoints** are `checkpoints/<hash>.toml` on `_global`, each naming its
  parent. A new one is appended only when the accepted set grew; it is derived
  from the whole register each time, so a lost race re-derives it. The chain is
  **reported, never repaired** when: the remote's `_global` no longer contains
  the tip this tree last found sound (`rewritten`, compared with the tip kept
  in the mount's own `.git/omniscience-seen-global`, because a plain `fetch`
  moves the remote-tracking ref); a checkpoint is not named by its hash or names
  a parent that is absent; the chain has two heads; or a record an earlier
  checkpoint covers is gone. Each gives `status` `rewritten` or `refused`, a
  `problem`, and no new checkpoint.
- **Observations** (`omniscience observe [project]`,
  `omniscience/omniscience_observer.py`, `omniscience/omniscience_observation.py`): one file
  `observations/<hash>.toml` on the project's branch per finding, named by the
  hash of everything it says (tag `CGS:OBSERVATION:v1`). They are evidence
  beside the registrations, **not leaves**: no observation enters `H_GLOBAL`,
  removes a leaf or rewrites a record, so adding one is not a schema change.
  Targets: the memory and each published repository of every record of the
  project. A probe is `ls-remote`, then a fetch of the commit; what Git printed
  is sorted by `ObservationStatus.of_git_failure`, and the unrecognised is
  `UNKNOWN`, never guessed. Statuses: `AVAILABLE`, `ACCESS_DENIED`,
  `UNREACHABLE`, `NOT_FOUND` (the host says it is not there; a private
  repository can answer that without access), `COMMIT_MISSING`, `REF_MISSING`
  (the ref is gone, the commit is still served), `CLOSED` (the remote answered,
  the ref is gone and the ledger's relocations declare the close; a failed
  fetch never gives it), `UNKNOWN`, `DELETION_CONFIRMED`. The last is never
  probed: it is the owner's note (`--confirm-deleted REPOSITORY --reason`), only
  for a target the host still says is `NOT_FOUND`, in a commit signed with
  `--gpg-sign`; if Git cannot sign it, nothing is recorded. Only `https://`,
  `ssh://` and `git@` addresses and `provider:owner/repo` identifiers are
  handed to Git, never a local path a record names, and a record's published
  rows are refused unless each has a repository, a ref and a hex commit, none
  starting with `-` (they are outside the hash, so anyone can write them).
  A hand-written observation is read as written: its signature is not
  verified on read, so "signed" holds for what `observe` writes. A mount
  killed between writing and committing is refused as having uncommitted
  changes; discard them and run again.
- **Completeness** (`omniscience/omniscience_completeness.py`, `CompletenessReport`): per
  target the latest finding; the verdict is `ok`, `warning` or `failure`.
  `NOT_FOUND` is a warning, and becomes a permanent failure once there are at
  least `PERMANENT_AFTER_COUNT` (2) consecutive `NOT_FOUND` findings whose first
  and last are at least `PERMANENT_AFTER` (7 days) apart. Any other finding in
  between, `AVAILABLE` included, starts the count again. `ACCESS_DENIED` and
  `UNREACHABLE` never escalate. These two numbers are this module's choice, not
  the owner's; changing them is a change here first. `observe` exits 1 on a
  permanent failure.
- **Not built here**: a `register` of several States at once.

### Asking the register (OmniscienceQuery)

*Added 2026-10-21 (owner's answers: nine subcommands, one per API method; a
temporary clone for authorized memory reads; anyone the provider lets read the
register may ask).* `Omniscience` (`omniscience/omniscience.py`) only reads, and
the CLI and `ComplexGitSyncClient` mirror it one to one. The register is fetched
into the mount's remote-tracking refs (never the worktree), a registered
`.memory` is cloned into a throwaway directory under `.cgitsync/`
(`SystemClock.scratch_directory(prefix, parent)`) and removed, and nothing is
written to the register, a memory or the tree. `cgitsync` adds no check of its
own: the provider decides who may read, and refusing is `unauthorized`.

- **Five outcomes** (`omniscience/omniscience_answer.py`): `verified`, `invalid`,
  `unavailable`, `unauthorized`, `not_registered`. A memory read that does not
  verify also carries a `detail`: `remote_unavailable`, `commit_unreachable` (the
  registered ref does not lead to the registered commit: a local clone copies
  every object, so presence is never taken for reachability), `invalid_proof`,
  `ledger_corrupt` (including a ledger whose timestamps go backwards). `verified`
  is only said of what was checked, and a proof of registration never says a
  repository is available.
- **A registration is registered at a checkpoint.** A reader trusts a
  checkpoint, never a file beside it: a record counts only if the checkpoint's
  body names it, and the checkpoint is sound only if the root recomputed over
  exactly those records is the root it states, every record carries the `os_id`
  of its project's name, and each is filed on the branch its project and branch
  name. A file no checkpoint accepts is *proposed* and listed with its reason.
  `--checkpoint` takes any unambiguous prefix, so earlier registrations can be
  proved under the checkpoint that first covered them.
- **The proof** is a `GlobalInclusionProof` (path private) over the ordered leaf digests of the
  accepted records, checked against the checkpoint's stated root and size. Order
  in `history` is causal (the checkpoint that first covered the record), then
  the contributor's claimed time, then the record hash.
- **The register's own state** (`omniscience verify`): `intact`; `attested`
  (intact, and the index's tip commit has a good signature, `git log %G?`);
  `rewritten` (the remote's `_global` no longer contains the tip this tree last
  found sound, which only `register` and `observe` remember, so a tree that has
  done neither says `last_seen_tip_known: false`); `contradicted` (a forked or
  broken chain, a checkpoint naming a record that is gone, a root that does not
  recompute). Reported, never repaired. Branch protection is `not checked`.
- **The memory read** (`omniscience_memory.py`): the address (only a
  `provider:owner/repo` identifier becomes one; a ref or address starting with
  `-` is refused), the clone (a refusal is `unauthorized` when Git printed an
  access denial, else `remote_unavailable`, never "deleted"), reachability of the
  commit from the ref, the ledger chain at that commit and its tip against the
  record's, the ledger entry for the State, then the State: it must hash to its
  name and to the record's `gittree_root`. When it does not, the repositories
  whose own `repo_hash` fails are named (`diagnosis: located`); when the
  evidence cannot be read the answer says `diagnosis: unavailable` and guesses
  nothing. An unauthorized reader gets the registration and its proof, which
  are public, and none of the memory.
- **Availability is `omniscience status`**: the registration (which still
  verifies) and the newest observation of that repository. Only an `AVAILABLE`
  observation is `verified`; none yet is `unavailable` (`not_observed`), and any
  other finding is `unavailable` with that status as the `detail` and the
  observation attached. Observation is evidence beside the register and never a
  leaf (OmniscienceAppend).
- **`state --out FILE`** writes the verified State's `.gts` once, and refuses
  to overwrite a file; `cgitsync bootstrap FILE` then restores it elsewhere with
  the same project name, hence the same `os_id`.

## The hash-chained ledger: schema, storage and threat model

**This is the ledger ComplexGitSync writes.** One file per entry under
`.cgitsync/lgr/`, hash-chained, appended to by every command that writes a
State. The single-file `.lgr` described in the section above is the older
format: still read — every workspace created before this holds one — and no
longer written by anything.

Its rules were written in `IsolationPlan.md` §2, a planning document that no
longer exists; they are **binding**, so they live here. `src/` cites this
section, not a ticket: an archived ticket is a historical record and is
never edited, and a live schema must not sit inside one.

### Entry schema

One entry is these thirteen fields and the hash over them, and adding or
renaming one is a change to this section first:

| Field | Meaning |
|---|---|
| `seq` | Position in the chain, from 1, no gaps and no duplicates |
| `prev` | The previous entry's `entry_hash`; the genesis entry carries `sha256:` + 64 zeros |
| `recorded_at` | When the entry was written |
| `command` | The command that produced it |
| `argv` | Its arguments, secrets scrubbed |
| `state_id` | The State the entry records |
| `state_dir` | Where that State was written |
| `outcome` | How the command ended |
| `toolchain` | The versions that produced it: cgitsync, git, pixi, dvc, git-lfs |
| `commit_log` | The digest of the commit-log rows this entry wrote; absent when it wrote none |
| `environment` | `env(<hash>)`, pointing to `.cgitsync/env/<hash>.toml`; absent when none was observed |
| `release` | `semver` (the tool's version), `git_tag`, `project`, `project:version` (the root `pixi.toml`'s version, absent when it declares none), and one `artefact:<name>` pair per versioned artefact (`src` and `agent_contract` today; `data` once that ticket lands); absent except on the entry `freeze_release()` writes for an actual release. `project` and `project:version` are additive (ReleaseCommand): absent on older entries, which still verify |
| `relocations` | The address mutations this entry records (BranchAncestors WP3): one item per asset a branch alone held that was kept on `ancestors`, each with `asset` (`commit:<repo>:<sha>`, or `lgr:<repo>:<chapter>:<seq>` for a ledger entry), `from` (`<repo>:refs/heads/<branch>`, or `.../closed/<branch>` when kept at delete), `to` (`<repo>:refs/heads/ancestors`, `<project>_ancestors` in a private/local repository) and `ancestor` (the commit sha, or the entry's `entry_hash`, at its old address). A commit asset is the branch's tip, which stands for every commit it reaches. Absent except on the entry written by the step that keeps a branch |
| `entry_hash` | `sha256:` over every field above, in canonical form |

The toolchain is inside the hash like every other field, so an edited
version string is as detectable as an edited command. An entry written
before the field existed carries none, and hashes exactly as it did then —
the key is absent from the payload rather than present and empty.
`commit_log`, `environment`, `release` and `relocations` were added the
same way and follow the same rule: an older entry omits them and therefore
retains its original hash (`tests/unit/test_ledger_relocations.py` pins one).

**A relocation is verified against Git.** `verify` checks every recorded
relocation (`UNRESOLVED_RELOCATION`, structural): a commit must be reachable
from its `to` branch, locally or on origin, and a ledger entry must be found,
with the recorded `entry_hash`, in a history the `to` branch keeps. A move is
identified by `asset`, `to` and `ancestor`, not by `from`: closing renames
`x` to `closed/x`, and the delete that follows must find the relocation the
close wrote rather than record it again.

**The canonical form is an explicit field list**, serialised with sorted
keys and no whitespace — never "whatever the record happens to hold" — so
an unrelated addition to the entry object cannot silently change a hash.
`entry_hash` covers every other field and never itself.

### Storage

One file per entry, written with `O_EXCL` so two writers cannot silently
share a sequence number. The `HEAD` pointer beside them is a **cache and is
always treated as untrusted**: it is compared against the chain recomputed
from the entries, never believed. Permission bits are best-effort — a
filesystem that cannot honour them is not a reason to refuse to record
history.

### What is scrubbed

Command arguments and URLs are scrubbed of credentials **before** hashing
and writing, so a secret never enters the chain at all and no later pass
has to rewrite an entry to remove one.

### Threat model, and the rule that follows from it

The ledger is **tamper-evident, not tamper-proof**. Anyone who can write
the files can edit them; the chain's job is to make that visible.

Two consequences, both load-bearing:

- **A break contaminates everything downstream.** Once a link fails,
  `verify` reports every later entry as unverifiable rather than
  resynchronising on a later entry's own hash. Bytes that are
  self-consistent among themselves still describe a history nobody can
  vouch for.
- **`verify` never heals.** `--repair` corrects the untrusted `HEAD` cache
  and nothing else. Entries are never rewritten or deleted: a ledger that
  can be edited back into looking clean is evidence of nothing.

### What the chain is checked against

Two passes, and the second became possible only once a State was named by
its content:

- **The chain**, on its own: links, entry hashes, sequence gaps and
  duplicates, and the `HEAD` cache against the recomputed head.
- **The States on disk**: an entry naming a State that is not there
  (`MISSING_STATE`), a stored snapshot whose content no longer hashes to the
  name it is filed under (`STATE_DIGEST_MISMATCH`, preceded by
  `REPO_HASH_MISMATCH` for each edited repository and
  `GITTREE_ROOT_MISMATCH`), and a State on disk that no entry records
  (`ORPHAN_STATE`).
- **The commit logs**: rows that no longer digest to what the entry that
  wrote them recorded — edited, added or removed (`COMMIT_LOG_MISMATCH`), or
  all deleted by the pre-6.8.1 fold (`COMMIT_LOG_LOST`, a recorded loss) —
  and commit messages kept under a State that is gone
  (`ORPHAN_COMMIT_LOG`). The second is reported and never deleted: removing
  a record because the thing beside it went missing is how a record stops
  being one.

### Merging when the tree contains the tool

`pixi.toml` installs this checkout editable and the developer tree *is*
`CGSHOME` — the `NESTED` use case `tree/settings.py` names. So a tree-wide
checkout rewrites the code that runs the **next** command.

> **A checkout and the merge that follows it must be one command.**
> `cgitsync checkout <older>` then `cgitsync merge <newer>` makes the older
> build perform the merge, against a workspace the newer one wrote.

`merge --into <target>` (`operations.merge_into_tree`) is that one command.
The property it relies on is that **Python imports its modules at start-up**,
so a running process keeps the build it began with whatever happens to
`src/` underneath it; the code on disk when it finishes is the merged code.
Nothing may be inserted between its checkout and its merge that starts
another process, and the two must never be split into separate commands
again.

Three supporting rules:

- **Every repository is checked before any is touched**, so a conflict or a
  missing target leaves the whole tree on the source branch — the promise
  `merge_tree` already made, extended to cover the checkout.
- **`checkout` warns and never refuses** when it is about to install a
  different build (`ComplexGitSyncClient._warn_if_build_changes`). Checking
  out an older branch to read it is legitimate; `main_1-2_SnapshotVersionGuard`
  is what makes that older build fail honestly if it is then used.
- **A scoped call's preflight does not check branch alignment.** The shared
  preflight (`operations._run_preflight_checks`) enforces "this repository
  is on the branch the tree expects" for every other command, because for
  them that is a real precondition — `checkout`/`branch` were meant to have
  put it there already. `merge --into` is the one command whose job is
  taking a repository *from* wherever it sits *to* the branch named by the
  call, so "not yet there" is this command's input, not a fault. Without
  this, a `--private` or `--all` call run after an earlier scoped `--into`
  would refuse the very repositories it exists to move — see
  `main_1-1_MergeIntoScopeSync`.

### Creating a repository: the one thing this project asks another tool to do

ComplexGitSync used to state that it never creates a repository on a host,
"because that would mean a network call and a stored credential where there
is neither". The second half was the reason, and it still holds. The rule is
therefore amended rather than dropped:

> **This project stores no credential and implements no provider's API.**
> When a repository must be created, it runs the provider's own
> command-line tool, which the user has already signed in to.

| Provider | Tool | Signed in with |
|---|---|---|
| `github` | `gh` | `gh auth login` |
| `gitlab` | `glab` | `glab auth login` |
| `codeberg` / Gitea | `tea` | `tea login add` |

`git_repo/provider.py` (Ring 0) decides which tool and which arguments;
`git_runner.run_tool` runs it, because that module is the project's only
`import subprocess` and a second importer would put the decoding and
environment policies out of reach. The same split `tree/memory/repository.py`
already uses: decide in one place, run in another.

Three answers, and none of them is an exception for the ordinary cases:

- **created** — it did not exist and now does.
- **exists** — it was already there. Asked with `git ls-remote` before any
  tool runs, so creating a repository twice costs nothing and cannot fail.
  This is the normal answer for anybody who created it by hand first.
- **unavailable** — the tool is missing or signed out. The command to run is
  returned, and the exit code is `2` (*could not run*) — which is what this
  project did for repository creation before it could do any of it.

`cgitsync memory setup` (*The tree profile*) is the one other caller: it runs
`repo create` as its first step, so the same three answers apply.

Everything else about a repository is still plain Git.

### The commit log: what was written, and whether anyone else has seen it

**One file per State**, at `.cgitsync/commit-logs/<state hash>.toml`, so
"given this State, what was committed?" is answered by swapping one
directory name. Two tables, both **append-only**:

| Table | One row per | Fields |
|---|---|---|
| `[[commit]]` | Repository a `commit` wrote to | `entry`, `repository`, `repo_id`, `scope`, `branch`, `sha`, `message`, `authored_at` |
| `[[published]]` | Commit a `push` made public | `entry`, `repository`, `sha`, `remote`, `ref`, `at` |

`entry` is the ledger `seq` that wrote the row. `repo_id` is the
repository's position in the tree, which is what tells two repositories of
the same name apart; `scope` is `project` or `private`, the two halves of
one change. `remote` is the canonical `provider:owner/repository`, the form
`parse_repo_id` reads — never a URL, which can carry a user name.

**Publication is a row of its own, not a field inside the commit's row.**
An entry carries the digest of the rows it wrote, so a later `push` editing
a commit's row would break a digest recorded before that push existed. Rows
are therefore only ever appended, and every digest stays true for ever —
the same rule the ledger follows, for the same reason.

**The digest covers the rows one entry wrote, in a fixed order**: the
commits first, then the publications, each ordered by State name and then
by the order the file lists them. A `push` writes into the logs of the
States whose commits it publishes, which is why the order has to be stated
rather than assumed — an entry can write into more than one file.

**The push witness.** Right after each repository's push, `push` asks the
remote what it holds at the pushed ref (`ls-remote`) and records the answer
on the publication row: `remote_commit` (empty when the remote holds no such
ref) and `observed_at`. Both are absent on rows written before, and on a
row whose remote could not be asked; an absent field is neither serialised
nor hashed, so every older row and digest verifies byte for byte and no
State hash changes. `memory verify --published` re-asks read-only and
answers `attested`, `moved` or `unreachable` per witnessed row; `moved` is
reported and never repaired. A USER tree records the witness for its project
repositories too.

Nothing here records a path or a user name. A commit made outside
`cgitsync` gets no row at all: the memory speaks for what it watched.

### What a State records about the machine that wrote it

**One path, and it is the tree's own root.** Everything else a State
records — each repository's path, its parent's, the `.cgs` it came from —
is written against the tree as `$CGSTREE/...`, and a path outside the tree
is not recorded at all.

The reason is that a memory gets pushed. A snapshot that said
`$HOME/work/demo/docs` published one developer's directory layout to
everyone who could read the memory; `$CGSTREE/docs` says the same thing
about the tree and nothing about the disk. The root survives because a
snapshot handed to `pull` from outside any workspace still has to say where
its tree goes; it carries no user name, because `$HOME` is substituted.

`$CGSTREE` is deliberately not `$CGSHOME`: that names an environment
variable which may be unset or pointing at a different workspace, and a
path that resolves differently depending on a shell is the trap the token
exists to avoid. A reader resolves it against the workspace it found the
snapshot in — which is what makes a memory cloned onto another machine
rebuild *that* machine's tree — and falls back to the root the document
records.

The same rule governs a ledger entry's `argv`: a path inside the tree
becomes `$CGSTREE/...`, and a path outside it keeps only its file name.

### Which snapshot is "current"

The newest entry names it. Resolution asks the chain first, then falls back
to the single-file register and finally to the most recently modified
snapshot — the two rules that serve workspaces written before the chain
existed. Deciding from a filesystem timestamp is what the register used to
do to pick a parent, and it is what the chain exists to stop.

### The six answers `verify` owes

A verification pass ends in exactly one of these, never a blur of two:

| Answer | When | Exit |
|---|---|---|
| **verified** | A non-empty chain was read and every link checked out | `0` |
| **no history** | Nothing has been recorded here yet. A new workspace is not a broken one | `0` |
| **legacy** | History exists only in the single-file `.lgr` format, which carries no chain: readable, not verifiable | `1` |
| **corrupt** | A chain was read and it does not hold | `1` |
| **time-inconsistent** | The chain holds — every link checked out — and its own timestamps move backwards somewhere | `1` |
| **incomplete** | The chain holds, and the only loss is commit messages the pre-6.8.1 fold deleted (`COMMIT_LOG_LOST`, CommitLogLoss, owner 2026-10-27) | `0` |

`Finding` enumerates what "does not hold" can mean: `BROKEN_LINK`,
`BAD_ENTRY_HASH`, `SEQ_GAP`, `SEQ_DUPLICATE` and `HEAD_STALE` for the chain
and its cache, plus `MISSING_STATE`, `ORPHAN_STATE`,
`STATE_DIGEST_MISMATCH`, `REPO_HASH_MISMATCH` and `GITTREE_ROOT_MISMATCH`,
for the store-level pass that becomes
possible once a State is named by its content, `UNRESOLVED_RELOCATION` (a
recorded move whose asset is not at its new address), and `TIME_REGRESSION`
below. `COMMIT_LOG_LOST` is the one finding that says something is *missing*
without anything being wrong with what is there: an entry whose
`toolchain.cgitsync` is older than 6.8.1 (`ChainVerifier.COMMIT_LOG_FOLD_FIXED_IN`),
which records a commit log, and of which **no** row is left. That fold deleted
the pending commit logs; 6.8.1 fixed it and said the rows are not recovered.
The version is inside the entry's hash, so it cannot be lowered to excuse a
loss. A partial loss, a changed row, or a loss on a 6.8.1-or-later entry
stays `COMMIT_LOG_MISMATCH`. `INCOMPLETE` is below `CORRUPT` and
`TIME_INCONSISTENT` in `resolve_state`'s precedence. Omniscience accepts it
as a chain that holds (CommitLogLoss D2), which is trivially true: its memory
read checks the hash chain only and never reads commit logs, so a recorded
loss never reaches its answers (owner, 2026-10-27).

#### `time-inconsistent`, and why it is not `corrupt`

**The chain fixes the order of entries; each entry also says when it was
written. Put those together and each checks the other**: entry *N+1* was
written after entry *N*, which the hash chain proves, so `recorded_at`
moving backwards is a detected fault rather than a difference of opinion.
That is what turns a local clock reading from an unchecked claim into a
checked one, with no network, no signature and no third party.

It catches a clock corrected mid-session, a restored VM snapshot, a
dual-boot machine disagreeing about the hour — and a **backdated entry**,
which is the tampering case: a date cannot be forged downwards without
contradicting the chain around it.

**It is a verdict of its own, and never folded into `corrupt`.** The
history *did* hold; only the clock that stamped it did not, and the two
send a reader to look at completely different things. Calling an intact
chain corrupt is the specific false alarm this project has already paid
for once — see [MerkleCore.md](MerkleCore.md) §2, where a perfectly
good snapshot was reported as corrupt and the note that this "is the worst
possible answer, because it is not true and it invites deleting the one
thing that was fine". It still exits `1`: the history holds, but something
is wrong that a build gating on `verify` should not sail past.

**What it does not claim.** That the dates are *true*. A machine whose
clock was wrong from the start, consistently, produces a perfectly
monotonic chain of wrong timestamps. Absolute time needs a witness outside
the machine: the remote's answer to a push (the `PushAnchor` ticket, which
needs no Omniscience) and, across machines, the Omniscience layer, not this
one.

`integrity.resolve_state()` is the single authority on which findings mean
which verdict — structural findings beat `TIME_REGRESSION`, which beats
`ORPHAN_STATE` (reported, never fatal). Both the chain pass and the
store-level pass call it, so a finding cannot mean one thing to one of
them and something else to the other.

---

## The self-history record: schema and what has landed so far

**This is the AgentReport ticket's own record**, content-addressed the
same way an Environment record or an `AgentContractRecord` is —
`tree/memory/self_history.py`, `SelfHistoryRecord.digest()` over sorted-key
compact JSON, sha256, no prefix. Written to
`.cgitsync/.self-history/<hash>.toml` (the pending half); `memory push`
folds it into `.cgitsync/.memory/.self-history/<hash>.toml` (the folded
half, a repository of its own once adopted — see *What has landed so far*
below) leaf-first, before folding and pushing `.memory` itself.

### Entry schema

| Field | Meaning | Source |
|---|---|---|
| `ticket` | The ticket served, by its short name — never a path, which the lifecycle renames | Declared |
| `goal` | The ticket's objective, at most 3 lines of plain English | Declared |
| `action` | The main action taken, at most 3 lines of plain English | Declared |
| `worker` | `{role, vendor, model}` — the agent that implemented the ticket. `role` is validated against `.localSpec/AGENT.md`'s six-role roster | Declared |
| `orchestrator` | Same three fields, for the independent agent that quoted the work and wrote the record | Declared |
| `conformity` | `{spec_respect, gating, quality}`, each `{score, basis, reasoning}` — `basis` is `"measured"` or `"asserted"`, never blended; plus an optional `explanation`. Scored on the scale in *The conformity score* below | Declared |
| `contract` | The current signed `AgentContractRecord`'s own hash, or `""` when nothing is signed | **Observed** — `agent_contract.read_current_contract()` |
| `checks.status_errors` | This workspace's own `errors=` count, when a tree is loaded | **Observed** — `ComplexGitSyncClient._collect_status()` |
| `checks.lint_passed` / `checks.tests_passed` | Whether `pixi run lint`/`pixi run test` passed | Declared — the tool cannot run Pixi itself; `subprocess` stays confined to `git_repo/git_runner.py` |
| `state_before` / `state_after` | `state(<hash>)` ids | `state_before` Declared; `state_after` **Observed** when omitted (the ledger's own most recent entry) — both **verified** against the ledger regardless of who supplied them (see below) |
| `repos_written` | `[{repo, scope}, ...]` | **Observed** when `state_before`/`state_after` both resolve — `_repos_written_between` diffs the two States' own `commit_sha` per repo (WP4/D5); Declared otherwise (no `state_before` to diff against) |
| `pushed` / `pushed_reason` | Whether anything reached a remote, and on whose instruction | Declared |
| `recorded_at` | ISO timestamp, from the caller's own `ClockProtocol` — this module reads no clock | Declared, by the caller |

### The conformity score

An orchestrator's quote of the work is out of **100**, built from three
criteria the owner weighted at 33, 33 and 34. Each is scored from **0 up to
its own maximum**, and the total is their **plain sum**: no percentage, no
rounding, no average.

| Criterion | Maximum | What a full score means |
|---|---|---|
| `spec_respect` | **33** | Every rule in the specs was followed: lint and tests pass, `status` shows `errors=0`, `bump-build` done for `src/` and followed by `bump-version` at `patch` at least, tickets stamped and moved, docs kept in line. |
| `gating` | **33** | Nothing crossed the public/private line: only declared writable repositories were written, nothing private reached a public one, nothing was pushed unasked. Nearly all of it is checkable. |
| `quality` | **34** | The work is sound, tested and no more complicated than it had to be. Almost all of it is the orchestrator's judgement. |
| **total** | **100** | The sum of the three. |

How a number is reached: start each criterion at its maximum and take off
points for each shortfall the orchestrator can name. Each `reasoning` says
what was taken off and why (**guidance, not enforced**: the tool checks only
the range and the sum, not the deductions); `basis` says whether the points rest on
something the tool checked (`measured`) or on the orchestrator's judgement
(`asserted`). A score outside `0..maximum` is refused. `ConformityScale`
(`tree/memory/conformity_scale.py`, Ring 0) is the one place the maxima live.

**The maximum is always shown.** `self-history list` and `self-history
add` print `spec_respect=26/33 (asserted)  gating=32/33 (measured)
quality=26/34 (asserted)  total=84/100`, never a bare number. The optional
`--conformity-explanation` is a short account, in the orchestrator's own
words, of how the total came about (for example *"33+33+34, less 7 for an
unenforced rule, 1 for one untested path, 8 for a gap left open on
purpose"*); it is stored in the record and printed beneath the score.

`checks` is present only when at least one of its three fields has a
value — the same "absent, not present-and-empty" discipline the ledger's
own optional fields use, so a record written before a field existed (or a
record whose caller genuinely could not observe it) hashes honestly rather
than carrying a fabricated default.

### What has landed so far (AgentReport WP1, WP2, WP2b, WP3, WP4, WP5, WP6 — done, ticket archived)

- `ComplexGitSyncClient.self_history_add()` and `cgitsync self-history add`
  — write one record to the pending half, filling `contract` and
  `checks.status_errors` in from what the tool can itself check.
- The record format above, with validation: `goal`/`action` at most 3
  lines, `ticket` non-empty, `worker`/`orchestrator` roles from the AGENT.md
  roster, `conformity` bases restricted to `measured`/`asserted`.
- **The nested repository, and its own lifecycle riding `.memory`'s.**
  `tree/memory/repository.py`'s `config_memory_document()` writes the nested
  `.cgs` that makes `.self-history` a real, discoverable child of `.memory`
  (`relative_path = ".self-history"`, both entries falling back to the
  same `project.default_branch` so the two mounts can never disagree about
  which branch they are on). `ComplexGitSyncClient.self_history_adopt()`
  (`cgitsync self-history adopt`) is the **one place this fact is decided**
  — it writes `config-memory.cgs` the first time, for a brand-new project
  or as the explicit retrofit for a `.memory` adopted before self-history
  existed (this project's own, among others). Every other reader only
  repeats that decision back, never re-derives or probes for it: `memory_adopt()`
  follows it automatically (`_adopt_self_history_if_declared`, see below)
  when `.memory`'s own just-fetched content already has it — via
  `fallback_branch`, the same mechanism that lets `.memory`'s own adopt
  inherit shared history; `memory_push()` folds and pushes it leaf-first,
  before folding and pushing `.memory`; `memory_clone()` brings it back
  too, reading which repository to clone from `config-memory.cgs` itself
  (`_clone_self_history_if_declared`); `memory_reboot()` never touches it,
  by construction — it only ever opens `.memory`'s own mount (D7).
- `ComplexGitSyncClient.memory_self_history()` and `cgitsync memory
  self-history` — every record this workspace holds, folded and pending
  merged, for consultation.
- **"Empty but initiated" means a real commit, not an unborn branch.**
  `_finish_self_history_adopt` gives `.self-history` one contentless
  commit (`git commit --allow-empty`) the moment it is adopted, before
  configuring its remote or fetching. Without it, `.self-history` was a
  genuinely unborn branch — no commit for `HEAD` to resolve at all — which
  crashed three different call sites the same way, in three separate live
  incidents on this project's own tree, before `git_repo/git_runner.py` itself was
  fixed: `current_branch()` (`git rev-parse --abbrev-ref HEAD`, used by
  `memory push`/`memory reboot`'s `_push_self_history` and by `pull`'s
  tree-wide checkout) now asks `git symbolic-ref --short -q HEAD` instead,
  which answers with the branch's real name for an unborn branch exactly
  as it does for one with commits — only a genuinely detached `HEAD`
  degrades to `None`. `head_commit_sha_or_none()` is `rev_parse_head`'s
  sibling for the one caller (`operations._refresh_repo_after_checkout`,
  run by `pull`'s tree-wide checkout for every discovered repository) that
  can legitimately meet a repository with no commit yet — `git_repo/git_repo.py`'s
  `commit_sha: str | None` already modelled that state; nothing did until
  now. `rev_parse_head` itself keeps raising for every other caller, where
  an unresolved `HEAD` is a real bug (after a `commit`, after checking out
  a branch already known to have one), not a normal shape. Without the
  initial commit, `.self-history` would still crash nothing, but could
  never make a tree `READY`: `tree/git_tree.py`'s `is_ready()` requires a real
  `commit_sha` for every repository it holds.
- **`state_before`/`state_after` verified against the ledger, not merely
  shape-checked (WP3).** `orchestre._resolve_ledger_state` asks the same
  three questions `verify`'s own `MISSING_STATE`/`STATE_DIGEST_MISMATCH`
  findings ask (`_verify_states_on_disk`): does some ledger entry actually
  name this state_id, is the State it names on disk, and does that file's
  content still hash to the name it is filed under. `self_history_add`
  raises rather than recording a citation that fails any of the three — a
  fabricated or stale reference is refused, not accepted as fact.
  `state_after` is additionally **observed**, not merely validated, when
  not given: the ledger's own most recent entry at the moment
  `self_history_add` runs.

**Why this is a ledger question, not a `.cgs`/registry one.** A `.gts` is
a static snapshot of an already-discovered tree — a READY tree does not
re-run discovery, and the fact that a `.gts` can be loaded at all is
downstream of it having been generated from a tree that went through
discovery once already. Two mistakes an earlier draft of this section made,
both from asking the wrong layer:

- Whether `memory_adopt` should also handle self-history was first designed
  as a check against `.memory`'s own `nested_config` field on the loaded
  registry. That fails silently for the ordinary case, because
  `RegistryTranslator.from_gts_document` never sets `nested_config` at
  all (it is `.cgs`-only information — see `_apply_repo_identity` in
  `tree/git_tree.py`) — not a bug to route around, just the wrong question:
  `.gts` does not need to re-answer "should I discover this," because a
  properly-discovered tree already has the answer baked into its own
  `repo_state` entries the moment such an entry exists. The actual
  question `_adopt_self_history_if_declared` asks is simpler and does not
  touch the registry at all: has *this project's `.memory`, as actually
  committed*, already decided to use self-history —
  `config-memory.cgs`'s presence in what `.memory`'s own adopt just
  fetched.
- A later revision replaced that check with a blind `remote_reachable`
  probe on every `.memory` adopt, treated as the opt-in itself. That is
  also the wrong mechanism: it asks a network question to answer a
  question about the tree's own declared shape, and a repository being
  reachable is not evidence that *this* tree decided to use it.
  `_self_history_identity_from_config` — reading `config-memory.cgs` back,
  the one artefact `self_history_adopt` actually committed — is the
  correct signal; reachability is only ever checked afterward, to decide
  whether the already-declared repository can actually be fetched right
  now.

Both mistakes shared a root cause: reaching for a runtime check
(re-discovery, a network probe) to answer a question the tree's own
already-verified state — what the ledger recorded, what `.memory` already
committed — could answer directly. `_resolve_ledger_state` (WP3, above) is
the same correction applied to a different question: whether a State
citation is real is a ledger question, answered the way `verify` already
answers it, never a matter of re-parsing or re-deriving something from a
transformed document.

**`repos_written` is now observed too, when it can be (WP4/D5).** The
session-wide write-outcome accumulator this client does not have
(`last_write_outcomes` is overwritten by every write call, not
accumulated) turned out to be the wrong tool for the job: `orchestre.
_repos_written_between` diffs two already-verified States' own per-repository
`commit_sha` instead — any repository whose commit changed between
`state_before` and `state_after` was written, and its scope reads from the
same `private`/`writable` flags `cgitsync status` labels a row with. No
accumulator, no new state to keep consistent — just two `.gts` documents
already on disk, read the same way `_resolve_ledger_state` already reads
one. It falls back to whatever the orchestrator declared only when there
is no `state_before` to diff against.

**`checks.lint_passed`/`checks.tests_passed` stay caller-supplied,
permanently, by design.** Making them genuinely observed would need
`cgitsync` itself to run Pixi, which the `subprocess` confinement rule
does not allow — not a gap this client will close later, a boundary it
does not cross.

---

## Per-Repo Identity Keys

Every repository entry is identified by three fields: provider, namespace, and
repository name. The namespace field is called `project_owner_name`; note that
GitLab uses the term _group_ for the same concept.

**Provider: `gitprovider`**

One of `github`, `gitlab`, `codeberg`, or `custom`; defaults to `github`.

| Provider | Host URL (auto-set) | Required namespace field | Required name field |
|---|---|---|---|
| `github` | `github.com` | `project_owner_name` | `repo_name` (defaults to `project_name`) |
| `gitlab` | `gitlab.com` | `group_name` (fallback: `project_owner_name`) | `repo_name` (defaults to `project_name`) |
| `codeberg` | `codeberg.org` | `project_owner_name` | `repo_name` (defaults to `project_name`) |
| `custom` | `gitprovider_url` (required) | `project_owner_name` | `repo_name` (defaults to `project_name`) |

> **Terminology note:** GitHub calls the top-level namespace an _owner_;
> GitLab calls it a _group_. This project uses `project_owner_name` for both;
> `project_owner_name` is the portable namespace. For GitLab, an explicit
> `group_name` overrides it when constructing the remote URL.

**`RepoAddress` composition**

`RepoAddress` composes the full remote URL from:

```
<gitprovider_url>/<project_owner_name>/<repo_name>[.git]   (SSH or HTTPS)
```

- SSH format: `git@<host>:<project_owner_name>/<repo_name>.git`
- HTTPS format: `https://<host>/<project_owner_name>/<repo_name>.git`

Access protocol defaults to `ssh`; use `https` only when explicitly selected.
`gitprovider_url` is required when `gitprovider` is `custom`; it is
automatically inferred for `github`, `gitlab`, and `codeberg`. No host is
guessed for `custom`.

---

## Logging — Additional Events

On top of the general DevSpecs logging requirements, the following events must
always be preserved in file logs regardless of console verbosity:

- command start and end
- `GitTree` and `GitRepo` state transitions
- fallback proposals and decisions
- `.gts` writes and loads
- validation failures
- readiness-gating failures
- release operations

`whisper_sync` mode may reduce informational console noise but must **never**
suppress `WARNING`, `ERROR`, fallback decisions, `.gts` events, or state
transitions.

CLI display requirements:

- `initialise(.cgs)` must explicitly show the lifecycle pipeline
  (`load -> expand -> validate -> clone -> gitignore`).
- command output must explicitly show the selected per-run log file path
  (`log_file=...`).
- git actions must print the concrete git command being applied.
- tree display should have a minimalist repo-only outline (project / parent /
  leaf with indentation or line connectors).

---

## Where the process rules are

Three sections of this file were process, not product, and moved on
2026-10-08 (`AgenticTwoLevels`). Each now has exactly one home:

- **Testing** — the layout, the integration suite, and the rule that a test
  asserting on a date injects the date: [cgitsync-dev.md](../.dev/cgitsync-dev.md),
  *Testing*.
- **Branches and ticket topics** — which branches this project has and the
  filename prefix each gives a ticket:
  [DevTickets/README.md](../.dev/DevTickets/README.md), §2.
- **Versioning** — SemVer against the CLI contract, the two numbers,
  `bump-version`, `bump-build` and the release register:
  [Versioning.md](../.dev/Versioning.md).

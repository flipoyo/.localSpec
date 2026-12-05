# MerkleCore — the cryptographic backbone of ComplexGitSync

*Created: 2026-12-05*

## Abstract — read this first

**What this document is.** The core specification of every hash `cgitsync` records or compares: how a repository, a tree and
a State are named, how a project's release is named by one root over the commits it holds, and the interfaces the code
reaches both through. It is the product's own specification: no shared pattern stands above it.

**Why it exists.** The State's hashes sat in two sections of a 3000-line `AdditionalSpecs.md`, and a release tag linked to
them only indirectly. The owner named the Merkle root the main spec of a `.gts` and the backbone of the tool
(2026-12-05, ticket `MerkleRelease`): it now has a file of its own, the old levels moved into it unchanged, the release
root added, and the interfaces two implementation lanes share frozen here before any of them starts.

**What you will find.** §1 the principle. §2 the levels that already exist, moved here word for word. §3 the release root,
the link from a tag `<project>-M.m.p` to it, the checks, and the limit. §4 the frozen interfaces, with the exact texts the
code and the tests must agree on. §5 the golden vectors the first lane must freeze, specified before they are computed.

**Who it is for.** Anyone who changes a hash, a `.gts` or a release tag; the lanes ROOT, FREEZE and PIN of `MerkleRelease`;
an orchestrator quoting them.

**What you need to do with it.** Before touching anything that is hashed, read §1 and §2. Before writing code for a release
root, read §3 and §4, and use only what §4 names. A lane that needs one of §4 changed stops and reports; it never edits it.

```mermaid
graph TD
    NAME["project name"] -->|"NFC, SHA-256"| OS["os_id: the seed"]
    LEAF["H_REPO: one repository's leaf<br/>(§2)"] --> GT["H_GITTREE (§2)"]
    GT --> ST["H_STATE: names a State"]
    C1["a repository's commit<br/>with its path"] --> HC["H_COMP"]
    HC --> HS["H_COMPONENTS<br/>RFC 9162 tree"]
    NEST["a nested project's H_RELEASE"] --> HN["H_NCOMP"]
    HN --> HS
    OS --> REL["H_RELEASE<br/>YOU ARE HERE (§3)"]
    HS --> REL
    REL -->|"written in the root's annotated tag"| TAG["tag project-M.m.p"]
    TAG -->|"release load, a pin:<br/>recompute, refuse a mismatch"| OK["verified"]
    DOOR["MerkleRoot: the one door (§1, §4)"] -.-> LEAF
    DOOR -.-> HS

    classDef here fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class REL here;
```

---

## 1. The principle

- **One door.** `MerkleRoot` (`merkle/merkle_root.py`, Ring 0, imports nothing of the package) computes every hash the
  project records or compares. No other module imports `hashlib` to name a thing a document records. A new hash is added
  there, never beside it.
- **The tree is never materialised.** No caller gets a tree, a level, a node or a sibling out of `MerkleRoot`. An audit
  path is an inner node, so a proof says *verified* or *invalid* and shows no path.
- **A released schema is immutable.** Any change to what is hashed or how is a new schema, with the old one still
  verifiable. A new hash takes a new domain tag, so no existing digest, State name, `os_id` or `H_GLOBAL` moves.
- **Golden vectors on three systems.** Every schema is pinned by vectors that run on Linux, macOS and Windows
  (`tests/unit/test_merkle_root.py`, and `tests/unit/test_merkle_release.py` for the release root). LEFT = RIGHT, bit for
  bit: the same bytes come out whether they are computed from memory, from a `.gts` or from a remote.
- **A reader that meets a higher schema refuses by name, before hashing anything.** A wrong hash beside a mismatch check
  reads as *corrupt*, which is not true and invites deleting what was fine.
- **Tamper-evidence inside the CGS model, not a trust anchor.** The root proves which commits a name stands for. It does not
  prove who named them (§3.6).

## 2. The levels that already exist (moved from `AdditionalSpecs.md`, unchanged)

The text of this section is the text `AdditionalSpecs.md` held under *What a State's name is computed from* (*Three levels*)
and *Proving one repository is in a tree*, moved here word for word. No formula, tag, schema number or sentence about a
hash was changed by the move. What stays in `AdditionalSpecs.md` is what sits beside the hash: what is identity and what is
metadata, and the files next to a State.

### Three levels: repository, tree, State

The name is built in three levels, so a mismatch can say *which*
repository changed instead of only "this State is wrong"
(`merkle/merkle_root.py`; `document.integrity_schema = 1`):

```
H_REPO    = SHA256( b"CGS:REPO:v1\x00"  || canonical_json(repo_leaf) )        -> repo_state[i].repo_hash
H_NODE    = SHA256( b"CGS:NODE:v1\x00"  || raw(H_LEFT) || raw(H_RIGHT) )
H_STATE   = SHA256( b"CGS:STATE:v1\x00" || canonical_json(state_payload) )    -> document.snapshot_hash
```

- **The leaf** is each repository's identity fields, the left column of the
  table below. `relative_path` is POSIX (`.` for the root) on every
  platform.
- **The tree** (`[tree_integrity].merkle_root`) is RFC 9162 §2.1.1 over the
  leaves ordered by `relative_path` as UTF-8 bytes: split at the largest
  power of two below N, no leaf ever duplicated. A duplicate
  `relative_path` is invalid, never a tie broken by name. One repository is
  its own root; an empty tree has the RFC's empty root, SHA-256 of the
  empty string, and is allowed only while the tree is not `READY` (the
  default workspace) — owner, 2026-10-08.
- **The State payload** is `project.name`, `tree_state`, the freeze
  manifest and `gittree_root` as a hex string. `repo_state` contributes only
  through the root.

`verify check` recomputes bottom-up and reports every level that disagrees:
`REPO_HASH_MISMATCH` naming the repository's path, `GITTREE_ROOT_MISMATCH`,
then `STATE_DIGEST_MISMATCH` against the State's own name. The stored
`repo_hash` and `merkle_root` are checkpoints; their authority comes from
recomputation and, in the end, from the State's name in the ledger, so an
edit that rewrites them too still fails on the name. This is
tamper-evidence inside the CGS model, not an external trust anchor: whoever
controls a whole memory can recompute a consistent chain from a new
genesis. Checking `commit_sha` against the live working tree is I/O and
stays in Ring 1 and above.

**A released integrity schema is immutable.** Any change to what is hashed
or how is `integrity_schema = 2`, with schema 1 still verifiable. Schema 1
replaced three earlier, flat canonicalisations with no compatibility path,
before any release: a stamped snapshot without `integrity_schema` is
refused with a pointer to `memory reboot`, which opens a new genesis.
Reboot is the one reader of such a State: it takes the repositories it
held and sets every recorded hash aside (`GtsDocument.unmeasured`), then
writes a fresh schema-1 State in its place.

**A reader that meets a version it does not know refuses by name, before
computing anything.** This is the general rule every stored format in this
project follows, not a `.gts`-specific one: a document declares its own
version, and a build encountering a *higher* one than it understands must
say so and stop, rather than apply its own rules to a payload it was never
designed for. Applying today's hash rules to a document written
under tomorrow's produces a hash that is simply wrong — not close, not a
useful approximation — and a wrong hash next to a mismatch check reads as
*corrupt*, which is the worst possible answer, because it is not true and
it invites deleting the one thing that was fine. This is exactly what
happened once, self-hosted (`SnapshotVersionGuard`,
`.agent/.local/.dev/DevTickets/archive/20260918_SnapshotVersionGuard_DevPlanTicket.md`):
`checkout main` wrote a version-2 State and, in the same run, swapped this
editable checkout's own code to a build that only understood version 1 —
which then recomputed the hash the old way, got a different digest, and
reported a perfectly good snapshot as corrupt. `GtsDocument` now raises
`UnsupportedSnapshotFormatError` — a `ConfigValidationError` subclass the
CLI maps to exit `2` unconditionally, even under `validate` — the moment a
document's declared `integrity_schema` exceeds the one this build knows,
before any hash is computed.

RFC 9162 (Certificate Transparency 2.0) obsoletes RFC 6962 and keeps its
Merkle tree hash unchanged: the same split, the same empty root, the same
audit path. Its version-2 changes concern a log (its data formats, signed
tree heads, hash-algorithm agility), not the tree, and this tree replaces the
RFC's `0x00`/`0x01` prefixes with CGS domain tags anyway, so schema 1 is
unchanged (owner's short ticket `RFC6962-obsolete`, 2026-10-21). Older text
and the golden vectors' generator cite RFC 6962; they mean the same tree.

### Proving one repository is in a tree

An **inclusion proof** (`merkle/merkle_root.py`, `InclusionProof`) shows that one
repository's leaf is in a GitTree without showing the other leaves, which may
be private. It is the RFC 9162 audit path: the leaf's index in
`relative_path` order, the tree size, the sibling subtree roots from the
leaf up, as hex, the root it was made against and `schema = 1`. Every digest
in it comes from `MerkleRoot` (`repo_leaf_hash`, the inner-node hash, and
the root over a sub-range cut where the root cuts), so no schema-1
digest moves and there is no second hash implementation. It is checked
(RFC 9162 §2.1.3.2) against a trusted root **and** that root's tree size: the
path alone does not fix the size (leaf 3 walks the same path in a tree of 5
and of 6), so the size is trusted with the root, as a `.gts` or a register
record carries both. `verify` answers `False` for a proof whose fields were altered or are not hex; it never raises. **The path is private** (owner, 2026-10-27, Minimalism D3): it is an inner node of the tree, so a proof has no accessor for it, no `to_dict` or `from_dict`, and `summary()` shows only the schema, the leaf's index, the tree size and the root. A caller learns *verified* or *invalid*.
Only the GitTree level is proved: `H_GITTREE` to `H_STATE` is one hash,
carried by the record that holds the proof (InclusionProofs D1, D2, owner,
2026-10-21). `OperatingSpace.inclusion_proof(repo_id)` makes one from the
tree, with the leaves `gittree_root` uses. It is private: no client method or
command uses it. The proof a user receives is the global one, of a registration
in the register's index (*Asking the register*).


### The register's hashes (`GLOBAL_SCHEMA = 1`), listed here so the door is complete

`H_OS_STATE`, the record hash, the global leaf, `H_GLOBAL`, the checkpoint hash and the observation hash are specified in
`AdditionalSpecs.md`, *The Omniscience register*, *The hashes*. They stay there with the register they belong to, and are
computed by `MerkleRoot` all the same. Nothing in this file changes them.

## 3. The release root (`RELEASE_SCHEMA = 1`)

*Added by `MerkleRelease` (owner's answers MR1 to MR8, 2026-12-05). This section is new; §2 is not.*

### 3.1 The formulas

```
H_COMP       = SHA256( b"CGS:COMP:v1\x00"    || canonical_json({"relative_path": p, "commit": c}) )
H_NCOMP      = SHA256( b"CGS:NCOMP:v1\x00"   || canonical_json({"relative_path": p, "release_root": r}) )
H_CNODE      = SHA256( b"CGS:CNODE:v1\x00"   || raw(H_LEFT) || raw(H_RIGHT) )
H_COMPONENTS = RFC 9162 tree over H_COMP / H_NCOMP, ordered by relative_path as UTF-8 bytes, inner nodes H_CNODE
H_RELEASE    = SHA256( b"CGS:RELEASE:v1\x00" || raw(os_id) || raw(H_COMPONENTS) )
os_id        = SHA256( UTF8( NFC( project_name ) ) )            (OperatingSpace.id_of, unchanged)
```

- **The seed is a prefix** (MR1). `os_id` stays out of the component tree, so a component's inclusion proof never contains
  the project's id. Two projects that release the same commits have two roots.
- **The component is a repository's Git commit, with its path** (owner). A commit is Git's own Merkle root of the
  repository's content. Nothing else enters: no branch, no sync state, no provider, no data. So anyone recomputes
  `H_RELEASE` from the remotes alone, without a `.gts`.
- **The path** is the repository's place **in the project's tree, from the project's root**, POSIX, `.` for the root.
  It is **not** the `relative_path` key of a `[[repo_state]]` table: that key is the path from the repository's *parent*,
  not unique tree-wide for a nested `.cgs`. It is read from `absolute_path`, which a State writes as `$CGSTREE` (the root)
  or `$CGSTREE/<path>`.
- **The tree** is ordered, split and hashed as `H_GITTREE` is (RFC 9162 §2.1.1, no leaf duplicated, a duplicate path
  invalid), with `H_CNODE` for an inner node. One component is its own `H_COMPONENTS`; the empty set has the RFC's empty
  root, SHA-256 of the empty string.
- **A commit string** is 40 or 64 lowercase hex digits (a SHA-1 or a SHA-256 repository). It is hashed as a string, so both
  formats work. Anything else is refused by name.
- **New domain tags only** (`COMP`, `NCOMP`, `CNODE`, `RELEASE`). No existing digest, golden vector, State name, `os_id` or
  `H_GLOBAL` moves.

### 3.2 A nested project is one component (MR3)

A nested project's own `H_RELEASE` (seeded by its own `os_id`, over its own components) is **one component of the
parent**, not its repositories flattened.

- **How it is recognised.** A nested project is a **pinned project that carries a verified release root**: an entry whose
  `[[repo_state]]` holds `pinned_root` (§3.5), set by the install that verified the project's tag. A `.cgs` nested in a
  repository that is not pinned has no tag, so no release root: its repositories are components of the parent one by one.
  The tree needs no other marker, and no field naming the nested project.
- **Its place.** The component's `relative_path` is the **pin root's** own path in the parent tree, as above.
- **Its leaf value.** `"release:" + <the nested H_RELEASE, 64 lowercase hex>`, hashed as `H_NCOMP`, with the key
  `release_root` in place of `commit` **and** a domain tag of its own. A commit string is bare hex and never starts with
  `release:`, so a commit and a root can never be one value, and even equal bytes would hash under two tags.
- **What it covers.** The pin root and every row of the tree **below it** (by path): they are dropped from the parent's set.
  When pin roots nest, the **outermost** one collapses its whole subtree; an inner one is that project's own business.
- **A pinned project with no verified root** (§3.4) has no `pinned_root`: its repositories enter the parent's set one by
  one, by commit. Its release becomes a nested component only after it is re-released and re-pinned.
- **What the parent's body holds.** The pinned entry's `pinned_tag` and `pinned_root` are in the State tables of the
  parent's release tag, so the body alone lets anyone recompute the parent's root the same way (`ReleaseLink.components`,
  §4.4).

### 3.3 The link: `<project>-M.m.p` and the root (owner: the name does not change)

- `release freeze` still tags `<project>-<suffix>` (`--force-tag`, the version, else the next number).
- **Project scale.** The **root repository's annotated tag body** has a `[cgitsync_release]` table. It gains two keys, next
  to the keys it has (`project`, `tag`, `message`, `made_with`, `version`) and before the State tables:
  `release_schema = 1` and `release_root = "<64 hex>"`. The State tables hold each component's path and commit, so the body
  alone lets anyone recompute the root. Older builds ignore the two keys.
- **Component scale** (MR2). Every other repository holds the same tag name, **lightweight**, on its own commit, as today.
  A component is proven by its path and commit **against the root tag's body**: no component tag is annotated, `release
  freeze` stays one pass and `tree/operations/push.py` is not edited.
- **The tree's own root appears only in a release tag body** (MR7), never in every State's `[tree_integrity]`: a State is
  not a release. **The root is never typed in a `.cgs`** (MR6).
- **No new `GitRunner` method** (it is at 1989 of 2000 lines). A tag body is read with the existing
  `GitRunner.tag_records` and `ReleaseCommands.parse_release`; the root tag is written by `create_annotated_tag`.

### 3.4 Where a release is checked

| Where | When | What is checked | If it does not hold |
|---|---|---|---|
| `release load <tag>` | before anything moves | the body's commits hash to its `release_root` (`claimed` = the body's own components) | refused, naming each component; nothing moves |
| `release load <tag>` | after the load | the commits the tree now holds hash to the body's root | reported, the tree is left detached as loaded, nothing repaired |
| a pinned project (TagPin's `pinned_tag`) | after its repositories are cloned or checked out at the tag, before the install ends `READY` | the live commits hash to the root the `.gts` recorded (`pinned_root`) if there is one, else to the root of the pin root's tag body | refused by name, nothing installed for it |
| `release list` | when listed | nothing: it shows the first 12 hex of each release's root, an empty cell for a release without one | |

**MR4: a pinned tag with no release root** (made before this ticket, or by hand) **installs `READY` with a named warning,
*unverified***. Refusing it is for the next MAJOR. A `.gts` that recorded a root for the entry is decisive: when the tag now
carries none, or the commits no longer hash to the recorded root, the install is refused (§4.5, texts).

**The project's name for a pinned project** is the `project` key of its tag body (the tree holds no name for a nested
project), accepted only when the tag is `<project>-<anything>` and the body's `tag` key is the tag read. A tag body that
names another project is a refusal, not a seed.

### 3.5 What a `.gts` records: `pinned_root`, schema 1.4 (MR5)

For a **pin root**, an entry that has `pinned_tag` whose parent has none, or another one (the entry that types the tag, or
that types its own against an inherited one), `RegistryTranslator` writes, **beside `pinned_tag`**, one more key of its
`[[repo_state]]`:

| Field | Value |
|---|---|
| `pinned_root` | `<64 lowercase hex>`: the release root the install verified; **written only** for a pin root whose tag carried a root; absent for an unverified pin, for every inherited entry, and for an entry that is not pinned |

- **Not hashed.** It is derived from commits that are hashed (`commit_sha`), so it stays out of the canonical leaf like
  `pinned_tag`, `private` and `writable`. `GtsDocument.repo_leaf` is **not** edited and **no State hash of any existing
  snapshot moves**.
- **Read.** Loading a `[[repo_state]]` that has `pinned_root` sets `WorkingRepo.pinned_root`; one that has not leaves `None`.
- **The schema moves to `1.4`**, by the rule that moved it to `1.3`: a `1.3` build would load the entry and drop the key
  silently, and with it the protection. `SnapshotSchema.CURRENT = "1.4"`, written by every snapshot this build writes
  (`document.schema_version` is outside the State's hash). A build that reads up to `1.3` refuses a `1.4` by name, "written
  by a newer ComplexGitSync". A `1.0` to `1.3` snapshot still loads, with no `pinned_root`.
- **Where it is used.** A second `bootstrap` from that `.gts` recomputes the root from the commits it clones and compares it
  with `pinned_root`, **not** with the tag body: a tag moved on its remote, even with its body rewritten to match, is refused.
  The parent's own release body carries it (§3.2).

### 3.6 The limit

This is tamper-evidence **inside the CGS model**. A root proves which commits a tag names. It does not prove **who** named
them: anyone who can rewrite a tag can rewrite its body. Only a root kept elsewhere (`pinned_root` in a `.gts`) catches that.
Signing (GPG or SSH-signed tags) is out of scope. A tag released before the root existed carries none and is *unverified*
(MR4).

## 4. Frozen interfaces

*Frozen 2026-12-05 by the orchestrator, wave W0, before any lane starts. A lane that needs one of these changed stops and
reports; it never edits this section. Ring 0 reads no Git and no file.*

### 4.1 Lanes and files

| Lane | Wave | Owns (alone) |
|---|---|---|
| **ROOT** | 1 | `merkle/merkle_root.py`, `merkle/__init__.py`, `operating_space/operating_space.py`, `git_repo/git_repo.py` (the one field `WorkingRepo.pinned_root`), a new `tree/release_link.py`, `tests/unit/test_merkle_release.py`, `tests/unit/test_release_link.py`, the release cases of `tests/unit/test_operating_space.py` |
| **FREEZE** | 2 | `orchestre/release_commands.py`, `cli/release_command.py`, their tests |
| **PIN** | 2 | `orchestre/installer.py`, `orchestre/running_install.py`, `orchestre/discovery_commands.py`, `tree/registry.py`, `tree/snapshot_schema.py`, their tests |

`scripts/ceiling_baseline.json` is **the lead's**, raised after each lane merges, within the owner's estimates (installer
about 775 lines, `release_commands.py` about 400, `operating_space.py` about 305, `discovery_commands.py` and `registry.py` a few
lines each; `tree/release_link.py` is a new Ring 0 module and is added to `ring0_modules`); a lane reports its measured
numbers and never edits the file. No other file is edited by two lanes.

### 4.2 `MerkleRoot` (ROOT; the single door)

```python
class MerkleRoot:
    RELEASE_SCHEMA = 1                      # the release root's schema; a table with another one is refused by name
    NESTED_PREFIX = "release:"              # the leaf value of a nested project's component

    @classmethod
    def nested_value(cls, release_root: str) -> str: ...
        # "release:" + release_root; MerkleError unless release_root is 64 lowercase hex

    @classmethod
    def component_hash(cls, relative_path: str, value: str) -> str: ...
        # H_COMP hex when value is a commit (40 or 64 lowercase hex);
        # H_NCOMP hex when value is "release:" + 64 lowercase hex;
        # MerkleError for any other value, an empty path, or a path with a backslash

    @classmethod
    def release_root(cls, seed_hex: str, components: Sequence[tuple[str, str]]) -> str: ...
        # H_RELEASE hex. components are (relative_path, value) pairs in ANY order; seed_hex is os_id
        # (64 lowercase hex, else MerkleError); a duplicate relative_path is a MerkleError;
        # the tree is never returned
```

A component is the plain tuple `(relative_path, value)`: `value` is a commit string, or
`MerkleRoot.nested_value(<nested H_RELEASE>)`. `MerkleError` messages (the same words as the existing ones where one fits):
`duplicate relative_path 'x' in one release`, `relative_path 'x' must use forward slashes`,
`'v' is neither a commit (40 or 64 lowercase hex) nor a release root`, `the seed 's' is not a 64-hex digest`.
The new private constants are `_COMP_TAG = b"CGS:COMP:v1\x00"`, `_NCOMP_TAG = b"CGS:NCOMP:v1\x00"`,
`_CNODE_TAG = b"CGS:CNODE:v1\x00"`, `_RELEASE_TAG = b"CGS:RELEASE:v1\x00"`; the tree is `_subtree(digests, _CNODE_TAG)`.
`MerkleRoot.SCHEMAS`, `SCHEMA`, `DATA_SCHEMA`, `GLOBAL_SCHEMA` and every existing method are untouched.

### 4.3 `WorkingRepo.pinned_root` (ROOT) and `OperatingSpace.release_root` (ROOT)

```python
# git_repo/git_repo.py, next to pinned_tag
pinned_root: str | None = None      # the release root a pin root's install verified (MerkleCore §3.5); None everywhere else

# operating_space/operating_space.py
def release_root(self, scope: RepoScope = RepoScope.PROJECT) -> str: ...
```

`release_root` is the release root of the tree **as it is now**: seed `self.os_id` (a tree with no valid name raises
`ConfigValidationError("the project has no valid name, so it has no release root.")`), over the entries `scope.includes(...)`
selects (`PROJECT`, the non-private repositories, is exactly what a release lists). Each entry becomes the row
`RegistryTranslator.repo_state_dict(self.tree, entry)` **plus** `"pinned_root": entry.pinned_root` when set (the method adds
it itself, so ROOT is testable before PIN edits `registry.py`), and `ReleaseLink.components(rows)` turns the rows into
components. It reads no Git: an entry's `commit_sha` is what the registry holds. An entry with no commit is a `MerkleError`
(§4.4). Nested projects are found by `pinned_root` alone (§3.2).

### 4.4 `ReleaseLink` (ROOT; new Ring 0 module `tree/release_link.py`, imports `merkle` only)

```python
class ReleaseLink:
    SCHEMA_KEY = "release_schema"
    ROOT_KEY = "release_root"
    NO_ROOT = "carries no release root"             # the one line of a table with no root

    @staticmethod
    def table(release_root: str) -> dict[str, Any]: ...
        # {"release_schema": MerkleRoot.RELEASE_SCHEMA, "release_root": release_root}: the keys release freeze adds

    @staticmethod
    def has_root(table: Mapping[str, Any]) -> bool: ...        # the table holds a release_root key

    @staticmethod
    def short(table: Mapping[str, Any]) -> str: ...            # its first 12 hex, "" with no root: release list's cell

    @staticmethod
    def components(rows: Sequence[Mapping[str, Any]], root: str = "$CGSTREE") -> list[tuple[str, str]]: ...

    @staticmethod
    def problems(os_id: str, table: Mapping[str, Any], components: Sequence[tuple[str, str]],
                 claimed: Sequence[tuple[str, str]] | None = None) -> list[str]: ...
```

**`components(rows, root)`.** `rows` are `[[repo_state]]`-shaped mappings: the keys read are `absolute_path` (`$CGSTREE` or
`$CGSTREE/<path>`), `commit_sha`, and `pinned_root` (optional). `root` is the `absolute_path` form of the repository that plays
the project's root (`$CGSTREE` for the tree's own; a pin root's for the check of a pinned project): only the rows at or
under it count, their paths are made relative to it (`.` for the root), and **the `pinned_root` of the `root` row itself is
ignored** (it is the project being checked). Then, in order: (1) every other row with a `pinned_root` is a pin root, and the
**outermost** ones collapse their subtree: they become `(path, MerkleRoot.nested_value(pinned_root))` and the rows under
their path are dropped; (2) every remaining row becomes `(path, commit_sha)`. The result is in no particular order.
It raises `MerkleError` for a row with no `absolute_path` (`'<name>' is outside the tree and has no place in a release
root`) or no commit (`'<name>' has no commit, so it has no place in a release root`). The caller has already left private
repositories out.

**`problems(os_id, table, components, claimed)`.** It takes the seed **as `os_id`** (not the name): `OperatingSpace.id_of`
is Ring 2, so a caller computes it with `OperatingSpace.id_of(name)`. `components` are the live ones; `claimed` is what the
release itself lists (its body's rows through `components`), or `None`. It returns `[]` when all holds, else lines, **first
match wins**, with these exact texts (`{x12}` is the first 12 characters of a value):

1. no `release_root` key: `["carries no release root"]` (`ReleaseLink.NO_ROOT`), alone. The caller turns it into the MR4
   warning, or into a refusal when a `.gts` recorded a root.
2. `release_schema` absent or not an integer of at least 1: `release_schema {v!r} is not a release schema`; above
   `MerkleRoot.RELEASE_SCHEMA`: `release_schema {v} is newer than this build reads ({n}): upgrade ComplexGitSync`, alone.
3. `release_root` not 64 lowercase hex: `release_root {r!r} is not a 64-digit hex digest`, alone.
4. `claimed` given and `MerkleRoot.release_root(os_id, claimed)` is not the table's root: `the release root does not hash the
   commits the release itself lists: the tag body was edited`, alone.
5. `claimed` given: one line per component that differs, sorted by path: `{path}: the release names {claimed12} and the
   repository holds {live12}`; `{path}: the release lists a repository the tree does not hold`; `{path}: the tree holds a
   repository the release does not list`. (`{claimed12}` of a nested component is `release:` plus 12 hex.)
6. `claimed` is `None` and the live root is not the table's: `the commits held do not hash to the release root {root12}`
   (no component can be named: the table holds only the root).

The pure parts (`table`, `has_root`, `short`, `components`, `problems`) read no Git and no file. `tree/release_link.py` opens
`Ring: 0 (pure)`, `Imports: merkle`, one class, and is added to the baseline's `ring0_modules` by the lead.

### 4.5 Who writes and reads the root, and the exact texts the callers use

| Lane | Does | Uses |
|---|---|---|
| **FREEZE** | `release freeze` writes `ReleaseLink.table(MerkleRoot.release_root(os_id, ReleaseLink.components(document.to_dict()["repo_state"])))` into `[cgitsync_release]`, computed **from the same document it writes** in `ReleaseCommands._annotation` (so the body is consistent by construction, whether or not PIN has merged); `release load` checks before and after; `release list` adds a `root` key to each row (`ReleaseLink.short`) and the CLI prints it | `ReleaseCommands.parse_release`, `GitRunner.tag_records`, `OperatingSpace.id_of(project)` |
| **PIN** | after the clone or checkout of a pinned project: reads its tag body, checks (§3.4), sets `entry.pinned_root`, and `RegistryTranslator` writes and reads `pinned_root` (§3.5, schema 1.4) | `ReleaseCommands.parse_release`, `GitRunner.tag_records` (and `fetch_tags` when the clone left the tag object unread), `ReleaseLink`, `MerkleRoot.release_root` |

**FREEZE texts** (`{tag}`, `{problems}` = the lines joined by `; `):

- before: `{tag} was not loaded: its release root does not hold ({problems}). Nothing was moved.`
- after: `{tag} was loaded, but the commits now held do not hash to its release root ({problems}). The tree is left detached as loaded and nothing was repaired.`
- a tag with no root loads as before, silently (it is an older release).

**PIN texts** (`{name}` the pinned entry, `{tag}` its tag, `{problems}` as above, `{old12}` and `{new12}` 12 hex):

- refusal: `{name} is pinned to the tag '{tag}', but its release root does not hold ({problems}). The tag may have been moved or rewritten on its remote. Nothing was installed for it.`
- recorded and moved: `{name} is pinned to the tag '{tag}', whose commits no longer hash to the release root {old12} this .gts recorded ({problems}). The tag was moved or rewritten on its remote. Nothing was changed.`
- recorded and the tag now has none: `{name} is pinned to the tag '{tag}', which carried a release root when this .gts recorded it and carries none now. Nothing was changed.`
- unverified (MR4, a `UserWarning`, the install still ends `READY`): `{name} is pinned to the tag '{tag}', which carries no release root, so its commits are unverified: the tag was made before release roots existed, or by hand. Release it again with 'cgitsync release freeze' to give it one.`
- the tag body names another project: `{name} is pinned to the tag '{tag}', whose body is a release of '{other}', not of this tag's own project. Nothing was installed for it.`

**What PIN rebuilds to check a pinned project.** Rows for the pin root and every non-private entry below it, from
`RegistryTranslator.repo_state_dict` (plus `pinned_root` of an inner pin root), with `root` = the pin root's `absolute_path`
form; the seed is `OperatingSpace.id_of(table["project"])`; `claimed` is the tag body's State rows through `components`
(a recorded `pinned_root` is checked with `claimed` built from the `.gts`'s own rows, taken before the clone).

## 5. The golden vectors the first lane must freeze

*Specified here, computed by the ROOT lane in `tests/unit/test_merkle_release.py`, and never edited after. Inputs only: the
digests are written the day they are first computed, from an independent re-implementation in the test using `hashlib`.*

Inputs: `C1 = "1" * 40`, `C2 = "2" * 40`, `C3 = "3" * 40` (SHA-1 length), `S4 = "4" * 64` (SHA-256 length);
seeds `OperatingSpace.id_of("Alpha")` and `OperatingSpace.id_of("Beta")`.

| # | Case | Input | Also pinned |
|---|---|---|---|
| V1 | the empty set | `("Alpha", [])` | `H_COMPONENTS` is the SHA-256 of the empty string (`e3b0c442...b855`) |
| V2 | one component | `("Alpha", [(".", C1)])` | `H_COMPONENTS == H_COMP`; `H_COMP` of `(".", C1)` itself |
| V3 | three components out of order | `("Alpha", [("src/a", C2), (".", C1), ("docs", C3)])` | the same set in sorted order gives the same root; the order by UTF-8 bytes is `.`, `docs`, `src/a`; the tree is `H_CNODE(H_CNODE(a, b), c)` rebuilt in the test |
| V4 | the seed | the V3 set under `"Alpha"` and under `"Beta"` | the two roots differ; the two `H_COMPONENTS` are equal |
| V5 | a nested component | `("Alpha", [(".", C1), ("cawaqs", MerkleRoot.nested_value(R)), ("docs", C3)])`, `R` = the V2 root under `"Beta"` | `H_NCOMP` of `("cawaqs", R)` differs from `H_COMP` of `("cawaqs", R)` (the bare 64 hex is a valid commit string) and from `H_COMP` of the same path with a commit |
| V6 | both commit lengths | `("Alpha", [(".", C1), ("lib", S4)])` | `(".", "1"*40)` and `(".", "1"*64)` hash differently; both accepted |
| V7 | refusals (`MerkleError`) | a duplicate path; a path with `\`; an empty path; an uppercase or short or non-hex commit; a `release:` value that is not 64 hex; a seed that is not 64 hex | each message is the one in §4.2 |

And for `ReleaseLink` (`tests/unit/test_release_link.py`): each of the six `problems` cases of §4.4 with its exact text;
`components` on rows with a nested pin root (a row under it dropped, the `root` row's own `pinned_root` ignored, the outermost
of two nested pin roots winning, a nested path rebased on a given `root`, a row with no commit refused).
Every existing golden vector is unchanged: `tests/unit/test_merkle_root.py` is not edited.

# AdditionalSpecs — what HydrologicalTwinBetaSeries is made of, and what it may write

*Created: 2026-12-09*

## Abstract — read this first

**What this document is.** HydrologicalTwinBetaSeries's own specification:
its components, its Operating Spaces, and the rules that bind them. It has no
pattern above it (`standalone` in [AgenticManifest.md](AgenticManifest.md)).

**Why it exists.** HTBS is mostly composition: it couples repositories it
does not own. What HTBS may write, and what it only reads, has to be stated
once, before code exists to blur it.

**What you will find.** §1 the components. §2 the Operating Spaces. §3 what
HTBS writes and what it never writes. §4 the public interface. §5 what is not
decided yet.

**Who it is for.** The Dev and Orchestration agents, and the owner.

**What you need to do with it.** Read §3 before any change to `.config/` or
`pixi.toml`. When a decision of §5 is answered, move it into §1–§4 in the
same change.

```mermaid
graph LR
    INV["invariant DATA<br/>parameters, forcing, gis"] --> FM["forward model<br/>CaWaQS, read-only"]
    FM --> OUT["output DATA"]
    OUT --> HTAS["HTAS hypercube<br/>read-only"]
    OUT -.->|"same as the reference?"| ALIVE["ALIVE"]
    HTBS["HTBS root<br/>YOU ARE HERE<br/>.config/ holds the spaces"] --> INV
    HTBS --> FM
    HTBS --> HTAS

    classDef here fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class HTBS here;
```

---

## 1. The components

| Component | Repository | In HTBS |
|---|---|---|
| HTBS root | `github:flipoyo/HydrologicalTwinBetaSeries` | The project, writable: `.config/`, `src/`, `tests/`, `pixi.toml` |
| HTAS | `github:flipoyo/HydrologicalTwinAlphaSeries` | A Pixi dependency of the default environment, pinned by `rev` in `pixi.toml` (§1.1); not mounted |
| Forward model | `gitlab:cawaqs/cawaqs` and its libraries | Read-only at `cawaqs/`, pinned by the tag `cawaqs-4.4.3`, its libraries from its own `.config/cawaqs.cgs` (HtbsFirstSpecs D3) |
| Invariant DATA | not mounted yet | Comes with a resimulation space (§5) |
| ComplexGitSync | `github:flipoyo/ComplexGitSync` | The tool that recomposes the spaces: the `dev` Pixi dependency, pinned by the tag `ComplexGitSync-9.6.0`; not mounted |

### 1.1 The pins

`pixi.lock` is the one record of a package version; the tree mounts only what
HTBS must read as files. Each pin below is moved only with its row, in the
same change. A `rev` says which commit, not which version: the memory ledger
(`flipoyo/.memory`, branch `ComplexGitSync_<Project>_<branch>`) links it to a
state and a SemVer. Look it up with:

```bash
git -C .cgitsync/.memory fetch -q origin ComplexGitSync_<Project>_<branch>
git -C .cgitsync/.memory grep -l <full-sha> FETCH_HEAD -- state      # the states that hold the commit
git -C .cgitsync/.memory grep -l <state-hash> FETCH_HEAD -- lgr      # the ledger entries that name them
```

| Dependency | Pin | SemVer | Memory branch | State | Recorded |
|---|---|---|---|---|---|
| ComplexGitSync | tag `ComplexGitSync-9.6.0`, `28a271e` | 9.6.0 | `ComplexGitSync_ComplexGitSync_HT-BETA` | `f2a63b0b…` | 2026-12-09T14:43:08Z, `commit`, cgitsync 9.6.0 |
| HTAS | `rev` `705888a` | 1.2.5 | `ComplexGitSync_HydrologicalTwinAlphaSeries_HT-BETA` | `d60d8d3a…` (ledger entry 72) | 2026-12-09T22:50:38Z, `commit` |
| CaWaQS | tag `cawaqs-4.4.3`, `36a6c91` | 4.4.3 | its own ledger | the tag's release root `f514cd94…` | frozen 2026-12-09 with cgitsync 9.6.0 |

## 2. The Operating Spaces

Each space is one flat `.cgs` in `.config/`, of order 1: every entry is a
leaf of the root, and only CaWaQS nests its own `.cgs` (D3).

| File | Installs |
|---|---|
| `htbs.cgs` | The product tree: root, CaWaQS, the memory |
| `htbs-dev-beta.cgs` | The same, plus `.omniscience` and the agentic mounts |

`htbs-resim-synthcase1.cgs`, the space that resimulates `ht-synthcase-1`, is
planned by HtbsFirstSpecs and does not exist yet.

## 3. What HTBS writes, and what it never writes

- HTBS writes only its root, `.cgitsync/.memory`, `.omniscience` and
  `.agent/.local/*`.
- **A space never writes into another project.** CaWaQS, its libraries
  and the invariant DATA are mounted `private = true` without `writable`:
  never committed, pushed or tagged from HTBS. Work they need is a ticket in
  `DevTickets/dependencies/<project>/`.
- **Secrets never enter a `.cgs`.** DVC credentials stay in
  `.dvc/config.local`.
- **The agentic mounts are HTBS's own.** `.dev`, `.localSpec` and `.claude`
  hold HTBS content only, on `HydrologicalTwinBetaSeries_HT-BETA`; another
  project's tickets or specs never sit there.

## 4. The public interface

`HydrologicalTwinBetaSeries.__version__`, the `.cgs` files of `.config/` as
installed by `cgitsync`, the Pixi tasks of `pixi.toml`, and the owner
commands that `pixi run agentic --help` lists, with their orders in
`CLAUDE.md`: they are how HTBS behaves for whoever develops it (owner,
2026-12-09). SemVer is measured against them
([Versioning.md](../.dev/Versioning.md)).

## 5. Not decided yet

- HtbsFirstSpecs D4 (ht-synthcase-1's line), D5 (where a resimulation's
  exports go), D7 (what "bit for bit" means).
- Packaging CaWaQS, which would remove its 19 repositories from the tree:
  CaWaQS's work, not HTBS's.

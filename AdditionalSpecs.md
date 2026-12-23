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
HTBS writes and what it never writes. §4 the public interface, `htbs` and its
modules. §5 a twin's names, places and states. §6 what `htbs` calls, and what
it never runs. §7 what is not decided yet.

**Who it is for.** The Dev and Orchestration agents, and the owner.

**What you need to do with it.** Read §3 before any change to `.config/` or
`pixi.toml`, and §6 before any change to what `htbs` runs. When a decision of
§7 is answered, move it into §1–§6 in the same change.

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
| Forward model | `gitlab:cawaqs/cawaqs` and its libraries | Not in the tree on `HT-BETA` (owner, 2026-12-23): no `.cgs` of `.config/` mounts it and `pixi.toml` does not name it |
| Invariant DATA | not mounted yet | Comes with a resimulation space (§7) |
| ComplexGitSync | `github:flipoyo/ComplexGitSync` | `cgitsync`, the tool that recomposes the spaces, and the library `htbs` checks a received STATE with (§6): a Pixi dependency of the default environment, pinned by `branch = "HT-BETA"` (TwConnect D5); not mounted |
| sshKeyGen | `github:flipoyo/sshKeyGen` | `genkey`, which `htbs` asks who X is (§6): a Pixi dependency of the default environment, pinned by `branch = "HT-BETA"`; not mounted |
| adminSys | `github:flipoyo/adminSys`, private | `asys`, the back end's tool on a GATE; `htbs` never runs it: a Pixi dependency of the `dev` feature, over ssh, pinned by `branch = "HT-BETA"`; not mounted |

### 1.1 The pins

`pixi.lock` is the one record of a package version; the tree mounts only what
HTBS must read as files. Each pin below is moved only with its row, in the
same change. The tools are pinned by `branch = "HT-BETA"`, the state of the
branch, and `pixi.lock` records the commit; `pixi update <package>` moves it.
A tag is made only for a release, with cgitsync (TwConnect D5). A `rev` or a
locked commit says which commit, not which version: the memory ledger
(`flipoyo/.memory`, branch `ComplexGitSync_<Project>_<branch>`) links it to a
state and a SemVer. Look it up with:

```bash
git -C .cgitsync/.memory fetch -q origin ComplexGitSync_<Project>_<branch>
git -C .cgitsync/.memory grep -l <full-sha> FETCH_HEAD -- state      # the states that hold the commit
git -C .cgitsync/.memory grep -l <state-hash> FETCH_HEAD -- lgr      # the ledger entries that name them
```

| Dependency | Pin | SemVer | Memory branch | State | Recorded |
|---|---|---|---|---|---|
| ComplexGitSync | `branch` `HT-BETA`, locked at `7ac4afb` | 9.7.0 | `ComplexGitSync_ComplexGitSync_HT-BETA` | not looked up | `pixi.lock`, 2026-12-23 (TwConnect Gate A) |
| sshKeyGen | `branch` `HT-BETA`, locked at `41b1505` | 2.7.0 | `ComplexGitSync_sshKeyGen_HT-BETA` | not looked up | `pixi.lock`, 2026-12-23 (TwConnect Gate A) |
| adminSys (`dev`) | `branch` `HT-BETA`, locked at `3620df3` | 0.7.0 | `ComplexGitSync_adminSys_HT-BETA` | not looked up | `pixi.lock`, 2026-12-23 (TwConnect Gate A) |
| HTAS | `rev` `705888a` | 1.2.5 | `ComplexGitSync_HydrologicalTwinAlphaSeries_HT-BETA` | `d60d8d3a…` (ledger entry 72) | 2026-12-09T22:50:38Z, `commit` |

## 2. The Operating Spaces

Each space is one flat `.cgs` in `.config/`, of order 1: every entry is a
leaf of the root, and none nests another `.cgs`. The files carry no header
(owner, 2026-12-23): the install commands are in `htbs-dev.md`.

| File | Installs |
|---|---|
| `htbs.cgs` | The product tree: the root alone |
| `htbs-dev-beta.cgs` | The same, plus `.omniscience` and the agentic mounts |

`htbs-resim-synthcase1.cgs`, the space that resimulates `ht-synthcase-1`, is
planned by HtbsFirstSpecs and does not exist yet.

## 3. What HTBS writes, and what it never writes

- HTBS writes only its root, `.cgitsync/.memory`, `.omniscience` and
  `.agent/.local/*`.
- **A space never writes into another project.** The `.agent/.distant/`
  mounts, and the invariant DATA once mounted, are `private = true` without
  `writable`: never committed, pushed or tagged from HTBS. Work they need is a ticket in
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

The rest of this section is frozen by TwConnect's wave F0 (2026-12-23) before
its lanes write the code; it lands at TwConnect's Gate A, and the ticket's §5
holds the signatures.

### 4.1 The command `htbs`

`htbs` is HTBS's command, the local client a person runs on X:
`pixi run htbs <command>`, the script `htbs = "HydrologicalTwinBetaSeries.cli:main"`
of `pyproject.toml`. It follows DevSpecs *CLI Grammar*; run alone, it refuses
and lists its commands.

| Command | Does |
|---|---|
| `htbs tw-connect NAME [--gate ALIAS] [--email EMAIL] [--dry-run]` | asks the GATE `ALIAS` for the twin `NAME`, and writes the answer in the local space (§5) |

**Exit codes of `tw-connect`**, part of the interface:

| Code | Means |
|---|---|
| 0 | served |
| 2 | a problem on X: a bad NAME or option, no GATE alias, the local space, genkey |
| 3 | registration needed: a ukey with no public line, or a key the GATE does not know |
| 4 | transferred: no GATE for X (KYC: no ukey, or no adminSys-secrets key and no GATE given); the twin's public repository is cloned over https into `$HOME/.cgs/PREFIX-NAME` |
| 5 | the GATE refused, timed out, or answered badly (a bad answer I2 or a bad Merkle root) |

### 4.2 The modules

| Module | Public names |
|---|---|
| `names.py` | `PipelineRecord`, `TwinName`, `TwinState`, `TwinNameError`, `NAME_PATTERN`, `PIPELINE_TOML` |
| `local.py` | `LocalSpace`, `CgsParts`, `LocalSpaceError`, `LOCAL_PATTERN`, `REPO_ID_PATTERN`, `STATE_PATTERN` |
| `whois.py` | `Whois` (`ask`, `kyc`, `keys`, `has_crypt`), `WhoisError`, `Runner`, `run`, `GENKEY`, `WHERE_TIMEOUT`, `PUBLIC_KEY_PATTERN` |
| `connect.py` | `TwConnect`, `GateSession`, `Answer`, `AnswerError`, `Refused`, `RegistrationRequest`, `check_state`, `EXIT_SERVED`, `EXIT_USAGE`, `EXIT_REGISTER`, `EXIT_TRANSFER`, `EXIT_GATE`, `SSH_TIMEOUT`, `CONNECT_TIMEOUT`, `GATE_ALIAS_PATTERN` |
| `interactive.py` | `Prompter`, `is_interactive`, `create_ukey` |
| `cli.py` | `main`, `build_parser` |

`__init__.py` exports `__version__` alone and imports no module, so the
package imports without ComplexGitSync or genkey. Every subprocess goes
through a `Runner` (`whois.run` by default), which tests replace.

### 4.3 The documents

Every document HTBS reads or writes is TOML (DevSpecs *Interface
Conventions*): the pipeline record, the answer I2, `env.toml`, `name.cgs` and
the STATE. A class that reads a document carries `from_dict`, `to_dict` and
its TOML reader (`PipelineRecord.from_toml`, `Answer.parse`). The documents
htbs writes are rendered by `LocalSpace.render_cgs` and `LocalSpace.render_env`,
and a STATE is written as received. htbs never writes a pipeline record, so
`PipelineRecord` has no `to_toml`. HTBS offers no JSON or YAML form. htbs writes
TOML strings with `json.dumps`, and needs no TOML writer.

| Document | Where | Class | Written by |
|---|---|---|---|
| The pipeline record | `.config/pipeline.toml` | `PipelineRecord` | by hand, in this repository |
| The answer I2 | stdout of `ssh ALIAS tw-connect NAME` | `Answer` | asys, on the GATE |
| The registration request I1 | stdout of `htbs tw-connect`, exit 3 | `RegistrationRequest` | htbs |
| `env.toml`, `name.cgs` | the local space | `LocalSpace` | htbs |
| STATE, `PREFIX-NAME-i.gts` | the local space, `.cgitsync/` | read with ComplexGitSync's `GtsDocument` | cgitsync, on the host |

## 5. A twin's names, places and states

- **TW** is `PREFIX-NAME` (`ht-synthcase`); NAME matches `^[a-z][a-z0-9]*$`.
  **TWX** is `NAME-i` (`synthcase-1`).
- **STATE** is `PREFIX-NAME-i.gts` (`ht-synthcase-1.gts`): the GitTree State
  of the twin, identified by its Merkle root (`[tree_integrity] merkle_root`).
- **`i` only grows.** It counts every `.gts` emitted for the twin, whatever the
  branch. as-orx keeps it on the host, runs `cgitsync release freeze` of `i`,
  then `i++`. htbs reads `i` from the answer and never makes, sets or lowers
  it; `TwinState` has `next()` and no way down.
- **The pipeline record** (`.config/pipeline.toml`) holds `name`, `alias`,
  `prefix`, `owner` (`flipoyo@github`), `state`, `default_branch` (`HT-BETA`)
  `fallback_branch` (`main`), `gate` (`MOLO1`, the default GATE of the demo,
  named as adminSys-secrets names its hosts, always in capitals: it is also the ssh alias)
  `transfer` (`gitlab:htas1`) and `secrets` (`github:flipoyo/adminSys-secrets`, the repository that holds the GATE ids). `state` is the release tag of a Merkle root,
  written by `cgitsync release freeze`, and leads straight to a GitTree State;
  `""` means no release yet. **Tags are made by cgitsync only, for a release.**
- **A private twin** (the https clone asks a password, which git is never allowed to ask on the terminal) is answered `Private twin only, you must present a ukey.`; the ukey is then checked: none gives `ukey create` (on a terminal htbs asks the e-mail alone and runs genkey itself through `interactive.create_ukey`; with no e-mail or no terminal, exit 3, and with no terminal two comment lines send X to a terminal: no genkey command is printed, since it could not carry the address), one gives `ukey passwd` (the default GATE, the master password typed into genkey). The GATE names are always in capitals (`MOLO1`), the ssh alias too.
- **The twin is installed by ORX**: an unknown X sends the request I1, which invites ORX to register the key and to install the twin's repository on the GATE in its current state. A repository known to the GATE is always ready; the GATE serves nothing for a twin whose repository it does not know (exit 5). A DEVX then chooses the state, a `.gts`, with `cgitsync release load`.
- **htbs never reveals an address or a uid** (owner, 2026-12-23): the stderr of genkey, ssh, git, ssh-copy-id and cgitsync goes through `whois.redact` (a uid of 32 hexadecimal digits or more becomes `<uid>`, an IPv4 address `<address>`), and htbs prints no genkey command (it could not carry the address; genkey would write the alias as `HostName`). An unreachable GATE whose `~/.ssh/config` block is `Host molo1` (ssh matches the case of `Host`) gets a hint to write `Host MOLO1`.
- **The GATE seed**: `gate_address` of the pipeline record (`141.95.64.239`, MOLO1, owner 2026-12-23) is the address genkey writes as `HostName`, since adminSys-secrets is encrypted and X has no key to it; the address is public in this repository by the owner's decision. The login is not the e-mail: it is X's machine user name made fit for `^[a-z_][a-z0-9_-]{0,31}$`, given to genkey (`--user`) and to ORX (`login` in I1); the profile is the group `as-usrx` or `as-devx` of that login.
- **The KYC** (Know Your Consumer, owner, 2026-12-23) comes before any GATE:
  `genkey where`, with no password. No ukey: no GATE is asked, and the twin is
  sent to `transfer/PREFIX-NAME` (`gitlab:htas1/ht-synthcase`), exit 4. A
  ukey and no GATE given (`--gate`, `env.toml`): with a `crypt` file
  (`<uid>.crypt.ukey`, the adminSys-secrets key) htbs asks the record's
  `gate`; without one it transfers, exit 4. htbs never reads adminSys-secrets.
- **The local space** is `$HOME/.cgs/htbs-<UTC YYYYMMDDhhmmss>/`, mode 0700,
  with `.config/`, `.cgitsync/`, `env.toml` and `name.cgs`. **One per machine:
  with several `htbs-<TS>`, htbs refuses and names them.** It holds no secret
  and no e-mail.
- **Its lifecycle**: absent, then *made* (the four entries, `env.toml` and
  `name.cgs` empty) by the first `tw-connect`, then *served* by each served
  `tw-connect`, which adds `.cgitsync/<STATE>` and rewrites `name.cgs` and
  `env.toml`, all or nothing. **A STATE file is read-only (0400) and never
  rewritten**: the same name with other bytes is refused.
- **`name.cgs` has three parts**: the project (`.cgs`, the root), `.pipeline`
  (private/distant, read-only on X, written by as-orx) and `.local`
  (private/local, writable), with the branch the answer names.

## 6. What `htbs` calls, and what it never runs

`htbs` is the local client. It runs two programs, both through its `Runner`,
never through a shell:

| Program | Exactly | Why |
|---|---|---|
| genkey (sshKeyGen) | `genkey where`; `genkey list --public --email EMAIL` | the KYC: whether X has a ukey and an adminSys-secrets key (a `crypt` row), with no password; then its public lines, the master password typed into genkey |
| sshKeyGen (library) | `sshKeyGen.cli.main(["create", "--universal", ...])` | interactive only (owner, 2026-12-23): htbs makes X's UniversalKey in its own process; imported inside the function |
| git | `git clone https://PROVIDER/OWNER/PREFIX-NAME.git $HOME/.cgs/PREFIX-NAME` | the transfer (no GATE for X): the public twin, never over an existing folder |
| ssh-copy-id | `ssh-copy-id -o PubkeyAuthentication=no -i KEY.pub ALIAS` | interactive only (owner, 2026-12-23): after the key is made, and once when the GATE refuses a key the ukey holds; `KEY.pub` is the `IdentityFile` of the `Host` ALIAS (`KeyGen.host_identity_files`); the GATE account password is typed on the terminal |
| cgitsync | `cgitsync bootstrap .config/FILE PREFIX-NAME` | once served (owner, 2026-12-23): `FILE` is `NAME.cgs` for a USRX, `NAME-dev-SUFFIX.cgs` for a DEVX (`SUFFIX` the last part of `default_branch`, in lower case), the profile `role` being a key of I2; it makes `$HOME/.cgs/PREFIX-NAME-<timestamp>/`, where htbs places the `pixi.toml` the GATE transmits (key `pixi` of I2): its one task is `htas` for a USRX, `htas-dev` for a DEVX, any other refused with exit 5 |
| ssh | `ssh -o ConnectTimeout=15 ALIAS tw-connect NAME` | asks the GATE; as-usrx's forced command is `asys tw-connect` |

- **Interactive** only when stdin and stdout are a terminal and not `--dry-run`: htbs asks the e-mail alone (`Enter your email`); the GATE is never asked (`--gate`, `env.toml`, else the record's `MOLO1`). Otherwise its behaviour and exit codes are unchanged. **The master password is never asked by htbs**: genkey asks it, in the same process.
- **htbs never runs asys**, and never runs cgitsync on the host; on X it runs `cgitsync bootstrap` once served, and nothing else of it.
  asys, on the GATE, consumes NAME and serves TWX; as-orx runs cgitsync there.
- **ComplexGitSync is a library on X**, used only to check the STATE the
  answer carries: `GtsDocument` must recompute every stored hash
  (`integrity_mismatches()` empty) and its `gittree_root` must equal the
  answer's `merkle_root`.
- **A bad answer writes nothing.** A bad I2 or a bad Merkle root exits 5
  before the local space receives a byte of it.
- **htbs never opens `~/.cgs/.ukey/`** and never reads a secret; the KYC and
  X's public lines come through genkey. **htbs never reads adminSys-secrets**:
  a `crypt` file only tells it that X may know the GATEs.
- **The GATE is a bare ssh alias** of X's `~/.ssh/config`, never an address,
  and htbs sends it nothing but `tw-connect NAME`.

## 7. Not decided yet

- HtbsFirstSpecs D4 (ht-synthcase-1's line), D5 (where a resimulation's
  exports go), D7 (what "bit for bit" means).
- Packaging CaWaQS, which would remove its 19 repositories from the tree:
  CaWaQS's work, not HTBS's.
- adminSys's freeze of the request I1 (HostEntry) and of the answer I2; until
  then HTBS's own forms (TwConnect §5.2, §5.3) hold.

# AdditionalSpecs — what is true of atCGS in particular

*Created: 2026-12-01*

## Abstract — read this first

**The one-line version.** atCGS is one Python package, `atcgs`, with one command, `cgs`
(`pixi run cgs`): the gate of an Operating Space synchronised by ComplexGitSync. It decides
who may run a `cgitsync` command, with which keys, and runs it. This file states its
architecture, its public interface, its contract with sshKeyGen, the security rules every
change must keep, and what may never change.

**What this document is.** The project's own specification, on top of the shared
[DevSpecs.md](../../.distant/dev-sync/DevSpecs.md). Every rule there applies here; this file
only adds or tightens. It has no pattern above it (`standalone`). The operator's detail (every
verb, the register, the UniversalKey layout) is in the public `TUTOS/operator/REFERENCE.md`;
this file does not repeat it, it says what must stay true.

**Why it exists.** atCGS's rules lived in its tickets and in REFERENCE.md. A ticket stops being
true once its work is done; a rule must stay true and be found by an agent before it edits.

**What you will find.** §1 the package and its modules (as landed in 2.0.0). §2 the public interface. §3 the
contract with sshKeyGen. §4 the security rules. §5 what may never change. §6 ComplexGitSync and
the environment. §7 where the planning lives. §8 the target shape frozen for
DevSpecConformity (2.0.0): modules, the `Gate` API, the command line, logging, tests.

**Who it is for.** The worker who changes `atcgs/`, `scripts/` or `tests/`, the orchestrator
who quotes the change and chooses the version level, and the owner.

**What you need to do with it.** Before a change under `atcgs/`, read §4 and §5. Before
choosing a version level, read §2 and [Versioning.md](../.dev/Versioning.md).

```mermaid
graph TD
    CLI["pixi run cgs<br/>cli.py: argparse, logging, exit codes"] --> G["gate.py<br/>Gate: one method per action"]
    G --> V["workspace, access, login, credential, ukeygen<br/>ownerinit, onboard, registration, github"]
    V --> ID["identity.py<br/>login+password → Ed25519"]
    V --> J["journal, register, grant<br/>identity + access journals"]
    V --> UK["ukey.py<br/>UniversalKey: sealed ssh keys"]
    V --> S["session.py<br/>private ssh-agent, one key per repo"]
    S --> CGS["ComplexGitSync<br/>cgitsync, pinned on HT-BETA"]
    GK["genkey (sshKeyGen)"] -.->|"same IDSEED, same ukey file (§3)"| UK

    classDef here fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class CLI here;
```

---

## 1. The package and its modules

The project is `CGS` (build name `cgs`), the repository `flipoyo/atCGS`, the Python
distribution `atcgs` (`pyproject.toml`) and the command `cgs` (owner, 2026-12-01). `@cgs` is the
name the code and the docs give the gate itself.

| Module | Holds | Rule |
|---|---|---|
| `__init__.py` | `__version__`, `Gate`, `run` | The package surface; `cli.main` refuses to run outside this repository's Pixi environment |
| `__main__.py` | `python -m atcgs` and the `cgs` console script | Calls `run` |
| `cli.py`, `legacy.py`, `delegation.py`, `log.py` | the argparse parser built from `Gate.ACTIONS`, the refusal of 1.x spellings, the delegated cgitsync operations, the logging handler | `cli.py` alone configures handlers and prints; every other module logs |
| `gate.py`, `prompter.py` | `Gate`, the one Python API (one method per command-line action); `Prompter`, who asks a person | A login or a password never crosses `Gate`: the `Prompter` asks them with `getpass` |
| `frontier.py`, `mounts.py`, `authorization.py`, `build.py` | the selectors `OPX DEV USR PUB` (from ComplexGitSync's `op_levels`), `OpFrontier`, the mount policy, `Authorization`, the build name | `ATCGS_AUTHORIZE` is read from the operator environment only |
| `identity.py` | `Identity.derive(login, password)` (Argon2id IDSEED, Ed25519) | No other module derives a key from a password |
| `journal.py`, `register.py`, `grant.py` | the journals, `Register`, `Grant`, `State` | Append-only, every line signed; trusted only under the pinned OPX key |
| `pin.py` | `Pin`: `spec/opx.toml`, the OPX public key | Append-only |
| `ukey.py` | `UniversalKey` (seal, open, reseal, levels) and `SshKey` | The only code that reads or writes its bytes |
| `session.py` | `Session`: the granted keys in a private ssh-agent, then `cgitsync` | Never `~/.ssh`; the ukey bytes are dropped once opened |
| `workspace.py`, `access.py`, `login.py` | `Workspace` (environment, register, UniversalKey paths), `AccessDesk` (request, enrol, admit, revoke, publish), `Login` (login, promote) | Each prints no plan itself: the `Prompter` shows it and asks before anything is written |
| `credential.py`, `ukeygen.py`, `github.py`, `ownerinit.py`, `onboard.py`, `registration.py` | `user-credential`, `ukey adopt` and `ukey regenerate`, `GitHub`, `OPX init`, `OPX onboard`, registration files and `intake` | A run that cannot finish does not start |

ComplexGitSync owns every tree invariant (integrity, release, memory, environment): atCGS
selects a level, resolves keys and calls `ComplexGitSync.cli.main`; it never re-implements a
`cgitsync` operation.

## 2. The public interface

SemVer is measured against the list in [Versioning.md](../.dev/Versioning.md), *The scheme*:
the command line (since 2.0.0 built by argparse, see §8), the `Gate` methods and their JSON keys, the task names, the register's formats, the UniversalKey,
the pin, `spec/contracts.toml`, the `.cgs` files and the user's environment variables. A file
an older release wrote must still be read by a newer one, unless the change is a `MAJOR`, whose
CHANGELOG entry says what breaks and what to do.

The public interface is the command line `cgs [--quiet] [--version] <LAYER> <command>` (the table
of §8.4, spelled in 2.0.0 form, old spellings refused with a pointer and exit 2) and the Python API
`atcgs.Gate`, with the exit codes `0` done, `1` a failed tool or credential check, `2` bad input,
`3` refused. Logs go to `stderr`; `--quiet` drops `INFO`.

`tests/unit/test_docs.py` keeps the public command line and REFERENCE.md in step: an action of
`Gate.ACTIONS`, a login operation, a module, a script or a `.cgs` file the reference does not name
fails the suite.

## 3. The contract with sshKeyGen

genkey (sshKeyGen ≥ 1.0.0) and atCGS share one identity and one key file (sshKeyGen's
AdditionalSpecs §3, C1–C6). A change to any of these is a `MAJOR` of both.

| # | Rule |
|---|---|
| C1 | `Identity.derive` and genkey's `derive` return the same IDSEED: salt `atCGS/id/v1/<profile>/<login>`, the same Argon2id costs, NFC normalisation |
| C2 | The KDF profiles are `real` and `test`; `ATCGS_KDF_PROFILE` is honoured by both |
| C6 | The shared test vectors (login, password, profile `test` → IDSEED, UID) hold in both repositories |
| U1 | The UniversalKey is `~/.cgs/.ukey/<uid>.ukey`, or `$ATCGS_UKEYS/<uid>.ukey`, for both tools |
| U2 | Its bytes are the layout of §5; any level 0–4 opens; a file grows and never shrinks |
| U3 | `tests/fixtures/genkey-0.4.3.ukey`, sealed by genkey, opens in atCGS; sshKeyGen's fixtures written by atCGS open in genkey |

Up to 1.13.2-alpha the file was the GLYPH, at `~/.cgs/.glyph/<uid>.glyph` (`ATCGS_GLYPHS`).
`Workspace.universal_path` moves such a file once to the new place, bytes unchanged, and never when
`ATCGS_UKEYS` is set without `ATCGS_GLYPHS` (so the tests never touch the real `~/.cgs`).

## 4. The security rules

| # | Rule |
|---|---|
| S1 | A login or password is asked with `getpass`: never an argument, an environment value, a log line or an exception text |
| S2 | The private ssh keys exist only inside the UniversalKey and in memory; registers and GitHub hold public halves only. A lost UniversalKey is replaced (`ukey regenerate`), never recovered |
| S3 | A session loads the granted keys into a private ssh-agent, one key per repository, and kills it afterwards; it never reads or writes `~/.ssh` |
| S4 | A register line is trusted only if signed under the pinned OPX key (`spec/opx.toml`); a project register holding a line the published copy lacks is refused, never merged |
| S5 | `ATCGS_AUTHORIZE` is operator configuration, never read from the request; it grants only `OPX` and/or `DEV`; `USR` and `PUB` never reach `.cgitsync` |
| S6 | The access journal stays private (`.cgitsync/.memory`); only identities are published to `.omniscience` |
| S7 | A UniversalKey is never published, even sealed, and never committed (`*.ukey` is not in any tree) |
| S8 | A plan that cannot finish does not start: problems are listed before the `y`, and a refused run writes nothing |
| S9 | Tests run with the `test` KDF profile and temporary `ATCGS_UKEYS`, `ATCGS_REGISTER`, `ATCGS_TREES`: they never read or move the real `~/.cgs` |

## 5. What may never change

- The UniversalKey's bytes: the HKDF info `atCGS/glyph/v1` (`UNIVERSAL_KEY_INFO`), the magic
  `CGSG`, the version byte 1, the 12-byte nonce, the 16-byte tag, the level sizes (8 192 bytes
  at level 0, ×4 per level, up to level 4). They are inside every file; the name `glyph` in the
  info string is frozen bytes, not a name. A new value is a new version, with the old still read.
- C1's salt string and Argon2id costs, and the shared vectors.
- The journal formats and their signatures: a register written by a released version must
  still verify.
- The pin file is append-only: earlier blocks stay as history.
- `spec/contracts.toml`'s ontology tokens (`CGS-ALPHA` as the engine name in the BIOS
  extensions and `OpFrontier.target`): they name the routing contract, not a branch.

## 6. ComplexGitSync and the environment

- One environment (`pixi.toml`), atCGS installed editable; ComplexGitSync comes from
  `pyproject.toml`, from git on `HT-BETA`, pinned by `pixi.lock`. The `./ComplexGitSync` mount
  of the workspace is read-only and never installed.
- `pixi.toml` keeps ComplexGitSync's channels, platforms, Python and tools, and `ruff.toml` its
  lint rules (`tests/unit/test_layers.py`).
- Linux is the platform used and tested; win-64 and osx-arm64 are declared for the
  environment, not claimed for `login` (ssh-agent, `pass_fds`).

## 7. Where the planning lives

Tickets are in `.agent/.local/.dev/DevTickets/` ([README](../.dev/DevTickets/README.md)); how a
change is finished is [atcgs-dev.md](../.dev/atcgs-dev.md).

## 8. Target shape — frozen for DevSpecConformity (2.0.0)

*Frozen: 2026-12-13, by the orchestrator of `implement DevSpecConformity`, wave W0.*

**What this section is.** The five interfaces (I1 modules, I2 `Gate`, I3 command line, I4
logging, I5 tests) that the five lanes of
[HT-BETA_1-1_DevSpecConformity_DevPlanTicket.md](../.dev/DevTickets/archive/20261213_DevSpecConformity_DevPlanTicket.md)
code against, with the owner's answers. A lane codes against this section, never against
another lane's code; a lane that needs another lane's class before the merge writes a stub with
the frozen signature. Since 2.0.0 §1–§2 describe the landed shape and this section stays as the frozen record.
`Gate.ACTIONS` names the generated delegated operations with one sentinel path, `Gate.DELEGATED = ("<delegated>",)`, which the parser expands from `DelegatedOps.table()`; the mirror test counts it as the `delegate` action. A change to a name or signature below is made here first, by the orchestrator, and told to
every lane.

```mermaid
graph TD
    subgraph L2["L2 keys (imports no other atCGS module)"]
        ID["identity.Identity"] --> UK["ukey.UniversalKey, SshKey"]
        ID --> JR["journal, register, grant"]
        PIN["pin.Pin"]
        SE["session.Session"]
    end
    subgraph L1["L1 gate-cli"]
        FR["frontier, mounts, authorization"]
        PR["prompter.Prompter"]
        G["gate.Gate"]
        CLI["cli.main, legacy, delegation, log"]
    end
    subgraph L3["L3 verbs"]
        WS["workspace.Workspace"] --> AD["access.AccessDesk"]
        WS --> LG["login.Login"]
        WS --> CR["credential.CredentialReport"]
        WS --> UR["ukeygen.UkeyRecovery"]
    end
    subgraph L4["L4 owner"]
        GH["github.GitHub"] --> OI["ownerinit.OwnerInit"]
        GH --> OB["onboard.Onboarding"]
        RG["registration.Registration, Intake"]
    end
    CLI --> G
    G --> L3
    G --> L4
    L3 --> L2
    L4 --> L3
    L4 --> L2
```

### 8.1 Owner answers (2026-12-13)

| # | Answer |
|---|---|
| D1 | The facade is `Gate` (`atcgs.Gate`, defined in `atcgs/gate.py`) |
| D2 | Every rename of I3 as proposed (table 8.4) |
| D3 | A cgitsync operation is delegated as a generated subcommand: `cgs OPX status` keeps working; argparse lists them, built from ComplexGitSync's own parser (8.4) |
| D4 | `generate-ukey --from PATH` becomes `ukey adopt PATH` and plain `generate-ukey` becomes `ukey regenerate`; `generate-ukey` is refused with a pointer. The same rule moves `OPX init --from PATH` to `ukey adopt PATH` (it is the same rule-2 break; confirmed by the owner, 2026-12-13) |
| D5 | Logs go to `stderr` at `INFO`; `--quiet` drops `INFO` but keeps `WARNING`+ and the audit events (state transitions, critical writes); no log file |
| D6 | `pixi run test` runs unit and integration; `pixi run test-unit` is the fast run |
| D7 | An old spelling is refused with a one-line pointer to the new form, no alias |
| D8 | `request register` takes the output file first, like `request keys`: `request register OUT.toml PROJECT=ROLE ...` (owner, 2026-12-13) |

### 8.2 I1 — modules and classes

Rules for every module: `from __future__ import annotations`; `__all__` listing every public
class and function; at most three behaviour classes per file; no module-level function that
writes a file (a writer is a method of the class that owns what it writes); no module-level
function that mutates state; `LOG = logging.getLogger(__name__)` (8.5). A private helper stays
private: **the only names another lane may import are those in the tables of 8.2 and 8.3.**
`ComplexGitSync/cli/` is exempt from the check-oo lists 1 and 2, and so is `atcgs/cli.py`.

**L1 — gate-cli** (owns `__init__.py`, `__main__.py` and the files below)

| Module | Public names |
|---|---|
| `__init__.py` | `__version__` (defined first, the bump script's single source), `Gate`, `run`, `__all__`. Nothing else: `USAGE`, `SYSTEM`, `Request`, `accept` and the selectors are gone |
| `frontier.py` | `PRIME_G`, `PRIME_CGS` (from `ComplexGitSync.orchestre.op_levels.LEVELS`), `TRANSITIONS`, `FRONTIERS`, `ROLE_CODES` (moved from `commands.py`), `Evidence`, `Unauthorized(PermissionError)`, `Transition`, `OpFrontier` (`serve_poex`, `emit`, `outgoing`; `accept` and `Request` are removed, argparse is the parser) |
| `mounts.py` | `PUBLIC` (`.omniscience`), `PRIVATE` (`.cgitsync`), `MOUNT_POLICY`, `PRIVATE_LAYERS`, `MOUNTS_ENV`, `CgsMount` (with static `identity_of(repository) -> str \| None`, the old `repository_identity`), `MountTable` |
| `authorization.py` | `AUTHORIZE_ENV`, `Authorization` (`from_env(env=None)`, `require(layer)`) |
| `prompter.py` | `Prompter` (Protocol), `ConsolePrompter` (the only code that calls `getpass` or `input`; with `cli.py`, the only code that prints) |
| `gate.py` | `Gate` (8.3) |
| `build.py` | `Build` with static `name(manifest=None) -> str` and `commit_subject(summary) -> str` (the old `build_name`, `commit_subject`) |
| `legacy.py` | `LegacySpelling` with static `refusal(argv: Sequence[str]) -> str \| None` (table 8.4.3) |
| `delegation.py` | `DelegatedOps` (8.4.2) |
| `log.py` | `Logs`, `AUDIT` (8.5) |
| `cli.py` | `build_parser() -> argparse.ArgumentParser`, `main(argv=None) -> int` |

**L2 — keys** (imports no other atCGS module)

| Module | Public names (exact) |
|---|---|
| `identity.py` | constants `SALT_PREFIX`, `KDF_PROFILES`; `Identity` with classmethods `derive(login, password, profile=None)` and `from_seed(seed)`, properties `uid`, fields `pub`, methods `sign(data)`, `universal_seal_key()`, statics `uid_of(pub)`, `verify(pub, signature, data)`, `profile_from_env(env=None)`. The old free `derive`, `uid_of`, `verify`, `profile_from_env` are removed |
| `journal.py` | `ROLES`, `JournalError(ValueError)`, `Journal` (`entries`, `draft`, `write`), `Statement` with statics `canonical(obj)`, `enrol(pub)`, `rotate(old_uid, new_pub)`, `ssh_public(text)`, `fingerprint(ssh_pub)` (the old `canonical`, `enrol_statement`, `rotate_statement`, `ssh_public`, `fingerprint`) |
| `register.py` | `Register(directory, opx_pub)` with `state()`, `verify_identities`, `init`, `enrol`, `rotate`, `revoke_identity`, `grant`, `rekey`, `revoke_access`, and the attributes `identity`, `access` (Journals), `opx_pub` |
| `grant.py` | `Grant`, `State` as today |
| `pin.py` | `Pin(root)` with `history()`, `read() -> bytes \| None`, `append(pub, uid, when=None) -> bool` |
| `ukey.py` | constants `MAGIC`, `NONCE`, `PLAINTEXT`, `TAG`, `SIDE`, `GROWTH`, `UNIVERSAL_KEY_BYTES`, `UNIVERSAL_KEY_INFO` (values frozen, §5); `UniversalKeyError(ValueError)`; `SshKey` (`generate(repo, role)`, `public`); `UniversalKey` with statics `universal_bytes(level=0)`, `plaintext_bytes(level=0)`, `side(level=0)`, `level_of(ukey)`, `usage(keys, level=0)`, `seal(identity, keys, min_level=0) -> bytes`, `open(identity, ukey) -> list[SshKey]`, `reseal(identity, ukey \| None, added) -> bytes`, `to_pbm(ukey) -> bytes` |
| `session.py` | `AccessRefused(PermissionError)`, `Session` as today, with statics `Session.repo_path(repo) -> str` and `Session.challenge(nonce, uid, twin, when)` (the old `repo_path`, `challenge`) |

**L3 — verbs** (`commands.py` is removed)

| Module | Public names (exact) |
|---|---|
| `workspace.py` | `ROOT`; env-name constants `REGISTER_ENV`, `OPX_PUB_ENV`, `UNIVERSAL_KEY_DIR_ENV`, `LEGACY_DIR_ENV`, `PROJECT_ENV`, `REGISTRATION_ENV`, `INTAKE_ENV`; `Workspace(env=None)` with `env`, `root`, `opx_pub()`, `project_root()`, `is_master()`, `register() -> Register`, `published_identities()`, `sync_identities(reg) -> int`, `universal_path(uid) -> Path` (moves a 1.13.x file once, notice at `WARNING`), `write_private(path, data)`, `folder(variable, name, given=())`, and static `require_pixi(env=None)` (was `atcgs.require_pixi`) |
| `access.py` | `AccessDesk(workspace, prompter)` with `request_keys(layer, out, pairs)`, `request_register(layer, out, ask, name="")`, `opx_identity(reg, given=None) -> Identity`, `admit_doc(reg, opx, doc, keys=None)`, `admit(authorization, request)`, `enrol(authorization, request)`, `revoke(authorization, uid, repo=None)`, `publish(authorization)` |
| `login.py` | `Login(workspace, prompter)` with `OPS` (the old `LOGIN_OPS`, by layer), `login(layer, twin, op=())`, `promote(layer, twin, directory, source, target)`, `tests_before_push(root)` |
| `credential.py` | `TreeReport`, `CredentialReport` with statics `discover(base=None)`, `retired_branch(tree)`, `collect(identity, ukey, trees, opx_pub, prober=None)`, `probe_github(...)`, `render(report) -> str` |
| `ukeygen.py` | `UkeyRecovery(workspace, prompter, github=None)` with `adopt(identity, source) -> dict`, `regenerate(identity, *, trees=None, out=None, plan_only=False, assume_yes=False) -> dict` |

**L4 — owner**

| Module | Public names (exact) |
|---|---|
| `github.py` | `GitHub` (moved from `onboard.py`, methods unchanged: `check`, `admin`, `keys`, `exists`, `key_ids`, `remove`, `add`) |
| `ownerinit.py` | `OwnerInit(workspace, prompter, github=None)` with `run(authorization, project=None, *, plan_only=False) -> dict` (no `source`: adoption is `ukey adopt`) |
| `onboard.py` | `Entry`, `Plan`, `Onboarding(workspace, prompter, github=None)` with `run(authorization, list_path, *, plan_only=False) -> dict` |
| `registration.py` | `RegistrationError(ValueError)`, `Registration` (`read(path)`, `render(...)`, `check`, `check_asked`, `request_doc`, `key_for`), `Intake(workspace)` with `run(folder=None) -> dict` |

Import map for the scripts and tests (L5, and every lane's tests): `from atcgs import require_pixi`
becomes `Workspace.require_pixi()`; `atcgs.commands.ROLE_CODES` becomes `atcgs.frontier.ROLE_CODES`;
`atcgs.commands.register` becomes `Workspace().register()`; `atcgs.identity.derive` becomes
`Identity.derive`; `atcgs.ukey.seal` and the like become `UniversalKey.seal`; `atcgs.pin.read(root)`
becomes `Pin(root).read()`; `atcgs.journal.Register` becomes `atcgs.register.Register`;
`atcgs.journal.State` and `Grant` become `atcgs.grant.State` and `Grant`; `atcgs.commands.ask` and
`ask_identity` and the `confirm` hooks of the modules become an injected `Prompter` (tests pass
`FakePrompter`, 8.6).

### 8.3 I2 — the Python API: `Gate`

`Gate(layer: str, *, env: Mapping[str, str] | None = None, prompter: Prompter | None = None,
github: GitHub | None = None)`. It builds a `Workspace(env)`, reads `Authorization.from_env(env)`
once, and refuses an unknown layer (`ValueError`). `prompter` defaults to `ConsolePrompter()`;
`github` defaults to a `GitHub()` made when a method needs one (tests inject a double).

`Prompter` (a `typing.Protocol`, `atcgs/prompter.py`) has three methods:
`identity(who: str, confirm: bool = False) -> Identity` (asks the login and the password,
twice for the password when `confirm`, and returns `Identity.derive(...)`; the only place a
password exists as a string), `show(plan: Mapping[str, object]) -> None` (writes the plan or
the table to stdout) and `confirm(question: str) -> bool`. **A login or a password never
crosses `Gate` as an argument, a return value or an exception text** (S1).

Every method returns the `dict` the command prints as JSON, with exactly the keys 1.14.1
printed (they are public interface, §2), except `delegate`, which returns cgitsync's exit
code. Every docstring names its exceptions. All methods can raise: `Unauthorized` (the layer
may not do this, `ATCGS_AUTHORIZE` is missing, or the login is not OPX's pinned key),
`AccessRefused` (a session refuses: no UniversalKey, no grant, a `CGSHOME` mismatch),
`ValueError` and its subclasses `JournalError`, `RegistrationError`, `UniversalKeyError` (bad
input, a refused plan, a declined or refused write), `OSError` (a file cannot be read or
written), `RuntimeError` (`git`, `gh`, `ssh-agent` or `cgitsync` failed: the request was right,
the world was not).

| Method | Layers | Does | Today |
|---|---|---|---|
| `transition() -> dict` | OPX DEV USR | the layer's outgoing OpFrontier transition: `{"layer", "transition", "evidence"}` | bare `OPX`, `DEV`, `USR` |
| `answer() -> dict` | PUB | the read-only public answer (`.poe` frontier, `.omniscience` view) | bare `PUB` |
| `mount(name: str) -> dict` | all | `name` is `"omniscience"` or `"cgitsync"`; `cgitsync` needs OPX or DEV and the authorization (`Unauthorized`); an unknown name is a `ValueError` | `.omniscience`, `.cgitsync` |
| `delegate(*argv: str) -> int` | OPX DEV | needs the authorization; `argv` must start with a path of `DelegatedOps.paths()` (`ValueError` otherwise); runs `ComplexGitSync.cli.main(argv)` and returns its exit code; cgitsync prints its own output | `OPX status`, `env show`, `release list` ... |
| `request_keys(out: Path, pairs: Sequence[tuple[str, str]]) -> dict` | OPX DEV USR | new ssh keys sealed into the caller's UniversalKey; `out` is the JSON request for OPX; `pairs` are `(repository, role)`, never empty, role in `ROLES` | `request OUT REPO ROLE ...` |
| `request_register(out: Path, ask: Mapping[str, str], name: str = "") -> dict` | OPX DEV USR | the same for whole projects (`{project: role}`); `out` is the registration TOML for the Owner | `request --register P=R ... OUT.toml` |
| `user_credential(*, probe: bool = False, trees: Sequence[Path] = ()) -> dict` | OPX DEV USR | the credential report (uid, UniversalKey, registers, verdict per repository); its `ok` key gives the exit code, the text form is `CredentialReport.render` | `user-credential` |
| `ukey_adopt(source: Path) -> dict` | OPX DEV USR | take a UniversalKey copy (a file or a folder holding it); it must open with this login | `generate-ukey --from`, `init --from` |
| `ukey_regenerate(*, trees: Sequence[Path] = (), out: Path \| None = None, plan_only: bool = False) -> dict` | OPX DEV USR | keep the keys that match a grant, make new ones for the others; plan, then `y`; the OPX applies, anyone else writes a request file | `generate-ukey` |
| `init(project: str \| None = None, *, plan_only: bool = False) -> dict` | OPX | `OPX init` (cases 1 to 3 of `ownerinit`) | `OPX init` |
| `intake(folder: Path \| None = None) -> dict` | OPX | the day's list from the registration files (asks no password) | `OPX intake` |
| `onboard(listed: Path, *, plan_only: bool = False) -> dict` | OPX | enrol, publish, admit, install deploy keys, push the registers | `OPX onboard` |
| `enrol(request: Path) -> dict` | OPX | enrol the requester in the master register, no grant | `OPX enrol` |
| `admit(request: Path) -> dict` | OPX | enrol and grant what the request asks | `OPX admit` |
| `revoke(uid: str, repo: str \| None = None) -> dict` | OPX | revoke a UID, or only its grant on `repo` | `OPX revoke` |
| `publish() -> dict` | OPX | copy the identity journal to `.omniscience` | `OPX publish` |
| `login(twin: str, op: Sequence[str] = ()) -> dict` | OPX DEV USR | a session: granted keys into a private ssh-agent, then `cgitsync op` through it; a bare login writes `TWIN.cgs`; an `op` outside `Login.OPS[layer]` is a `ValueError`; `op[0] == "promote"` calls `promote` | `login TWIN [op ...]` |
| `promote(twin: str, directory: str, source: str, target: str) -> dict` | OPX | fast-forward branch `target` of one repository of the tree to `source`, pushed with that repository's key only | `login TWIN promote DIR FROM TO` |

`Gate.ALLOWED: Mapping[str, frozenset[str]]` (method name to layers, the column above) and
`Gate.ACTIONS: Mapping[tuple[str, ...], str]` (command path to method name, 8.4.1) are the one
table the parser is built from: `cli.build_parser()` registers a path under a layer if and only
if the layer is in `ALLOWED[ACTIONS[path]]`. `Gate.TAIL_ACTIONS = {("login", "promote")}` is the
one action that is a login tail and not a parser leaf. `test_api_mirror.py` checks that the
parser's leaf paths and `ACTIONS` are the same set, that `ACTIONS.values()` is exactly the set
of public `Gate` methods, and that every public `Gate` method has a docstring with a `Raises`
section.

### 8.4 I3 — the command line

`cgs [--quiet] [--version] <LAYER> <command> [<subcommand>] [<argument>...] [--option ...]`,
built with `argparse` in `cli.build_parser()`. `<LAYER>` is `OPX`, `DEV`, `USR` or `PUB`, a
command of the root parser, and each layer's parser lists only the commands it may run. The
grammar rules are those of DevSpecs *CLI Grammar* (1 to 6), checked on this parser by
`tests/unit/test_cli_grammar.py` (ported from ComplexGitSync's, with the layer commands as the
top level). `--quiet` (`-q`) and `--version` belong to the root parser; `--version` prints
`ComplexGraphSync <version>`. Exit codes stay: `0` done, `1` a `RuntimeError` or a failed
credential check, `2` a `ValueError`, `OSError`, a bad command line or a refused old spelling,
`3` a `PermissionError` (`Unauthorized`, `AccessRefused`); a delegated command exits with
cgitsync's own code.

**8.4.1 The commands**

| Path under `<LAYER>` | Layers | Arguments and options | Gate method |
|---|---|---|---|
| `transition` | OPX DEV USR | none | `transition` |
| `answer` | PUB | none | `answer` |
| `mount omniscience`, `mount cgitsync` | all | none | `mount` |
| *delegated, 8.4.2* | OPX DEV | the rest of the line goes to cgitsync unchanged | `delegate` |
| `request keys` | OPX DEV USR | `OUT REPOSITORY ROLE [REPOSITORY ROLE ...]` | `request_keys` |
| `request register` | OPX DEV USR | `OUT.toml PROJECT=ROLE [PROJECT=ROLE ...] [--name NAME]` | `request_register` |
| `user-credential` | OPX DEV USR | `[--json] [--probe] [--tree PATH]...` | `user_credential` |
| `ukey adopt` | OPX DEV USR | `PATH` | `ukey_adopt` |
| `ukey regenerate` | OPX DEV USR | `[--tree PATH]... [--out FILE] [--plan]` | `ukey_regenerate` |
| `init` | OPX | `[PROJECT] [--plan]` | `init` |
| `intake` | OPX | `[FOLDER]` | `intake` |
| `onboard` | OPX | `LIST [--plan]` | `onboard` |
| `enrol` | OPX | `REQUEST` | `enrol` |
| `admit` | OPX | `REQUEST` | `admit` |
| `revoke` | OPX | `UID [REPO]` | `revoke` |
| `publish` | OPX | none | `publish` |
| `login` | OPX DEV USR | `TWIN [op ...]`, the tail goes to cgitsync unchanged; `login TWIN promote DIR FROM TO` (OPX) | `login`, `promote` |

`--json`, `--plan`, `--probe`, `--quiet` change how an action runs, never which; `--tree` and
`--name` mean one thing everywhere (rule 6). `user-credential` and `view-tree` hyphenate words
that are not commands (rule 4). Only `user-credential` renders text (`--json` selects the JSON
report); every other command prints its dict as JSON, indent 2.

**8.4.2 Delegated operations (D3).** `DelegatedOps` (`atcgs/delegation.py`) holds
`ALLOWED = ("bootstrap", "initialise", "status", "view-tree", "env", "release")`, the
cgitsync commands atCGS has always delegated, and builds the table of paths and help texts by
walking `ComplexGitSync.cli.build_parser()` at parser-build time: `bootstrap`, `initialise`,
`status`, `view-tree` are leaves; `env` has the subcommands `show` and `check`; `release` has
`freeze`, `list` and `load`; the help text of each is ComplexGitSync's own. `DelegatedOps.paths()`
returns the leaf paths. A test checks that every name of `ALLOWED` is in
`ComplexGitSync.cli._PLANNED_COMMANDS`, so a cgitsync release that drops one fails atCGS's
build. The delegated tail (`status --json`, `release freeze --help`) never goes through
argparse: `cli.main` splits the line at the end of the matched delegated path (and, for
`login`, after `TWIN`) and hands the tail to `Gate` verbatim; tests cover `status --json` and
`login TWIN commit -m "x"`. The bare ops `--version`, `--help` and `-h` are no longer
delegated: the root parser has `--version`, and argparse gives `-h` at every level.

**8.4.3 Old spellings refused (D7).** `LegacySpelling.refusal(argv)` runs before argparse and
returns the line `cgs: "<old>" is now "<new>"`; `cli.main` logs it at `WARNING`, prints
nothing else and exits 2. Nothing is executed, no password is asked.

| Old (after `cgs`) | New |
|---|---|
| `OPX`, `DEV` or `USR` alone | `<LAYER> transition` |
| `PUB` alone | `PUB answer` |
| `<LAYER> .omniscience`, `<LAYER> .cgitsync` | `<LAYER> mount omniscience`, `<LAYER> mount cgitsync` |
| `<LAYER> request OUT REPO ROLE ...` (first word not `keys`, `register` or an option) | `<LAYER> request keys OUT REPO ROLE ...` |
| `<LAYER> request --register P=R ... [--name N] OUT.toml` | `<LAYER> request register OUT.toml P=R ... [--name N]` (OUT first, as in `request keys`) |
| `<LAYER> generate-ukey [--tree P]... [--out F] [--plan]` | `<LAYER> ukey regenerate [same options]` |
| `<LAYER> generate-ukey --from PATH` | `<LAYER> ukey adopt PATH` |
| `OPX init --from PATH` | `OPX ukey adopt PATH` |

Every other spelling of 1.14.1 (`env show|check`, `user-credential`, `intake`, `onboard LIST
--plan`, `enrol`, `admit`, `revoke`, `publish`, `login TWIN [op ...]`, `--version`, the delegated
operations) is unchanged. The CHANGELOG entry of 2.0.0 carries this table.

### 8.5 I4 — logging

- **Loggers.** Every module has `LOG = logging.getLogger(__name__)` (`atcgs.gate`,
  `atcgs.workspace`, ...). `atcgs/log.py` also holds `AUDIT = logging.getLogger("atcgs.audit")`
  for the events a quiet run must still show.
- **Handlers.** `Logs.configure(quiet: bool = False, stream: IO[str] | None = None) -> None`
  is called by `cli.main` and by tests, and by nothing else. It installs one handler on the
  `atcgs` logger, on `stderr` by default, format `%(levelname)s %(name)s: %(message)s`, and
  replaces its own handler when called again. No log file (D5).
- **Levels.** `INFO` for the start and the end of every `Gate` method (`LOG.info("start %s
  layer=%s", method, layer)`), every file loaded, and every external call (`git`, `gh`,
  `ssh-agent`, `ssh-add`, `cgitsync`: the program and its subcommand, never an environment).
  `AUDIT.info` for each OpFrontier transition emitted, each register line appended, each
  UniversalKey or pin written, each grant or revocation, each session opened or closed, each
  push, and each other file written. `WARNING` for each refusal (`Unauthorized`,
  `AccessRefused`, a plan with problems, a declined plan, an old spelling, a moved legacy
  UniversalKey). `ERROR` for a failed external tool and for the exit-1 and exit-2 reports of
  `cli.main`. `DEBUG` for detail.
- **Quiet (D5).** `--quiet` sets the `atcgs` logger to `WARNING` and leaves `atcgs.audit` at
  `INFO`: `INFO` is dropped, `WARNING`, `ERROR`, transitions and critical writes stay.
- **Never logged, at any level, in any message, argument or exception text:** a login, a
  password, an IDSEED, a private ssh key, UniversalKey bytes, its plaintext, nonce or tag, a
  signature, an environment dictionary (S1, S2). A log line may carry UIDs, public keys,
  fingerprints, paths, repository names, roles and counts. `Identity` and `SshKey` keep their
  redacted `repr`. A unit test runs the whole `Gate` with a `FakePrompter` whose login and
  password are known strings, captures every record of every level, and fails if either string,
  the IDSEED in hex or base64, or a private key's text appears in a record or in the captured
  output.
- **Output is not logging.** The JSON answer, the credential text, the plan (`Prompter.show`)
  and the delegated cgitsync output go to stdout. `print` is allowed only in `cli.py` and
  `prompter.py` (and `scripts/`); everywhere else it is an error, and a unit test greps for it.
- **No refusal is silent.** `cli.main` logs the exception it turns into an exit code, once, and
  prints nothing else: the old `@cgs: ...` line on stderr is the `WARNING` or `ERROR` record.

### 8.6 I5 — tests and tasks

- `tests/unit/` (no subprocess, no network, no `ssh-agent`, no sshd, no real `~/.cgs`) and
  `tests/integration/` (ssh-agent, sshd, git, `gh` doubles, `pixi run` tasks). Both are
  packages (`__init__.py`) so a name may exist in both. Shared files in `tests/`:
  `conftest.py` (S9: temporary `ATCGS_UKEYS`, `ATCGS_REGISTER`, `ATCGS_TREES`, KDF profile
  `test`, fixtures `prompter` and `github`; sets the marker `integration` on every test under
  `tests/integration/` and none on the others), `tests/unit/conftest.py` (an autouse fixture
  that makes `socket.connect` and `subprocess.Popen` raise), `tests/integration/conftest.py`,
  `tests/fixtures/` (unchanged, `genkey-0.4.3.ukey` included).
- Shared doubles, importable as `from fakes import ...` (`tests/` is on the path):
  `tests/fakes.py` (L1) holds `FakePrompter(login="alice", password="correct horse",
  confirms=(True,))`, a `Prompter` that derives with `Identity.derive`, answers each
  `confirm` from `confirms`, and records `shown` and `questions`; `tests/fake_github.py` (L4)
  holds `FakeGitHub`, a `GitHub` with the same methods over an in-memory dict.
- Which tests are which: `test_docs.py`, `test_version.py`, `test_build_name.py`,
  `test_layers.py`, `test_contracts.py`, `test_bump_version.py`, `test_cli_grammar.py`,
  `test_api_mirror.py` and the secret-logging test are unit tests. A test that starts a
  subprocess, ssh, sshd, git or `gh` (`test_identity_layer`, `test_ownerinit`,
  `test_project_register`, `test_scripts`, `test_atcgs` where it runs the entry point) goes to
  `tests/integration/`, or is split so that its pure part is unit.
- `pyproject.toml` `[tool.pytest.ini_options]`: `testpaths = ["tests"]`, the marker
  `integration`. Pixi tasks (none renamed): `test` runs `python -m pytest tests` (both, D6);
  new `test-unit` runs `python -m pytest tests/unit`; new `test-integration` runs
  `python -m pytest tests/integration`; new `check-oo` runs
  `python .agent/.local/.dev/scripts/check_oo_conformance.py --check` (ComplexGitSync's checker
  ported over `atcgs/`, its baseline beside it, `cli.py` exempt from lists 1 and 2); `lint` and
  the others stay. At release the five baseline lists are empty.

### 8.7 What does not move

The bytes and formats of §5, the contract of §3, the rules S1 to S9 of §4 and
`spec/contracts.toml` do not change in this ticket; a refactor that needs one to move stops and
is asked. The role vocabulary stays `OPX DEV USR PUB` (the Owner and the machine levels are
`HT-BETA_1-2_RolesClarification_DevPlanTicket.md`, which starts from `Gate` and argparse).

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

**What you will find.** §1 the package and its modules. §2 the public interface. §3 the
contract with sshKeyGen. §4 the security rules. §5 what may never change. §6 ComplexGitSync and
the environment. §7 where the planning lives.

**Who it is for.** The worker who changes `atcgs/`, `scripts/` or `tests/`, the orchestrator
who quotes the change and chooses the version level, and the owner.

**What you need to do with it.** Before a change under `atcgs/`, read §4 and §5. Before
choosing a version level, read §2 and [Versioning.md](../.dev/Versioning.md).

```mermaid
graph TD
    CLI["pixi run cgs<br/>atcgs/__init__.py: selectors, OpFrontier"] --> CMD["commands.py<br/>identity verbs, login"]
    CMD --> ID["identity.py<br/>login+password → Ed25519"]
    CMD --> J["journal.py<br/>identity + access journals"]
    CMD --> UK["ukey.py<br/>UniversalKey: sealed ssh keys"]
    CMD --> S["session.py<br/>private ssh-agent, one key per repo"]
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
| `__init__.py` | the selectors `OPX DEV USR PUB` (from ComplexGitSync's `op_levels`), `OpFrontier`, the mount policy, `USAGE`, `run`, `__version__` | The only entry point; refuses to run outside this repository's Pixi environment |
| `__main__.py` | `python -m atcgs` and the `cgs` console script | Calls `run` |
| `identity.py` | `derive(login, password)` → `Identity` (Argon2id IDSEED, Ed25519) | No other module derives a key from a password |
| `journal.py` | the identity and access journals, `Register` | Append-only, every line signed; trusted only under the pinned OPX key |
| `pin.py` | `spec/opx.toml`, the OPX public key | Append-only |
| `ukey.py` | the UniversalKey: `seal`, `open_universal`, `reseal`, levels | The only code that reads or writes its bytes |
| `session.py` | `Session`: the granted keys in a private ssh-agent, then `cgitsync` | Never `~/.ssh`; the ukey bytes are dropped once opened |
| `commands.py` | the identity verbs (`request`, `admit`, `revoke`, `publish`, `login`, …), `universal_path` | Logins and passwords are asked with `getpass`, never read from argv |
| `ownerinit.py`, `onboard.py`, `registration.py`, `credential.py`, `ukeygen.py` | `OPX init`, `OPX onboard`/`intake`, registration files, `user-credential`, `generate-ukey` | Each prints its plan and asks before it writes; a run that cannot finish does not start |

ComplexGitSync owns every tree invariant (integrity, release, memory, environment): atCGS
selects a level, resolves keys and calls `ComplexGitSync.cli.main`; it never re-implements a
`cgitsync` operation.

## 2. The public interface

SemVer is measured against the list in [Versioning.md](../.dev/Versioning.md), *The scheme*:
the command line and its JSON keys, the task names, the register's formats, the UniversalKey,
the pin, `spec/contracts.toml`, the `.cgs` files and the user's environment variables. A file
an older release wrote must still be read by a newer one, unless the change is a `MAJOR`, whose
CHANGELOG entry says what breaks and what to do.

`tests/test_docs.py` keeps the public command line and REFERENCE.md in step: a verb, a login
operation, a module, a script or a `.cgs` file the reference does not name fails the suite.

## 3. The contract with sshKeyGen

genkey (sshKeyGen ≥ 1.0.0) and atCGS share one identity and one key file (sshKeyGen's
AdditionalSpecs §3, C1–C6). A change to any of these is a `MAJOR` of both.

| # | Rule |
|---|---|
| C1 | `identity.derive` and genkey's `derive` return the same IDSEED: salt `atCGS/id/v1/<profile>/<login>`, the same Argon2id costs, NFC normalisation |
| C2 | The KDF profiles are `real` and `test`; `ATCGS_KDF_PROFILE` is honoured by both |
| C6 | The shared test vectors (login, password, profile `test` → IDSEED, UID) hold in both repositories |
| U1 | The UniversalKey is `~/.cgs/.ukey/<uid>.ukey`, or `$ATCGS_UKEYS/<uid>.ukey`, for both tools |
| U2 | Its bytes are the layout of §5; any level 0–4 opens; a file grows and never shrinks |
| U3 | `tests/fixtures/genkey-0.4.3.ukey`, sealed by genkey, opens in atCGS; sshKeyGen's fixtures written by atCGS open in genkey |

Up to 1.13.2-alpha the file was the GLYPH, at `~/.cgs/.glyph/<uid>.glyph` (`ATCGS_GLYPHS`).
`universal_path` moves such a file once to the new place, bytes unchanged, and never when
`ATCGS_UKEYS` is set without `ATCGS_GLYPHS` (so the tests never touch the real `~/.cgs`).

## 4. The security rules

| # | Rule |
|---|---|
| S1 | A login or password is asked with `getpass`: never an argument, an environment value, a log line or an exception text |
| S2 | The private ssh keys exist only inside the UniversalKey and in memory; registers and GitHub hold public halves only. A lost UniversalKey is replaced (`generate-ukey`), never recovered |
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
  lint rules (`tests/test_layers.py`).
- Linux is the platform used and tested; win-64 and osx-arm64 are declared for the
  environment, not claimed for `login` (ssh-agent, `pass_fds`).

## 7. Where the planning lives

Tickets are in `.agent/.local/.dev/DevTickets/` ([README](../.dev/DevTickets/README.md)); how a
change is finished is [atcgs-dev.md](../.dev/atcgs-dev.md).

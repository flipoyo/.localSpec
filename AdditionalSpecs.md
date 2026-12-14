# AdditionalSpecs — what is true of sshKeyGen in particular

*Created: 2026-12-01*

## Abstract — read this first

**The one-line version.** sshKeyGen is one Python package, `sshKeyGen`, built around one
class, `KeyGen`, with one command, `genkey`. This file states its architecture, its public
interface (what a version bump is measured against), its compatibility contract with
atCGS, and the security rules S1 to S10 that every change must keep.

**What this document is.** The project's own specification, on top of the shared
[DevSpecs.md](../../.distant/dev-sync/DevSpecs.md). Every rule there applies here; this
file only adds or tightens. It has no pattern above it (`standalone`).

**Why it exists.** These rules lived in the KeyGenPackage ticket, which was archived on
2026-12-01: a ticket stops being true once its work is done, a rule must stay true. They
are moved here so a reader finds them in a living document.

**What you will find.** §1 the package and its modules. §2 the public interface. §3 the
compatibility contract with atCGS. §4 the security rules. §5 what may never change. §6
platforms. §7 where the planning lives.

**Who it is for.** The worker who changes `src/sshKeyGen/` or `tests/`, the orchestrator
who quotes the change and chooses the version level, and the owner.

**What you need to do with it.** Before a change under `src/`, read §4 and §5. Before
choosing a version level, read §2.

```mermaid
graph TD
    CLI["genkey<br/>cli.py: arguments and printing"] --> KG["KeyGen<br/>keygen.py: all the logic"]
    CLI --> GC["GitCrypt<br/>gitcrypt.py"] --> KG
    CLI --> HO["read_host<br/>hosts.py"] --> KG
    API["Python caller<br/>from sshKeyGen import KeyGen"] --> KG
    KG --> SSH["~/.ssh<br/>key files, ssh config"]
    KG --> AG["ssh-agent<br/>stdin, nothing on disk"]
    KG --> GL["UniversalKey<br/>keys for every machine"]
    AT["atCGS"] -.->|"same derivation,<br/>same file layout (§3)"| KG

    classDef here fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class KG here;
```

---

## 1. The package and its modules

The project is `sshKeyGen` (repository `flipoyo/sshKeyGen`), the Python package
`sshKeyGen`, and the command `genkey`, as ComplexGitSync is the package `ComplexGitSync`
and the command `cgitsync` (owner, 2026-12-01). The name `gk`, used up to 0.4.3, is gone,
except inside the frozen derivation strings of §5.

| Module | Holds | Rule |
|---|---|---|
| `src/sshKeyGen/keygen.py` | `KeyGen`, `SshKey`, the errors (`KeyGenError`, `PolicyError`, `UniversalKeyError`), the policy checks, `derive`, `__version__`, the UniversalKey and the crypt store, the ssh config | All the key logic. It imports neither `gitcrypt` nor `hosts`, so atCGS can still vendor it whole |
| `src/sshKeyGen/gitcrypt.py` | `GitCrypt`, `GitCryptError`, `LockReport` | Runs `git-crypt`: bytes in, bytes out, knows nothing of the store. Imports `keygen`, never the reverse |
| `src/sshKeyGen/hosts.py` | `HostEntry`, `read_host` | Reads the host inventory (§1.1). Imports `keygen` and `gitcrypt`, never the reverse |
| `src/sshKeyGen/cli.py` | The `genkey` parser | Collects arguments, reads secrets, prints. No logic: every action is a `KeyGen`, `GitCrypt` or `read_host` call |
| `src/sshKeyGen/__main__.py` | `python -m sshKeyGen` | Calls `cli.main` |
| `genkey.sh` | A shim for the old Bash script | Calls `genkey`; removed when the owner says so (KeyGenPackage D6) |

`tests/test_sshkeygen.py` runs in a temporary `$HOME` and a private ssh-agent
(`tests/conftest.py`), so the suite never touches the real ones. `tests/vectors.toml` is
the shared test-vector file of §3 (C6).

### 1.1 The host inventory (frozen 2026-12-14, ticket GitCryptKeys)

adminSys's `secrets/hosts.toml`, frozen in adminSys's AdditionalSpecs §8.15.1 (read there
2026-12-14; genkey only reads it). **One table per host**, the table name upper case, written
exactly like this (documentation addresses only):

```toml
[HTB1]
address = "192.0.2.10"   # required: A-Z a-z 0-9 . : - only, at most 253 characters
port    = 22             # optional: integer 1 to 65535
login   = "admin"        # required: ^[a-z_][a-z0-9_-]{0,31}$
family  = "rhel"         # adminSys's ("rhel" or "debian"); genkey reads it and ignores it
```

`genkey --server htb1` looks up the table `HTB1`: the name is upper-cased, never folded the
other way. Any other key is ignored by genkey (adminSys refuses it). If adminSys changes §8.15.1,
`read_host` follows in the same release of both.

## 2. The public interface

SemVer is measured against these, and nothing else
([Versioning.md](../.dev/Versioning.md)):

| Surface | What is public |
|---|---|
| **The command** | `genkey` and `pixi run genkey`; its subcommands (`create`, `make-universal`, `load`, `export`, `passphrase`, `list`, `crypt-init`, `crypt-add`, `crypt-unlock`, `crypt-lock`), every documented option (among them `--name`, `--hosts-file`, `--address`, `--port`), the short form `genkey EMAIL [GIT_PROVIDER] [HOST] [PROFILE]`, and the exit status (0 or not) |
| **The Python API** | What `sshKeyGen.__all__` exports, and the public methods of `KeyGen` and `SshKey` |
| **The files written** | Key names (`id_ed25519_<provider>_<host>[_profile]`, …), the ssh config blocks, the UniversalKey file and the crypt store (§3) |

**The crypt commands** (frozen 2026-12-14). Each takes a work tree, `.` by default;
`crypt-lock` takes a folder. Each that reads or writes the store asks for the master password
(S6). `crypt-init [REPO]` runs `git-crypt init`, exports the key into memory and stores it under
the repository's name; `crypt-add [REPO]` does the same for a repository already unlocked;
`crypt-unlock [REPO]` takes the key from the store and runs `git-crypt unlock`, the key on its
stdin; `crypt-lock [DIR]` asks no password, runs `git-crypt lock` in every unlocked work tree
under `DIR`, skips and names one with uncommitted changes (never `--force`), and prints what
remains on the machine, and exits 1 when it skipped a tree (its key is still on disk; owner, 2026-12-14); `list` also prints the store's names, one per line, as
`<name>\tgit-crypt`. `--name OWNER/NAME` overrides a repository's name, which is otherwise
`OWNER/NAME` from the path of its `origin` remote, whatever the URL's form; no `origin` and no
`--name` is refused. On `create --server`, `--hosts-file PATH` takes address, port and login from
the host's entry, `--address A [--port P]` gives them without a file; `--hosts-file` with
`--address` or `--port` is refused.

**Frozen interfaces** (the Python names, signatures and texts; a change is a new ticket):

| # | Frozen |
|---|---|
| I1 | the store, in `keygen.py`: `CRYPT_INFO = b"gk/crypt/v1"`; `KeyGen.crypt_path() -> Path`; `KeyGen.crypt_names() -> list[str]`; `KeyGen.crypt_get(name: str) -> bytes` (`KeyGenError` if absent); `KeyGen.crypt_add(name: str, key: bytes) -> Path` (refuses a held name with `KeyGenError`; S5). The payload: `[{"name": "<OWNER/NAME>", "key": "<base64 of git-crypt's exported key>"}]`. `universal_seal` and `universal_open` become one helper that takes the purpose (info string); the UniversalKey's bytes do not change |
| I2 | git-crypt, in `gitcrypt.py`: `class GitCryptError(KeyGenError)`; `@dataclass(frozen=True) class LockReport` with `locked: list[Path]`, `skipped: list[tuple[Path, str]]` (path and reason) and `remaining: list[str]` (what stays on the machine, one line each: the sealed files under `~/.cgs/.ukey`, ssh keys in the agent, and every skipped tree); static methods of `GitCrypt`: `repo_name(work_tree: Path) -> str`, `is_unlocked(work_tree: Path) -> bool`, `is_encrypted(path: Path) -> bool` (first bytes `\0GITCRYPT\0`; False when absent), `init(work_tree: Path) -> bytes` (the exported key), `export(work_tree: Path) -> bytes`, `unlock(work_tree: Path, key: bytes) -> None`, `lock_all(directory: Path) -> LockReport`. The key travels on `git-crypt`'s stdin; git-crypt's stderr is passed on truncated, never the key (S6, S10) |
| I3 | the inventory, in `hosts.py`: `@dataclass(frozen=True) class HostEntry` with `name: str`, `address: str` (`repr=False`), `port: int \| None`, `login: str`; `read_host(path: Path, server: str) -> HostEntry`. It raises `KeyGenError` before anything is written, for: a missing file; a file still encrypted (message tells `genkey crypt-unlock <its repository>` first); a name the file does not hold (the message lists the names, never an address); an address with a space, a quote or a leading `-`, or outside the characters of §1.1; a port outside 1 to 65535. No message repeats an address |
| I4 | the server block, in `keygen.py`: `ssh_config(..., address: str = "", port: int \| None = None)` and `add_ssh_config(..., address: str = "", port: int \| None = None)`, keyword arguments. With an address, the block is `Host <server>`, `HostName <address>`, `Port <port>` (only when given), `User <login>` (only when given), `IdentityFile`, `IdentitiesOnly yes`. If `~/.ssh/config` sits inside a git work tree and an address is given, nothing is written, `KeyGenError` is raised, and the message prints the block to paste by hand. An existing `Host` block is never changed: genkey says so and prints the `HostName` and `Port` lines to set. Without the new arguments, every block, name and message is 1.0.0's, byte for byte |

**Added by the lanes, not frozen as public** (W1, 2026-12-14): `check_address(address) -> str` and
`check_port(port) -> int` in `keygen.py` (they raise `KeyGenError`; the address check there is the
loose one for `--address`: no space, control character or quote, no leading dash; `read_host` and
the CLI apply the inventory's stricter character set of §1.1), and `KeyGen.crypt_seal_key()`. They
are module or method helpers, not in `__all__`, so they may change without a version level.
`crypt_add` also refuses an empty name or key and a store folder inside a git work tree (S5).
`crypt-unlock` always prints the S10 warning on stderr before it runs, since genkey cannot know
whether the machine is the owner's. `hosts.py` does not need `gitcrypt.py`: it recognises an
encrypted file by its first bytes itself.

A key file, a config block or a UniversalKey written by an older release must still be read by
a newer one, unless the change is a `MAJOR`; the CHANGELOG entry says what breaks, and what
to do.

## 3. The compatibility contract with atCGS

A change to any of these is a `MAJOR` of sshKeyGen and of atCGS together.

| # | Rule |
|---|---|
| C1 | `derive(login, password, profile)` returns atCGS's IDSEED: salt `atCGS/id/v1/<profile>/<login>`, the same Argon2id costs, NFC normalisation |
| C2 | The KDF profiles are `real` and `test`, with atCGS's costs; `ATCGS_KDF_PROFILE` is honoured |
| C3 | Every other secret is `HKDF(IDSEED, info = "gk/<purpose>/v1/…")`; the purposes include `passphrase`, `ssh` and `crypt` (the crypt store's own, which atCGS never derives or opens) |
| C4 | `KeyGen` can return its keys as objects with `repo`, `role`, `private`, `public` (atCGS's `SshKey` shape) and touch no file |
| C5 | sshKeyGen imports nothing from atCGS; atCGS will import `sshKeyGen` |
| C6 | `tests/vectors.toml` (login, password, profile `test` → IDSEED, UID) is checked by both repositories |

**UniversalKey (ukey)** is the store of level 2: the keys of every machine, sealed under
the master password. The name GLYPH belongs to FLiPOYO and left sshKeyGen on 2026-12-01
(owner), and so did its place: the file is `~/.cgs/.ukey/<UID>.ukey`, or
`$ATCGS_UKEYS/<UID>.ukey`. Its bytes are atCGS's layout, unchanged: magic `CGSG`, version 1,
a 12-byte nonce, then ChaCha20-Poly1305 under `HKDF(IDSEED, "atCGS/glyph/v1")`, zero-padded to
the size of its level (8 192 bytes at level 0, four times more per level, up to level 4,
2 MiB). The length names the level; a file grows and never shrinks. `tests/fixtures/` holds
files written by atCGS (levels 0 and 1) and by genkey 0.4.3, and the tests open them.

**The crypt store** is a second file, `~/.cgs/.ukey/<UID>.crypt.ukey` (or
`$ATCGS_UKEYS/<UID>.crypt.ukey`), the git-crypt keys of the user's repositories. Its bytes
follow the UniversalKey's layout (magic `CGSG`, version 1, 12-byte nonce, ChaCha20-Poly1305,
the same five levels, grows and never shrinks) but are sealed under its own key,
`HKDF(IDSEED, "gk/crypt/v1")`, so it never opens as a UniversalKey. **atCGS never opens it**:
its `adopt` skips it, `universal_open` refuses it (tested), and its `reseal` never touches it.
So adding it is a `MINOR`, and atCGS is told by a dependency ticket, for its record only.

atCGS still reads `~/.cgs/.glyph/` until its own rename (DevTickets `dependencies/atCGS`).

## 4. The security rules

`genkey` turns a password into key material: whoever can test a guess against something
they hold can try billions of guesses offline. Every rule below is about what that
something is. Each has a test or a documented check.

| # | Rule |
|---|---|
| S1 | At level 2 (`--universal`), the universal store is the source of truth; `~/.ssh/<key>` is an export. Level 1 is ssh-keygen's result and has no store |
| S2 | No derive mode: a derived key's public half would be a public check on the password |
| S3 | The master password has at least 16 characters, is not a common one, and uses the `real` profile; `test` warns |
| S4 | On a machine you do not own, nothing is written: `load` pipes keys to the ssh-agent through stdin, with an optional lifetime |
| S5 | The store is a private file: directory 0700, file 0600, atomic write, never inside a git work tree, never in git (`*.ukey` is ignored) |
| S6 | A secret is read with `getpass` or `--password-fd` only: never an argument, an environment value, a log line or an exception text |
| S7 | A lost store is a revocation procedure: the public keys on each provider are the list |
| S8 | A flipped bit and a wrong password are refused; no private key appears in clear in the store; two stores of one user differ |
| S9 | A key-file passphrase typed by a person has at least 8 characters, is asked twice, is never empty, and never equals the master password |
| S10 | A git-crypt key leaves the crypt store only on `git-crypt`'s stdin; if git-crypt cannot read stdin, in a 0600 file in a fresh 0700 directory, removed whatever happens. It is in no argument, environment value, log line, exception text or file left behind. An unlocked repository holds the key in `.git/git-crypt/keys/default` until `genkey crypt-lock`, and a session on a host ends with it. `crypt-unlock` warns, before it runs, that the key stays there until `crypt-lock` (always: genkey cannot know whose machine it is) |

**Before merging a change under `src/`**, answer: *if my store were stolen tomorrow, would
the password hold?* The edit-time reminder (`.claude/hooks/security-reminder.py`) asks
Claude Code once per session.

**The answer, as of 1.0.0.** A stolen UniversalKey can be attacked offline. Each guess costs
one Argon2id run of 256 MiB and 3 passes, about a second on one CPU core. Memory, not
compute, limits a GPU: a 24 GB card holds about 90 runs at once, so it tests on the order of
100 guesses a second, and a thousand such cards on the order of 100 000. These are orders of
magnitude, not measurements. Against that:

| Master password | Guesses to try | Holds? |
|---|---|---|
| 4 random words from a 7 776-word list (about 52 bits) | about 4 × 10^15 | yes: centuries for a thousand GPUs |
| 16 random characters from 70 symbols (about 98 bits) | about 3 × 10^29 | yes |
| A memorable sentence, a quotation, a word with digits, 16+ characters long | what a phrase dictionary holds | **no**: length alone does not make it random |

So the password holds if, and only if, it is random. S3 can enforce its length, not its
randomness: TUTOS/02 tells the user to draw it at random, and that is the rule.

## 5. What may never change

- The UniversalKey's bytes: the HKDF info `atCGS/glyph/v1`, the magic `CGSG`, the version
  byte, the level sizes. They are inside every file; changing one makes every existing file
  unreadable, so a new value is a new version, with the old one still read. Its name and
  place (`.ukey`, `ATCGS_UKEYS`) are names, and moved on 2026-12-01 (owner).
- The HKDF info strings (`PASSPHRASE_INFO = b"gk/passphrase/v1"`, `CRYPT_INFO = b"gk/crypt/v1"`, and every `gk/…/v1`):
  they are inside every derived passphrase. Renaming them makes every exported key file
  unreadable. A new derivation gets a new string (`…/v2`), and the old one stays readable.
- C1's salt string and Argon2id costs.
- A key name a released version wrote: `genkey` must still find it.

## 6. Platforms

Linux and macOS are tested in CI (`.github/workflows/ci.yml`). Windows is not claimed: the
tests rely on POSIX file modes and `pass_fds`, and S5's modes have no meaning there. The S6
test that reads the live process's argv and environment runs on Linux only (`/proc`).

## 7. Where the planning lives

Tickets are in `.agent/.local/.dev/DevTickets/` ([README](../.dev/DevTickets/README.md));
how a change is finished is [sshKeyGen-dev.md](../.dev/sshKeyGen-dev.md).

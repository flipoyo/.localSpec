# AdditionalSpecs — what is true of sshKeyGen in particular

*Created: 2026-12-01*

## Abstract — read this first

**The one-line version.** sshKeyGen is one Python package, `sshKeyGen`, built around one
class, `KeyGen`, with one command, `genkey`. This file states its architecture, its public
interface (what a version bump is measured against), its compatibility contract with
atCGS, and the security rules S1 to S28 that every change must keep.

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
    CLI --> CU["cleanup/<br/>local-memory-clean-up"] --> KG
    CU --> GC
    CLI --> HO["read_host<br/>hosts.py"] --> KG
    CLI --> WA["bck-up, wallet push / pull<br/>wallet.py"] --> KG
    CLI --> AR["archive.py: the sealed archive"] --> KG
    CLI --> SE["secret.py: a key from the wallet"] --> KG
    SE --> GC
    CLI --> ID["identity.py: identity list"] --> KG
    WA --> BW["bw (Bitwarden CLI)<br/>its own lock"]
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
| `src/sshKeyGen/gitcrypt.py` | `GitCrypt`, `GitCryptError`, `LockReport`, `UnlockReport`, `DEFAULT_REMAIN`, `MAX_REMAIN` | Runs `git-crypt` and schedules the relock (§2.4 A5): bytes in, bytes out, knows nothing of the store. Imports `keygen`, never the reverse |
| `src/sshKeyGen/hosts.py` | `HostEntry`, `read_host` | Reads the host inventory (§1.1). Imports `keygen` and `gitcrypt`, never the reverse |
| `src/sshKeyGen/cleanup/` | The package of `genkey local-memory-clean-up` (§2.3): `report.py` (`CleanItem`, `CleanReport`, `LocalEnv`, `Seams`), `explore.py`, `clipboard.py` (places 1 and 2), `files.py` (places 3 to 5), `history.py` (place 8), `__init__.py` (`clean_up`, places 6 and 7) | Imports `keygen` and `gitcrypt`, never the reverse, so atCGS can still vendor `keygen.py` whole; asks no secret |
| `src/sshKeyGen/archive.py` | `ArchiveError`, `ArchiveInfo`, `pack_store`, `unpack_store`, `archive_info`, `archive_name`, `check_pseudo`, `default_pseudo`, `ARCHIVE_SUFFIX` (§2.4 A2) | The sealed archive of the whole store. Imports `keygen` and `cleanup.report.safe_text`, never the reverse |
| `src/sshKeyGen/secret.py` | `read_secret`, `wipe`, `is_tmpfs`, `adopt_from_wallet`, the three sources (§2.4 A4) | A git-crypt key from the wallet to the crypt store, no file. Imports `keygen`, `gitcrypt`; `wallet` only for types |
| `src/sshKeyGen/temp.py` | `TempKey`, `TempError`, `parse_lifetime`, `check_dir`, `resolve_repos`, `alias`, `create`, `list_keys`, `revoke`, `expire` (§2.7 I1) | Temporary ssh keys per name, with an injected clock and runner. Imports `keygen`, never the reverse |
| `src/sshKeyGen/tempgpg.py` | `make_temp_key`, `unlock`, `run` (§2.9 T2) | Temporary GPG keys in a throwaway home on a tmpfs. Imports `keygen`, `gitcrypt`, `gpg`, `temp` |
| `src/sshKeyGen/tempagent.py` | `socket_path`, `pid_path`, `probe`, `held`, `serve`, `take_out`, `stop_if_empty`, `config_lines` (§2.7 I1b) | The ssh-agent of a name. Imports `keygen`, `temp` |
| `src/sshKeyGen/gpg.py` | `GpgError`, `throwaway_home`, `make_key`, `add_user`, `remove_user`, `migrate`, `users`, `unlock`, `RotationReport` (§2.6 I2) | Runs `gpg` and git-crypt's GPG mode in a throwaway home on a tmpfs. Imports `keygen`, `gitcrypt`, never the reverse |
| `src/sshKeyGen/index.py` | `UkeyIndex`, `HostRecord` (§2.5 H1) | The sealed index of Host records. Imports `keygen`, never the reverse |
| `src/sshKeyGen/sshconfig.py` | `read_part`, `write_part`, `outside_part`, the marks (§2.5 H2) | genkey's marked part of `~/.ssh/config`. Imports `keygen`, never the reverse |
| `src/sshKeyGen/deploy.py` | `deploy`, `adopt`, `record`, `block_text`, `short_host`, `DeployLine` (§2.5 H3) | Imports `keygen`, `index`, `sshconfig` |
| `src/sshKeyGen/identity.py` | `list_identities`, `IdentityList`, `IdentityView`, `KeyView` (§2.4 A6) | Read-only. Imports `keygen`, `gitcrypt` |
| `src/sshKeyGen/wallet.py` | `WalletAdapter`, `BitwardenAdapter`, `WalletError`, `get_adapter` (§2.4 A3) | Runs the wallet's own command-line tool: bytes in, bytes out, no wallet secret. Imports `keygen`, never the reverse, so atCGS can still vendor `keygen.py` whole |
| `src/sshKeyGen/cli.py` | The `genkey` parser | Collects arguments, reads secrets, prints. No logic: every action is a `KeyGen`, `GitCrypt` or `read_host` call |
| `src/sshKeyGen/__main__.py` | `python -m sshKeyGen` | Calls `cli.main` |
| `genkey.sh` | A shim for the old Bash script | Calls `genkey`; removed when the owner says so (KeyGenPackage D6) |

**The documents a user reads** (frozen 2026-12-15, ticket UkeyErgonomics, U1): `TUTOS/README.md` (the map), `TUTOS/01_first_key.md`, `02_universal_key.md`, `03_wallet.md`, `04_servers.md`, `05_git_crypt.md`, and `docs/concepts.md`, whose `##` headings are exactly: `The two secrets`, `Why it is safe`, `Its limits`, `The levels of a UniversalKey`, `Scripts with --password-fd`. Where each old tutorial went: `01_key_for_this_machine.md` to card 01; `02_key_for_every_machine.md` and `03_make_a_key_universal.md` to card 02 (the wallet is new, card 03); `04_deploy_key_on_a_server.md` to card 04; `05_unlock_a_git_crypt_repository.md` parts 1 to 3 to card 05 and part 4 to card 04; their explanations to `docs/concepts.md`. The old files are deleted and no link points to them.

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
| **The command** | `genkey` and `pixi run genkey`; its subcommands (`create`, `make-universal`, `load`, `export`, `passphrase`, `list`, `where`, `use`, `crypt-init`, `crypt-add`, `crypt-unlock`, `crypt-lock`, `local-memory-clean-up`, `wallet push`, `wallet pull`, `bck-up create`, `bck-up load`, `crypt-run`, `identity list`, `deploy`, `adopt`, `gpg-create`, `gpg-list`, `crypt-add-user`, `crypt-remove-user`, `crypt-migrate`, `crypt-users`, `temp create`, `temp list`, `temp revoke`, `temp expire`, `temp agent`, `temp unlock`, `temp run`), every documented option (among them `--name`, `--kind`, `--dir`, `--repo`, `--owner`, `--lifetime`, `--json`, `--ssh-config`, `--hosts-file`, `--address`, `--port`, `--gpg`, `--public-key`, `--no-rotate`, `--level`, `--host`, `--deploy`, `--dry-run`, `--pseudo`, `--out`, `--to-wallet`, `--from-wallet`, `--attachment`, `--remain`, `--force`), the short form `genkey EMAIL [GIT_PROVIDER] [HOST] [PROFILE]`, and the exit status (0 or not) |
| **The Python API** | What `sshKeyGen.__all__` exports, and the public methods of `KeyGen` and `SshKey` |
| **The files written** (and, for `local-memory-clean-up`, the two last lines of its output, which a script may read) | Key names (`id_ed25519_<provider>_<host>[_profile]`, …), the ssh config blocks, the UniversalKey file and the crypt store (§3) |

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
| I4 | the server block, in `keygen.py`: `ssh_config(..., address: str = "", port: int \| None = None)` and `add_ssh_config(..., address: str = "", port: int \| None = None)`, keyword arguments. With an address, the block is `Host <server>`, `HostName <address>`, `Port <port>` (only when given), `User <login>` (only when given), `IdentityFile`, `IdentitiesOnly yes`. If `~/.ssh/config` sits inside a git work tree and an address is given, nothing is written, `KeyGenError` is raised, and the message prints the block to paste by hand. An existing `Host` block is never changed silently (§2.1: only `genkey use`, or a yes to the switch offer, changes its `IdentityFile` line); otherwise genkey says so and prints the `HostName` and `Port` lines to set. Without the new arguments, every block, name and message is 1.0.0's, byte for byte |

**Added by the lanes, not frozen as public** (W1, 2026-12-14): `check_address(address) -> str` and
`check_port(port) -> int` in `keygen.py` (they raise `KeyGenError`; the address check there is the
loose one for `--address`: no space, control character or quote, no leading dash; `read_host` and
the CLI apply the inventory's stricter character set of §1.1), and `KeyGen.crypt_seal_key()`. They
are module or method helpers, not in `__all__`, so they may change without a version level.
`crypt_add` also refuses an empty name or key and a store folder inside a git work tree (S5).
`crypt-unlock` always prints the S10 warning on stderr before it runs, since genkey cannot know
whether the machine is the owner's. `hosts.py` does not need `gitcrypt.py`: it recognises an
encrypted file by its first bytes itself.

### 2.1 Where, list, use (frozen 2026-12-15, ticket UkeyErgonomics, U2)

Exit status everywhere: 0 done, 1 a `KeyGenError` (message on stderr, no stack trace, nothing
written), 2 a usage error (argparse). Every command below prints no secret (S6); `where` and
`list --file` print no address.

**The ssh config rule.** An existing `Host` block is never changed silently: only `genkey use`,
or a yes to the switch offer, changes its `IdentityFile` line (and adds `IdentitiesOnly yes`),
after a backup `config.bak`. `HostName`, `Port` and `User` are never changed by genkey in an
existing block. The sealed files' bytes, the `gk/…/v1` strings and C1 do not change (§5).

**`genkey where [--since YYYY-MM-DD]`** (no e-mail, no secret, read-only). Output, in this
order, to stdout:

```
store: <directory>
UniversalKeys: <n>
KIND<TAB>FILE<TAB>SIZE<TAB>MODE<TAB>CHANGED
ukey<TAB><uid>.ukey<TAB>8192<TAB>0600<TAB>2026-12-15 10:32
crypt<TAB><uid>.crypt.ukey<TAB>8192<TAB>0600<TAB>2026-12-15 10:32
bak<TAB><name>.bak<TAB>8192<TAB>0600<TAB>2026-12-14 09:00
warning: <FILE> has mode 0644, expected 0600
warning: <directory> has mode 0755, expected 0700
warning: the store is inside a git work tree (S5)
note: <n> UniversalKeys: one e-mail and master password per person; several mean a second store was started
copy to your wallet: <the files changed since DATE, or "all">
  <uid>.ukey
  <uid>.crypt.ukey
```

`<directory>` is `~/.cgs/.ukey` or `$ATCGS_UKEYS`, printed with `~`. KIND is `ukey` (`*.ukey`
that is not `*.crypt.ukey`, `*.id.ukey` or `*.gpg.ukey`), `crypt` (`*.crypt.ukey`), `id` (`*.id.ukey`, the index of §2.5), `gpg` (`*.gpg.ukey`, §2.6) or `bak` (`*.bak`); other files are not
listed. SIZE is bytes, MODE four octal digits, CHANGED local time `YYYY-MM-DD HH:MM`. The
`warning:` lines come only when the condition holds (each file with a wrong mode: 0600 expected
for a file, 0700 for the directory), the `note:` line only when `n` is 2 or more. The wallet list
holds the `ukey`, `crypt`, `id` and `gpg` files only, never a `bak` (D2); with `--since`, only those whose
CHANGED is on or after that date, and its header reads `copy to your wallet: changed since DATE`;
nothing to copy prints `  none`. No sealed file in the folder, or no folder: print
`store: <directory>`, then `none yet: no sealed file here. Make the first with: genkey create --email EMAIL --universal`,
exit 0. A bad date is a usage error (2).

**`genkey list [--public] [--file [PATH]]`** (master password, as today). The three new columns
follow the two existing ones, tab-separated, no header line:
`NAME<TAB>FINGERPRINT<TAB>SSH<TAB>ALIAS<TAB>AGENT`, where SSH is `ssh` when `~/.ssh/NAME`
exists and `-` if not; ALIAS is the `Host` alias in `~/.ssh/config` whose `IdentityFile` is this
key, `-` if none, and `!<alias>` when the key's provider block (`github.com`, …) exists and names
another key; AGENT is `loaded` when the agent holds the key, `-` if not. The crypt names stay
`<name><TAB>git-crypt`.

- `--public`: instead of the table, one line per key on stdout, exactly the line `export` would
  write in `~/.ssh/NAME.pub` (`ssh-ed25519 AAAA… comment`), nothing else (no crypt names). With
  `--file`, the `file:` and `opens:` lines go to **stderr**, so stdout stays only public lines
  (built and accepted 2026-12-15).
- `--file [PATH]`: **PATH is optional.** With no PATH, `--file` opens the user's own UniversalKey,
  `~/.cgs/.ukey/<uid>.ukey` (or `$ATCGS_UKEYS/<uid>.ukey`), for the e-mail given. With a PATH, it
  opens that copy (a restored one) with the same e-mail and master password. It reads that one
  file only (not the crypt store), writes nothing, and prints first
  `file: <path>` and `opens: level <n>, <k> key(s)`, then the key lines as above. If the file does
  not open: `KeyGenError` `<path> does not open with this e-mail and master password`, exit 1. With no
  PATH and a master password or e-mail that derive another UID, there is no such file: the error is
  `no UniversalKey file: <path>`, exit 1 (built and accepted 2026-12-15). The
  default must be said in `--help` (`--file [PATH]  open this UniversalKey file; with no PATH,
  your own ~/.cgs/.ukey/<uid>.ukey`) and in every card that shows the option. `--file` takes an
  optional argument: give the e-mail before it, or write `--file=PATH`.

**New-store guard**, on `create --universal` and `make-universal`, option `--new-store`. When
the e-mail and master password open no UniversalKey but the folder holds `n` >= 1 others,
before anything is written, it asks (text exact, one line, then `input()`):

```
No UniversalKey opens with this e-mail and master password; <n> other(s) exist in <directory>. A different e-mail or master password starts a new one. Start a new UniversalKey? [y/N] 
```

Only `y` or `yes` goes on; anything else, or no terminal, exits 1 with `nothing written`. With
`--password-fd` and no `--new-store`: refused, exit 1, `no UniversalKey opens with this e-mail and
master password; <n> other(s) exist. Nothing written. To start a new one on purpose, add --new-store`.
`--new-store` skips the question. With no other file, nothing is asked.

**`genkey use NAME [--host ALIAS] [--no-test]`**. Points one `Host` block to the key `NAME`.
The alias comes from the key name (`KeyGen.platform_of`, the provider's host, the server or deploy
alias that `create` wrote); `--host ALIAS` overrides; when it cannot be told: `cannot tell which
Host NAME belongs to: give --host ALIAS`. **What is told without `--host`** (built and accepted
2026-12-15): a block that already names the key; a provider key's deploy alias (`github-<repo>`) only
when that block exists, else the provider's host; a server key's server only when its block exists. A
deploy key whose block is gone, or a server key with no block, needs `--host` (the server case
says so; a deploy key falls to the provider's host, so give `--host` there). `use` also takes
`--email`, `--password-fd`, `--ssh-dir` and the passphrase options, only for the export it does first. If `~/.ssh/NAME` does not exist, the CLI first exports it
from the UniversalKey (master password and a key passphrase, as `export`); otherwise it asks no
secret. Then `KeyGen.use_key` runs: no block for the alias: genkey's block is appended
(`add_ssh_config`); a block that already names this key: `Host ALIAS already uses NAME: nothing
to change`, exit 0; otherwise it prints, then writes:

```
Host <alias>: IdentityFile changed
  before: <the old IdentityFile line, as written>
  after : <the new IdentityFile line>
backup: <config path>.bak
```

and copies the config to `config.bak` (0600, overwritten) before an atomic write (0600), with
every other byte, and every other block, unchanged. It refuses, writing nothing, a config that is
a symbolic link or sits in a git work tree, and prints the block or the line to set by hand.
Then the test (skipped by `--no-test`): for a forge, `ssh -T -o BatchMode=yes -o ConnectTimeout=10 <alias>`;
`authenticated as <ACCOUNT>` (the account read from the forge's reply) exit 0;
`the forge does not know this key: paste this line at <URL>` followed by the public line (the
`registration_message` text), exit 1; unreachable: `could not reach <host>: the config change
stands; test later with: ssh -T <alias>`, exit 0. For a server: `try: ssh <alias>`, exit 0. `use`
is itself the consent: under `--password-fd` or with no terminal it asks nothing more. **The test's
outcome is `use`'s exit status** (1 for an unknown key). In the switch offer below, the `use` that a
yes runs prints its result and its test outcome, but does not change the exit status of `create`,
`export` or `make-universal` (an unknown key is told, the command's own work is done; accepted
2026-12-15).

**The switch offer**, on `create`, `export` and `make-universal`, after the key is in
`~/.ssh` (or the store): when the provider's `Host` block exists and names another key, ask (text
exact):

```
Host <alias> uses <OTHER>. Switch it to this key? [y/N] 
```

`y` runs `use` (its output as above). Under `--password-fd` or with no terminal: no question; the
block is left and genkey prints `Host <alias> uses <OTHER>; to switch it: genkey use <NAME>`.
No block, or a block that already names this key: no offer.

**`export`'s early check.** `export` (and `create`) check `~/.ssh/NAME` before any secret is
asked. A key already there: `KeyGenError`, exit 1, nothing written, no secret asked:
`<NAME> is already in ~/.ssh: nothing to export.` and, when an alias can be told and its block does
not name this key, the second sentence ` To make <alias> use it: genkey use <NAME>`. The old
message `an ssh key already exists` stays in `write_key`, unchanged, as the last line of defence,
and **`create` keeps it as its message too** (its check already ran before any secret, and an
existing test pins the text; accepted 2026-12-15): only `export` has the new message.

**Python names (frozen):**

| Name | Frozen |
|---|---|
| `StoreFile` | `@dataclass(frozen=True)` in `keygen.py`, fields `path: Path`, `kind: str` (`"ukey"`, `"crypt"` or `"bak"`), `size: int`, `mode: int` (the permission bits, e.g. `0o600`), `mtime: float` (seconds since the epoch) |
| `KeyGen.store_files(directory: Path \| None = None) -> list[StoreFile]` | a staticmethod, no secret: the sealed files of `~/.cgs/.ukey` (or `$ATCGS_UKEYS`, or `directory`), sorted by name; `[]` when the folder does not exist |
| `KeyGen.set_identity_file(config_path: str \| Path, host: str, key_path: str \| Path) -> tuple[str, str]` | a staticmethod: in the first `Host` block that names `host` (case-insensitive), replaces every `IdentityFile` line by one `    IdentityFile "<key_path>"` (the first one's place; its indentation kept), adds `    IdentitiesOnly yes` after it when the block has no `IdentitiesOnly` line, writes atomically (0600), keeps line endings and every other byte. Returns `(before, after)`: the replaced lines and the new lines, joined by `\n`, `before` empty when the block had no `IdentityFile`. `KeyGenError`, nothing written: no such block, the config a symbolic link or in a git work tree, a `"` in `key_path`. It writes no backup (that is `use_key`'s) |
| `KeyGen.use_key(name: str, *, host: str = "", ssh_dir: str \| Path \| None = None, config_path: str \| Path \| None = None, test: bool = True) -> UseReport` | a classmethod: the logic of `use` after the export: finds the alias, appends or edits the block, backs up, runs the test; `ssh_dir` and `config_path` default to `~/.ssh` and `~/.ssh/config`; `UseReport` is a frozen dataclass: `host: str`, `config_path: Path`, `before: str`, `after: str`, `changed: bool`, `backup: Path \| None`, `test: str` (`"authenticated"`, `"unknown-key"`, `"offline"`, `"server"` or `"skipped"`), `account: str` |

`StoreFile`, `UseReport`, `store_files`, `set_identity_file` and `use_key` are exported in
`__all__` (`StoreFile` and `UseReport`) and documented. The cli only collects, asks and prints.

### 2.2 The tutorial contract (frozen 2026-12-15, ticket UkeyErgonomics, U3)

A card (`TUTOS/01_…` to `05_…`) has these parts, in this order, and nothing else: (1) a title of
five words or fewer, what you get; (2) the compact abstract, five answers one line each, with
*You need* and *Time*; (3) the mermaid for dummies, `YOU ARE HERE` on the starting stage, no arrow
label over three words; (4) the steps, one heading in the imperative per lifecycle stage, one
`bash` block, then *You should see:* and the line that proves it; (5) *If it fails*, a table of
three rows at most, message then what to do; (6) *Next*, one link to the next card and one to
`docs/concepts.md`. **Budgets:** a card 100 lines at most, the map (`TUTOS/README.md`) 80, a
paragraph 3 lines, a `bash` block 5 lines, a card diagram 8 nodes. `tests/test_tutorials.py`
enforces them, checks that every `pixi run genkey …` line parses with `_parser()` and that every
relative link in `TUTOS/`, `docs/` and `README.md` resolves. A card never asks the reader to edit
`~/.ssh/config`: it shows `genkey use`.

A key file, a config block or a UniversalKey written by an older release must still be read by
a newer one, unless the change is a `MAJOR`; the CHANGELOG entry says what breaks, and what
to do.

### 2.3 Local memory clean-up (frozen 2026-12-16, ticket LocalMemoryCleanUp, LC1 to LC3)

The ticket calls these C1 to C3; here they are **LC1 to LC3**, since §3 already holds atCGS's C1 to C6.
`genkey local-memory-clean-up` cleans what handling secrets leaves on **the machine it runs on**, for
the user running it: no fan-out over ssh, nothing installed. A real clean asks the **master password** of the
UniversalKey on this machine (S11, owner 2026-12-16); `--explore` and `--dry-run` ask nothing. It imports `keygen` (`KeyGen.store_files`) and `gitcrypt` (`GitCrypt.lock_all`) and nothing is
added to them.

**The command (LC3).**

```
genkey local-memory-clean-up [--explore | --dry-run] [--full] [--file PATH]... [--repo DIR]...
                             [--os {debian,rhel}] [--yes] [--email E] [--password-fd N]
```

| Option | Does |
|---|---|
| `--explore` | prints what the machine has (below), changes nothing; with `--dry-run`: usage error (2) |
| `--dry-run` | prints the plan, key files **with their path**, changes nothing |
| `--full` | the whole clipboard history of every manager, the whole trash, and every shell history file emptied (bash, zsh, fish, python), instead of the secret-like entries, the key files in the trash and the secret lines; never a trash entry holding another private key (with its `.trashinfo`) nor a manager history whose real path is outside the real home (1.3.1, owner D1 and D3 of LocalMemoryCleanUpCheck) |
| `--file PATH` (repeatable) | a regular file to clean even if not recognised as key material, or another private key the walk keeps; counts as a hidden key |
| `--archive-in-wallet FILE` (repeatable) | a leftover backup archive `<TS>-<uid>.bck.ukey` that you say is in your wallet: a real clean opens it with the master password and, if it opens, erases it; `--dry-run` plans it; **with `--explore` a usage error (2)**; see §2.8 |
| `--repo DIR` (repeatable) | `GitCrypt.lock_all(DIR)`, as `genkey crypt-lock DIR`; DIR must exist (`no such folder`), be a folder, not a symbolic link, and its `realpath` under the real home, else `could-not`, detail `not a folder under your home`; nothing is walked or locked outside home |
| `--os debian\|rhel` | the system family, `debian` by default, never guessed; it words the install hints only |
| `--yes` | no confirmation question; ignored with `--explore` and `--dry-run`. It never skips the master password |
| `--email E` | the e-mail of the UniversalKey on this machine; **required for a real clean**, unused by `--explore` and `--dry-run` |
| `--password-fd N` | the master password read from file descriptor N, for scripts (S6); a real clean only |

Exit status: 0 when no item of the report is `could-not`; 1 when one is, or when the user does not
answer `y`; 2 a usage error. `--explore` exits 0 unless it cannot read the environment.
`--dry-run` follows the same rule as a clean-up (a missing tool is `could-not`).

**The master password (a real clean only).** Before the plan is printed, the command asks
`Master password (16+ characters): ` with `getpass`, or reads it from `--password-fd` (S6), and opens **this
machine's UniversalKey** with `--email` and that password (`KeyGen(email, master)`, then `universal_open` of
`universal_path()`): the requester is the owner when it opens. The password is never in an argument, an
environment value, a log line, an exception text or a file. It is refused, **nothing cleaned**, exit 1, with:
`--email is required for a real clean (the e-mail of your UniversalKey): nothing cleaned`; `no terminal: nothing
cleaned. Give the master password with --password-fd N, or run in a terminal` (no terminal and no fd); the rule S3
sentence when the password is too short or too common; or `no UniversalKey on this machine opens with this e-mail
and master password: nothing cleaned` (a wrong e-mail or password names another file, so it is not found; it does
not say which). **A machine with no UniversalKey for that e-mail cannot run a real clean**, since there is nothing
to check against: clean it *before* deleting the sealed file there. `--explore` and `--dry-run` still work. The seam
is `cli._check_requester(args) -> str | None` (`None` when accepted).

**Order of a run.** The master password, then plan (the same functions with `dry_run=True`), print it, **one** confirmation, then
the places in this order (the lines of every output follow it): 1 clipboard selections; 2 clipboard
manager histories; 3 trash; 4 key files out of place; 5 the store's `.bak`; 6 `--repo` folders;
7 the agent; 8 shell history. The confirmation (text exact, one line, `input()`, only `y` or `yes`
goes on):

```
<K> key file(s) out of place (<T> of them in the trash)
<A> backup archive(s) you say are in your wallet
--full: <F> shell history file(s), the whole clipboard history and the whole trash will be emptied
Clean these <N> items? [y/N] 
```

printed after the plan lines (no key-file path in them). `<K>` counts items with `key` true, `<T>` those
in the trash, `<F>` the history files; the second line only with `--full`; `<N>` is the number of plan
items whose status is `would-clean`. Anything else than `y` or `yes`, or no terminal (`stdin` not a
tty) without `--yes`: nothing is changed, exit 1, stderr `nothing cleaned` (with no terminal:
`no terminal: nothing cleaned. Run in a terminal, or give --yes, --email and --password-fd N`).

**The report (LC1)**, in `sshKeyGen/cleanup/report.py`:

```python
@dataclass(frozen=True)
class CleanItem:
    place: str       # "clipboard-selection" | "clipboard-history" | "trash" | "key-file"
                     # | "store-backup" | "repo" | "agent" | "history" | "wallet"
    target: str      # selection "CLIPBOARD"|"PRIMARY"|"SECONDARY"; manager name; "~/.local/share/Trash";
                     # a key file's absolute path; "~/.bash_history:<line_no>"; "~/.ssh"
    status: str      # "cleaned" | "not-found" | "could-not" | "kept" | "would-clean"
    detail: str = "" # the reason, a hint, a count; never a path of a key file, a key, a clipboard text
    key: bool = False   # a hidden key: counted by "hidden keys found"
    kind: str = ""      # for key items: "ssh private key" | "git-crypt key" | "sealed file"
                        # | "store-named file" | "named file" | "backup archive" | "other private key" (named with --file);
                        # a kept other private key has this kind and key=False (1.3.1)

@dataclass
class CleanReport:
    items: list[CleanItem]
    never_promised: list[str]      # NEVER_PROMISED, below
    hidden_keys: int               # items with key=True whose status is not "kept"/"not-found", one per file
    clipboard_entries: int         # entries removed from managers' histories + selections emptied
    dry_run: bool = False
    @property
    def exit_code(self) -> int: ...                       # 1 if any status == "could-not", else 0
    def lines(self, show_paths: bool = False) -> list[str]: ...   # items, then the not-promised block
    def summary(self) -> list[str]: ...                   # the two last lines, below
```

Line of an item, `lines()`: `<label>: <target>: <status text>` plus `: <detail>` when `detail` is not
empty. Labels: `clipboard selection`, `clipboard history`, `trash`, `key file`, `store backup`,
`unlocked repository`, `ssh-agent`, `shell history`, `wallet`. Status texts: `cleaned`, `not found`,
`could not clean`, `kept`, `would clean`. **A `key` item shows its `kind` instead of its `target`,
unless `show_paths`** (only `--dry-run` passes it): `key file: ssh private key: cleaned`, and with
paths `key file: /home/u/safe/x.key: would clean (ssh private key, 411 bytes)`. An item with a `kind`
and `key` false (a kept other private key) shows neither: `key file: kept: other private key: not
touched (name it with --file to remove it)`; with paths `key file: ~/srv/server.key: kept: <detail>`. A `history` item
carries its masked line in `detail` in the plan only; the run's items carry `1 line` or `emptied`. The
block after the items is always:

```
not promised:
  - the swap and hibernation files
  - the memory of other running processes
  - the blocks of a file already deleted (SSD, copy-on-write, journal): old data may survive
  - a clipboard manager genkey does not know
  - the shells still open: type history -c in each open terminal
  - the wallet: never touched
```

and the run **always ends with exactly these two lines** (counts only, no name, no text, no password):

```
hidden keys found: <N>
clipboard history cleaned: <M> entries
```

`--dry-run` ends with `hidden keys found: <N>` and `clipboard history would be cleaned: <M> entries`;
`--explore` prints the same two lines, then `nothing changed` as its last line.

```python
NEVER_PROMISED: tuple[str, ...]   # the six texts above, without "  - "

@dataclass(frozen=True)
class LocalEnv:
    os_family: str                       # "debian" | "rhel", from --os
    session: str                         # "x11" | "wayland" | "tty" | "ssh"
    desktop: str                         # XDG_CURRENT_DESKTOP, else DESKTOP_SESSION, else ""
    clipboard_tools: list[str]           # names found on PATH
    managers_running: list[str]          # manager names, below
    managers_on_disk: dict[str, Path]    # manager name -> its history file or folder
    trashes: list[Path]
    histories: list[Path]                # existing, regular, not a symbolic link
    agent: bool                          # SSH_AUTH_SOCK set and ssh-add -l answers 0 or 1
    agent_keys: int = 0                  # count only
    hints: list[str] = field(default_factory=list)             # what is missing, one line each, e.g.
                                         # "clipboard: X11, no manager running, no xsel or xclip: could not clean (apt install xsel)"
    def lines(self) -> list[str]: ...    # the --explore lines
```

Session: `wayland` when `WAYLAND_DISPLAY` is set or `XDG_SESSION_TYPE` is `wayland`; else `x11` when
`DISPLAY` is set or `XDG_SESSION_TYPE` is `x11`; else `ssh` when `SSH_CONNECTION` is set; else `tty`.
Managers (lower-case names, the keys of `managers_running` and `managers_on_disk`): `gpaste`, `copyq`,
`clipit`, `parcellite`, `diodon`, `klipper`, `xfce4-clipman`, `cliphist`, `greenclip`; running means
a process of the user (`proc_root/<pid>/comm`, owner = uid) of that program. Hints: install `xsel`
(X11) or `wl-clipboard` (Wayland), `apt install <pkg>` for `debian`, `dnf install <pkg>` for `rhel`;
printed, never run. The trashes: `<XDG_DATA_HOME or ~/.local/share>/Trash`, and `.Trash-<uid>` and
`.Trash/<uid>` at each mount point of `proc_root/self/mounts` that exists, is a directory and is not a
symbolic link.

**`--explore` output**, in this order, stdout:

```
os family: <debian|rhel>
session: <x11|wayland|tty|ssh> (desktop: <name or none>)
clipboard tools: <names, comma separated, or none>
clipboard managers running: <names or none>
clipboard managers on disk: <names or none>
trashes: <n>
shell histories: <n> file(s)
agent: <n> key(s) | none
key files out of place: <n>
kept in their proper place: ~/.ssh, <store directory>, .git/git-crypt/ of unlocked repositories, wallet data
missing: <one hint line each, none if nothing is missing>
hidden keys found: <N>
clipboard history would be cleaned: <M> entries
nothing changed
```

(`key files out of place` is a count, never a path.) `--explore` also prints `unreadable folders skipped: <N>` (a count of folders the walk could not read) just before `hidden keys found`.

**The seams (LC2).** Every function takes a keyword-only `seams: Seams | None = None` (`None` is the
real machine), so a test needs no real clipboard, trash, home, history or agent:

```python
Runner = Callable[..., subprocess.CompletedProcess[bytes]]   # run(argv: list[str], input: bytes | None = None)

@dataclass(frozen=True)
class Seams:
    run: Runner               # real: subprocess.run, no shell, bytes, 10 s timeout; a missing program
                              # answers returncode 127, a timeout 124, never an exception
    home: Path                # real: Path.home()
    proc_root: Path           # real: Path("/proc")
    environ: Mapping[str, str]  # real: os.environ
    tmp: Path                 # real: Path("/tmp")
    uid: int                  # real: os.getuid()
    @staticmethod
    def real() -> "Seams": ...
```

The place functions, all returning items in plan order and changing nothing when `dry_run`:

| Function | Returns |
|---|---|
| `explore(os_family: str = "debian", *, seams=None) -> LocalEnv` | read-only; reads `environ`, the PATH, `proc_root`, `home`; runs only `ssh-add -l` |
| `clipboard.clean(env, dry_run: bool, full: bool, *, seams=None) -> tuple[list[CleanItem], int]` | places 1 and 2; the int is the entries counted (histories' entries removed or that would be, plus each selection emptied, 1 each) |
| `files.trash(env, dry_run: bool, full: bool, *, seams=None) -> list[CleanItem]` | place 3: one `key` item per key file in a trash (and its `.trashinfo`), one `kept` item per other private key; with `full`, one item per trash (`detail` "<n> entries", "1 entry" for one), the entries holding another private key left out |
| `files.out_of_place(env, extra: list[Path], dry_run: bool, *, seams=None) -> list[CleanItem]` | place 4, with `kept` items (other private keys among them); `extra` are the `--file` paths; one item per file, twice-found files once (a `--file` path replaces the kept line of the same other key) |
| `files.store_backups(dry_run: bool, *, seams=None) -> list[CleanItem]` | place 5; `key` false |
| `history.find(env, *, seams=None) -> list[HistoryHit]` | the secret lines, read-only |
| `history.remove(hits: list[HistoryHit], *, seams=None) -> list[CleanItem]` | removes those entries, atomic, mode kept; a hit whose line changed since `find` is `could-not` |
| `history.empty_all(env, dry_run: bool, *, seams=None) -> list[CleanItem]` | `--full`: every file of `env.histories` emptied (size 0, mode kept), one item per file |
| `clean_up(env, options, *, seams=None, confirm=None) -> CleanReport` | the whole run (below) |

```python
@dataclass(frozen=True)
class HistoryHit:
    path: Path
    line_no: int          # first physical line of the entry, from 1
    masked: str           # the line with the secret replaced by ****, 80 characters at most
    text: str = field(repr=False, compare=False)    # the raw entry; never printed

@dataclass(frozen=True)
class CleanOptions:
    dry_run: bool = False
    full: bool = False
    files: tuple[Path, ...] = ()
    repos: tuple[Path, ...] = ()
    history: bool = True      # False for callers such as crypt-run, which skip place 8
```

`clean_up` plans, calls `confirm(plan: CleanReport) -> bool` when it is not `None` (the CLI passes
the printing and the question; `None` means yes), raises `CleanCancelled(KeyGenError)` (message
`nothing cleaned`) on a no, then cleans and returns the report. `plan(env, options, *, seams=None) ->
CleanReport` is the dry run. Places 6 and 7: `--repo` runs `GitCrypt.lock_all(DIR)`, one `repo`
item per folder with the counts in `detail` (no path); the agent is emptied with
`run(["ssh-add", "-D"])`; no key, `not-found`. A history entry is one entry of its file (a zsh
extended entry, a fish `- cmd:` entry with its `when:` and `paths:` lines, a line continued by `\`).
`sshKeyGen.cleanup.__all__` and `sshKeyGen.__all__` export `CleanItem`, `CleanReport`, `CleanOptions`,
`CleanCancelled`, `LocalEnv`, `explore`, `clean_up`; `Seams`, `HistoryHit` and the place modules stay
in the subpackage.

**The proper places** (never cleaned, listed `kept`): `~/.ssh/` whole; the store directory
(`~/.cgs/.ukey`, or `$ATCGS_UKEYS`) whole, except its `*.bak` files (place 5); `.git/git-crypt/` of any
work tree (until `crypt-lock`, S10). A copy of any of them elsewhere is cleaned, whatever its twin.
**The wallet** (never touched, never entered, listed `kept`): any `*.kdbx` file; a directory named
`.password-store` or `keyrings`, or, case-insensitively, `Bitwarden`, `1Password`, `Proton Pass` or
`ProtonPass`, wherever the walk meets it.

**The walk (place 4).** From `home`, plus the files of `tmp` and `environ["XDG_RUNTIME_DIR"]` owned by
`uid`. It never follows or reports a symbolic link; skips `~/.cache`, `node_modules`, `.pixi`,
`.git/objects`, the trashes (place 3), the proper places and the wallet; reads only the first 256
bytes of a regular file of 1 MiB or less (the size limit does not apply to a *name* match: a level 3 or
4 sealed file named `*.ukey` is found). **Recognisers**, a file is key material when:

- its first bytes are `-----BEGIN OPENSSH PRIVATE KEY-----`: kind `ssh private key`;
- its first bytes are `-----BEGIN RSA PRIVATE KEY-----`, `-----BEGIN EC PRIVATE KEY-----` or `-----BEGIN DSA PRIVATE KEY-----`, and its name starts with `id_` or a `<its name>.pub` sits beside it: kind `ssh private key`;
- it starts with the 12 bytes `\x00GITCRYPTKEY`: `git-crypt key` (**not** `\x00GITCRYPT\x00`, which is an encrypted repository file and is never matched);
- it starts with `CGSG`: `sealed file`;
- its name ends `.bck.ukey` (a backup archive of `bck-up create`): `backup archive`, **tested before the next line** and never a sealed-file copy (§2.8);
- its name ends `.ukey`, `.ukey.bak` or `.crypt.ukey`: `store-named file`;
- it is named with `--file`: `named file`.

**Other private keys** (1.3.1, owner D1 of LocalMemoryCleanUpCheck, after a real clean removed TLS
test keys of Python installations). A file whose first bytes are `-----BEGIN ` and whose first 256
bytes hold `PRIVATE KEY`, and that no recogniser above names (`BEGIN PRIVATE KEY`, `BEGIN ENCRYPTED
PRIVATE KEY`, a PGP private key block, an RSA, EC or DSA key that does not look like ssh's), is kind
`other private key` (`files.OTHER_KEY`): one item `kept`, detail `other private key: not touched (name
it with --file to remove it)` (`files.OTHER_KEY_DETAIL`), `key` false, never counted in `hidden keys
found` nor in the confirmation, never overwritten, in the walk and in the trash, with or without
`--full`; in the trash the top-level entry holding it stays, with its `.trashinfo`. Named with
`--file`, it is judged like any named file (proper place, wallet, link, tracked, plan identity) and,
when cleaned, counts as a hidden key with kind `other private key`.

**Tracked files.** A candidate that git tracks is never removed, with or without `--full` (it would
delete repository content, e.g. `tests/fixtures/*.ukey`): it becomes an item `place` `key-file`, status
`kept`, detail `tracked by git`, `key` true with its kind (so a run other than `--dry-run` shows the kind, not the path), but `kept` is never counted in `hidden keys found` nor in the confirmation's key-file count. A file is
tracked by this order: no `.git` entry in its directory or any ancestor means not tracked (git is not run); else `run(["git", "-c", "core.fsmonitor=false", "-c", "core.hooksPath=/dev/null", "-c", "core.untrackedCache=false", "--literal-pathspecs", "-C", <its directory>, "ls-files", "--error-unmatch", "--", "./<its name>"])`: returncode 0 is tracked; returncode 1 without `not a git repository` is untracked; **any other outcome (127, 124, 128, a raise) means we cannot tell**: the file is `kept`, detail `could not tell if git tracks it`, never removed, not counted as a hidden key. The git
call goes through the `run` seam, never a real `git` in a test. An untracked key file inside a work
tree (a stray key in a clone) stays in scope. `--file` of a tracked file: `kept`, `tracked by git`.

**Every git and git-crypt call** (the cleaner's, and `GitCrypt`'s for `--repo`) carries the three `-c` options above right after `git`, and the real runner sets `GIT_CONFIG_NOSYSTEM=1`, `GIT_OPTIONAL_LOCKS=0`, `GIT_TERMINAL_PROMPT=0` and `GIT_CONFIG_COUNT`/`KEY`/`VALUE` for the same three settings (so the git that git-crypt starts obeys them too): a repository's own config never runs a program for us, and `--explore` and `--dry-run` never run one. The seam `run(argv, input)` has no env, so the env is set inside the real runner.

**`--file` path.** The parent folder is resolved with `realpath` (`..` and every link), the last name stays as given (a final symbolic link is refused), and every decision (proper place, wallet, tracked, scope) runs on the resolved path; one outside the real home, `/tmp` and the runtime folder is `could-not`, detail `outside this home`. A store-named target (under the store folder) is shown `~/.cgs/.ukey/<store file>`, and a `.bak` item `~/.cgs/.ukey/<backup file>`, in a real run and in the plan printed before its confirmation; the exact path or name shows only under the user's `--dry-run` (an explicit `show_paths`, since that plan pass is itself a dry pass). `--password-fd` must be 0 to 1048576 (a usage error otherwise); an unreadable one is `cannot read the password from file descriptor N`.

**Proper places.** A path with a `.git` component followed later by a `git-crypt` component (`.git/modules/<sub>/git-crypt`, a linked worktree's git dir), or `git-crypt/keys` next to a `HEAD` file (a bare repository), is a proper place anywhere under home.

**Trash.** A trash whose root, `files` or `info` is a symbolic link, or whose real path leaves the home it is in (a parent link), is `could-not`, detail `a symbolic link`, and nothing in it is touched. The trash's `files` and `info` folders are opened once (`O_DIRECTORY|O_NOFOLLOW`, same device) and every listing, overwrite and removal is relative to those descriptors, so a folder swapped for a link meanwhile is never followed. An entry is removed by what `lstat` says (a link is unlinked, never entered). An entry's `.trashinfo` goes only when its `files` entry is gone.

**Overwriting.** A file is opened with `O_NOFOLLOW` and checked by `fstat`: a regular file, the same (device, inode) and the same real parent as the plan saw (the plan's items carry them), else `could-not`, detail `changed since the plan`. A file with more than one name (`st_nlink > 1`) is unlinked without being overwritten, detail `hard link: removed without overwriting`.

**Shell history scope.** A `HISTFILE` outside the real home is never listed, read or rewritten: one `history` item, `kept`, detail `outside this home`.

**Printed text.** All text from the filesystem (paths, names, details) goes through `report.safe_text()`: `os.fsdecode`, then every control, format or separator character (newline, CR, ESC, DEL, C1) becomes `?`, a lone surrogate shows as `\udcXX`, and what the terminal's encoding cannot show is escaped. Counts read `1 entry` / `N entries` (the two frozen final lines stay literal).

`--file` of a path in a proper place or the wallet, or a symbolic link, or a directory: `could-not`
with the reason, nothing touched; a path that does not exist: `not-found`. **Removal** of a key file:
one pass of random bytes over the whole size, `fsync`, unlink (mode raised to 0600 first when it is
the user's own); a trashed key file is overwritten the same way, its `.trashinfo` unlinked; other
trash entries (`--full`) are unlinked, a directory emptied by descriptor (`dir_fd`, `O_NOFOLLOW`) and removed, never following a link.

**Secret-like clipboard entries** (default, no `--full`): text starting `-----BEGIN ` with
`PRIVATE KEY`; a match of `\bgh[pousr]_[A-Za-z0-9]{20,}`, `\bglpat-[A-Za-z0-9_-]{20,}` or
`\bAKIA[0-9A-Z]{16}\b`; or a single word of 16 characters or more with no whitespace. **Secret shell
history lines** (default): a match of `--password(?![-\w])(=|\s+)\S+`, `(?i)\bpassword=\S+`,
`\b(mysql|sshpass)\b.*\s-p\S+`, `\bsshpass\b[^|;&]*?\s-p\s+\S+`, `(?i)\b\w*(KEY|TOKEN|SECRET|PASSWORD|PASSWD)\w*=("[^"]*"|'[^']*'|\S+)` (so `export NAME=value` too), the three token patterns above, `PRIVATE KEY`, or
`\bgit-crypt\s+unlock\s+\S+` (`genkey --password-fd 0` is **not** a hit; the assignment value is masked `****`, whatever its length). Masking replaces the secret
part (the value, the token, the key path; the whole line for `PRIVATE KEY`) by `****`. A clipboard
entry is passed to a manager's client on stdin or by index, **never in an argument** (S6).

**Managers, what is promised.** Running manager with a client: default, the secret-like entries
removed one by one (`copyq remove`, `gpaste-client delete`, `cliphist delete`); `--full`, the whole
history (`gpaste-client empty`, CopyQ, Klipper over D-Bus, `cliphist wipe`, `greenclip clear`). A
manager that cannot remove one entry: `could-not`, detail `could not clean selectively: use --full`.
One not running with a history file on disk: without `--full`, `could-not`, detail
`on disk only, <N> entries: use --full`; with `--full` the file is removed. A history file or folder
whose real path (every link of its folders resolved) is outside the real home, through
`XDG_DATA_HOME`, `XDG_CACHE_HOME` or a linked folder, is `kept`, detail `outside this home`, never
removed, even with `--full` (1.3.1, owner D3). No manager found: one item
`clipboard-history`, target `any manager`, `not-found`. A selection with no tool (X11: `xsel` or
`xclip`; Wayland: `wl-copy`): `could-not`, detail the hint of `LocalEnv.hints`; a session `tty` or
`ssh` with no display: `not-found`, detail `no clipboard in this session`. Selections: X11
`CLIPBOARD`, `PRIMARY`, `SECONDARY`; Wayland `CLIPBOARD`, `PRIMARY`.

### 2.4 The archive and the wallet (frozen 2026-12-22, ticket GenkeySecretHandling, A1 to A7; replaces WalletConnector's WC1 to WC3)

`genkey bck-up` seals the whole store into **one archive**, writes it to a file or hands it to the user's
password manager through that manager's own command-line tool, and restores it on another machine.
`genkey wallet push` and `genkey wallet pull` are its short forms for the wallet. A git-crypt key
comes from the wallet into the crypt store with no file (`crypt-add --from-wallet`), a repository
relocks by itself (`--remain`, `crypt-run`), and `genkey identity list` says which e-mail holds what.
Exit status as §2.1: 0 done, 1 a `KeyGenError` (message on stderr, no stack trace, nothing written),
2 a usage error (argparse). Owner's answers, 2026-12-22 (D1 to D11 of the ticket): D1 purpose
`gk/backup/v1`; D2 name `<pseudo>.bck.ukey` (**amended 2026-12-22 by the owner after the first real run, twice: the local file and the attachment are `<TS>-<uid>.bck.ukey`, with no e-mail; the e-mail appears only in the title of the wallet item, `<TS>-<label>.bck.ukey`, one item per backup; see A2, A3**); D3 the pseudo is kept inside the archive and `load`
needs none (the label is the pseudo, by default the **full** e-mail); D4 a store file the main password does not open is packed only if another `--email`
opens it; **D5 the 1.4.0 layout (the two loose attachments `<uid>.ukey` and `<uid>.crypt.ukey`) is dropped, and
because §5 listed it, that is a `MAJOR`: 2.0.0 at G1**; D6 the master password is asked once;
D7 relock by a `systemd-run --user` timer, a detached helper where it is absent; D8 a second `--remain`
replaces the timer; D9 a git-crypt key is the one attachment of the wallet item `ITEM`; D10 a
`local-memory-clean-up` flag for a leftover archive is a later patch, out of scope; D11 two releases,
G1 (wallet repaired, `bck-up` in) then G2. **Released: G1 is 2.0.0 (with the layout of one wallet entry `genkey sealed files` and one attachment per backup, superseded by 2.0.1: the names and the one-item-per-backup layout below are 2.0.1, a PATCH by the owner since 2.0.0 shipped a day earlier and nothing needed converting; a 2.0.0 item is read only with `--item`)** (A1 to A3 and the `bck-up` and `wallet` commands of A7); **G2** brings A4 to A6 and the rest of A7 (`crypt-add --from-wallet`, `--remain`, `crypt-run`, `identity list`, S13, S14).

**The multi-identity argument rule** (used by `bck-up create` and `identity list`). `--email E` may be
given several times. Passwords go with them by position: none given means one `getpass` prompt per
e-mail, in order (`Master password for <E>: `); `--password-fd N` given exactly once per `--email`
means each is read from its descriptor, in order; any other count is a usage error (2). The first
`--email` is the **main identity**. A password is read once (D6): opening the main UniversalKey with it
is the confirmation, nothing is asked twice, never in an argument (S6).

**A1, the seal, in `keygen.py`** (the only edit of `keygen.py`; it imports nothing new):

```python
BACKUP_INFO: bytes = b"gk/backup/v1"        # the archive's HKDF purpose (D1), frozen forever (§5), C3's purpose `backup`
BLOB_MAGIC: bytes = b"GKB1"
BLOB_MAX: int = 256 * 1024 * 1024            # most bytes of one sealed blob; more is refused

class KeyGen:
    def blob_seal(self, info: bytes, payload: bytes) -> bytes: ...   # variable size, see the layout
    def blob_open(self, info: bytes, sealed: bytes) -> bytes: ...    # UniversalKeyError on a wrong password, a changed bit, a wrong info, a short or odd blob
```

Layout of a blob, in this order, no padding to a level: `GKB1` (4 bytes), a random 12-byte nonce, the
length of the payload as an 8-byte big-endian unsigned integer, then the ChaCha20-Poly1305 ciphertext
and its 16-byte tag over the payload, the key `HKDF(IDSEED, info)` derived exactly as `_seal` derives
its own (same hash, same salt, 32 bytes), **the first 24 bytes (magic, nonce, length) as associated data**.
`blob_open` checks magic, then that the total size is exactly `24 + length + 16`, and `length` and the
total at most `BLOB_MAX`, before it decrypts; any failure is `UniversalKeyError("sealed blob does not open")`
(the same text for every cause, S8). A blob never opens as a UniversalKey (magic `CGSG`) or the crypt
store, and they never open as it (different magic and info). The UniversalKey's and the crypt
store's bytes do not change. `blob_seal` refuses an empty `info` and a payload above `BLOB_MAX`
(`KeyGenError`). HostKeys reuses the pair for its index file under its own purpose.

**A2, the archive, in the new `src/sshKeyGen/archive.py`** (imports `keygen` and `cleanup.report.safe_text`, never the reverse; the
names are added to `sshKeyGen.__all__`):

```python
ARCHIVE_SUFFIX: str = ".bck.ukey"
class ArchiveError(KeyGenError): ...

@dataclass(frozen=True)
class ArchiveInfo:
    pseudo: str
    made: str                    # "YYYY-MM-DDTHH:MM:SSZ", UTC
    files: tuple[str, ...]       # member names, sorted

def check_pseudo(pseudo: str) -> str: ...        # 1 to 229 of [A-Za-z0-9._@+-], not starting with "." or "-"; else ArchiveError(f"refusing the pseudo {safe_text(pseudo)!r}: use 1 to 229 letters, digits, dot, dash, underscore, @ or +")
def default_pseudo(email: str) -> str: ...       # the FULL e-mail, every other character replaced by "_", cut at 229, leading "." and "-" removed; empty gives "genkey"
def compact_ts(made: str | datetime) -> str: ... # "YYYYMMDDTHHMMSSZ" (UTC) from the manifest date or a datetime (naive = UTC); else ArchiveError
def archive_name(uid: str, made: str | datetime) -> str: ...   # f"{compact_ts(made)}-{uid}.bck.ukey": the LOCAL FILE name and the wallet ATTACHMENT name; uid = the main identity's (64 hex digits, else ArchiveError("refusing the uid: it is 64 hex digits")); never an e-mail
def item_title(label: str, made: str | datetime) -> str: ...  # f"{compact_ts(made)}-{check_pseudo(label)}.bck.ukey": the wallet ITEM TITLE, the only place an e-mail goes
def parse_archive_name(name: str) -> tuple[str, str] | None: ...  # (ts, uid) of ^(\d{8}T\d{6}Z)-([0-9a-f]{64})\.bck\.ukey$, else None
def parse_item_title(title: str) -> tuple[str, str] | None: ...    # (ts, label) of ^(\d{8}T\d{6}Z)-([A-Za-z0-9._@+-]{1,229})\.bck\.ukey$, else None (an older <pseudo>.bck.ukey is not one)
def select_archives(titles: Sequence[str], label: str, at: str | None = None) -> list[str]: ...   # titles of that label, newest first; with `at`, only those whose TS starts with it
def pack_store(kg: KeyGen, directory: Path | None = None, *, pseudo: str,  # `now` is the one moment of the manifest AND of the name: the CLI computes it once
               others: Sequence[KeyGen] = (), now: Callable[[], datetime] | None = None) -> tuple[bytes, list[str]]: ...
def archive_info(kg: KeyGen, sealed: bytes) -> ArchiveInfo: ...
def unpack_store(kg: KeyGen, sealed: bytes, directory: Path | None = None, *,
                 force: bool = False) -> list[tuple[str, str]]: ...   # (name, "written" | "same" | "kept .bak")
```

- `pack_store` returns the sealed archive (`kg.blob_seal(BACKUP_INFO, tar)`, sealed under the main
  identity `kg`) and the member names, sorted. The members are the files of `kg.store_files(directory)`
  whose kind is not `bak`, **of every identity** (a kind added later joins with no change of the format), each
  under its own name, bytes unchanged (each stays sealed under its own identity). Never a `.bak`, never a
  file of `~/.ssh`, never `~/.ssh/config`. D4: a member that `kg` does not open (a `<uid>.ukey` whose
  `uid` is not `kg`'s, or its crypt store) is packed only if one of `others` has that `uid`, and that other
  `KeyGen` opens it. **Every** such file is collected first, then one multi-line `ArchiveError` (nothing is packed) reads, in this order:
  `nothing made: <N> sealed file(s) of the store are sealed under an identity that none of the --email you gave opens:`, one line per file `  <name>  (changed YYYY-MM-DD HH:MM)` (local time of the file, `<name>` through `safe_text`), an explanation that a sealed file cannot name its own e-mail and none is stored beside the files (it is the e-mail used when the file was made), then `Next: give it as another --email, for example: genkey bck-up create --email <first e-mail> --email <second e-mail> --to-wallet. To test one e-mail alone, run: genkey list --file --email <that e-mail> (it opens only the file of that e-mail and master password).` (the angle-bracket words are printed literally, never `MAIN` or `OTHER`, which a user once typed as an e-mail) and last `Nothing was written, and nothing was sent to the wallet.` (the file's own `kg` that fails to open it keeps `<name> does not open with this e-mail and master password: nothing made`).
  No file of the store: `ArchiveError("no sealed file to pack: nothing made. Make the first with: genkey create --email EMAIL --universal")`.
- The tar is uncompressed, ustar, no folder, uid and gid 0, empty owner names, mode 0600, mtime 0. **Its first
  member is `archive.json`** (`json.dumps({"format": 1, "pseudo": ..., "made": ..., "files": [sorted names]}, sort_keys=True)`), then
  the files sorted by name. A member is at most 16 MiB, the whole at most 128 MiB, at most 256 members of the tar, `archive.json` counted: so at most 255 sealed files.
- `archive_info` and `unpack_store` first open the blob (`ArchiveError("the archive does not open with this e-mail and master password: nothing written")`),
  then check **everything before the first write**: the tar reads; the first member is `archive.json`, format 1, with `files`
  equal to the set of the other members; every other member is a regular file whose name is a bare file name
  (no `/`, `\`, NUL or `..`, not starting with `.` or `-`), ends in `.ukey`, is not `*.bck.ukey` or `*.bak`, appears once
  (a link, a directory, a device, a path, a second copy, an extra member, a missing member, an oversize member:
  `ArchiveError(f"the archive holds a member that is not a sealed file ({safe_text(name)!r}): nothing written")`,
  or `... holds {name} twice: nothing written`; a tar that does not read:
  `the archive is damaged or was not made by genkey: nothing written`); the member of `kg`'s own `uid` (and its crypt store)
  opens (`kg.universal_open`, `kg._open(CRYPT_INFO, ...)`; else `f"{name} in the archive does not open with this e-mail and master password: nothing written"`).
  Another identity's member is only size-checked (1 byte at least).
- `unpack_store` then writes each member with `KeyGen._write_store(target, data)` (atomic, 0600, folder 0700, S5), the
  target folder created 0700, never inside a git work tree (`ArchiveError(f"refusing to write a sealed file inside a git work tree: {folder}")`,
  checked before the first write). Statuses: `written` (no file there before), `same` (identical bytes: untouched),
  `kept .bak` (a differing file there: **without `force`, `ArchiveError(f"{name} here differs from the one in the archive: nothing written; run again with --force to keep the old one as {name}.bak")`
  before any write**; with `force`, replaced and the old one is `<name>.bak`). Returns `(name, status)` in member order.

**A3, the adapter, in `wallet.py`** (imports `keygen`, never the reverse; `push_sealed` and `pull_sealed` are removed;
`WalletAdapter`, `BitwardenAdapter`, `WalletError`, `get_adapter`, `WALLETS` stay; **`ENTRY_NAME` and the 1.4.0 entry are gone and never read**; `ARCHIVE_SUFFIX = ".bck.ukey"` is added; `archive.item_title` is exported from the package):

```python
WALLETS: tuple[str, ...] = ("bitwarden",)          # the values of --wallet and of --to-wallet / --from-wallet; the first is the default
ARCHIVE_SUFFIX: str = ".bck.ukey"                  # a wallet item of genkey is titled <TS>-<label>.bck.ukey and holds ONE attachment <TS>-<uid>.bck.ukey

class WalletError(KeyGenError): ...

class WalletAdapter(Protocol):                     # typing.Protocol, runtime_checkable
    name: str
    def available(self) -> bool: ...               # installed AND unlocked; never raises
    def push(self, title: str, attachment_name: str, data: bytes) -> None: ...   # CHANGED: ONE new item titled `title`, ONE attachment `attachment_name`
    def pull(self, title: str) -> bytes: ...                   # the one .bck.ukey attachment of the item titled exactly `title` (its name need not be known)
    def names(self) -> list[str]: ...                          # NEW: sorted titles of the items of the title form `<TS>-<label>.bck.ukey` that hold exactly one .bck.ukey attachment
    def read_attachment(self, item: str, name: str | None = None) -> bytearray: ...   # NEW: any item, bytes through stdout, no file

class BitwardenAdapter:
    name = "bitwarden"
    def __init__(self, runner: Callable[..., Any] = subprocess.run, which: Callable[[str], str | None] = shutil.which,
                 environ: Mapping[str, str] | None = None,
                 resolve: Callable[[str], str] = os.path.realpath, home: Path | None = None) -> None: ...
    def is_snap(self) -> bool: ...                 # which("bw") resolved with `resolve`: a path under /snap/ , or a file named snap or snapd

def get_adapter(name: str) -> WalletAdapter: ...   # WalletError(f"unknown wallet {name}: use one of bitwarden")
```

- Everything of the 1.4.0 adapter that stays: `available()` (`which("bw")` and `bw status` says `unlocked`; the
  session is the inherited `BW_SESSION`, never asked, stored, printed, set or put in an argument, S12); the item
  search by exact title; the item is a secure note with empty `notes` (no secret); a name is a bare file name (`WalletError("refusing the wallet name <repr>")`); a `bw`
  that exits non-zero is `WalletError(f"bw failed: {first stderr line, at most 200 characters, through safe_text}")`,
  its stdout never repeated.
- **The temporary folder.** Sealed bytes reach `bw` only in a 0600 file in a fresh 0700 `tempfile.mkdtemp` folder, removed
  whatever happens. With a snap `bw` (`is_snap()`), the folder is made **under `<home>/snap/bw/common/`** (a snap sees its own
  private `/tmp` and no hidden folder, and sees `SNAP_USER_COMMON` only), its name `genkey-wallet-<random>`; if
  `~/snap/bw/common` does not exist: `WalletError("the snap bw has no ~/snap/bw/common folder: run bw once, then try again")`. The
  path given to `bw` is absolute. Otherwise the system temporary folder, as in 1.4.0. `resolve` and `which` are the seams: tests never need a snap.
- **One item per backup (owner, 2026-12-22).** The wallet holds one Bitwarden secure note **per archive**, titled `<TS>-<label>.bck.ukey`
  (`<label>`: `--pseudo`, else the full first e-mail), empty `notes`, **exactly one attachment `<TS>-<uid>.bck.ukey`** (no e-mail in a
  file or attachment name). Nothing is read or written on the 1.4.0 entry `genkey sealed files`. Titles are unique per push, so no old copy is replaced.
- **`push(title, attachment_name, data)`**: both names pass `_check_name` (a bare file name); refused when an item has that exact **title**
  (`WalletError(f"the wallet already holds {safe_text(title)}")`, before anything is created); creates the item, runs
  `bw create attachment --file <tmp> --itemid <id>` (the file named `attachment_name`), reads the item back and requires exactly one
  attachment, named `attachment_name`. On any failure after the item exists it runs **`bw delete item <id> --permanent` on that item only,
  the `id` bw returned for the item this call just created**, and re-raises; if that delete fails too the message is
  `f"{failure}; the new item {safe_text(title)} was not removed: {bw error}"`. **No other item is ever deleted or edited**, and no attachment is deleted.
  **A `bw` that exits 0 and leaves no file** where it was told to write (pull) or does not list the new attachment (push) is named:
  `WalletError("bw wrote nothing: it exited without error but no file was made; a snap bw only sees ~/snap/bw/common")`, never reported as an empty wallet.
- `pull(title)`: finds the items titled exactly `title` (several: `WalletError(f"several wallet items are named {safe_text(title)}: keep one")`),
  takes the item's **one** `.bck.ukey` attachment, and runs `bw get attachment <attachment id> --itemid <id> --output <tmp>` in the same kind of folder
  (the attachment's **id**, not its name: `bw` matches a name by substring); none, or not exactly one:
  `WalletError(f"the wallet holds no {safe_text(title)} with exactly one .bck.ukey attachment")`.
- `read_attachment(item, name=None)` (point 1 of the request): finds the item named `item` among all items (exact name; `bw get item`-style
  search; several: `WalletError(f"several wallet items are named {item}: keep one")`; none:
  `WalletError(f"the wallet holds no item {item}")`), takes its attachments (`name` None: the only one; none:
  `WalletError(f"item {item} holds no attachment")`; several: `WalletError(f"item {item} holds several attachments ({names}): choose one with --attachment")`;
  `name` absent: `f"item {item} holds no attachment {name}"`), and reads it with `bw get attachment <attachment id> --itemid <id> --raw` (the id of the attachment found by its exact file name, never the name: `bw` matches a name by substring, so `key` could match `key2`),
  **stdout captured as bytes into a `bytearray`, no file, no temporary folder**; the runner's returned `bytes` are copied into the
  `bytearray` and the original dropped at once (Python cannot promise more: S14). Never the stdout of any other call is repeated.

**A4, the secret, in the new `src/sshKeyGen/secret.py`** (imports `keygen` and `gitcrypt`; `wallet` only under `TYPE_CHECKING`):

```python
@dataclass(frozen=True) class FdSource:         fd: int                                  # a descriptor opened by the caller (--password-fd)
@dataclass(frozen=True) class PromptSource:     prompt: str                              # getpass; writes nothing to disk
@dataclass(frozen=True) class AttachmentSource: adapter: WalletAdapter; item: str; name: str | None = None
SecretSource = FdSource | PromptSource | AttachmentSource

def read_secret(source: SecretSource) -> bytearray: ...    # FdSource: reads to EOF or the first newline, strips one trailing newline; empty is KeyGenError
def wipe(buf: bytearray) -> None: ...                       # overwrites every byte with 0, then clears; idempotent
def is_tmpfs(path: Path) -> bool: ...                       # True only when the filesystem holding `path` is tmpfs or ramfs (Linux: statfs or /proc/self/mountinfo); False elsewhere
def adopt_from_wallet(kg: KeyGen, repo: Path, adapter: WalletAdapter, item: str,
                      name: str | None = None, repo_name: str | None = None) -> str: ...   # returns the name stored (OWNER/NAME)
```

`adopt_from_wallet`, in this order, and every refusal **before the first change**: the repository's name
(`repo_name` or `GitCrypt.repo_name(repo)`); the name held in the crypt store (`KeyGenError(f"{name} is already in the crypt store")`);
the repository already unlocked (`GitCryptError(f"{name} is already unlocked: run genkey crypt-add without --from-wallet")`);
then `read_attachment(item, name)` into a `bytearray`; `GitCrypt.unlock(repo, bytes(buf))` (the key on git-crypt's stdin, S10; a
git-crypt that cannot read stdin falls back to a 0600 file in a fresh 0700 folder **on a tmpfs only**, `is_tmpfs`, else
`GitCryptError("git-crypt cannot read its key from stdin and no tmpfs folder is available: nothing done")`); `kg.crypt_add(name, key)`;
then `GitCrypt.lock_all(repo)` so the repository is closed again (its `LockReport.skipped` non-empty is a `GitCryptError` naming it);
`wipe(buf)` in a `finally`, and the repository is relocked in a `finally` if it was unlocked here. No file of the key is made
anywhere in the home or the temporary folders (tested by comparing both trees before and after).

**A5, relock, in `gitcrypt.py`** (the I2 names and signatures stay as they are, including the existing `LockReport` of `lock_all` and
`unlock(work_tree, key) -> None`; the ticket's draft name `LockReport(repo, locked_at, skipped)` collides with it, so the new report is `UnlockReport`):

```python
DEFAULT_REMAIN: int = 5                    # minutes
MAX_REMAIN: int = 1440

@dataclass(frozen=True)
class UnlockReport:
    repo: Path
    relock_at: datetime                    # local time
    minutes: int
    mechanism: str                         # "systemd" | "helper"
    replaced: bool                         # an earlier timer of this repository was replaced (D8)

class GitCrypt:
    @staticmethod
    def unlock_timed(work_tree: Path, key: bytes, remain_minutes: int = DEFAULT_REMAIN, *, runner=..., which=..., clock=..., spawn=...) -> UnlockReport: ...
    @staticmethod
    def schedule_relock(work_tree: Path, remain_minutes: int, *, runner=..., which=..., clock=..., spawn=..., kill=..., read_cmdline=...) -> UnlockReport: ...
    @staticmethod
    def cancel_relock(work_tree: Path, *, runner=..., which=..., kill=os.kill, read_cmdline=...) -> bool: ...   # stops this repository's timer or helper; True when one existed
    @staticmethod
    def run(work_tree: Path, key: bytes, argv: Sequence[str], *, runner=...) -> int: ...
```

- `unlock_timed` is `unlock` followed by `schedule_relock`; if scheduling fails the repository is locked again at once and
  `GitCryptError` is raised (a key that cannot be relocked is not left behind). `remain_minutes` outside 1 to `MAX_REMAIN`: `GitCryptError`.
- **The mechanism (D7).** With `systemd-run` on the path and a user manager reachable: `systemd-run --user --quiet --collect --on-active=<N>m --unit=genkey-relock-<h> --setenv=PATH=<the caller's PATH> -- <sys.executable> -m sshKeyGen crypt-lock <absolute work tree>` (the `--setenv=PATH` is needed because the user manager's own PATH may not hold `git-crypt` when it lives in a pixi or conda environment; PATH is no secret; `tests/test_e2e_fake_bw.py` imports `sshKeyGen` under a minimal environment to check that the interpreter that runs the relock can),
  `<h>` the first 12 hex digits of the SHA-256 of the resolved work-tree path. Else a **detached helper**: `<sys.executable> -c <HELPER_CODE>` started with
  `start_new_session=True`, all three standard streams on `/dev/null`, that sleeps to the end time and then runs `<sys.executable> -m sshKeyGen crypt-lock <absolute work tree>`; its pid is written to
  `<work tree>/.git/genkey-relock.pid` (inside `.git`, never tracked). The command carries no secret and the relock **never passes `--force`**: a tree with uncommitted changes is skipped as `crypt-lock` always does (S10, S13).
- **A second `--remain` replaces the timer (D8):** with systemd, `systemctl --user stop genkey-relock-<h>.timer genkey-relock-<h>.service` (an absent unit is no error), then the new unit; with a helper, the pid in the file is stopped (SIGTERM) only if
  its command line holds `genkey-relock` / the helper's marker, then the new one is started. `UnlockReport.replaced` says whether an earlier one existed.
- `run(work_tree, key, argv)`: `unlock`, run `argv` with the **caller's environment, stdin, stdout, stderr and current folder unchanged** (the key is in none), then
  `lock_all(work_tree)` **in a `finally`**, whatever the command's exit, an exception or SIGINT/SIGTERM; returns the command's exit status (a signal `s` as `128 + s`; a command not found as 127, with `command not found: <argv[0]>` on stderr after relocking; a command that exists but cannot be run, `PermissionError`, as **126**, with `command not runnable: <argv[0]>`).
  A repository **already unlocked** when `run` starts is left unlocked as found (it prints `note: <name> was already unlocked: left unlocked` on stderr). A relock that was skipped (uncommitted changes) or failed is a stderr line `warning: <name> could not be relocked: <reason>; run genkey crypt-lock` and does not change the returned code.
- **`cancel_relock(work_tree)`** stops this repository's systemd timer (`systemctl --user stop genkey-relock-<h>.timer genkey-relock-<h>.service`) and its helper (by the pid file, only after the command-line marker check), removes the pid file, and returns whether one existed. It never raises for an absent timer.
- **`crypt-run` and the fallback timer (frozen 2026-12-22).** `crypt-run` sets the fallback timer (`schedule_relock`, default 60 minutes) **only** for a repository it finds locked, before it starts the command; a repository found open gets none and is left open. When the command ends, whatever its exit, `crypt-run` calls `cancel_relock` **when, and only when, the repository is locked again** (`not is_unlocked`): a relock that was skipped for uncommitted changes keeps the timer as the safety net that will close it later. Failures in this step are swallowed and never change the exit status. A timer that could not be set is a stderr warning, not a refusal.

**A6, identities, in the new `src/sshKeyGen/identity.py`** (imports `keygen` and `gitcrypt`; read-only: writes nothing, runs no program). *Identity here means an e-mail with its master password, never a git identity* (the command keeps the name `genkey identity list`; owner, 2026-12-23):

```python
@dataclass(frozen=True) class KeyView:      name: str; target: str; created: str    # key name; target = the third `_` part of the name (forge or host, "" if none); created = "YYYY-MM-DD", the day the identity's UniversalKey file last changed (UTC): the store keeps no per-key date, so every key of an identity shows the same day
@dataclass(frozen=True) class IdentityView: email: str; uid: str; keys: tuple[KeyView, ...]; crypt_repos: tuple[str, ...]; rank: int = 0   # rank: the 1-based index of its pair in `pairs`
@dataclass(frozen=True) class IdentityList: known: tuple[IdentityView, ...]; others: tuple[str, ...]; missing: tuple[str, ...] = (); missing_ranks: tuple[int, ...] = ()   # others: file names; missing: e-mails that opened nothing; missing_ranks: their 1-based pair indexes, in the same order

def list_identities(pairs: Sequence[tuple[str, str]], directory: Path | None = None) -> IdentityList: ...
```

`pairs` are `(email, password)`. `known` has, in the order given, one view for each pair whose UniversalKey opens (its crypt store's
names in `crypt_repos`, empty when it has none). `list_identities` never raises for a wrong pair: it omits it and names its e-mail in
`missing` and its pair index in `missing_ranks` (two pairs with one e-mail keep their own ranks; the CLI prints `identity <rank>` from `rank` and `missing_ranks`, never by matching e-mails), and the CLI prints everything else first, then the refusal. `others` is every `<uid>.ukey` of the folder that no pair opens,
sorted. Never a secret, never a key's bytes, never a path in the output.

**A7, the commands** (added to `COMMANDS`; `bck-up` and `identity` are subcommands with a required second word; every option is documented in `--help`):

```
genkey bck-up create --email E [--email E2 ...] [--password-fd N ...] [--pseudo P] [--out PATH | --to-wallet [NAME]]
genkey bck-up load   --email E [--password-fd N] [--force] ( PATH | --from-wallet [NAME] [--item TITLE | [--pseudo P] [--at TS]] )
genkey wallet push [--wallet NAME] --email E [--email E2 ...] [--password-fd N ...] [--pseudo P]
genkey wallet pull [--wallet NAME] --email E [--password-fd N] [--item TITLE | [--pseudo P] [--at TS]] [--force]
genkey crypt-add [REPO] --from-wallet ITEM [--attachment NAME] [--wallet NAME] [--name OWNER/NAME] --email E [--password-fd N]
genkey crypt-unlock [REPO] [--remain [MINUTES]] [--name OWNER/NAME] --email E [--password-fd N]
genkey crypt-run [REPO] [--remain MINUTES] [--name OWNER/NAME] --email E [--password-fd N] -- COMMAND [ARG ...]
genkey identity list [--email E ...] [--password-fd N ...]
```

- `wallet push` is exactly `bck-up create ... --to-wallet NAME` and `wallet pull` exactly `bck-up load ... --from-wallet NAME`
  (`--wallet` is the wallet's name, default `bitwarden`, one of `WALLETS`; another value is a usage error, 2). `--to-wallet` and
  `--from-wallet` without a value mean `bitwarden`. `--out` with `--to-wallet`, `PATH` with `--from-wallet`, neither on `load`, no `--email` on `create` or `load`, a `--pseudo` that
  `check_pseudo` refuses (that one is exit 1, `ArchiveError`); `--pseudo`, `--item` or `--at` without `--from-wallet` or with a `PATH` (`--pseudo, --item and --at go with --from-wallet`), `--item` together with `--pseudo` or `--at` (`--item names one archive: do not add --pseudo or --at`), an `--item` that does not end in `.bck.ukey`, and an `--at` that is not the start of a UTC moment such as `20261222` or `20261222T1645` (all exit 2); `--remain` outside 1 to 1440 or not a whole number (2), `crypt-run` with no command after `--` (2), `crypt-add --from-wallet` without `--email` (2) are errors as marked.
  Neither command runs by itself after an addition (S12). `genkey where` is unchanged (its `copy to your wallet` list keeps naming the files the archive holds).
- **`bck-up create`**, in this order, **every refusal before any file or `bw` call that writes**:
  1. usage; the `--out` target and the target folder (never inside a git work tree: `refusing to write an archive inside a git work tree: <folder>`; never inside the store folder: `refusing to write an archive inside the store folder`;
     a file name that does not end in `.bck.ukey`: `the archive file name must end with .bck.ukey`; an existing file: `<name> already exists: choose another --out`);
  2. the passwords (the multi-identity rule; once each);
  3. the main UniversalKey is opened with the first e-mail and its password (`no UniversalKey opens with this e-mail and master password: nothing made`), and every other e-mail likewise (the same text with that e-mail) **before** any `bw` call or file;
  4. with `--to-wallet`: the adapter checks (`bw (the Bitwarden command-line tool) was not found: install it, then run: bw login`; `Bitwarden is locked: run bw unlock, then export the BW_SESSION line it prints, then run genkey bck-up create again`; for `wallet push` the last words are `genkey wallet push again`);
  5. one stdout line per `--email`, in order, **after the adapter check and before packing**: `main identity: opens its UniversalKey` for the first, `identity <N>: opens its UniversalKey` for each other (`<N>` the rank of the `--email`, 2, 3, ...; **no e-mail and no uid on these lines**, S15), so the user sees that each `--email` opened a file, and the order they gave;
  6. `pack_store` (D4 refusal above), then the write: the moment `now` is taken **once** (UTC) and is both the manifest's `made` and the name's `TS`; the file name and the attachment name are `<TS>-<uid>.bck.ukey` (`uid` of the **main** identity, the first `--email`; **no e-mail ever in a file or attachment name**) and the wallet item title is `item_title(label, now)` = `<TS>-<label>.bck.ukey` (`<label>` is `--pseudo`, else the full first e-mail through `default_pseudo`); without `--out` and `--to-wallet` the file `./<TS>-<uid>.bck.ukey`, `--out PATH` the exact file (it must end `.bck.ukey`) or, when `PATH` is an existing folder, `<folder>/<TS>-<uid>.bck.ukey`, 0600, atomic, never over an existing file, in a 0700-or-existing folder; `--to-wallet`, `adapter.push(title, <TS>-<uid>.bck.ukey, data)` (one new item). **`--out` is checked twice**: before any password (the folder is not in a git work tree or the store, the file name ends `.bck.ukey`, an `--out` file does not already exist) and after the password for the real `<TS>-<uid>` name.
  Output, stdout (after the identity lines of step 5):
  ```
  packed <name>
  packed <name>
  archive: <TS>-<uid>.bck.ukey, <n> file(s), sha256 <64 hex digits>
  written to <path>
  ```
  and, with `--to-wallet`, the last line is instead `wallet: bitwarden, one item added (made <TS>)` (**no title, no attachment name**: the title holds the e-mail, S15). The `archive: <TS>-<uid>.bck.ukey ...` and `packed <name>` lines are unchanged: they hold a uid and never an e-mail. The `<name>`s are file names of the store, `sha256` is of the sealed archive.
- **`bck-up load`**: usage; the password (once; the e-mail only opens, no pseudo is needed, D3); the archive is read (`PATH`, at most 256 MiB, `cannot read <path>`; or `--from-wallet`: the adapter checks as above with `create` replaced by `load` (and `pull` by `wallet pull`), then, **with `--item TITLE`**, `adapter.pull(TITLE)` (the exact title; also an older item with another title if it holds exactly one `.bck.ukey` attachment); else among `adapter.names()` the titles `select_archives(titles, label, at)` where `<label>` is `--pseudo`, else the full `--email`: the newest, or the newest whose TS starts with `--at` (older-titled items are never picked without `--item`). It prints `using the archive made at <TS>` before it pulls (`using the item you named` for an `--item` title that does not parse; **never the title, which holds the e-mail**). Refusals (exit 1): `the wallet holds no archive` (no archive item at all); `the wallet holds no archive of <label>; it holds: <titles>`; `the wallet holds no archive of <label> at <at>; it holds those made at: <TS, ...>` (lists through `safe_text`, **capped at 10, newest first, then `... and N more`**); a title is never trusted: only a title matching `parse_item_title` is chosen by label, and any title given to `pull` is a bare file name (`_check_name`)); `unpack_store` with `force`. Output, stdout:
  ```
  unpacked <name> (written)
  unpacked <name> (same)
  unpacked <name> (replaced; the old one is <name>.bak)
  made <YYYY-MM-DDTHH:MM:SSZ>
  ```
  then the output of `genkey where` (§2.1), and nothing is written until `unpack_store` has checked everything (A2). With the wrong password, nothing but the refusal is printed and no file is touched.
- **`crypt-add --from-wallet ITEM`** (`REPO` as `crypt-add`): the adapter checks as above (with `genkey crypt-add`), the master password is read once (`getpass` or `--password-fd`, **never the clipboard**, S14), then `adopt_from_wallet`. Output: `stored <OWNER/NAME> in the crypt store (key read from the wallet, no file made)` then `<OWNER/NAME> is locked again`. `--attachment` without `--from-wallet` is a usage error (2).
- **`crypt-unlock`** relocks by default: `--remain` absent means 5 minutes, `--remain` alone means 5, `--remain N` means N (1 to 1440; `crypt-lock` closes it sooner). After the unlock, to stdout:
  `unlocked <OWNER/NAME>` and `relock: <HH:MM:SS> (in <N> minutes, by systemd timer)` or `... by background helper)`; on a replaced timer the second line is `relock: replaced the earlier timer; <HH:MM:SS> (in <N> minutes, by ...)` (D8). It **always** prints on stderr first,
  before it runs: `warning: the git-crypt key stays in .git/git-crypt/ of this repository until it relocks at <HH:MM:SS> or until genkey crypt-lock` (S10, S13; it replaces 1.4.0's text and its tests). The time shown is the end time the plan will have. **On a repository already unlocked**: without `--remain` it prints `<OWNER/NAME> is already unlocked; left as it is.` and exits 0 (no password); with `--remain N` it asks **no password** (nothing is read from the store; the relock is `crypt-lock`, which needs none) and calls `schedule_relock` (D8: it replaces the timer), printing `<OWNER/NAME> is already unlocked` and the `relock:` line.
- **`crypt-run [REPO] -- COMMAND ...`**: the master password once; the key is read from the store; `GitCrypt.run`; the exit status is the command's (A5); genkey adds nothing to the command's environment or arguments. `--remain MINUTES` does not apply to a run that ends; it is the time of a **fallback timer** (A5 `schedule_relock`, default 60 minutes) set before the command starts, so a killed `genkey` still ends locked; it is **cancelled by `cancel_relock` when the command ends and the repository is locked again** (A5); a repository found open gets no timer.
- **`identity list [--email E ...] [--password-fd N ...]`** (multi-identity rule; no `--email` is allowed). **S15 binds it, frozen for W2:** a person is
  designated **by the rank of the `--email` given, never by an e-mail beside a uid**; the listing shows **neither the e-mail nor a uid** for an identity that opened,
  and a line shows an e-mail or a uid, **never both, and the same listing never shows an e-mail at all when it shows a uid**. For each identity that opens, to stdout,
  ```
  identity <N>: <n> key(s), <m> repository(ies) in its crypt store
    <name>  <target>  <created>
    crypt: <OWNER/NAME>
  ```
  (`<N>` is 1 for the first `--email`; `target` omitted with its separator when empty; `crypt store: none` instead of the count when absent); then one line `<uid>.ukey  belongs to another identity` per file no given pair opens (a uid alone, as `genkey where` prints it); with no `--email` at all, only those lines and `give --email E to see what a file holds`. A pair that opens nothing prints `identity <N>: no UniversalKey opens with this e-mail and master password` (rank, no e-mail) and the exit status is 1 after everything else is printed. `IdentityView` still carries `email` and `uid` as data for a Python caller; the **command** never prints both. It writes no file, no `.bak`, runs no program, and prints no key bytes, fingerprint or path.
- **Texts shared with the 1.4.0 commands that stay as they were:** the tool refusals' first sentences, `bw failed: ...` (the only wallet text ever shown), and the `where` footer.

**How this is validated, and the limit (documented assumption, owner 2026-12-22).** No test, and no step of any plan, depends on a person
running a command by hand, on a real vault, on a real systemd timer or on another server. The wallet is tested against **our own
fictitious Bitwarden**, `tests/fakes/bw` (a real executable on `PATH`, plain and snap modes, a locked state, `--raw` on stdout, a vault in a
JSON file of the test's temporary folder), through `tests/test_e2e_fake_bw.py`: a backup and its restore into a fresh `HOME` for two identities, newest,
`--at` and `--item`, a locked vault, `crypt-add --from-wallet` with a **real git-crypt in a temporary repository**, `crypt-run`'s exit codes and relock, a
second temporary `HOME` standing for another host, S15, and an import under a minimal environment. The relock scheduler is faked by an
autouse guard in `tests/conftest.py`, so no test starts a real timer. **The fake encodes our understanding of two behaviours of the real `bw`:
`get attachment --raw` writes the file to stdout, and `get attachment --output` can write only under `~/snap/bw/common/` for a snap. It is validated against a fake `bw`, not
against the real tool**; if the real tool differs, the fix is a patch and a changed fake.

**Later patches, not in 2.1.0 (decided 2026-12-22):** a typed flag on `GitCryptError` (for example `stdin_unsupported`) in place of `secret.py`'s match on the words `stdin` and `standard input` to choose the tmpfs fallback; a direct import, with no `try/except ImportError`, for the wallet names in `__init__.py`; `local-memory-clean-up` removing a leftover archive file (D10, a flag); a command that recalls which other e-mails an owner uses, protected by the master password (not part of sshKeyGen: it would recall e-mails, and S15 forbids printing an e-mail beside a uid).

**Tests the frozen text implies (L1 to L7):** a fake `bw` of two kinds (a plain one, and a snap one with its own private `/tmp` that sees only `~/snap/bw/common`), `bck-up create --to-wallet` then `load --from-wallet` into a clean `$HOME` gives the same sealed bytes and `list --file` opens them, also through `--out` then `load PATH`; a wrong password on `create` stops before any `bw` call or file, on `load` before any file is touched; an archive with an extra member, a path, a link, a duplicate or a flipped bit is refused and nothing written; a push whose upload fails leaves the old attachment; a `bw` that wrote no file says so; no file appears in the home or temporary folders during `crypt-add --from-wallet`; the argument list, environment and every log line of every call hold no password, key or session; no temporary folder is left under `/tmp` or `~/snap/bw/common/`; relock tests use a fake `systemd-run` and a fake clock; `tests/fixtures/` and `tests/vectors.toml` open unchanged.

### 2.5 The index of Host records, deploy and adopt, one key one name, the label (frozen 2026-12-22, ticket HostKeys, H1 to H6)

genkey seals, beside the keys, the `Host` block that makes ssh use each key, so that another machine can rebuild its keys and its
part of `~/.ssh/config` from the wallet. The record lives in a sealed index file, never in the keys file. A `--level` gives a server
key its own alias through an **opaque label**: genkey checks the label's shape and knows no vocabulary of labels, roles, levels or
profiles (owner, 2026-12-22). Owner's answers: D1 *this host* is the machine's short host name, printed first, `--host`
overrides; D2 a key with no record gets its key file and the line `no record: run genkey adopt on a machine that has it`; D3 blocks
`create` appended outside the marks before are left, `adopt` records only; D4 a key removed from the UniversalKey leaves the index
and the marked part only; D5 `create` writes a new block into genkey's marked part from now on; D6 card 03 carries the tutorial; D10 a
host or profile equal to the label is refused with `--server`; D11 `universal_add` always refuses a key held under another name.
Release: G1 is the index, `deploy`, `adopt`, one key one name and D5; G2 is the label. Exit status as §2.1.

**The index file** `~/.cgs/.ukey/<uid>.id.ukey` (or `$ATCGS_UKEYS`) is a blob (A1) sealed under `INDEX_INFO = b"gk/index/v1"`, never
opening as a keys file, a crypt store or an archive, and they never open as it. Its JSON, kept in `sort_keys` order:

```json
{"v": 1, "hosts": {"id_ed25519_htb1_laptop_a1": {"machine": "laptop", "alias": "htb1-a1", "hostname": "<address>",
  "port": 22, "user": "<login>", "kind": "server", "level": "a1"}}}
```

`kind` is `provider`, `server` or `deploy`; `machine` is the `--host` the key was made for, stored and never parsed back from a
name; `hostname` is the value of the block's `HostName` line (the address, the server name or the provider's host; `""` when the
block has none); `port` is `null` when the block has no `Port`; `user` is `""` when it has no `User`; `level` is the opaque label, `""` for
none. There is **no profile field**. A reader keeps, and writes back unchanged, any top-level key and any record field it does not
know. A `v` other than 1 is refused: `the index is of a newer format: nothing changed`.

**H1, in the new `src/sshKeyGen/index.py`** (imports `keygen`, never the reverse; `INDEX_INFO`, `INDEX_SUFFIX = ".id.ukey"` and
`KeyGen.index_path() -> Path` are added to `keygen.py` by L1):

```python
@dataclass(frozen=True)
class HostRecord:
    machine: str; alias: str; hostname: str = field(repr=False); port: int | None; user: str; kind: str; level: str = ""

class UkeyIndex:
    @classmethod
    def open(cls, kg: KeyGen, path: Path | None = None) -> UkeyIndex: ...   # an absent file is an empty index; a wrong password or a changed bit: KeyGenError("the index does not open with this e-mail and master password: nothing changed")
    def hosts(self) -> dict[str, HostRecord]: ...                          # a copy, by key name
    def record(self, name: str, record: HostRecord) -> None: ...           # replaces the record of that name
    def forget(self, name: str) -> bool: ...                               # True when it held one
    def save(self, kg: KeyGen, path: Path | None = None) -> Path: ...      # blob_seal(INDEX_INFO, ...), KeyGen._write_store (atomic 0600, folder 0700, never in a git work tree, the old file as .bak, S5)
```

**H2, in the new `src/sshKeyGen/sshconfig.py`** (imports `keygen`, never the reverse):

```python
MARK_BEGIN = "# >>> genkey >>>"
MARK_END = "# <<< genkey <<<"
def read_part(path: Path) -> dict[str, str]: ...            # alias -> the block text (its Host line and its indented lines) inside the marks; {} when the file or the part is absent
def write_part(path: Path, blocks: dict[str, str]) -> Path | None: ...   # replaces the whole part by these blocks, sorted by alias; appends the part after a blank line when absent; None (nothing written) when the file sits in a git work tree
def outside_part(path: Path, alias: str) -> bool: ...        # True when a `Host` line outside the marks names `alias` exactly (case-insensitive)
```

`write_part` makes the backup `config.bak` (mode 0600) before it changes an existing file, writes the file 0600 atomically, creates `~/.ssh`
0700 when absent, never touches a byte outside the marks, and refuses a part whose begin mark has no end mark
(`~/.ssh/config has an unclosed genkey part: nothing changed`). A block text ends with a newline. Writing an empty `blocks` leaves
the empty marks.

**H3, in the new `src/sshKeyGen/deploy.py`** (imports `keygen`, `index`, `sshconfig`):

```python
@dataclass(frozen=True)
class DeployLine:
    status: str      # "written" | "already there" | "kept" | "no record" | "no key" | "recorded" | "no block"
    name: str        # the key name
    alias: str = ""
    detail: str = ""     # the reason of "kept", for example "Host htb1-a1 exists outside genkey's part" or "another key file is in ~/.ssh"

def short_host() -> str: ...                                  # the machine's host name up to the first dot, lower case, characters outside [a-z0-9._-] removed
def block_text(name: str, record: HostRecord, key_path: Path) -> str: ...   # Host <alias>; HostName <hostname> only when non-empty; Port only when not None; User only when non-empty; IdentityFile "<key_path>"; IdentitiesOnly yes; as KeyGen.ssh_config writes them
def deploy(kg: KeyGen, index: UkeyIndex, *, host: str, names: Sequence[str] = (), ssh_dir: Path | None = None,
           dry_run: bool = False) -> list[DeployLine]: ...
def adopt(kg: KeyGen, index: UkeyIndex, *, names: Sequence[str] = (), ssh_dir: Path | None = None) -> list[DeployLine]: ...
def record(kg: KeyGen, index: UkeyIndex, name: str, block: str, *, machine: str = "") -> None: ...   # parses `block` into a HostRecord (machine defaults to short_host()) and calls index.record
```

- `deploy` takes the keys whose record has `machine == host`, plus each of `names`, sorted by name. For each, in order: a name that
  the UniversalKey does not hold is `no key`; a key with no record is written without a block and reported `no record` (D2); else it
  writes the key file as `export` does (private key encrypted with the derived passphrase, mode 600, public half 644) unless the same
  public key is already there (`already there`; a different key under that file name is `kept`, detail `another key file is in ~/.ssh`),
  then puts its `block_text` into the marked part replacing genkey's own earlier block of that alias; when `outside_part` is true for
  the alias the block is **not** written and the line is `kept` with the detail `Host <alias> exists outside genkey's part`. A key
  removed from the UniversalKey whose record remains is dropped from the index and its block from the marked part (D4), reported nowhere
  else. With `dry_run` nothing is written and the statuses say what would be (the CLI prefixes `would`). A `deploy` run twice changes nothing
  the second time. **Before its first write** (not under `dry_run`) `deploy` refuses when the ssh folder sits inside a git work tree: `KeyGenError("deploy: <dir> sits inside a git work tree: nothing was written. Use --ssh-dir with a folder outside it")`; the only later error is a `write_part` that returns `None`: `deploy: <config> could not be written: nothing was changed there`. Neither message holds a block or an address. **`deploy()` and `adopt()` change the index in memory only; the caller saves it once, and only when `index.hosts()` changed**, so the `.bak` of the index is always the previous file.
- `adopt` records, for each key of the UniversalKey (or each of `names`), the block of `<ssh_dir>/config` (default `~/.ssh`) whose
  `IdentityFile` names `<ssh_dir>/<name>` (quotes and `~` expanded); `recorded` or `no block`. Its `kind` is `provider` when the alias is a
  provider's host, `deploy` when it is a deploy alias (`KeyGen.deploy_host`), otherwise `server`; its `level` is the label only when the
  name is `id_ed25519_<server>_<host>_<label>` (with an optional profile) and the alias is `<server>-<label>`, else `""`. It changes no
  block and no key file. **An existing record keeps its `machine`** (a key made on one machine and adopted on another stays that first machine's; `--name` on `deploy` picks a key for another host); a key with no record takes this machine's `short_host()`.
- Every refusal and message of H3 repeats no address, no e-mail and no uid (S15, S16).

**H4, one key one name** (in `keygen.py`): `KeyGen.universal_add` raises `KeyGenError(f"the UniversalKey already holds this key as {other}: one key, one name")`
when `fingerprint(key.public)` equals that of a key held under another name, before it writes, leaving the file's bytes unchanged. The
refusal for the same name is unchanged. A file that already holds one key twice still opens (§3).

**H5, the label** (in `keygen.py`):

```python
def check_label(label: str) -> str: ...        # case-folds to lower case; 1 to 16 characters of a-z and 0-9; else KeyGenError("the level must be 1 to 16 lower case letters and digits")
def key_name(platform="", hostname="", profile="", server="", level="") -> str: ...
def level_host(server: str, level: str) -> str: ...      # f"{server}-{check_label(level)}"
KeyGen.ssh_key(platform="", hostname="", profile="", server="", level="")
KeyGen.ssh_config(..., *, address="", port=None, level="")   KeyGen.config_host(platform, server="", repo="", level="")
KeyGen.add_ssh_config(..., *, server="", user="", repo="", address="", port=None, level="")   KeyGen.registration_message(..., level="")
```

With `level`, a key name is `id_ed25519_<server>_<host>_<label>[_<profile>]` (the host part is omitted when no `--host`); `level` needs a
`server`: `--level goes with --server only`; a host or profile equal to the label: `the host or profile <word> is the same word as the level: choose another`.
The alias is `config_host` = `<server>-<label>`; the block is the server block of today with `Host <server>-<label>`, `HostName` the address or the
server, `User` from `--user`, `IdentityFile` the key and `IdentitiesOnly yes`; the test line is `ssh <server>-<label>`; `registration_message` with a label is exactly (no `user@`: the block carries `HostName` and `User`, so the alias is what resolves):

```
Your public key:

<public line>

Add it to ~/.ssh/authorized_keys on <server>, e.g. with  ssh-copy-id -o PubkeyAuthentication=no -i <public key path> <server>-<label>
This key is for label <label> of <server>: give it to the account meant for that label.

Then test:  ssh <server>-<label>
```

and without a label it is 2.2.0's (`... <public key path> <user>@<server>`, `Then test:  ssh <user>@<server>`). With `--no-config` the message still names the alias although no block was written: accepted, `--no-config` means the person sets the config.

`check_label` case-folds (`A1` is `a1`; the key name, the alias and the record hold `a1`). Every label refusal (`--level goes with --server only`, a label of the wrong shape, the same-word refusal) is a `KeyGenError` (exit 1), raised at the top of `create` before any prompt, ssh-folder check, UniversalKey write, key file or config; it also applies with `--git-provider` or `--deploy-key`. The same-word comparison with the host or profile is case-insensitive, and the message prints the word as typed. `check_label` and `level_host` are exported from `sshKeyGen`. The label is an opaque word: genkey knows no list of labels, roles or levels. The role of the key in the UniversalKey is the profile, unchanged.

Without `level`, every name, block and message is 1.0.0's byte for byte, except that a new block goes into the marked part (D5): **every command that writes a block (`create`, `export`, `make-universal`)** calls
`sshconfig` (H2) for every block it writes, level 1 included, and an existing `Host` of the same alias outside the marks is never changed, as §2.1 says.

**H6, the commands and their printed lines**

```
genkey deploy --email E [--password-fd N] [--host H] [--name NAME ...] [--dry-run] [--ssh-dir DIR]
genkey adopt  --email E [--password-fd N] [--name NAME ...] [--ssh-dir DIR]
genkey bck-up load ... --deploy [--host H]            genkey wallet pull ... --deploy [--host H]
genkey create ... --server S [--host H] --level NAME        # the label, case-folded
genkey create --universal / make-universal               # also record the block it wrote or found
```

`--host` on a load without `--deploy` is a usage error (2). The master password is asked once, also for `load --deploy`. `deploy`, to stdout:

```
deploy for host <host>: <n> key(s)
written <name>
already there <name>
kept <name>: <detail>
no record <name>: run genkey adopt on a machine that has it
no key <name>: not in the UniversalKey
config: <n> block(s) in genkey's part of ~/.ssh/config (the old one is config.bak)
test: ssh <alias>
```

The `config:` line and one `test:` line per alias come **only when at least one block was placed** (a key `written` or `already there` with an alias); the suffix `(the old one is config.bak)` only when `config.bak` exists.

`<host>` is `--host` or `short_host()` and is printed first. Before it writes anything `deploy` prints on stderr `warning: deploy writes keys to this
machine's disk; to keep nothing on disk use genkey load`. With `--dry-run` nothing is written and the words are `would write <name>` and `would keep <name>: <detail>`; the other statuses (`already there`, `no record`, `no key`) are unchanged and the `config:` and `test:` lines are not printed. `adopt`: `recorded <name> (Host <alias>)`
or `no block <name>`, then `adopt: <n> recorded`. `create --universal` and `make-universal` record the block in the same run, after the keys file is written, and add no
line; a failing index open or save during them is a stderr line `genkey: the Host record was not saved (<reason>): run genkey adopt later`, the key and the config stand, and the exit is 0. No line holds an address, an e-mail or a uid (S15). Exit 0, 1 (`KeyGenError`, nothing written) or 2.

**Test infrastructure (not public):** `tests/conftest.py` holds two autouse fixtures: `private_temp_folder` points `tempfile.tempdir` at a folder of the test, so a parallel run cannot add a `genkey-*` folder to a shared system temp folder, and `harmless_relock_scheduler` (2.4) keeps any test from starting a real timer. `deploy` is not exported from `sshKeyGen.__init__` (the package attribute `deploy` is the module); call `sshKeyGen.deploy.deploy`.

**Tests the frozen text implies:** the 1.0.0 tests prove the names unchanged; the index never opens as a keys file, crypt store or archive and the reverse; a keys file with no index opens and
`deploy` says `no record`; a `Host` of the same alias outside the marks is left byte for byte; `deploy` twice changes nothing; the archive and the wallet round trip keep `<uid>.id.ukey`
(the member name rule reads the uid before `.id`; the owner's index is opened with `blob_open(INDEX_INFO)`, another identity's is packed only if an `--email` opens it, as D4 of 2.4); `identity list` never lists the index as another
identity's file; `tests/test_e2e_hostkeys.py` runs `adopt`, `bck-up create --to-wallet`, then `load --from-wallet --deploy --host <host>` in a second temporary `HOME` against `tests/fakes/bw`, and reads the blocks back.

### 2.6 git-crypt in GPG mode (frozen 2026-12-22, ticket GitCryptGpg, I1 and I2)

genkey makes a GPG key for a **repository**, keeps its secret half in a sealed file of its own, and runs git-crypt's GPG mode with it, so a
repository is unlocked by its GPG users and no shared key file is needed on a host. The code and the documents say person or account and
repository, nothing else. Owner's answers: D1 the GPG secret key has its own file `<uid>.gpg.ukey` (not the crypt store, which holds git-crypt's
symmetric keys), purpose `gk/gpg/v1`, kind `gpg`, one record per repository, never of a git-provider account; D2 removal is the user's file and a
rotation (`--no-rotate`: the file only); D3 release `MINOR`. Exit status as §2.1.

**The file** `~/.cgs/.ukey/<uid>.gpg.ukey` (or `$ATCGS_UKEYS`) is a blob (A1) sealed under `GPG_INFO = b"gk/gpg/v1"`, never opening as another sealed file and no
other opening as it. Its JSON, in `sort_keys` order, one entry per repository `OWNER/NAME`; a reader keeps and writes back any field it does not know:

```json
{"v": 1, "keys": {"OWNER/NAME": {"keyid": "<16 hex>", "fingerprint": "<40 hex>", "created": "YYYY-MM-DD",
  "secret": "<base64 of the exported secret key>", "public": "<base64 of the public key>",
  "users": {"<fingerprint>": "<base64 of that user's public key>"}}}}
```

**I1, in `keygen.py`** (L1; the only edit of `keygen.py` of this ticket):

```python
GPG_INFO: bytes = b"gk/gpg/v1"
GPG_SUFFIX: str = ".gpg.ukey"
@dataclass(frozen=True) class GpgRecord:
    keyid: str; fingerprint: str; created: str; secret: bytes = field(repr=False); public: bytes = b""; users: Mapping[str, bytes] = field(default_factory=dict)
KeyGen.gpg_path() -> Path                                   # <store>/<uid>.gpg.ukey
KeyGen.gpg_names() -> list[str]                             # sorted repository names; [] when there is no file
KeyGen.gpg_get(name: str) -> GpgRecord                      # KeyGenError(f"no GPG key for {name} in this store") if absent
KeyGen.gpg_put(name: str, record: GpgRecord, *, replace: bool = False) -> Path   # refuses a held name unless replace (replace only adds a user's public key); S5 writing
KeyGen.crypt_remove(name: str) -> bool                      # drops the symmetric key of `name` from the crypt store (True if it held one); the old file is kept as .bak; the file never shrinks
store_files(): kind "gpg" for *.gpg.ukey (before the plain *.ukey test)
```

`archive.py` (the member name rule reads the uid before `.gpg`; the owner's file is opened with `blob_open(GPG_INFO)`), `identity.py` (`others` never lists it) and
`cleanup/files.py` (recognised by name as a sealed-file copy) learn the kind exactly as they learned `id`; it travels in the archive and the wallet round trip unchanged.

**I2, in the new `src/sshKeyGen/gpg.py`** (L2; imports `keygen` and `gitcrypt`, never the reverse):

```python
class GpgError(KeyGenError): ...
@contextmanager
def throwaway_home(*, base: Path | None = None) -> Iterator[Path]: ...   # S19
def make_key(name: str) -> GpgRecord: ...        # gpg --batch --pinentry-mode loopback --passphrase "" --quick-generate-key "<name>" default default never, in a throwaway home; no passphrase (S18)
def add_user(work_tree: Path, record: GpgRecord, *, public: bytes | None = None) -> str: ...     # git-crypt add-gpg-user; the user is `record` (public None) or the given public key; returns the fingerprint
def users(work_tree: Path) -> list[str]: ...    # sorted fingerprints from .git-crypt/keys/default/0/<fingerprint>.gpg
@dataclass(frozen=True) class RotationReport: removed: str; remaining: tuple[str, ...]; rotated: bool
def remove_user(work_tree: Path, record: GpgRecord, fingerprint: str, *, rotate: bool = True) -> RotationReport: ...
def migrate(work_tree: Path, record: GpgRecord, symmetric_key: bytes, publics: Sequence[bytes] = ()) -> RotationReport: ...
def unlock(work_tree: Path, record: GpgRecord) -> None: ...      # the secret into a throwaway home from stdin; `git-crypt unlock` with no argument; the key is never written to a file
```

**The rotation, verified with the real tools (git-crypt 0.6.0, gpg 2.2.27, one `GNUPGHOME` per person) before it was frozen.** `remove_user(..., rotate=True)`:
1. **Refuse before any change** (`GpgError`, nothing written): the folder is no git work tree; `git status --porcelain` is not empty (uncommitted or staged changes); the repository is locked (`<name> is locked: unlock it first with genkey crypt-unlock`); `<fingerprint>` is not a user (`<fingerprint> is not a user of <name>`); no user would remain (`<name> would have no user: nothing changed`); a remaining user's public key is neither the record's own nor in `record.users` (`the public key of <fingerprint> is not held: give it with crypt-add-user --public-key FILE first`); no tmpfs.
2. `git rm -r -q .git-crypt/keys/default/0`: **every** user file, because `git-crypt add-gpg-user` silently skips a user whose file exists, so a left-in file stays encrypted to the old key.
3. Move `.git/git-crypt` aside (kept until the end), then `git-crypt init`: a new repository key and the filter reset.
4. `git-crypt add-gpg-user <fingerprint>` for each remaining user, in a throwaway home holding their public keys (it commits each file itself).
5. `git add --renormalize .`, then one commit `rotate the key and remove a user`. The working tree stays unlocked with the new key; any relock timer is unchanged.
6. On any failure after step 1: the old `.git/git-crypt` is put back, the index and tree are restored to the commit they were at, and the error is raised.

Verified outcome: a fresh clone unlocks for each remaining user and **not** for the removed one; the removed user, with their own key, still reads **old commits**. `rotate=False` does step 1's refusals and removes only that user's file, then one commit `remove a user`. `migrate`: unlock with `symmetric_key`, the same steps 2 to 5 with the users `record` plus each `publics` entry (no user removed), then the caller drops the symmetric key (`crypt_remove`); verified: the old symmetric key no longer unlocks the new head and the new user does.

**The commands:**

```
genkey gpg-create [REPO] --email E [--password-fd N] [--name OWNER/NAME]
genkey gpg-list --email E [--password-fd N]
genkey crypt-add-user REPO (--gpg KEYID | --public-key FILE) --email E [--password-fd N] [--name OWNER/NAME]
genkey crypt-remove-user REPO --gpg KEYID [--no-rotate] --email E [--password-fd N] [--name OWNER/NAME]
genkey crypt-migrate REPO [--public-key FILE ...] --email E [--password-fd N] [--name OWNER/NAME]
genkey crypt-users REPO --email E [--password-fd N] [--name OWNER/NAME]
genkey crypt-unlock / crypt-run REPO ...     # with no symmetric key in the crypt store but a record in the gpg file, unlock by the GPG key
```

`REPO` is a work tree, `.` by default; the name is `OWNER/NAME` from `origin` or `--name`, as the crypt commands. The master password is asked once (S6). `KEYID` is a key id or a fingerprint (hex, any case). Printed, to stdout:

```
gpg-create:       created a GPG key for <OWNER/NAME>
                  fingerprint <40 hex digits>
                  public key (give it to whoever adds you):
                  <the armored public key>
gpg-list:         <OWNER/NAME>  <fingerprint>  <YYYY-MM-DD>      (one line per repository; none: "no GPG key in this store")
crypt-add-user:   added <fingerprint> to <OWNER/NAME>
crypt-remove-user: removed <fingerprint> from <OWNER/NAME>
                  rotated the repository key: <n> user(s) remain, every file re-encrypted, committed
                  warning: <fingerprint> keeps anything it already read, and the old history stays readable with the old key: change the secrets inside
  --no-rotate:    removed <fingerprint> from <OWNER/NAME> (committed)
                  warning: --no-rotate revokes nothing already granted: the old key still opens the old history and every clone that holds it
crypt-migrate:    moved <OWNER/NAME> to GPG mode: new repository key, <n> user(s), committed
                  removed the symmetric key of <OWNER/NAME> from the crypt store
                  warning: the old key still opens the old history and any clone that holds it: change the secrets inside
crypt-users:      <fingerprint>            (one per user; <fingerprint>  (this store) for the key of this store; none: "no GPG user")
```

Refusals (exit 1, before any change): `<OWNER/NAME> already has a GPG key in this store: nothing made`; `<OWNER/NAME> is locked: unlock it first with genkey crypt-unlock`; `<fingerprint> is already a user of <OWNER/NAME>`; `no key <KEYID> for <OWNER/NAME> in this store: give --public-key FILE`; `the public key file holds no usable key`; `<OWNER/NAME> has no GPG key in this store: run genkey gpg-create first`; `<OWNER/NAME> holds no symmetric key in the crypt store: nothing to move`; the rotation refusals of step 1; `no tmpfs folder is available for a GPG key: nothing done`. Neither `--gpg` nor `--public-key` on `crypt-add-user` is a usage error (2). No line holds an address, an e-mail or a uid (S15); a fingerprint is printed, never a key byte.

**Judgements frozen at the G1 review (2026-12-22):**
- `GitCrypt.unlock_timed(work_tree, key, remain_minutes, *, unlocker=None, ...)` and `GitCrypt.run(work_tree, key, argv, *, unlocker=None, ...)` take an optional `unlocker: Callable[[Path], None]`; when given it replaces the symmetric `GitCrypt.unlock` and `key` is unused. The GPG path of a repository whose crypt store holds no symmetric key calls `unlock_timed(tree, b"", n, unlocker=lambda t: gpg.unlock(t, record))`; the relock, timer and S13 rules are unchanged.
- `add_user` on a repository git-crypt never touched runs `git-crypt init` first (`gpg-create` then `crypt-add-user` makes a GPG-mode repository); it calls `git-crypt add-gpg-user -n --trusted <fingerprint>` in a throwaway home and **makes one commit itself**, `add a user`, of `.git-crypt` alone, restoring the index and removing the file if that commit fails. It refuses a user already present.
- `migrate` leaves the repository **unlocked with the new key**; the CLI relocks it unless it was unlocked before the call.
- A rotation parks the old key in `.git/git-crypt.genkey-old` and removes it on success; **a leftover from a crash refuses the next rotation** with `an earlier rotation left git-crypt.genkey-old in .git: look at it first, nothing changed` (the old key is never lost). On failure the old `.git/git-crypt` is put back.
- The CLI reads a `--public-key FILE` itself, before the password, to give the `already a user` and `holds no usable key` refusals without running gpg: it takes the armored block (public only) or the binary packets, reads only the **first** packet (a version 4 primary public key, tag 6), computes the fingerprint as SHA-1 of `0x99`, the two-byte length and the body, and refuses a private key block or secret-key packet, a version 3 or 5 key, a partial or indeterminate length, an empty file and a file over 1 MiB (`the public key file holds no usable key`). The **engine re-checks with gpg** (exactly one usable key, not revoked, expired or disabled) before any change, so a file with subkeys or a second key is judged there.
- `gpg-create` asks the master password twice only when no store file exists (as `crypt-init`) and is the only command that accepts a folder with no `.git`; `crypt-add-user` skips the locked check when `.git-crypt` does not exist yet; the key-stays warning (S10) prints before a GPG unlock as before a symmetric one.
- The `where` wallet-copy list is `{ukey, crypt, id, gpg}` (it omitted `id` since 2.2.0).
- Test infrastructure, not public: `tests/test_tutorials.py` lists card `07_gpg_mode.md` in `CARDS`; `tests/conftest.py` fixtures are those of 2.5. Card 07 and `docs/secrets.md` say git-crypt 0.6 or later (verified with 0.6.0; the pixi environment has 0.8.0).

**Tests the frozen text implies:** the gpg file never opens as a UniversalKey, the crypt store, the index or an archive and the reverse; the archive, `where`, `identity list`, the clean-up and the wallet round trip keep it; the real `gpg` and `git-crypt` in temporary repositories, one scratch `GNUPGHOME` per person: add, remove with the rotation (a fresh clone unlocks for the remaining person only, the removed one reads old commits), `--no-rotate`, `crypt-migrate`, a failure in the middle of a rotation restores the old state, `crypt-unlock` by the GPG key, no `gpg-agent` and no throwaway folder left; no secret in any argument or environment value.

### 2.7 Temporary ssh keys (frozen 2026-12-23, ticket TempKeys, I1, I1b, I2, I3)

`genkey temp` makes ssh keys that **end**: one per name and repository, with an end date, taken back at once by `revoke` or at their end by `expire`, served to a
session by an ssh agent for a lifetime, so that the session never holds a private key in its home. A temporary key is **random**, belongs to no UniversalKey and is never in
the archive or the wallet. genkey holds no provider token and makes no network call: it **prints** the public half and the repository it is for, and the caller registers
it (D5). The word `--name` is a short opaque label (the shape of `check_label`: 1 to 16 lower case letters and digits, case-folded); genkey knows no meaning of a name, and no
word of a profile, a twin, an account rule or a login. Owner's answers: D1 `--name`; D2 default lifetime `12h`, longest `30d`; D3 the private key is plain, mode 0600 in a 0700
folder, no passphrase, a tmpfs advised and not required; D5 the caller registers the key; D6 ssh keys only; D7 `revoke` removes local files and says the public key stays registered;
**there is no built-in owner**: a bare repository name needs `--owner` or the environment value `GENKEY_TEMP_OWNER`. Release: `MINOR`. Exit status as §2.1. Nothing here needs
the master password or an e-mail.

**What the real run showed (2026-12-23; `ssh-keygen`, `ssh-agent`, `ssh-add`, `ssh` and a real `sshd` on `127.0.0.1`, an agent of our own, every process killed):**
`ssh-keygen -q -t ed25519 -N '' -C <comment> -f <file>` makes the key (0600) and its `.pub` (0644); `ssh-add -t <seconds> -` takes a private key from stdin (its name in the
agent is `(stdin)`), and `ssh-add -t <seconds> <file>` takes a file; **`ssh-add -d <key>.pub` removes by the public file** (status 1, `agent refused operation`, when the key is not held; status 2,
`Error connecting to agent`, when the agent is dead); `ssh-add -l` is status 0 with keys, 1 with `The agent has no identities.`, 2 with no agent; a unix socket path over **107 bytes** cannot be bound
(`too long for Unix domain socket`); a socket file left by a dead agent blocks `ssh-agent -a` (`Address already in use`); and with `IdentityFile <key.pub>`, `IdentitiesOnly yes` and
`IdentityAgent <socket>` ssh offers **only the key named**, taken from that agent, even when the agent also holds another key (a login with the right key succeeded, one with a key the server did
not know failed without the other being offered).

**I2, the layout and `meta.toml`** (the caller gives `--dir PATH`, required): `PATH` exists or its parent does; it is refused inside a git work tree (`<dir> sits inside a git work tree: nothing was written`);
an existing `PATH` readable by group or others is refused (`<dir> is readable by others: chmod 700 it`); a new one is made 0700.

```
PATH/<name>/<owner>/<repo>/key        ed25519 private key, mode 0600, no passphrase
PATH/<name>/<owner>/<repo>/key.pub    public key, mode 0644; comment temp-<name>-<owner>-<repo>
PATH/<name>/<owner>/<repo>/meta.toml  mode 0600; every folder above it 0700
PATH/<name>.sock, PATH/<name>.pid     the agent of the name (I3); .pid holds the process number, mode 0600
```
```toml
name = "ci"
repo = "org1/repo1"
provider = "github"
created = "2026-12-23T10:00:00Z"
expires = "2026-12-23T22:00:00Z"
serial = "a1b2c3d4"          # 8 random hex digits, so a key made again for one repository is another key
# added when the key is taken back (the file stays, it holds no secret):
# revoked = "2026-12-23T11:00:00Z"   or   expired = "2026-12-23T22:00:05Z"
```
A key made by hand in this layout, with these fields (`serial` and `revoked`/`expired` optional), is read by `list` and served by the agent. Unknown fields are ignored.

**I1, in the new `src/sshKeyGen/temp.py`** (L1; imports `keygen`, never the reverse; the clock and the runner are injected so no test sleeps or needs a real tool):

```python
LIFETIME_DEFAULT = timedelta(hours=12); LIFETIME_MAX = timedelta(days=30); LIFETIME_MIN = timedelta(minutes=1)
class TempError(KeyGenError): ...
Runner = Callable[..., subprocess.CompletedProcess]                 # subprocess.run's shape
@dataclass(frozen=True) class TempKey:
    name: str; owner: str; repo: str; provider: str; created: datetime; expires: datetime; serial: str
    folder: Path                                                    # PATH/<name>/<owner>/<repo>
    state: str                                                      # "live" | "expired" | "revoked"
    public: str = ""                                                # the public line, "" when the files are gone
    fingerprint: str = ""                                           # keygen.fingerprint(public), "" when gone
def parse_lifetime(text: str) -> timedelta: ...                     # ^[1-9][0-9]*[mhd]$, 1m to 30d; else TempError("the lifetime is 30m, 12h or 7d, from 1m to 30d")
def check_dir(path: Path, *, create: bool) -> Path: ...             # absolute; the refusals of I2; create=True makes a missing last folder 0700
def resolve_repos(repos: Sequence[str], owner: str) -> list[tuple[str, str]]: ...   # (owner, repo) pairs; a bare name with owner "" : TempError("the repository <name> has no owner: give --owner OWNER or write OWNER/NAME"); check_repo on each; duplicates refused
def alias(provider: str, name: str, owner: str, repo: str) -> str: ...               # f"{provider}-{name}-{owner}-{repo}".lower()
def create(directory: Path, name: str, repos: Sequence[str], lifetime: timedelta = LIFETIME_DEFAULT, *, provider: str = "github",
           owner: str = "", now: Callable[[], datetime], runner: Runner = subprocess.run, dry_run: bool = False) -> list[TempKey]: ...
def plan_create(...same arguments...) -> list[str]: ...             # the plain bash of a dry run, no file written
def list_keys(directory: Path, name: str | None = None, *, now: Callable[[], datetime]) -> list[TempKey]: ...   # sorted by (name, owner, repo); a folder with a bad meta.toml is skipped and said
def revoke(directory: Path, name: str, repos: Sequence[str] = (), *, owner: str = "", now, runner=subprocess.run, dry_run: bool = False) -> list[TempKey]: ...
def expire(directory: Path, *, now, runner=subprocess.run, dry_run: bool = False) -> list[TempKey]: ...
```

`create` refuses, before anything is written: a bad `name` (`check_label`), a provider not in `PLATFORMS`, a `directory` refused by `check_dir`, a socket path of `PATH/<name>.sock` over 100 bytes, a repository that already
has a live key under the name (`a key for <owner>/<repo> already exists under <name>: revoke it first`; a `revoked` or `expired` tombstone is replaced), two repositories that give one alias, a lifetime out of range, an `ssh-keygen` that fails
(`ssh-keygen failed: <first stderr line>`, the folder it made removed). It makes each folder 0700 and runs `ssh-keygen -q -t ed25519 -N '' -C temp-<name>-<owner>-<repo> -f <folder>/key` (nothing secret in the argument), then
`meta.toml`. `revoke` and `expire` first take each key out of its agent (I1b `take_out`), then remove `key` and `key.pub`, then add `revoked` or `expired` to `meta.toml`; a key already taken back is skipped. `expire` takes back
every key of every name under `directory` whose `expires` is not after `now()`.

**I1b, in the new `src/sshKeyGen/tempagent.py`** (L2; imports `keygen` and `temp`; runs `ssh-agent`, `ssh-add`, `ssh-keygen` through the injected runner; `SSH_AUTH_SOCK` of the caller is **never read**: every call sets its own):

```python
def socket_path(directory: Path, name: str) -> Path: ...    # PATH/<name>.sock ; TempError(f"the socket path would be {n} bytes: the limit is 100; use a shorter --dir") when over 100
def pid_path(directory: Path, name: str) -> Path: ...       # PATH/<name>.pid
def probe(directory: Path, name: str, *, runner=subprocess.run) -> str: ...      # "none" (no socket), "stale" (a socket, no answer: ssh-add -l status 2), "alive" (status 0 or 1)
def held(directory: Path, name: str, *, runner=subprocess.run) -> set[str]: ...  # fingerprints the live agent holds; set() otherwise
@dataclass(frozen=True) class ServeLine: status: str; key: TempKey; seconds: int = 0     # status "added" | "already held" | "expired"
@dataclass(frozen=True) class ServeReport: name: str; socket: Path; started: bool; lines: tuple[ServeLine, ...]
def serve(directory: Path, name: str, keys: Sequence[TempKey], lifetime: timedelta | None = None, *, now, runner=subprocess.run, dry_run: bool = False) -> ServeReport: ...
def take_out(directory: Path, name: str, key: TempKey, *, runner=subprocess.run) -> str: ...      # "removed" | "not held" | "no agent" | "agent stopped"
def stop_if_empty(directory: Path, name: str, *, runner=subprocess.run) -> bool: ...              # True when it stopped the agent
def config_lines(directory: Path, keys: Sequence[TempKey]) -> str: ...                            # I3
```

`serve`: refuses a socket path over 100 bytes before anything; `probe`; `stale` removes the socket and the pid file; `none` or `stale` starts `ssh-agent -a <socket> -s` and reads `SSH_AGENT_PID` from its output into `pid_path` (0600); `alive` is **reused** (no second agent). For each **live** key that the agent does not already
hold it runs `ssh-add -t <seconds> <folder>/key` with `SSH_AUTH_SOCK=<socket>`, `seconds = min(expires - now, lifetime)` (`--lifetime` shorter than the end date: the agent drops the key at the lifetime, the files stay, `temp agent` again serves it); an expired key is `expired` and not added. A socket
file that is not a socket is refused. `take_out`: `probe` says `none`: `no agent`; `stale`: remove the stale socket and pid file, `no agent`; `alive`: `ssh-add -d <folder>/key.pub` (status 0 `removed`, status 1 `not held`); any other failure **stops the agent** (`agent stopped`) so that a revoked key is never left served.
`stop_if_empty`: when `ssh-add -l` says no identities, `kill` (SIGTERM) the process in `pid_path` **only if** `/proc/<pid>/cmdline` holds `ssh-agent` and the socket path, remove the socket and pid file.

**I3, the `ssh_config` lines and the socket.** One block per repository, the alias `alias(provider, name, owner, repo)`, blocks in sorted order, separated by a blank line, in this exact form (`HostName` is `PLATFORMS[provider][0]`; paths absolute and quoted):

```
Host github-ci-org1-repo1
    HostName github.com
    User git
    IdentityFile "<PATH>/ci/org1/repo1/key.pub"
    IdentitiesOnly yes
    IdentityAgent "<PATH>/ci.sock"
```

**The commands:**

```
genkey temp create --name N --repo R [--repo R ...] [--owner OWNER] [--provider github|gitlab|codeberg] [--lifetime T] --dir PATH [--dry-run]
genkey temp list [--name N] --dir PATH [--json]
genkey temp revoke --name N [--repo R ...] [--owner OWNER] --dir PATH [--dry-run]
genkey temp expire --dir PATH [--dry-run]
genkey temp agent --name N [--name M ...] --dir PATH [--lifetime T] [--ssh-config FILE] [--dry-run]
```

`temp` is a group with a required second word (usage error 2 otherwise); `--name`, `--repo` and `--dir` are required where shown (usage error 2); `--owner` defaults to the environment value `GENKEY_TEMP_OWNER`; `--lifetime` defaults to `12h` for `create` and to none for `agent`.

**Printed lines** (stdout; none holds an e-mail, an address or a private key byte; S15):

```
create, per key:
  <owner>/<repo> on <provider>: <folder>
  public key: <the public line>
  register it as a READ-ONLY deploy key at <DEPLOY_URLS[provider] with the repository>; it ends <expires>
  and once at the end, to stderr when --dir is not on a tmpfs:
  advice: <dir> is not on a tmpfs: a key there is a plain file until it ends or is revoked
list (tab separated, one header line):
  NAME<TAB>REPOSITORY<TAB>FINGERPRINT<TAB>ENDS<TAB>STATE<TAB>AGENT
  ci<TAB>org1/repo1<TAB>SHA256:...<TAB>2026-12-23T22:00:00Z<TAB>live<TAB>serving
  (STATE live | expired | revoked; AGENT serving | idle | no agent, "-" for a key taken back; nothing to list: "no temporary key here")
  --json: a list of objects with the keys name, repo, provider, fingerprint, created, expires, serial, state, agent, sorted by name then repo, keys sorted
revoke / expire, per key:
  revoked <owner>/<repo> of <name>            |  expired <owner>/<repo> of <name> (ended <expires>)
  taken out of the agent of <name>             (only when the agent held it)
  stopped the agent of <name>: no key is left  (only when it stopped it)
  and once at the end:
  warning: the public key stays registered at <provider> until you remove it there
  (nothing to take back: "no temporary key to revoke" / "no temporary key has expired")
agent, per name:
  SSH_AUTH_SOCK=<socket>
  agent of <name>: started | reused
  added <owner>/<repo> until <ends> (<seconds> seconds) | already held <owner>/<repo> | expired <owner>/<repo>: not added
  then the ssh_config lines (I3), or "ssh_config lines written to <FILE>" with --ssh-config
```

**Refusals** (exit 1, before any write, as a `TempError`): the ones named above plus `the key folder of <name> does not exist: nothing to serve` (`agent`, `revoke`), `<FILE> is ~/.ssh/config: genkey never writes there`, `<FILE> sits inside a git work tree`, and `the name <name> has no live key`.

**`--dry-run`** writes and starts nothing and prints **plain bash** that, run by hand, gives the same layout and effects, one command per line (`create`: `mkdir -p -m 700 ...`, `ssh-keygen -q -t ed25519 -N '' -C ... -f ...`, `cat > <meta.toml> <<'EOF' ... EOF`, `chmod 600 ...`; `agent`: `ssh-agent -a <socket>`, `SSH_AUTH_SOCK=<socket> ssh-add -t <seconds> <key>`; `revoke` and `expire`: `SSH_AUTH_SOCK=<socket> ssh-add -d <key>.pub`, `rm -f <key> <key>.pub`). The plan is computed with the same clock and checks as the real run.

**Judgements frozen at the G1 review (2026-12-23):**
- `temp.py` also exports `OWNER_ENV = "GENKEY_TEMP_OWNER"` and `SOCKET_LIMIT = 100`; `list_keys`, `revoke` and `expire` take an optional `notes: list[str] | None` that collects what was skipped or said; `plan_revoke` and `plan_expire` return the plain bash of a dry run; `revoke` and `expire` take an `agent` seam (the module that runs the agent) for tests. The environment value is read **only** in `temp.py`.
- `check_dir` refuses a folder with **any** group or other permission bit (mask `0o077`), not only read: `<dir> is readable by others: chmod 700 it`.
- An existing `key` or `key.pub` blocks `create` for that repository **even past its end date**, until the key is revoked or expired (a tombstone with no key files is replaced). A failing `ssh-keygen` removes everything that call made, including the earlier keys of the same call.
- `revoke` with `--repo` and no live key for it raises (`the name <name> has no live key`); without `--repo` it returns `[]` and the CLI prints `no temporary key to revoke`.
- `list_keys` skips, and says so in `notes`, a folder whose `meta.toml` disagrees with its path (`name`, `repo`, `provider`) or cannot be read.
- The dry-run bash makes **every parent** 0700 (`mkdir -p -m 700` once per level).
- `serve` reports a key that is not live (expired, revoked) as status `expired` (`expired <owner>/<repo>: not added`); the three statuses stay. **When no key is live it starts no agent and creates no socket or pid file** (`started` is False, one `expired` line per key); a stale socket and pid file are removed only when an agent is about to start. `stop_if_empty` returns True only when it actually signalled the agent. With `dry_run=True` `serve` still runs the read-only `ssh-add -l` probe on its own socket.
- The dry-run bash of `agent` is built in `cli.py` from the `ServeReport` (`ssh-agent -a <socket>` when it would start, then one `ssh-add -t` per key it would add). The AGENT column of `list` uses `probe` and `held` on genkey's own socket only.
- `--ssh-config FILE` is **overwritten** on every run (a refresh), written 0600 atomically through a temporary file opened with `O_EXCL|O_NOFOLLOW` (a planted link is removed first), and a FILE that is a symbolic link is refused (`<FILE> is a symbolic link: nothing was written`) before any agent starts.
- The tmpfs advice is printed by the CLI (`create`) through `secret.is_tmpfs`, to stderr.
- (extended by §2.9) The S24 vocabulary test greps `temp.py`, `tempagent.py`, `docs/temp-keys.md` and `TUTOS/*temp*.md` (the card `08_temp_keys.md`) for the four banned words; the ssh_config keyword `User` is no banned word. The tests start real `ssh-agent` processes in short folders under `/tmp` or `$XDG_RUNTIME_DIR` (never the caller's own agent), and kill each by the pid in its pid file whatever the test did.

**Tests the frozen text implies:** the refusals; a fixed clock for every date; a fake runner for `temp.py`; for `tempagent.py` and the end-to-end test the **real** `ssh-agent`, `ssh-keygen`, `ssh-add` and `ssh -F <config> -G <alias>` in a temporary folder with `SSH_AUTH_SOCK` unset, every agent started killed by its pid at the end of the test (no agent, socket or folder left); `ssh -G` names that repository's key only; after `revoke` or `expire` `ssh-add -l` against the socket no longer shows the key, an agent with no key is stopped; a second `agent` run reuses the agent; a stale socket is replaced; a hand-made key is listed and served; the dry run's bash is run by the test and gives the same layout; a grep of `temp.py`, `tempagent.py`, `docs/temp-keys.md` and the card finds no word of a profile, a twin, an account rule or a login.

### 2.8 The typed git-crypt refusal and the leftover archive (frozen 2026-12-23, ticket FinalCleanup, F1 to F3)

Owner's answers: D1 the typed flag is set from a table of git-crypt's refusal texts, in one place; D2 the option is `--archive-in-wallet FILE`; D3 a leftover backup archive found by the walk, with no option, is **kept and said** (it was removed as a
sealed-file copy until 2.5.0, which could destroy the only backup); D4 an erased archive counts in `hidden keys found`, one per file; D5 the archive must open with the master password before it is erased; D6 release `MINOR` (2.6.0). A2 (the wallet
names are imported directly in `__init__.py`, with no `try/except ImportError`) and A3 (the sentence on the word identity, in §2.4 A6 and `docs/secrets.md`) are not interfaces and need no freeze beyond this line. Exit status as §2.1 and §2.3.

**What the real tools said (2026-12-23; git-crypt 0.6.0 and 0.8.0, in temporary repositories, `HOME` and `GNUPGHOME` in a temporary folder; the two versions gave the same texts and the same status, 1, for every refusal):**
`git-crypt unlock -` **reads the key from standard input in both versions** (a good key: status 0), so no installed version needs the file fallback of S10. The refusals, on stderr:

| Case | Text (stderr) | `stdin_unsupported` |
|---|---|---|
| standard input closed | `git-crypt: I/O error: basic_filebuf::underflow error reading the file: Bad file descriptor` | **true** |
| standard input a directory | `git-crypt: I/O error: basic_filebuf::underflow error reading the file: Is a directory` | **true** |
| a git-crypt that does not take `-` as standard input (not installed here; the tool's text for an unreadable key file, naming `-`) | `Error: -: unable to read key file` | **true** |
| garbage or empty input | `Error: -: not a valid git-crypt key file` (then two lines about `migrate-key`) | false |
| a key of another repository | `git-crypt: error: encrypted file has been tampered with!`, then `Error: 'git checkout' failed` and `git-crypt has been set up but existing encrypted files have not been decrypted` | false |
| a repository with uncommitted changes | `Error: Working directory not clean.` | false |
| a repository with no GPG user for you, no key given | `Error: no GPG secret key available to unlock this repository.` | false |

(After a wrong key the tool leaves the filter set up and the file deleted from the work tree: a caller that unlocked must still lock again, as `adopt_from_wallet` does.)

**F1, in `gitcrypt.py`** (L1; the class and the one table, nothing else in the package matches a word of an error text):

```python
class GitCryptError(KeyGenError):
    stdin_unsupported: bool                                   # False unless the tool said it cannot read the key from standard input
    def __init__(self, message: str = "", *, stdin_unsupported: bool = False) -> None: ...   # the flag survives `raise ... from`

STDIN_REFUSALS: tuple[str, ...] = (
    "-: unable to read key file",
    "I/O error: basic_filebuf::underflow error reading the file",
)
def _is_stdin_refusal(stderr: str) -> bool: ...   # True when any entry of STDIN_REFUSALS is in the full stderr text (case sensitive, before any truncation)
```

`_run` sets `stdin_unsupported=_is_stdin_refusal(<full stderr>)` **only** for the command `git-crypt unlock -` and only for a non-zero status; every other command, and every other failure of that one, leaves it `False`. `secret._unlock` takes the tmpfs
fallback of S10 **if and only if** `exc.stdin_unsupported`, and re-raises otherwise; it reads no text.

**F2, in `cleanup/report.py` and `cleanup/files.py`** (L3; `cleanup/` imports `keygen` and `gitcrypt`, never `archive`):

```python
@dataclass(frozen=True)
class CleanOptions:                                           # existing fields unchanged
    archives: tuple[Path, ...] = ()                           # the files named with --archive-in-wallet
    check_archive: Callable[[Path], str] | None = None        # "" when the file opens as an archive with the requester's master password, else a short reason; None under --dry-run

files.ARCHIVE_SUFFIX = ".bck.ukey"
files.ARCHIVE_KIND = "backup archive"
files.ARCHIVE_KEPT_DETAIL = "backup archive: not touched (name it with --archive-in-wallet once it is in your wallet)"
files.ARCHIVE_UNOPENED_DETAIL = "backup archive: not opened by this master password: kept"
files.ARCHIVE_PLAN_DETAIL = "a real run opens it with your master password first"
```

- `key_kind(path)` returns `ARCHIVE_KIND` for a regular file whose name ends `ARCHIVE_SUFFIX`, before the `.ukey` name test. The walk (place 4) turns such a file into **one `kept` item**, `key` false, `kind` `ARCHIVE_KIND`, detail `ARCHIVE_KEPT_DETAIL`, never counted in `hidden keys found` nor in the confirmation, never overwritten, with or without `--full`; one in a proper place or the wallet is treated as before.
- Each path of `options.archives` is judged like a `--file` (a regular file, not a symbolic link, parent resolved with `realpath`, under home, `/tmp` or the runtime folder else `could-not` / `outside this home`, not a proper place or the wallet, not tracked by git or one whose tracking it cannot tell) **and** its name must end `ARCHIVE_SUFFIX`
  (else `could-not`, detail `not a backup archive: its name must end .bck.ukey`). Then: with `check_archive` **None** (`--dry-run`) the item is `would-clean`, `key` true, kind `ARCHIVE_KIND`, detail `ARCHIVE_PLAN_DETAIL`; with a `check_archive` the planning pass and the real pass call it:
  a non-empty answer makes a `kept` item, `key` false, detail `ARCHIVE_UNOPENED_DETAIL` (the reason is never printed); an empty answer makes `would-clean` and, in the real pass, an erase like any key file (overwritten once, then unlinked), `key` true, **counted as one hidden key**.
- **`--file PATH` never erases a backup archive**: a `--file` that names a `*.bck.ukey` gives the same `kept` item (`ARCHIVE_KEPT_DETAIL`), because the old name rule would otherwise erase it; only `--archive-in-wallet` does, after the archive opens (frozen at the G1 review, 2026-12-23).
- `CleanOptions` exists in `cleanup/__init__.py` (the one the package exports and `cli` builds) and, as an unused twin, in `cleanup/report.py`; both carry `archives` and `check_archive` (the twin may be removed in a later patch).
- The confirmation gains, after its first line and before the `--full` line, `<A> backup archive(s) you say are in your wallet`, only when `<A>` (the `would-clean` items of kind `ARCHIVE_KIND`) is not zero; `<K>` no longer counts those items; `<N>` counts them. The `not promised` block, the two last lines and every other option and text are unchanged; the wallet is never touched or asked.

**F3, in `cli.py`** (L2, the only owner of `cli.py` and `__init__.py`):

```
genkey local-memory-clean-up [... existing options ...] [--archive-in-wallet FILE]...
--archive-in-wallet FILE   a leftover backup archive (<TS>-<uid>.bck.ukey) that you say is in your wallet: a real clean opens it with your master
                           password and, if it opens, erases it; genkey never asks the wallet. Without this option an archive is kept. Repeatable.
```

`--archive-in-wallet` with `--explore` is a usage error (2): `--archive-in-wallet goes with a real clean or --dry-run, not --explore`. `_check_requester(args) -> str | None` keeps its signature and, when it accepts, leaves the opened `KeyGen` in `args.requester_kg` (never printed or logged); `cli` builds
`check_archive(path) -> str` from it (reads the file, at most 256 MiB, and calls `archive.archive_info(kg, sealed)`; `""` when it returns, else the first line of the `ArchiveError`) and passes it, with the `Path`s of the option, in `CleanOptions`. Without a real clean `check_archive` is `None`.
Printed lines hold no e-mail beside a uid (S15) and no path (a path only under `--dry-run`, as for every key file).

**Tests the frozen text implies:** `secret._unlock` takes the fallback exactly when the flag is true: a fake runner whose text for a wrong key holds the word `stdin` does **not**; one with each `STDIN_REFUSALS` text does; the real tool shows `false` for a wrong key and for garbage, and `true` for a closed standard input (`unlock -` run with `<&-`); an archive made by `bck-up create --out` is kept by a real clean without the option; with the option and the right master password it is erased and counted, and with a wrong password, another person's archive, a file that is no archive, a link, a git-tracked file, a path in the store or outside home it is kept or refused and nothing is removed; `--explore` with the option is 2; `--dry-run` asks no password and plans it; a runner that fails on any `bw` proves the wallet is never called; the two last lines are unchanged.

### 2.9 Temporary GPG keys (frozen 2026-12-23, ticket TempGpgKeys, T1, T2, T3)

`genkey temp create --kind gpg` makes a GPG key for a name and one repository that ends, as `--kind ssh` (the default; every 2.7 command line keeps its meaning) makes an ssh key. A person or account unlocks a git-crypt repository **that is in GPG mode and
already lists the key as a user** with `genkey temp unlock` or `temp run`; no master password, no e-mail, no crypt store. Owner's answers: D1 `--kind gpg|ssh`, default `ssh`; D2 the secret rests in a 0600 file `secret.gpg` in the temp layout, never in `<uid>.gpg.ukey`,
the UniversalKey, the archive or the wallet; D3 no passphrase, and the key's own expiry equals the lifetime; D4 both `temp unlock` and `temp run`; D5 `expire` removes the secret and prints the exact `crypt-remove-user` command and never touches a repository;
D6 `list` gets a KIND column appended and a `kind` key in `--json`; D7 the relock follows S13 and is capped at the key's end date; D8 `MINOR`. Everything of §2.7 holds (the `--dir` rules, the lifetime of 1 minute to 30 days with 12 hours by default, no built-in owner, `--name` an opaque label,
no network call, `--dry-run` printing plain bash, S21 to S24); this section only adds. The vocabulary is person or account, repository and name.

**What the real tools showed (2026-12-23; gpg 2.2.27; git-crypt 0.6.0 and 0.8.0, which agreed on every point; temporary folders, `HOME` and `GNUPGHOME` of the test, every `gpg-agent` stopped by its own home):**
1. `gpg --batch --pinentry-mode loopback --passphrase '' --quick-generate-key "temp-ci-org1-repo1" default default seconds=<n>` gives the **primary key** an end date of creation time plus `n` seconds (`--with-colons` field 7 holds the epoch); the encryption subkey has none.
2. `git-crypt add-gpg-user` **refuses an ended key** and writes nothing: `gpg: <keyid>: skipped: Unusable public key`, `gpg: [stdin]: encryption failed: Unusable public key`, `git-crypt: GPG error: Failed to encrypt`.
3. A secret key exported with `gpg --export-secret-keys` and imported **from stdin** into a fresh throwaway home unlocks a repository with `git-crypt unlock` (no argument), the folder being a plain temporary one. (An export redirected by the shell is mode 0644 under a normal `umask`: genkey writes `secret.gpg` 0600 from the first byte.)
4. **An ended secret key still unlocks a repository it was added to before its end**, with git-crypt 0.6.0 and 0.8.0: gpg lists it as expired (`validity e`) and still decrypts. The end date therefore refuses **only a new `add-gpg-user`**. **The refusal to unlock an ended key is genkey's own**, taken from `meta.toml` (`temp unlock` and `temp run`), and a copy of the secret made before the end keeps working outside genkey until the user's file is removed **and the key rotated**.
5. After `crypt-remove-user` (the verified rotation of §2.6): a fresh clone is **not** unlocked by the ended key (`Error: no GPG secret key available to unlock this repository.`) and **is** by a user that remains; but a checkout of the commit **before** the rotation is still read with the ended key (`hello`): the old history stays readable.

**I2, the layout and `meta.toml` for a GPG key** (the ssh files of the same repository stay where §2.7 puts them; `<folder>` is `<dir>/<name>/<owner>/<repo>`):

```
<folder>/gpg/secret.gpg    the exported secret key, binary, mode 0600, no passphrase
<folder>/gpg/public.gpg    the exported public key, ASCII armor, mode 0644
<folder>/gpg/meta.toml     mode 0600
```
```toml
name = "ci"
repo = "org1/repo1"
provider = "github"
kind = "gpg"
fingerprint = "<40 upper-case hex digits>"
created = "2026-12-23T10:00:00Z"
expires = "2026-12-23T22:00:00Z"
serial = "a1b2c3d4"
# added when the key is taken back, as for ssh keys: revoked = "<iso>"  or  expired = "<iso>"   (the file stays; the two key files are removed)
```
`meta.toml` of `<folder>` (no `kind`, or `kind = "ssh"`) is the ssh key's, as in §2.7. `expires` is authoritative; the key's own gpg expiry (`seconds=<lifetime>`) is gpg's second-level counterpart and **advisory** (finding 4). Depth tells the kinds apart: an ssh folder is `<name>/<owner>/<repo>`, a gpg folder `<name>/<owner>/<repo>/gpg`.

**T1, `temp.py` (L1; the 2.7 interface plus):**

```python
KINDS = ("ssh", "gpg")
@dataclass(frozen=True) class TempKey:      # 2.7's fields plus
    kind: str = "ssh"                       # "ssh" | "gpg"; for "gpg": folder = <name>/<owner>/<repo>/gpg, public = the armored public key, fingerprint = 40 hex digits (no "SHA256:")
def check_kind(kind: str) -> str: ...        # TempError("the kind is ssh or gpg") otherwise
def create(directory, name, repos, lifetime=LIFETIME_DEFAULT, *, provider="github", owner="", kind="ssh", now, runner=subprocess.run, dry_run=False, gpg=None) -> list[TempKey]
def plan_create(... same, including kind) -> list[str]
def list_keys(directory, name=None, *, now, notes=None) -> list[TempKey]      # both kinds, sorted by (name, owner, repo, kind)
def revoke(directory, name, repos=(), *, owner="", kind="", now, runner=..., dry_run=False, agent=None, notes=None) -> list[TempKey]   # kind "" takes back both kinds
def expire(directory, *, now, runner=..., dry_run=False, agent=None, notes=None) -> list[TempKey]
```
`create(kind="gpg")` asks `tempgpg.make_temp_key` (through the `gpg` seam) for `(secret, public, fingerprint)` **before any write**, then makes the folders 0700 (every level), writes `secret.gpg` 0600, `public.gpg`, `meta.toml`; it refuses, before any write: the refusals of §2.7 that apply (a bad name, provider, `--dir`, lifetime, a bare repository with no owner, a repository that already has a live **gpg** key under the name), and `no tmpfs folder is available for a GPG key: nothing done`;
the socket-path limit of §2.7 applies to ssh keys only. A failing `gpg` removes everything that call made. An ssh key and a gpg key of one repository may coexist under a name. `revoke` and `expire` of a **gpg** key: there is no agent to leave; remove `secret.gpg` and `public.gpg`, add `revoked` or `expired` to its `meta.toml`; they never touch a repository.

**The dry-run bash for a gpg key** (plain, each line runnable by hand; the user-id is the key spec):

```
mkdir -p -m 700 <dir> <dir>/<name> <dir>/<name>/<owner> <dir>/<name>/<owner>/<repo> <dir>/<name>/<owner>/<repo>/gpg
GNUPGHOME=$(mktemp -d -p /dev/shm genkey-gpg-XXXXXX); echo 'trust-model always' > "$GNUPGHOME/gpg.conf"
GNUPGHOME="$GNUPGHOME" gpg --batch --pinentry-mode loopback --passphrase '' --quick-generate-key 'temp-<name>-<owner>-<repo>' default default seconds=<lifetime in seconds>
umask 077; GNUPGHOME="$GNUPGHOME" gpg --batch --pinentry-mode loopback --passphrase '' --export-secret-keys 'temp-<name>-<owner>-<repo>' > <folder>/gpg/secret.gpg
GNUPGHOME="$GNUPGHOME" gpg --batch --armor --export 'temp-<name>-<owner>-<repo>' > <folder>/gpg/public.gpg; chmod 644 <folder>/gpg/public.gpg
cat > <folder>/gpg/meta.toml <<'EOF' ... EOF; chmod 600 <folder>/gpg/meta.toml        # the heredoc stays quoted, so its fingerprint line is the literal placeholder: fingerprint = "<the 40 upper hex digits of the key>" (frozen, ticket TempGpgKeys review); the real value is the fpr line of gpg --list-keys --with-colons
GNUPGHOME="$GNUPGHOME" gpgconf --kill gpg-agent; rm -rf "$GNUPGHOME"
```

**T2, `tempgpg.py` (L2; imports `keygen`, `gitcrypt`, `gpg`, `temp`; built on `gpg.throwaway_home`, S19):**

```python
def make_temp_key(name: str, owner: str, repo: str, lifetime: timedelta, *, runner=subprocess.run, base: Path | None = None) -> tuple[bytes, bytes, str]: ...
    # in a throwaway home: gpg --quick-generate-key "temp-<name>-<owner>-<repo>" default default seconds=<int lifetime>, no passphrase; returns (secret binary, public ASCII armor, fingerprint 40 upper hex); TempError(NO_TMPFS) with no tmpfs
def unlock(work_tree: Path, key: TempKey, *, now: Callable[[], datetime], runner=subprocess.run) -> None: ...
def run(work_tree: Path, key: TempKey, argv: Sequence[str], *, now, remain: int | None = None, runner=subprocess.run) -> int: ...
```
`unlock` refuses before any change: a `key` that is not gpg, a work tree that is not a git work tree, `now() >= key.expires` (`<owner>/<repo> key of <name> ended <expires>: nothing unlocked`), a repository already unlocked, `key.fingerprint` not in `gpg.users(work_tree)` (`<fingerprint> is not a user of <owner>/<repo>: ask the repository's admin to run genkey crypt-add-user REPO --public-key <folder>/public.gpg`), no tmpfs. It then reads `secret.gpg`, imports it **from stdin only** into a throwaway home, runs `git-crypt unlock` with no argument (`GNUPGHOME` set, a path and no secret), and leaves nothing: the agent stopped, the folder overwritten and removed whatever happens.
`run` is `GitCrypt.run(work_tree, b"", argv, unlocker=lambda t: unlock(t, key, ...))` (S13: relock in a `finally`, a repository found unlocked left as found, the command's exit status, 126, 127 and `128+s`, `command not found: <argv[0]>`). Both are the ones of §2.6: `GitCrypt.unlock_timed(..., unlocker=...)` gives the relock.

**T3, the commands, the end date and the relock cap**

```
genkey temp create --name N --repo R [--repo R ...] [--owner OWNER] [--provider github|gitlab|codeberg] [--kind ssh|gpg] [--lifetime T] --dir PATH [--dry-run]
genkey temp unlock [REPO] --name N [--repo R] [--owner OWNER] --dir PATH [--remain MINUTES] [--dry-run]
genkey temp run [REPO] --name N [--repo R] [--owner OWNER] --dir PATH [--dry-run] -- COMMAND [ARG ...]
genkey temp revoke --name N [--repo R ...] [--owner OWNER] [--kind ssh|gpg] --dir PATH [--dry-run]      (no --kind: both kinds)
genkey temp list / expire / agent                                                                          (as §2.7; list gains a column, agent serves ssh keys only)
```
`REPO` is the work tree (`.` by default); the key is the live **gpg** key of `--name` for the repository `--repo` (`OWNER/NAME` or a bare name with `--owner` or `GENKEY_TEMP_OWNER`; default: the repository named by `origin`, as `GitCrypt.repo_name`). `--kind` defaults to `ssh` on `create` only. `temp agent` with only gpg keys under the name: `the name <name> has no live ssh key`.
**The relock cap:** `minutes = min(remain, floor(seconds left to expires / 60))` with `remain` = `--remain`, or `DEFAULT_REMAIN` (5) when absent, and at most `MAX_REMAIN`; **below 1 minute left** `temp unlock` and `temp run` refuse (`<name> key of <owner>/<repo> ends in less than a minute: nothing unlocked`). `temp run` sets the fallback timer of `crypt-run` (60 minutes) **capped the same way**, and cancels it under the same rule.
`--dry-run` of `unlock` and `run` writes and starts nothing and prints plain bash (`GNUPGHOME=$(mktemp -d -p /dev/shm genkey-gpg-XXXXXX)`, `GNUPGHOME=... gpg --batch --import < <folder>/gpg/secret.gpg`, `cd REPO && GNUPGHOME=... git-crypt unlock`, `gpgconf --kill gpg-agent`, `rm -rf`; for `run` the command and the `git-crypt lock`).

**Printed lines** (stdout unless said; none holds an e-mail, an address or a key byte of a secret; S15):

```
create --kind gpg, per key:
  <owner>/<repo> on <provider>: <folder>  (gpg key)
  fingerprint <40 hex digits>
  public key (give it to whoever adds it to the repository):
  <the armored public key>
  it ends <expires>; to add it, on the repository: genkey crypt-add-user REPO --public-key <folder>/gpg/public.gpg
  (stderr, once, when --dir is not on a tmpfs: the advice line of 2.7)
list: one more column at the end, KIND (ssh|gpg); FINGERPRINT is the 40 hex digits for a gpg key; AGENT is "-" for a gpg key; --json adds "kind" (keys sorted)
revoke / expire, per gpg key:
  revoked <owner>/<repo> of <name> (gpg key)        |   expired <owner>/<repo> of <name> (gpg key) (ended <expires>)
  and for each gpg key, before the end of the output:
  warning: <fingerprint> is still a user of <owner>/<repo> until the repository's admin runs genkey crypt-remove-user REPO --gpg <fingerprint>: a copy of its secret still unlocks until then, it keeps what it already read and the old history stays readable
  (the warning of the ssh keys, "the public key stays registered at <provider> ...", is unchanged and printed once when an ssh key was taken back)
temp unlock:
  unlocked <owner>/<repo> with the temporary key of <name>
  relock: <HH:MM:SS> (in <N> minutes, by systemd timer|background helper)        (as crypt-unlock; "relock: replaced the earlier timer; ..." when it replaced one)
  relock capped at the end date of the key: <HH:MM:SS>                            (only when the cap shortened --remain or the default)
  (stderr, first: warning: the git-crypt key stays in .git/git-crypt/ of this repository until it relocks at <HH:MM:SS> or until genkey crypt-lock)
temp run: the command's own output and status; stderr "note: <owner>/<repo> was already unlocked: left unlocked" when found open; no extra line otherwise
```

**Refusals** (exit 1, before any change, as a `TempError`): those of `unlock` above; `the name <name> has no live gpg key for <owner>/<repo>`; `the repository <name> has no owner: give --owner OWNER or write OWNER/NAME`; `<dir> is not a git work tree` for `REPO`; `no tmpfs folder is available for a GPG key: nothing done`; `the kind is ssh or gpg`; `temp run` with no command after `--` is a usage error (2).

**Tests the frozen text implies:** fixed clock and fake runner for `temp.py`; the **real** `gpg` and `git-crypt` in temporary repositories for `tempgpg.py` and the end-to-end test, one scratch `GNUPGHOME` per person, `HOME` and the store of the test in the test's own folders, every `gpg-agent` stopped, no throwaway folder left; `temp unlock` refuses an ended key although the ended key would still unlock (finding 4 is the reason: the test proves it with a hand-made `secret.gpg`); a user added before the end unlocks, one added after the end is refused by `add-gpg-user`; `expire` prints the warning and the exact command; after `crypt-remove-user` the ended key cannot unlock a fresh clone but reads the old commit; the relock is capped (a key with 10 minutes left and `--remain 60` relocks in at most 10, and says so; under a minute is refused); `list` shows both kinds (the KIND column last, `kind` in `--json`); the grep of S24 covers `temp.py`, `tempagent.py`, `tempgpg.py`, `docs/temp-keys.md` and `TUTOS/*temp*.md`; an ssh test of 2.7 passes unchanged.

## 3. The compatibility contract with atCGS

A change to any of these is a `MAJOR` of sshKeyGen and of atCGS together.

| # | Rule |
|---|---|
| C1 | `derive(login, password, profile)` returns atCGS's IDSEED: salt `atCGS/id/v1/<profile>/<login>`, the same Argon2id costs, NFC normalisation |
| C2 | The KDF profiles are `real` and `test`, with atCGS's costs; `ATCGS_KDF_PROFILE` is honoured |
| C3 | Every other secret is `HKDF(IDSEED, info = "gk/<purpose>/v1/…")`; the purposes include `passphrase`, `ssh`, `crypt` (the crypt store's own) and `backup` (the archive's own, `gk/backup/v1`, 2026-12-22) `index` (the index file's own, `gk/index/v1`) and `gpg` (the GPG file's own, `gk/gpg/v1`): atCGS never derives or opens the last four; adding a purpose is no `MAJOR` |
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
| S10 | A git-crypt key leaves the crypt store only on `git-crypt`'s stdin; if git-crypt cannot read stdin, in a 0600 file in a fresh 0700 directory, removed whatever happens. It is in no argument, environment value, log line, exception text or file left behind. An unlocked repository holds the key in `.git/git-crypt/keys/default` until `genkey crypt-lock`, and a session on a host ends with it. `crypt-unlock` warns, before it runs, that the key stays there until `crypt-lock` (always: genkey cannot know whose machine it is; the relock is S13) |
| S11 | `local-memory-clean-up` (§2.3) removes nothing outside the places of its list; never follows a symbolic link; never removes a file tracked by git or one whose tracking it cannot tell; resolves a `--file` parent with `realpath` and works on that path; walks only the real home, `/tmp` and the runtime folder (the last two for the user's own files only) and never locks outside the real home; runs no program named by a repository's config (a `--repo` or `crypt-lock` repository whose local config has a filter other than git-crypt's own, `core.fsmonitor`, a hooks path, `core.sshCommand`, pager, editor, askPass, `diff.external`, a textconv, a credential helper, an alias or an include is skipped, `its git configuration runs a program (filter): not locked`, read with `git config --local --null --list` before any `git status` or lock); never overwrites a file with several names; prints every filesystem text through `safe_text`; never touches a proper place or the wallet's data; removes by default no private key but an ssh key (OpenSSH, or a PEM RSA, EC or DSA key named `id_*` or with a `.pub` beside it), a git-crypt key or a sealed-file copy (**a backup archive `*.bck.ukey` is no sealed-file copy: it is `kept`, uncounted, `backup archive: not touched (name it with --archive-in-wallet once it is in your wallet)`, and erased only when named with `--archive-in-wallet` and opened by the master password, §2.8**), any other private key being kept, uncounted and pathless outside `--dry-run`, and removed only when named with `--file`; never removes a clipboard manager history outside the real home; empties a whole shell history file only with `--full`; prints no secret (key content, a history line unmasked, a clipboard's text) and no path of a key file except under `--dry-run`; asks nothing for `--explore` and `--dry-run`, and for a real clean only the master password, read with `getpass` or `--password-fd` and checked by opening this machine's UniversalKey, never in an argument; puts no clipboard text or history line in an argument; and with `--dry-run` or `--explore` changes nothing (tested by comparing the tree before and after) |
| S12 | `bck-up create`, `bck-up load`, `wallet push` and `wallet pull` (§2.4) send and restore **sealed files only** (`<uid>.ukey`, `<uid>.crypt.ukey` and any sealed kind added later), packed in one archive sealed again under the main identity (`gk/backup/v1`), never the master password, a passphrase, a plain key, `~/.ssh/config` or a `.bak`; genkey holds no secret of the wallet: the `bw` session is the one the tool already has open (`BW_SESSION`, inherited unchanged, never asked, stored, printed, set or put in an argument, so S6 is kept); sealed bytes reach `bw` only through a 0600 file in a fresh 0700 `tempfile.mkdtemp` folder (under `~/snap/bw/common/` for a snap `bw`) removed whatever happens, never in an argument, a log line, an exception text or a file left behind; `create` opens the main UniversalKey with the e-mail and password **before** any `bw` call or file, so a typo seals nothing; a store file the main password does not open is packed only when another `--email` opens it; `load` checks the whole archive (opens, the members only sealed-file names, no path, link, second copy or extra member, the own identity's files open) **before the first write**, writes each file atomically 0600 in a 0700 folder, never inside a git work tree, and refuses a differing file unless `--force`, which keeps the old one as `.bak`; a push makes one new item per archive, refuses an existing title, and on failure deletes (`--permanent`) only the item it just made, never another item; a wallet name is a bare file name; a `bw` error shows one line of its stderr through `safe_text`, never its stdout; the archive file is written only where it is asked (`--out` or the current folder), never inside the store folder or a git work tree and never over an existing file; nothing runs `bck-up create`, `wallet push` or `wallet pull` by itself; `identity list` is read-only and prints no key bytes, fingerprint or path |
| S13 | **A repository is closed by default.** `crypt-unlock` always relocks: after 5 minutes, or the minutes of `--remain` (1 to 1440), by a `systemd-run --user` timer, or a detached helper where it is absent; the relock is `genkey crypt-lock <repository>`, which never passes `--force`, so a tree with uncommitted changes stays open and is named; a second `--remain` on one repository replaces its timer and prints the new end time; `crypt-run` unlocks, runs the command with the caller's environment, input and folder unchanged, and relocks in a `finally` whatever the exit, exiting with the command's status, and leaves a repository that was already unlocked as it found it; if no relock can be scheduled the repository is locked again at once; the timer, the helper and their arguments hold no secret; `crypt-unlock` always warns on stderr that the key stays in `.git/git-crypt/` until the printed time or `genkey crypt-lock` (S10); a reboot ends a helper, and `genkey crypt-lock` is then the only way to close; `crypt-run` cancels the fallback timer it set only when the repository is locked again, so a skipped relock keeps its timer; the systemd command carries the caller's `PATH` (not a secret) so `git-crypt` is found |
| S14 | **A git-crypt key from the wallet never rests on a filesystem.** `crypt-add --from-wallet` reads it from the wallet tool's stdout into a `bytearray`, gives it to `git-crypt` on stdin, seals it in the crypt store and overwrites the buffer, in a `finally`; the only file allowed is S10's fallback, and only on a `tmpfs`, else the command refuses and does nothing; no file of the key appears in the home or temporary folders; the repository is closed again at the end and a failure relocks it; every refusal (name held, repository already unlocked, item or attachment missing or ambiguous) comes before the first change; the master password is read with `getpass` or `--password-fd` and never from a clipboard, and `docs` tells a person with no wallet connection to type it or use the wallet's auto-type; Python cannot promise that no `str` copy, swap page or core dump holds a secret, and `docs` says so and asks the host for encrypted swap |
| S15 | **No output line of genkey shows an e-mail beside a uid, and no e-mail is printed where a uid is** (the pairing of an e-mail with its hash is a leak: in a terminal log, a screenshot, a pasted issue). A person is designated by the rank of the `--email` given (`main identity`, `identity 2`), by the `uid` alone, or by the e-mail alone, never both on one line or in one listing; the wallet item title, which holds the e-mail by design, is never printed, and a pulled item is named by its `TS` (`using the archive made at <TS>`). Applies to `bck-up`, `wallet`, `identity list` and every command added later; `genkey where` prints uids only. A test reads every printed line of `bck-up create` and `load` and fails on a line holding both an e-mail and a 64-hex uid |
| S16 | **The index and deploy** (§2.5). The index file is sealed under `gk/index/v1` with the blob seal, never opens as another sealed file, and is never needed to open a key; it holds addresses, so it is sealed, and no message, listing or log repeats an address, an e-mail beside a uid (S15) or a key byte; genkey writes `~/.ssh/config` only inside its marks, after a backup `config.bak`, never changes a `Host` outside them and never writes the file inside a git work tree; **the one place an address is printed is `create`'s block to paste by hand when `~/.ssh/config` sits in a git work tree (I4)**, and `deploy` refuses before writing anything there (no block, no address in its message); `deploy()` and `adopt()` change the index in memory and the caller saves it once; `deploy` writes keys to disk, says so on stderr before it does, never overwrites a different key file, and asks the master password once through `getpass` or `--password-fd` (S6); the label is checked for its shape only and means nothing to genkey |
| S17 | **One key, one name.** `universal_add` refuses a key whose fingerprint the UniversalKey already holds under another name, naming that name, before any write, so a key made for one use is never also another's; a file that already holds a key twice still opens |
| S18 | **The GPG secret key.** It is sealed in `<uid>.gpg.ukey` (`gk/gpg/v1`, blob seal, one record per repository, never of a git-provider account) and in no other file: never in the crypt store or the UniversalKey, a file left behind, an argument, an environment value, a log line or an exception text. It has **no passphrase of its own**: it is made with an empty one and sealed under the master password, which is its only protection, so a stolen file is attacked as a UniversalKey is (S3, the answer of §4); S9 governs a passphrase a person types, and no such passphrase exists, a second one would protect nothing the master password does not |
| S19 | **The throwaway home.** Any `gpg` or `git-crypt` call that needs a key runs with `GNUPGHOME` on a fresh 0700 folder on a tmpfs (`is_tmpfs`; none: refuse and do nothing); the secret key enters it from stdin only; the folder holds `gpg.conf` with `trust-model always`; at the end, whatever happens, `gpgconf --kill gpg-agent` stops the agent gpg started for it, the files are overwritten and the folder removed (gpg-agent outlives the call otherwise); a `GNUPGHOME` path is no secret |
| S20 | **Removal and rotation.** `crypt-remove-user` refuses before any change (not a work tree, uncommitted or staged changes, locked, not a user, no user left, a remaining user's public key not held), rotates by the verified sequence of §2.6 and restores the old state on failure; it **never claims a revocation it cannot make**: the removed user keeps what they already read, the old history stays readable with the old key, and old clones keep it, said in every output; `--no-rotate` removes the file only and says it revokes nothing already granted; `crypt-migrate` drops the symmetric key from the crypt store and says the same |
| S21 | **Temporary key files.** A temporary key is a random ed25519 key made by `ssh-keygen` into `<dir>/<name>/<owner>/<repo>/key`, mode 0600 in 0700 folders, with no passphrase (it ends; its protection is its place and its end date; a tmpfs is advised on stderr and not required, unlike S19, because an agent keeps these folders across a session); `--dir` is required, never inside a git work tree and, once it exists, not readable by others; a key file is never overwritten; no temporary key is ever in the UniversalKey, the archive or the wallet; nothing secret is in an argument, an environment value, a log line or an exception text |
| S22 | **End and revocation.** The lifetime is 1 minute to 30 days (default 12 hours) and the end date is `now + lifetime`; `ssh-add -t` never exceeds the time left; **`revoke` and `expire` take a key out of its agent before they delete its files** and stop that agent when the removal fails or no key is left, so a revoked key is never served; they remove local files only and **always say that the public key stays registered at the provider until the caller removes it there**, and never claim otherwise; `meta.toml` stays as the reminder |
| S23 | **The agent.** One `ssh-agent` per name at `<dir>/<name>.sock` (a path over 100 bytes refused before any write); a live agent is reused, a stale socket and pid file replaced, a socket file that is not a socket refused; a process is signalled only after its `/proc/<pid>/cmdline` names `ssh-agent` and the socket; genkey never reads or uses the caller's own `SSH_AUTH_SOCK` or agent; the `ssh_config` lines go to the output or to a file given with `--ssh-config`, never to `~/.ssh/config` and never inside a git work tree |
| S24 | **No network, no vocabulary.** `genkey temp` holds no provider token and makes no network call; it prints the public key and the repository and the caller registers it; `--name` is an opaque label that genkey never interprets; there is no built-in owner (`--owner` or `GENKEY_TEMP_OWNER`, else a bare name is refused); no code, message or document of it holds a word of a profile, a twin, an account rule or a login; no output line pairs an e-mail with a uid (S15) |
| S25 | **No module reads a word of an error text.** What a caller needs to know about a refused git-crypt call is a typed field of the error, `GitCryptError.stdin_unsupported`, set in **one** function of `gitcrypt.py` from a table of the tool's own refusal texts (§2.8); a wrong key, a damaged key and a locked tree never set it; no other module matches a word of an error text to choose what to do |
| S26 | **Temporary GPG key files.** A temporary GPG key is made in a throwaway home (S19) with no passphrase and its secret rests only in `<dir>/<name>/<owner>/<repo>/gpg/secret.gpg`, mode 0600 from the first byte in 0700 folders (a tmpfs advised, as S21); never in `<uid>.gpg.ukey`, the UniversalKey, the archive or the wallet; it enters a throwaway home from **stdin** only; the `--dir` rules, no network, no token and no built-in owner of S21 to S24 apply; no secret in an argument, an environment value, a log line or an exception text, and no `gpg-agent` or throwaway folder is left |
| S27 | **The end date of a GPG key is genkey's, not git-crypt's.** The key is made with its own expiry equal to the lifetime, which only stops a **new** `add-gpg-user` (verified with git-crypt 0.6.0 and 0.8.0); **an ended secret key still unlocks a repository it was added to before its end**. So `temp unlock` and `temp run` refuse a key past `meta.toml`'s `expires` themselves, `revoke` and `expire` remove the secret, and **only the repository's admin closes the repository to the key, by `crypt-remove-user` with its rotation (S20)**: every `revoke` and `expire` of a GPG key says so with the exact command, says that a copy of the secret still unlocks until then, that what it already read is kept and that the old history stays readable, and never claims a revocation of the repository |
| S28 | **Unlocking with a temporary key.** `temp unlock` and `temp run` ask no master password and read no crypt store; they refuse before any change (an ended key, a work tree that is not one, a key that is not a user of the repository, no tmpfs, under a minute left); they relock by the rules of S13 (never `--force`) **never later than the key's end date**, refuse a key with under a minute left, leave a repository found unlocked as found, and print the relock time and any cap |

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

- The temporary GPG key layout and names: `<folder>/gpg/{secret.gpg,public.gpg,meta.toml}` with `kind = "gpg"` and `fingerprint` (§2.9), the options `--kind`, `--remain` of `temp` and the verbs `temp unlock` and `temp run` once released.
- The temporary key layout and names: `<dir>/<name>/<owner>/<repo>/{key,key.pub,meta.toml}` with the fields of §2.7, `<dir>/<name>.sock` and `.pid`, the alias `<provider>-<name>-<owner>-<repo>`, the options `--name`, `--dir`, `--repo`, `--owner`, `--lifetime`, `--ssh-config`, `--dry-run` and the environment value `GENKEY_TEMP_OWNER` once released.
- The GPG file: `GPG_INFO = b"gk/gpg/v1"`, the file name `<uid>.gpg.ukey`, the JSON `v: 1` with its `keys` table and the fields of §2.6, one record per repository `OWNER/NAME`.
- The index format and name: `INDEX_INFO = b"gk/index/v1"`, the file name `<uid>.id.ukey`, the JSON `v: 1` with its `hosts` table and the fields of §2.5, the marks `# >>> genkey >>>` and `# <<< genkey <<<`, the alias form `<server>-<label>` and the key name form with a label (§2.5): a key named, or a block written, by a released version must still be found.
- The printed lines of S15 (`main identity: opens its UniversalKey`, `identity <N>: ...`, `wallet: bitwarden, one item added (made <TS>)`, `using the archive made at <TS>`, `made <date>`) and the rule that no line pairs an e-mail with a uid.
- The archive's file and attachment name form `<TS>-<uid>.bck.ukey` (UTC `YYYYMMDDTHHMMSSZ`, `uid` of the main identity, never an e-mail) and the wallet item title form `<TS>-<label>.bck.ukey` (label the pseudo or the full e-mail), `wallet`'s two words `push` and `pull` and `bck-up`'s two words `create` and `load` once released (§2.4). **The 1.4.0 layout (two loose attachments named `<uid>.ukey` and `<uid>.crypt.ukey` on the entry `genkey sealed files`, which genkey no longer reads or writes) was listed here and is dropped on 2026-12-22 (owner, D5: the wallet held nothing from it, the push having failed): that is a `MAJOR`, 2.0.0, and from it `pull` and `load` no longer read it. 2.0.0's own layout (one entry, a dated attachment per backup) was replaced in 2.0.1 by one item per backup (above); the names of 2.0.1 are the frozen ones.**
- The archive's bytes: `BACKUP_INFO = b"gk/backup/v1"`, the blob magic `GKB1`, its layout (magic, nonce, 8-byte length, ciphertext, tag, the first 24 bytes as associated data), the tar member `archive.json` with `format: 1`.

- The UniversalKey's bytes: the HKDF info `atCGS/glyph/v1`, the magic `CGSG`, the version
  byte, the level sizes. They are inside every file; changing one makes every existing file
  unreadable, so a new value is a new version, with the old one still read. Its name and
  place (`.ukey`, `ATCGS_UKEYS`) are names, and moved on 2026-12-01 (owner).
- The HKDF info strings (`PASSPHRASE_INFO = b"gk/passphrase/v1"`, `CRYPT_INFO = b"gk/crypt/v1"`, `BACKUP_INFO = b"gk/backup/v1"`, `INDEX_INFO = b"gk/index/v1"`, `GPG_INFO = b"gk/gpg/v1"`, and every `gk/…/v1`):
  they are inside every derived passphrase. Renaming them makes every exported key file
  unreadable. A new derivation gets a new string (`…/v2`), and the old one stays readable.
- C1's salt string and Argon2id costs.
- A key name a released version wrote: `genkey` must still find it.
- `local-memory-clean-up`'s option names, the two exact count lines `hidden keys found: <N>` and
  `clipboard history cleaned: <M> entries`, its exit codes, and the rule that its report holds counts
  and never a name, a text or a password (S11).

## 6. Platforms

Linux and macOS are tested in CI (`.github/workflows/ci.yml`). Windows is not claimed: the
tests rely on POSIX file modes and `pass_fds`, and S5's modes have no meaning there. The S6
test that reads the live process's argv and environment runs on Linux only (`/proc`).

## 7. Where the planning lives

Tickets are in `.agent/.local/.dev/DevTickets/` ([README](../.dev/DevTickets/README.md));
how a change is finished is [sshKeyGen-dev.md](../.dev/sshKeyGen-dev.md).

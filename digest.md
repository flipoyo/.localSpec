# Digest — every MUST/NEVER rule of sshKeyGen's spec tree, one line each

*Created: 2026-12-01*

## Abstract — read this first

**What this document is.** The binding rules of this project's spec tree, one line each,
with the source each comes from. No rationale: that stays in the source.

**Why it exists.** A rule two hops behind a pointer loses against an instruction one line
away. This file is loaded in full at the start of every session (`CLAUDE.md`), so the rule
is in view.

**Who it is for.** Any agent, before drafting a change, a commit message, a version bump or
a ticket.

**What you need to do with it.** Read it in full. When a line and its source disagree, the
source wins: fix this file in the same change.

```mermaid
graph LR
    S["the specs"] -->|"one line per rule"| D["digest.md<br/>YOU ARE HERE"]
    D -->|"loaded every session"| A["agent"]

    classDef here fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class D here;
```

---

## What this package is

- One package, `sshKeyGen`; `keygen.py` (class `KeyGen`) holds the key logic, the UniversalKey, the crypt store and the ssh config, and imports neither `gitcrypt.py` (class `GitCrypt`, runs git-crypt) nor `hosts.py` (`read_host`, reads the inventory), which import it; one command, `genkey`, which only collects arguments, reads secrets and prints. — `AdditionalSpecs.md` §1
- The names `gk` and GLYPH are never used again, except inside frozen bytes: the `gk/…/v1` and `atCGS/glyph/v1` HKDF info strings. The UniversalKey file is `~/.cgs/.ukey/<UID>.ukey` (`ATCGS_UKEYS`). — `AdditionalSpecs.md` §1, §3, §5
- A UniversalKey of any level (0 to 4) opens, a file grows and never shrinks, and the files in `tests/fixtures/` (atCGS's, genkey 0.4.3's) must keep opening. — `AdditionalSpecs.md` §3
- The crypt store `~/.cgs/.ukey/<UID>.crypt.ukey` is sealed under `gk/crypt/v1`, never opens as a UniversalKey, and atCGS never opens it; C3 says the purposes include `crypt` and `backup`; the archive is sealed under `gk/backup/v1`, never opens as either and neither opens as it. — `AdditionalSpecs.md` §3, §5
- The crypt commands (`crypt-init`, `crypt-add`, `crypt-unlock`, `crypt-lock`), `--name`, `--hosts-file`, `--address`, `--port` and the interfaces I1–I4 are frozen; a name the store holds is refused, `crypt-lock` never passes `--force`, names a tree with uncommitted changes and exits 1 when it skipped one, `--hosts-file` with `--address` or `--port` is refused, and an address is never written into a tracked file (`~/.ssh/config` inside a work tree: the block is printed). — `AdditionalSpecs.md` §2 (I1–I4)
- `genkey where [--since DATE]` lists the sealed files with no secret; `genkey use NAME` points one `Host` block to a key (backup `config.bak`, only `IdentityFile` and `IdentitiesOnly`, never `HostName`, `Port` or `User`) and tests it; `list --file [PATH]` with no PATH opens the user's own `~/.cgs/.ukey/<uid>.ukey`, said in `--help` and in every card showing it. — `AdditionalSpecs.md` §2.1
- An existing `Host` block is never changed silently: only `genkey use`, or a yes to the switch offer, changes its `IdentityFile` line, after a backup `config.bak`; under `--password-fd` there is no offer, the `use` command is printed. — `AdditionalSpecs.md` §2.1, I4
- The new-store guard: with an e-mail and master password that open nothing while other UniversalKeys exist, `create --universal` and `make-universal` ask first, and refuse under `--password-fd` without `--new-store`; `export` of a key already in `~/.ssh` is refused before any secret is asked (`create` keeps its older `an ssh key already exists`, also before any secret). — `AdditionalSpecs.md` §2.1
- The wallet holds, for each backup, one Bitwarden secure note titled `<TS>-<label>.bck.ukey` (UTC `YYYYMMDDTHHMMSSZ`; label the pseudo, by default the full e-mail: the only place an e-mail is written) with one attachment `<TS>-<uid>.bck.ukey` (the main identity uid, no e-mail), a sealed archive of the sealed files only (`<uid>.ukey`, `<uid>.crypt.ukey`, any sealed kind added later), never the master password beside it, never a plain key, `~/.ssh/config` or a `.bak`. — `AdditionalSpecs.md` §2.4, S12
- The tutorial contract: a card has the six parts in order and keeps 100 lines, the map 80, a paragraph 3 lines, a `bash` block 5 lines, a diagram 8 nodes; no card asks the reader to edit `~/.ssh/config`; `tests/test_tutorials.py` enforces it. — `AdditionalSpecs.md` §2.2
- The host inventory is adminSys's `secrets/hosts.toml`, one table per host (`[HTB1]`, upper case; `address`, `port`, `login`, `family`), read and never written; no message repeats an address. — `AdditionalSpecs.md` §1.1, adminSys `AdditionalSpecs.md` §8.15.1
- The HKDF info strings (`gk/…/v1`, among them `gk/backup/v1` of the archive), the blob layout (`GKB1`, nonce, 8-byte length, ciphertext, tag, 24 bytes of associated data), C1's salt and Argon2id costs never change; a new derivation is a new `/v2` string and the old one stays readable. — `AdditionalSpecs.md` §5
- sshKeyGen imports nothing from atCGS, and a change to C1–C6 is a `MAJOR` of both. — `AdditionalSpecs.md` §3
- Python work goes through `pixi`: never bare `pip`, `python -m pip` or `venv`, in code, docs or CI. — `DevSpecs.md` §Python Environment and Package Management
- Every exported symbol is in `__all__` and documented. — `DevSpecs.md` §Object-Oriented Design

## Security

- A secret is read with `getpass` or `--password-fd` only: never an argument, an environment value, a log line or an exception text (S6). — `AdditionalSpecs.md` §4
- A key-file passphrase typed by a person has 8+ characters, is asked twice, never empty, never the master password (S9); the master password has 16+ characters and the `real` profile (S3). — `AdditionalSpecs.md` §4
- On a machine you do not own, `load` writes nothing to disk (S4); the store is 0700/0600, written atomically, never in a git work tree (S5). — `AdditionalSpecs.md` §4
- No derive mode (S2). — `AdditionalSpecs.md` §4
- A git-crypt key leaves the crypt store only on git-crypt's stdin (else a 0600 file in a fresh 0700 directory, removed whatever happens), and is in no argument, environment value, log line, exception text or file left behind; an unlocked repository keeps it in `.git/git-crypt/` until `genkey crypt-lock`; `crypt-unlock` always warns of that on stderr before it runs (S10). — `AdditionalSpecs.md` §4
- `genkey local-memory-clean-up` cleans only the machine it runs on, asks nothing for `--explore` and `--dry-run`; a real clean asks the master password (`--email`, `getpass` or `--password-fd`) and opens this machine's UniversalKey with it, so a machine with no UniversalKey for that e-mail cannot be cleaned, and nothing is cleaned when it is refused; never follows a symbolic link, never removes a file tracked by git (reported `kept`, detail `tracked by git`, not counted as a hidden key) or one whose tracking it cannot tell (`kept`, `could not tell if git tracks it`); a `--file` parent is resolved with `realpath` and a path outside home is `could-not`; `--repo` must be a real folder under home; git runs with `core.fsmonitor`, hooks and untracked cache off, and a repository whose local config runs a program (a filter other than git-crypt's, a textconv, an alias, an include...) is not locked; the trash is emptied by open descriptors, never by re-resolving its path; a real run's plan names no store file or `.bak`; a file with several names is unlinked, not overwritten; every printed filesystem text goes through `safe_text`; by default removes no private key but an ssh key (OpenSSH; PEM RSA, EC, DSA named `id_*` or with a `.pub`), a git-crypt key or a sealed-file copy: any other private key is `kept` (`other private key: not touched`), not counted, its trash entry kept even with `--full`, removed only when named with `--file`; a clipboard manager history outside the real home is `kept` (`outside this home`), even with `--full`; a `HISTFILE` outside home is kept, never touches a proper place (`~/.ssh`, the store, `.git/git-crypt/`) or the wallet's data, and empties a whole shell history only with `--full`; `--explore` and `--dry-run` change nothing; a clean-up asks one confirmation (`Clean these <N> items? [y/N]`, or `--yes`; no terminal and no `--yes`: refused with `run in a terminal, or give --yes, --email and --password-fd N`); a key file is overwritten once, then unlinked (S11). — `AdditionalSpecs.md` §2.3, §4
- The run ends with exactly `hidden keys found: <N>` and `clipboard history cleaned: <M> entries` (`--dry-run` and `--explore`: `would be cleaned`), counts only: no key-file path (except `--dry-run`), key name, clipboard text, history line unmasked or password in any output; exit 1 when an item could not be cleaned; `--os debian|rhel`, never guessed; nothing is installed; the two lines and the option names are never changed without a `MAJOR`. — `AdditionalSpecs.md` §2.3, §5
- The interfaces LC1 to LC3 of `cleanup/` (`CleanItem`, `CleanReport`, `LocalEnv`, `Seams`, the place functions, `CleanOptions`) are frozen at G0; `cleanup/` imports `keygen` and `gitcrypt`, never the reverse; every test runs in a temporary `$HOME` with fake tools, a fake `/proc` and a fake runner. — `AdditionalSpecs.md` §1, §2.3
- `genkey bck-up create --email E [--email E2 …] [--password-fd N …] [--pseudo P] [--out PATH | --to-wallet [NAME]]` seals every sealed file of the store into one archive `<TS>-<uid>.bck.ukey`, a file name with no e-mail (a tar, sealed under the main identity with `gk/backup/v1`, blob magic `GKB1`; the pseudo and the date of making inside; the wallet item title takes the label, `--pseudo` or the full first e-mail; one `now` is both the manifest date and the TS); the password is asked once; the main UniversalKey is opened before any file or `bw` call; it prints `main identity: opens its UniversalKey` (and `identity <N>: …` per other `--email`) before packing; a store file the main password does not open is packed only if another `--email` opens it, else all such files are named in one refusal (name and change date, no e-mail guessed) and nothing is written or sent; it prints `packed <name>`, `archive: <TS>-<uid>.bck.ukey, <n> file(s), sha256 <hex>` and `written to <path>` or `wallet: bitwarden, one item added (made <TS>)`; `--out` is checked before and after the password; the file is never over an existing one, in the store folder or in a git work tree. — `AdditionalSpecs.md` §2.4 (A1, A2, A7), S12
- `genkey bck-up load --email E [--password-fd N] [--force] (PATH | --from-wallet [NAME] [--item TITLE | --pseudo P --at TS])` needs no pseudo; from the wallet it takes `--item TITLE` (the exact title) or the newest `<TS>-<label>` of `--pseudo` or the e-mail (`--at` picks a moment) and prints `using the archive made at <TS>` (lists in refusals capped at 10); it opens and checks the whole archive (sealed-file names only, no path, link, second copy or extra member, own files open) before the first write, writes 0600 atomically outside any git work tree, refuses a differing file without `--force` (kept as `.bak` with it), prints `unpacked <name> (written|same|replaced…)`, `made <date>` and the output of `genkey where`. — `AdditionalSpecs.md` §2.4 (A2, A7), S12
- `genkey wallet push` and `genkey wallet pull` are the short forms of `bck-up create --to-wallet` and `bck-up load --from-wallet` (`--wallet` is `bitwarden`, another value exit 2); `push` now asks the master password; neither runs by itself; exit 0, 1 (nothing written) or 2. The 1.4.0 layout of two loose attachments is dropped: a `MAJOR`, 2.0.0 (owner, D5). — `AdditionalSpecs.md` §2.4, §5
- `genkey crypt-add REPO --from-wallet ITEM [--attachment NAME]` takes the git-crypt key from the one attachment of the wallet item (stdout of `bw` into a `bytearray`, no file), unlocks to check it, seals it in the crypt store, wipes the buffer and locks again; refuses a name already held and a repository already unlocked before any change; a fallback file only on a `tmpfs`; the master password only from `getpass` or `--password-fd`, never a clipboard (S14). — `AdditionalSpecs.md` §2.4 (A4, A7), S14
- `genkey crypt-unlock` relocks by default after 5 minutes, `--remain [MINUTES]` (1 to 1440) sets the time; the relock is `genkey crypt-lock <repo>` run by a `systemd-run --user` timer or a detached helper, never `--force`; a second `--remain` replaces the timer and prints the new end time; `genkey crypt-run [REPO] -- COMMAND` unlocks, runs with the caller's environment and folder, relocks in a `finally` whatever the exit, exits with the command's status, and leaves an already unlocked repository as found (S13); a status 126 is a command that cannot be run, 127 one not found, 128+s a signal; `crypt-run` sets its fallback timer only for a repository it finds locked and cancels it (`GitCrypt.cancel_relock`) only when the repository is locked again, so a skipped relock keeps it; the systemd command carries the caller's `PATH`, and `crypt-unlock --remain N` on an already unlocked repository replaces the timer with no password. — `AdditionalSpecs.md` §2.4 (A5, A7), S13
- `genkey identity list [--email E …] [--password-fd N …]` is read-only: per identity (designated by the rank of its `--email`, never e-mail with uid) its keys and crypt repositories, and `<uid>.ukey  belongs to another identity` for each file no given pair opens; an e-mail that opens nothing is `identity <N>: no UniversalKey opens …`, exit 1 after the rest is printed; no e-mail anywhere in the listing, no key bytes, fingerprint or path. — `AdditionalSpecs.md` §2.4 (A6, A7), S15
- The frozen interfaces A1 to A7 (`KeyGen.blob_seal/blob_open`, `BACKUP_INFO`; `archive.pack_store/unpack_store/archive_info`; `WalletAdapter.names/read_attachment`, `BitwardenAdapter(which, resolve, home)`, snap folder `~/snap/bw/common/`, one item per backup, `push` refuses an existing title and on failure deletes only the item it just made; `secret.read_secret/wipe/is_tmpfs/adopt_from_wallet`; `GitCrypt.unlock_timed/schedule_relock/run`, `UnlockReport`; `identity.list_identities` with `IdentityView.rank` and `IdentityList.missing_ranks`) change only by a new ticket; `keygen.py` imports none of the new modules; `archive`, `wallet`, `identity` import `keygen`, never the reverse. — `AdditionalSpecs.md` §1, §2.4
- genkey holds no secret of the wallet: the `bw` session is the tool's own open `BW_SESSION`, never asked, stored, printed, set or in an argument; sealed bytes pass through `bw` only in a 0600 file of a fresh 0700 temporary folder (under `~/snap/bw/common/` for a snap `bw`) removed whatever happens; a push makes one new item per archive, refuses an existing title, and on failure deletes (`--permanent`) only the item it just made, never another; a `bw` that wrote nothing is named, never an empty wallet; only a `bw` stderr line is shown, through `safe_text` (S12). — `AdditionalSpecs.md` §2.4, §4
- No output line of genkey shows an e-mail beside a uid, and no e-mail is printed where a uid is: `bck-up create` prints `main identity: opens its UniversalKey` and `identity <N>: …` (rank only), `wallet: bitwarden, one item added (made <TS>)`, `using the archive made at <TS>`, `made <date>`; the item title (it holds the e-mail) is never printed; a person is a rank, a uid alone or an e-mail alone, never both on a line or in one listing (S15). — `AdditionalSpecs.md` §2.4, §4
- No test and no step of a plan rests on a person acting by hand, on the real `bw` or vault, a real systemd timer or another server: the wallet is tested against our own fake `tests/fakes/bw` (`tests/test_e2e_fake_bw.py`, with a real git-crypt in a temporary repository), the relock scheduler is faked by a guard in `tests/conftest.py`, and the two assumed behaviours of the real `bw` (`--raw` on stdout, `--output` under `~/snap/bw/common/`) are documented as validated against a fake only. — `AdditionalSpecs.md` §2.4
- Tests run in a temporary `$HOME` and a private ssh-agent, and never touch the real ones. — `AdditionalSpecs.md` §1

## The two levels of the spec tree

- `update agent` (the owner's command) fast-forwards the shared mounts under `.agent/.distant/` that are behind, reads their diff, and re-derives only what it reaches: fill-ins, digest lines, the orders in `CLAUDE.md`, the manifest; it asks every open choice, never edits a shared mount, never changes `src/`, and releases, commits or pushes nothing unless asked. — `SpecTree.md` §7, `CLAUDE.md` §When the owner says update agent
- Every agentic topic has one shared pattern and at most one local fill-in, which opens with a `*Fills in:*` line and states only this project's choices. — `SpecTree.md` §2
- A rule goes in this digest, and a mount or spec file in the manifest, in the same change that adds it. — `SpecTree.md` §3–§5

## Attribution and commits

- An agent is never credited on a commit, merge or pull request: no co-authorship trailer, no "generated with" line, in any repository of the tree. — `AgentConduct.md` §3
- In the public repository, an example that needs an agent's vendor or model writes `vendor-name` and `model-name`; the agent is named only in README's *LLM assistance* section. — `sshKeyGen-dev.md` §Attribution
- A self-history record never reaches a public repository. — `AgentConduct.md` §3
- Never push without being asked; deliver the commit message and let the owner commit. — `AgentConduct.md` §1
- A commit message starts with `sshKeyGen-<version>` (or `genkey-<version>`), is one message for every repository the change touched, plain English, three lines at most, with no apostrophe, no double quote, no backtick and no `$`: write `the version of the file`, never `the file's version`, and check the message for them before delivering it. — `AgentConduct.md` §2, `sshKeyGen-dev.md` step 6

## Before a task is finished

- `pixi run lint` and `pixi run test` both pass. — `sshKeyGen-dev.md` step 1
- `cgitsync status`, from the tree's root, shows `errors=0`. — `sshKeyGen-dev.md` step 2
- A change under `src/`, or to what `genkey` or a pixi task does, is released: `pixi run bump-version`, `patch` at least, with its CHANGELOG entry, in the same change. — `Versioning.md` (.dev), shared `Versioning.md` §3
- CI never writes a version, and a version field is never edited by hand. — shared `Versioning.md` §2, §6
- The root `README.md` stays a short front page under 150 lines; every step is a tutorial in `TUTOS/`. — `sshKeyGen-dev.md` step 5

## Tickets

- `implement <ticket>` is the request to launch an orchestrator with the Agent tool; the lead asks the ticket's open decisions first; no worker runs `bump-version`, writes a record or scores itself. — `CLAUDE.md` §When the owner says implement, `AgentConduct.md` §4.1
- A ticket with lanes is implemented by one worker per lane, all ready lanes launched at once, each in its own worktree on the files it owns, after the orchestrator has frozen the shared interfaces; one orchestrator quotes each lane, then the merged whole, and makes one release call; the lead merges a lane only once it is passed. — `CLAUDE.md` §When the owner says implement, `AgentConduct.md` §4.3
- A planning ticket archived on or after 2026-10-09 needs an orchestrator's record naming it, or `cgitsync commit` refuses; a ticket the owner dropped opens with `> **Dropped — YYYY-MM-DD, owner's decision.**`. — `sshKeyGen-dev.md` §The pair rule
- An open ticket is `HT-BETA_<priority>-<rank>_<Name>_DevPlanTicket.md` with a matching `*Branch: HT-BETA*` line, and is cited by name in prose. — `TICKETLIFECYCLE.md` §2, §3, `DevTickets/README.md` §2
- Archiving writes the history ticket in `archive/` (only a link may be corrected) and its never-edited copy in `archive/.deepArchive/`, in the change that finishes the work. — `TICKETLIFECYCLE.md` §4.1, §5
- A ticket holds no real e-mail address, account name, employer or full name: it writes `<pro-address>`, `<account>` and the like, and the values are asked of the owner at execution with `AskUserQuestion`. — `sshKeyGen-dev.md` §Tickets are anonymous
- A short ticket is stamped and moved to `archive/.closedUserTicket/` in the change that satisfies it, and never edited afterwards. — `TICKETLIFECYCLE.md` §6
- A worker's working copy never enters a commit: `.claude/worktrees/` is ignored, the lead removes each lane's copy and branch once merged, and `tree_integrity.py` runs from the root of every repository touched before a commit message is delivered; a refusal blocks it. — `AgentConduct.md` §4.5, `sshKeyGen-dev.md` step 2
- `pixi run agentic --help` lists the owner commands, and `pixi run agentic --check` fails when the list and the orders in `CLAUDE.md` differ. — `SpecTree.md` §5.6, §8
- An agent never writes outside its own Operating Space: work for another becomes a ticket in `DevTickets/dependencies/<name>/`, carried over only by `transfer ticket`. — `AgentConduct.md` §4.4, `TICKETLIFECYCLE.md` §1.2
- One concern per commit across agents. — `AGENT.md` (dev-sync) §Handoff rules

## Documents

- Every Markdown document opens with an abstract and a mermaid graph, except the root `README.md`. — `DOCSTYLE.md` §1, `CLAUDE.md` §Document conventions
- One authoritative file per purpose; plain English; no dated "recent improvements" blocks. — `DOCSTYLE.md` §5–§7

# Digest — every MUST/NEVER rule in the spec tree, one line each

*Created: 2026-12-01*

## Abstract — read this first

**What this document is.** The binding rules of adminSys's spec tree, compressed to one
line each, with a citation back to its source. No rationale and no example: those stay in
the source.

**Why it exists.** A rule correctly stated but two hops behind a pointer, read once,
competes badly against an instruction sitting next to where it must win. This file is
what a session loads in full, every time (`CLAUDE.md`).

**What you will find.** One bulleted list, grouped by topic, each line ending in a source
citation. adminSys has no `check-spectree` task yet (`audit.md` #4), so keeping every
citation true is this file's own editorial upkeep.

**Who it is for.** Any agent, at the start of any session in this repository, before
drafting a commit, a version bump or a ticket.

**What you need to do with it.** Read it in full. When a line and its source disagree,
the source wins; fix this file in the same change.

```mermaid
graph LR
    S["the specs<br/>DevSpecs, AdditionalSpecs, CLAUDE.md,<br/>AgentConduct, as-dev, ..."] -->|"one line per MUST/NEVER,<br/>with a citation"| D["digest.md<br/>YOU ARE HERE"]
    D -->|"loaded in full,<br/>every session"| A["agent"]

    classDef here fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class D here;
```

---

## What adminSys is

- Only `os/<family>/` may know which distribution runs: a script in `common/` never names a package manager, a firewall, a package, a service or a sudo group; it calls an `os_*` function or reads a `packages.ini` group. — `AdditionalSpecs.md` §3
- A new OS family is one `os.sh` and one `packages.ini` implementing every `os_*` function; no other file changes. — `AdditionalSpecs.md` §3
- In the package, only `src/adminsys/os/rhel.py` and `os/debian.py` name a package manager, a firewall, a service unit or an init command; `tests/guards/` fails otherwise. — `AdditionalSpecs.md` §3, §8.4
- A resource asks `host.os` for a command and a logical service id, never a unit; a role lists `Package` before its `Service` and `Service("firewall")` before the firewall rules; no role disables `ssh`. — `AdditionalSpecs.md` §8.4
- `asys apply` runs the displayed Changes only, and nothing runs when the plan holds a refusal. — `AdditionalSpecs.md` §8.7
- `bin/sys` needs only bash and the repository's files: never pixi or Python, so a fresh server runs it after `git clone`. — `AdditionalSpecs.md` §3
- The default pixi environment keeps no Python; Python lives in separate environments (`cgs` for ComplexGitSync, `py` for the `adminsys` package). — `as-dev.md` §Commands
- A command that changes the machine requires root and says so; a command that does not never asks for it. — `AdditionalSpecs.md` §5
- adminSys installs public keys only; it never makes, reads or stores a private key, a UniversalKey, a token or a password: an account it makes is locked. — `AdditionalSpecs.md` §5–§6, §8.13.7
- A machine level is host-wide: ORX, DEVX and USRX are held through the profiles `as-orx`, `as-devx` and `as-usrx`, declared as logins in `[host] orx`, `devx` and `usrx` (a login written once, in its highest profile, the cascade derived); the per-twin groups `devx-<account>` and `usrx-<account>` take their members from the profiles; an account is at most 27 characters. — `AdditionalSpecs.md` §8.13.1, §8.16.1, §8.16.3
- `[[person]]` is refused with its reason, as `[gate] level` is; a login or an account starting with `as-` (and `devx-`, `usrx-`) is refused: the prefix is reserved. — `AdditionalSpecs.md` §8.16.3
- The profile users are locked (no password, no key, shell `/usr/sbin/nologin`) and nobody logs in as a profile; asys never sets a password. — `AdditionalSpecs.md` §8.16.1 rule 1
- No human login is ever in a twin's own group `<account>`; its members are the account only. — `AdditionalSpecs.md` §8.16.1 rule 2
- A home is never group-writable, ACL mask included (`/home/<account>` is `0750` with the mask `r-x`, `/home/<login>` `0710`): sshd StrictModes refuses a key login otherwise. — `AdditionalSpecs.md` §8.16.1 rule 3
- `.ssh`, `.gnupg` and `.cgs` of a twin's home never carry an ACL; a plan that finds one removes it. — `AdditionalSpecs.md` §8.16.1 rule 4, §8.16.4
- `TreeAcl` never follows a symbolic link: it skips links in the check and passes `-P` to every `setfacl -R` and `getfacl`, so a link in a twin's home cannot give a profile an ACL on another file. — `AdditionalSpecs.md` §8.16.4
- ACLs and modes are listed and applied before any `GroupMembers`, so that nobody loses access between two steps. — `AdditionalSpecs.md` §8.16.1 rule 5, §8.16.5
- A login reaches a served twin only through `tw-connect NAME`: one sudo rule for `as-usrx`, on `/usr/local/lib/tw/tw-gate`, which checks its one argument and takes no path, option or profile from the caller; no rule gives a shell or `ALL`, and `File` writes the sudoers file only after `visudo -cf` accepts it. — `AdditionalSpecs.md` §8.16.6
- `asys tw-connect` runs as root and takes the login from `SUDO_USER` and the profile from its groups; `cgitsync`, `tw-keys` and every read, write or removal under `/var/.cgs` run as as-orx; root only makes the two delivered folders and writes no file in them; the checkout root runs is owned by root and not writable by others. — `AdditionalSpecs.md` §8.17.1, §8.16.6
- A serve prints one TOML answer on stdout or nothing; `i` grows only on a new Merkle root and is recorded only after `release freeze` succeeded; the same `i` always sends the same bytes; a failure leaves `i`; no state's folder is removed. — `AdditionalSpecs.md` §8.17.4, §8.17.5
- `home` is `/home/<TWX>` for both profiles; `/home/<TWX>` is `as-orx:as-usrx` `2750`, read-only to people, and holds the tracked files of the twin's root repository and the pixi environment installed at delivery; `/data/<TWX>` is `as-orx:as-devx` `2770`, holds `.local.git`, never `as-usrx`; no hypercube, key or other private or distant repository in either; `/var/.cgs` is as-orx only. — `AdditionalSpecs.md` §8.17.3
- `<gate>:htbs-<TS>/<TW>` resolves to two links in a DEVX or ORX login's home, made as that login, pointing at the current `/data/<TWX>/.local.git`; each new `.local` is carried on from the previous one; a USRX gets none. — `AdditionalSpecs.md` §8.17.3
- On a GATE `/etc/adminsys/gate.toml` (`root`, `0600`) is the reference for logins and keys: `register` and `unregister` edit it, and the owner copies it back to `adminSys-secrets`. — `AdditionalSpecs.md` §8.17.1
- A login written in a registration request NEVER binds an account that exists on the GATE: only the `--login` typed by ORX does. — `AdditionalSpecs.md` §8.17.7
- `unregister` NEVER removes the caller or the last keyed ORX login, and cuts access before it saves and applies; every step of `register` and `unregister` can be run again. — `AdditionalSpecs.md` §8.17.7, §8.17.9
- Every command that reads or writes under `/data` while serving runs as `as-devx`, NEVER as `as-orx` or root: DEVX can write there. — `AdditionalSpecs.md` §8.17.1
- A state is recorded (`release freeze`) before it is delivered, and a delivered front is the tree of the recorded State. — `AdditionalSpecs.md` §8.17.4
- The GATE's `orx` temporary key writes on both the twin's repository and its pipeline one. — `AdditionalSpecs.md` §8.17.6
- `AllowGroups as-usrx <administrative group>` is written only on a serving GATE, last, after `sshd -t`, and refused when no administrator would keep a key; `AuthorizedKey` writes as the user, never as root. — `AdditionalSpecs.md` §8.17.8
- Every login gets `/home/<login>/twin/<account>` for every twin of the host. — `AdditionalSpecs.md` §8.16.1 rule 10, §8.16.5
- A USRX never reads `/data`: no mode or ACL of `/data/twin/<account>` or `/data/<TWX>` names `as-usrx` or `usrx-<account>`; sensitive data stay in `/var`, and what a USRX receives goes to a home (`/home/<login>/twin/<account>`, or the front `/home/<TWX>`). — `AdditionalSpecs.md` §8.13.2, §8.17.3
- Nothing private is published: `check-public` passes, `secrets/` stays encrypted, no real server's key, token or address is in clear in a tracked file. — `AdditionalSpecs.md` §5
- The host inventory (`secrets/hosts.toml`, `secrets/hosts/<NAME>.toml`) lives in the git-crypt repository `adminSys-secrets`, mounted at `secrets/`; adminSys tracks nothing under `secrets/`, and no address is in clear in a tracked file, a commit message, the CHANGELOG or a ticket: a document writes `$HTB1`. — `AdditionalSpecs.md` §8.15.1, §8.15.7
- A host name is an upper-case shell identifier (`NAME_RE`), never a reserved one; `asys hosts list` prints names and families and never an address; `asys hosts env` and `hosts.env` hold the addresses. — `AdditionalSpecs.md` §8.15.2, §8.15.4
- `hosts.py` checks the guards in the frozen order (missing, then locked by the `\0GITCRYPT` header before any parse, then invalid); every refusal names `docs/04-secrets-git-crypt.md` and never repeats a value read from the file. — `AdditionalSpecs.md` §8.15.3
- `~/.config/adminsys/hosts.env` is written mode `0600` in a `0700` directory, through a temporary file and `os.replace`; asys never edits `~/.bashrc`. — `AdditionalSpecs.md` §8.15.3, §8.15.5
- adminSys writes no SSH `Host` block: genkey reads the same `hosts.toml` and writes them. — `AdditionalSpecs.md` §8.15.5
- An unlocked clone of the secrets repository lives on the admin's own machine only, never on a host. — `AdditionalSpecs.md` §8.15.7 (D4), `docs/04-secrets-git-crypt.md`
- The `secrets/**` rule of `.gitattributes` stays one release as a guard, then goes; nobody creates or pushes the secrets repository but the owner. — `AdditionalSpecs.md` §8.15.6, §8.15.7
- A twin builds its compiled code in the pixi environment of the project that declares it (`pixi run -m <path> <task>`), never with the host's compilers; a GATE host needs only what `base` installs, and `build` is for a project installed outside pixi (until GD also the safety net of MOLO1 and HTB1, then dropped from both declarations, packages kept). — `AdditionalSpecs.md` §8.13.2, §8.13.5
- The group `build` keeps the commands gcc, gfortran, make, bison and flex on every family; a test fails if one is dropped. — `AdditionalSpecs.md` §8.13.5
- A `Directory` with `mode=""` leaves the mode as found, neither set nor checked (`private` still closes group and other); the twin-host role uses it for `/home/<account>/.cgs` only (D7). — `AdditionalSpecs.md` §8.13.5
- A twin's `.cgs` is `private`: no ACL, no group or other bit, at creation and whenever found open. — `AdditionalSpecs.md` §8.13.5
- A probe of what a user may reach uses the bash builtin `test`, never an external `test`. — `AdditionalSpecs.md` §8.16.7
- A change to a role, a resource or `share/tw/` is judged in `tests/sandbox/` by what the kernel then allows, not only on fakes. — `as-dev.md` §Testing
- Python work goes through `pixi`, never bare `pip`, `python -m pip` or `venv`. — `DevSpecs.md` §Python Environment and Package Management

## The two levels

- Every agentic topic has one shared pattern and at most one local fill-in; a fill-in opens with a `*Fills in:*` line and states only the project's choices. — `SpecTree.md` §2
- A rule goes in this digest, and a mount or spec file in `AgenticManifest.md`, in the same change that adds it. — `SpecTree.md` §3–§5
- Never write in `.agent/.distant/` or in the `ComplexGitSync/` checkout from this tree; sshKeyGen is changed in its own Operating Space only. — `AgenticManifest.md` §Mounts, `AGENT.md` (.localSpec) §In a nested tree
- `update agent` is an owner command and its own permission; its orders are in the session entry, with the project's tools named. — `SpecTree.md` §6–§7, `CLAUDE.md` §When the owner says update agent
- Under `update agent`, only the shared mounts behind their remote are fast-forwarded; one that cannot fast-forward is reported and left as it is. — `SpecTree.md` §7 step 2
- `update agent` never fast-forwards `ComplexGitSync/`: it is the tool, not an agentic mount. — `CLAUDE.md` §When the owner says update agent
- Under `update agent`, only what moved in a shared mount is work, and every choice it leaves to the project is asked of the owner before it is written. — `SpecTree.md` §7 steps 3, 5
- A local document that contradicts a shared pattern is a failure, not a note. — `SpecTree.md` §7 step 6
- `update agent` never changes the product's code (a needed code change becomes a ticket), never releases, and never commits or pushes unless the owner asks. — `SpecTree.md` §7
- An open ticket is cited by name, never by path, because finishing it renames it. — `TICKETLIFECYCLE.md` §2.2

## Attribution and commits

- An agent is never credited on a commit, merge or pull request: no co-authorship trailer, no "generated with" line, in any repository of the tree. — `AgentConduct.md` §3
- An agent never changes the repository's commit identity (`git config user.email`). — `as-dev.md` §Attribution
- A self-history record never reaches a public repository. — `AgentConduct.md` §3
- Never push to a remote without being asked; deliver the commit message and let the owner decide whether to commit. — `AgentConduct.md` §1
- A commit message starts with `adminSys-<version>`, is one message reused in every repository the change touched, plain English, three lines at most. — `AgentConduct.md` §2, `as-dev.md` step 8
- A commit message holds no apostrophe, double quote, backtick or `$`; the agent checks it before delivering it. — `AgentConduct.md` §2

## Before a task is finished

- `pixi run lint` passes with no new finding and `pixi run sys detect` prints a `family` line; findings that predate the change are listed in the report. — `as-dev.md` step 1
- There is no CI: the local gate, run before every commit, replaces it. — `as-dev.md` §Commands
- A machine-changing command is tested on a disposable machine or container of its family, never on the workstation; the report says which families it ran on. — `as-dev.md` §Testing
- `cgitsync status`, run from the tree's own root, must show `errors=0`. — `as-dev.md` step 3
- `check-public` scans only the files git tracks, so it is run again after the lanes' files are staged or committed; a test never holds a whole private-key armor line. — `as-dev.md` §Testing, step 3
- A lane's worktree is cut from the committed HEAD; the lead checks it and creates it itself when the harness used a stale `origin/HEAD`. — `CLAUDE.md` §When the owner says implement
- The guards allow the module path `adminsys.resources.service`, the strings `.ukey` (the key folder, reached as `.cgs/.ukey`) and `.gnupg` (the ACL exclusion list `HOME_ACL_EXCLUDE`) in `roles/twin_host.py`, as exact values, and the refusal markers in `resources/omniscience.py` and `resources/authorized_key.py`, and nothing else. — `AdditionalSpecs.md` §8.11 row 18, §8.16.8
- A worker's working copy never enters a commit: `tree_integrity.py` runs from the root of every repository the change touched, and no commit message is delivered while it refuses. — `AgentConduct.md` §4.5, `as-dev.md` step 3
- The integrity guard is installed as a `pre-commit` hook in the project and each `.agent/.local/*` mount, once per clone; it never overwrites an existing hook. — `AgentConduct.md` §4.5 step 4, `as-dev.md` §Bootstrapping
- Every change to `bin/`, `common/`, `lib/`, `os/`, `.config/`, a task or a user document runs `cgitsync version bump <level>`, `patch` at least; never hand-edit a version field. — `as-dev.md` step 4, `Versioning.md` (.dev)
- Every version has its `CHANGELOG.md` entry, written in the same change as the bump. — `as-dev.md` step 5
- When a responsibility moves between the portable part and `os/<family>/`, `AdditionalSpecs.md` §2 and `CLASSIFICATION.md` are updated in the same change. — `as-dev.md` step 6
- Every change updates, in the same change, each document the doc-impact map names for it; the scripts are the reference. — `as-dev.md` step 7

## Implementing a ticket

- `implement <ticket>` is the explicit request to launch the orchestrator with the Agent tool, in the foreground, and needs no further permission. — `CLAUDE.md` §When the owner says implement
- A ticket's Decisions for the owner are asked with `AskUserQuestion` before the first edit; a recommendation is never the answer. — `AgentConduct.md` §4.1
- The worker never runs `cgitsync version bump` or `bump-version`, writes a self-history record or scores its own work; the orchestrator does, and re-quotes after every fix. — `AgentConduct.md` §4.1
- The orchestrator's quote carries a *Docs touched* and a *Ran on* line; a stale document the map names is a blocking defect. — `AGENT.md` (.localSpec) §The orchestrator's quote
- A planning ticket's filename prefix (`HT-BETA_`) and its `*Branch:*` line must agree. — `TICKETLIFECYCLE.md` §2.3
- A short ticket is stamped and moved to `archive/.closedUserTicket/` in the change that satisfies it, and never edited afterwards. — `TICKETLIFECYCLE.md` §6
- Archiving a planning ticket writes the history ticket in `archive/` and an immutable copy in `archive/.deepArchive/`, in one change. — `TICKETLIFECYCLE.md` §4.1
- A ticket that names lanes gets one worker per lane, launched together, each in its own worktree; the lead never writes a lane's code while that lane has a worker. — `AgentConduct.md` §4.1 step 6, §4.3; `CLAUDE.md` §When the owner says implement
- A lane's worker writes only the files its lane owns, never the version fields, the CHANGELOG's version heading or the ticket. — `AgentConduct.md` §4.3
- One orchestrator per ticket, never one per lane: it freezes the shared interfaces before any lane starts, writes one record per lane, and makes the release call once per gate on the merged whole. — `AgentConduct.md` §4.3
- A lane is merged only after the orchestrator passes it. — `AgentConduct.md` §4.1 step 6
- The harness's worktree folder (`.claude/worktrees/`) stays ignored; the lead removes each lane's worktree and branch once merged, before the orchestrator quotes the merged whole, and the ticket closes only when the guard finds the tree clean. — `AgentConduct.md` §4.3 steps 4–5, §4.5; `CLAUDE.md` §When the owner says implement
- Nobody, lead, worker or orchestrator, writes outside the Operating Space it was launched in; work for another one becomes a ticket in `DevTickets/dependencies/<name>/`, and a diff touching a path outside is a blocking defect. — `AgentConduct.md` §4.1 step 7, §4.4; `TICKETLIFECYCLE.md` §1.2
- Only the owner command `transfer ticket` carries a dependency ticket to another Operating Space, copying it unchanged to its `shortTickets/` and closing the original; never part of an `implement` run. — `AgentConduct.md` §4.4; `CLAUDE.md` §When the owner says transfer ticket
- `write DevPlanTicket` writes a plan with a Lanes section always, archives its object in the same change, and launches nobody. — `TICKETLIFECYCLE.md` §9.1; `CLAUDE.md` §When the owner says write DevPlanTicket
- `plan` asks the owner for the roles and who holds them, never invents people, and writes the roadmap in the form of §8. — `TICKETLIFECYCLE.md` §9.2; `CLAUDE.md` §When the owner says plan
- Every owner command listed in `AgenticManifest.md` has its orders in `CLAUDE.md`, and the reverse; `pixi run agentic --check` fails otherwise. — `SpecTree.md` §5.6, §8
- One concern per commit across agents. — `.agent/.distant/dev-sync/AGENT.md` §Handoff rules

## Documents

- Every Markdown document opens with an abstract carrying a mermaid graph; the one exception is the root `README.md`, the admin's front page. — `DOCSTYLE.md` §1, `CLAUDE.md` §Document conventions
- There is one authoritative file per purpose. — `DOCSTYLE.md` §7
- Documents and finishing reports are plain English. — `DOCSTYLE.md` §5
- Documents never carry dated "recent improvements" blocks that rot. — `DOCSTYLE.md` §6

# AdditionalSpecs — adminSys-specific constraints

*Created: 2026-12-01*

## Abstract — read this first

**What this document is.** The architecture rules of adminSys that bind every change:
what the project is, how it is laid out, the one boundary it never crosses, its public
interface, and the rules that have one home. It is the project's own specification, so no
shared pattern sits above it.

**Why it exists.** The public `CLASSIFICATION.md` explains to an admin what is portable
and what is not. An agent needs the binding part of that in one place, with a
`MUST`/`NEVER` it can be held to, and cited from `digest.md`.

**What you will find.** §1 what adminSys is. §2 the layout. §3 the OS boundary. §4 the
public interface. §5 security rules. §6 the boundary with sshKeyGen, atCGS and
ComplexGitSync. §7 where the details live.

**Who it is for.** The Dev agent working in `bin/`, `common/`, `lib/`, `os/`, and the
orchestrator quoting its work.

**What you need to do with it.** Read §3 before touching a script. When a responsibility
moves between the portable part and `os/<family>/`, update §2 and `CLASSIFICATION.md` in
the same change (`as-dev.md` step 6).

```mermaid
graph TD
    U["bin/sys &lt;command&gt;"] --> L["lib/common.sh<br/>shared helpers, version"]
    U --> C["common/*.sh<br/>portable"]
    C -->|"os_* functions only"| O["os/&lt;family&gt;/os.sh<br/>+ packages.ini"]
    O --- R["rhel"]
    O --- D["debian"]
    P["pixi.toml<br/>admin shell, tasks, cgs env"] -.-> U
    S["secrets/<br/>git-crypt"] -.-> U

    classDef here fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class O here;
```

---

## 1. What adminSys is

The administration of Linux-like servers, and in the DigitalTwin infrastructure the
**hardware level of a GATE**: OS, packages, firewall, sshd, Unix accounts, file-system
layout. It is plain bash today; a class-based Python package is proposed (ticket
`AsPackage`) and is not a rule until the owner adopts it.

## 2. The layout

| Path | Holds |
|---|---|
| `bin/sys` | the single entry point; dispatches a command to `common/` |
| `lib/common.sh` | helpers shared by every script, `ADMINSYS_VERSION` |
| `common/*.sh` | the portable scripts: `base`, `update`, `pixi-install`, `ssh-agent-user`, `ssh-harden`, `crypt-init`, `check-public`, `check-syntax` |
| `os/<family>/os.sh` | the `os_*` functions of one family (`rhel`, `debian`) |
| `os/<family>/packages.ini` | the package names of each tool group for that family |
| `secrets/` | private details, encrypted by git-crypt |
| `docs/`, `TUTOS/`, `CLASSIFICATION.md`, `README.md` | the admin's documentation |
| `.config/as.cgs`, `.config/as-dev-beta.cgs` | the server install and the development Operating Space |

## 3. The OS boundary

- **Only `os/<family>/` may know which distribution runs.** A script in `common/` calls
  an `os_*` function or reads a `packages.ini` group; it never names a package manager, a
  firewall, a package name, a service name or a sudo group.
- A new family is one `os/<family>/os.sh` and one `packages.ini`, implementing every
  `os_*` function the other families have; no other file changes.
- `bin/sys` needs nothing but bash and the files of the repository: no pixi, no Python,
  so a fresh server can run it right after `git clone`.

## 4. The public interface

What SemVer is measured against ([Versioning.md](../.dev/Versioning.md)): the `bin/sys`
commands and their options, the `pixi run` tasks, the `os_*` function names, the
`packages.ini` group names, and the `.config/*.cgs` install specs.

## 5. Security rules

- A command that changes the machine requires root and says so; a command that does not
  never asks for it.
- `ssh-harden` refuses to run while an account without a key could be locked out, and the
  docs tell the admin to keep a session open.
- Nothing private is published: `check-public` must pass, `secrets/` stays encrypted, and
  no key, token or address of a real server is written in clear in a tracked file.
- adminSys installs **public** keys only; it never makes, reads or stores a private key, a
  UniversalKey or a token.

## 6. The boundary with the other tools

| Tool | Owns | adminSys's side |
|---|---|---|
| sshKeyGen | keys, the UniversalKey, identity profiles | prepares the place a UniversalKey and an agent socket live in; installs public keys |
| atCGS | the gate of an Operating Space, profiles, register, published identities | reads them, never writes them |
| ComplexGitSync | the trees, the Operating Spaces | `pixi run cgitsync` from the `cgs` environment; never edits the `ComplexGitSync/` checkout |

## 7. Where the details live

`CLASSIFICATION.md` (portable or not, line by line), `docs/01`–`05` (OS, accounts, keys,
secrets, git access from a server), `TUTOS/Config-server-Infra-DigitalTwin.md` (a GATE's
install today).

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
ComplexGitSync. §7 where the details live. §8 the frozen interfaces of ticket
`AsPackage` (layout, command line, classes, fakes, the files each lane owns), §8.13 the host
levels and data places of ticket `HostLevels`, and §8.15 the host inventory of ticket
`HostInventory`, and §8.16 the access profiles, ACLs and tw-connect of ticket
`AccessProfiles`.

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
layout. It is bash (`bin/sys`) and, since 0.2.0, also a class-based Python package
`adminsys` with the `asys` command line (ticket `AsPackage`, delivered: the core, the OS
families, the resources, `plan` and `apply`, the roles `base`, `build`, `ssh-harden`, `gate`
and `twin-host`; tested on fakes, then run on a real Debian 13 host by `Molo1Takeover`, archived 2026-12-16;
parity with `bin/sys base` not proven; AlmaLinux is `Htb1Takeover`'s). The package
follows the rules below; §8 is its frozen interface.

## 2. The layout

| Path | Holds |
|---|---|
| `bin/sys` | the single entry point; dispatches a command to `common/` |
| `lib/common.sh` | helpers shared by every script, `ADMINSYS_VERSION` |
| `common/*.sh` | the portable scripts: `base`, `update`, `pixi-install`, `ssh-agent-user`, `ssh-harden`, `crypt-init`, `check-public`, `check-syntax` |
| `os/<family>/os.sh` | the `os_*` functions of one family (`rhel`, `debian`) |
| `os/<family>/packages.ini` | the package names of each tool group for that family; read as data by `bash` and by `src/adminsys/os/packages.py` |
| `src/adminsys/roles/` | the roles `base`, `build`, `ssh-harden`, `gate`, `twin-host`; a role is a module with `ROLE` |
| `src/adminsys/`, `pyproject.toml`, `tests/` | the Python package `adminsys` and its tests (§8); `pixi run asys`, `pixi run test`, `pixi run lint-py`, environment `py` |
| `secrets/` | private details, encrypted by git-crypt |
| `docs/`, `TUTOS/`, `CLASSIFICATION.md`, `README.md` | the admin's documentation |
| `.config/asys.cgs`, `.config/asys-dev-beta.cgs` | the server install and the development Operating Space |

## 3. The OS boundary

- **Only `os/<family>/` may know which distribution runs.** A script in `common/` calls
  an `os_*` function or reads a `packages.ini` group; it never names a package manager, a
  firewall, a package name, a service name or a sudo group.
- A new family is one `os/<family>/os.sh` and one `packages.ini`, implementing every
  `os_*` function the other families have; no other file changes.
- `bin/sys` needs nothing but bash and the files of the repository: no pixi, no Python,
  so a fresh server can run it right after `git clone`. Only `bin/sys plan` and
  `bin/sys apply` need the package, and they exec `asys`.
- In the package the same rule holds with other names: **only `src/adminsys/os/rhel.py` and
  `os/debian.py` name a package manager, a firewall, a service unit or an init command**;
  `tests/guards/` enforces it (§8.4). The family surface is therefore written twice, in
  `os/<family>/os.sh` for the bash scripts and in `os/<family>.py` for the package, until
  the roles reach parity and a `bin/sys` command is retired (D2).

## 4. The public interface

What SemVer is measured against ([Versioning.md](../.dev/Versioning.md)): the `bin/sys`
commands and their options, the `asys` commands and options (§8.2), the `pixi run`
tasks, the `os_*` function names, the `packages.ini` group names, and the `.config/*.cgs`
install specs.

## 5. Security rules

- A command that changes the machine requires root and says so; a command that does not
  never asks for it.
- `ssh-harden` refuses to run while an account without a key could be locked out, and the
  docs tell the admin to keep a session open.
- Nothing private is published: `check-public` must pass, `secrets/` stays encrypted, and
  no key, token or address of a real server is written in clear in a tracked file.
- adminSys installs **public** keys only; it never makes, reads or stores a private key, a
  UniversalKey, a token or a password: an account it makes is locked (§8.13.7).

## 6. The boundary with the other tools

| Tool | Owns | adminSys's side |
|---|---|---|
| sshKeyGen | keys, the UniversalKey, identity profiles | prepares the place a UniversalKey lives in (an empty 0700 directory in a TWIN account's home); installs public keys |
| atCGS | the gate of an Operating Space, profiles, register, published identities | reads them, never writes them |
| ComplexGitSync | the trees, the Operating Spaces | `pixi run cgitsync` from the `cgs` environment; never edits the `ComplexGitSync/` checkout |

## 7. Where the details live

`CLASSIFICATION.md` (portable or not, line by line, and the same boundary in the Python
package), `docs/01`–`05` (OS, accounts, keys, secrets, git access from a server),
`TUTOS/Config-server-Infra-DigitalTwin.md` (a server's install), `TUTOS/Install-a-GATE.md`
(declaring, planning and applying a GATE with `asys`).

## 8. The AsPackage freeze (F0)

*Frozen: 2026-12-08, by the orchestrator of ticket `AsPackage`. This section holds names,
signatures and promises, no logic. It is the contract every lane of the ticket codes
against; it becomes a rule of §3–§5 only when gate A merges. Python 3.11 syntax; every
module starts with `from __future__ import annotations`.*

```mermaid
graph TD
    CLI["cli.main"] --> HOST["host.Host / detect_host"]
    CLI --> GL["gate.load.load_gate"]
    CLI --> RL["roles.role.load_role"]
    CLI --> EP["engine.plan.build_plan / render_plan"]
    CLI --> EA["engine.apply.apply_plan"]
    HOST --> OSF["os.base.OsFamily<br/>Rhel · Debian"]
    HOST --> RUN["core.runner.Runner"]
    HOST --> FS["core.fs.Fs"]
    RL --> RES["core.resource.Resource<br/>Package · Service · FirewallRule<br/>SshdSetting · PixiInstall · User<br/>Group · Directory · AuthorizedKey"]
    RES -->|"asks for a command"| OSF
    EP --> RES
    EA --> RUN
    GL --> GATE["gate.schema.Gate"]
    GATE --> LV["levels.Level<br/>ORX · DEVX · USRX"]
```

### 8.1 Package layout

```text
pyproject.toml                      distribution "adminsys", console script asys, src layout
pixi.toml                           feature "py", environment "py", tasks asys / test / lint-py
src/adminsys/__init__.py            __version__ (read from importlib.metadata)
src/adminsys/__main__.py            python -m adminsys  ->  cli.main
src/adminsys/cli.py                 main, cmd_detect, cmd_plan, cmd_apply
src/adminsys/host.py                Host, detect_host, render_detect
src/adminsys/levels.py              Level, LevelDir, ORX, DEVX, USRX, twin_group, get_level
src/adminsys/core/                  errors.py types.py change.py runner.py fs.py resource.py
src/adminsys/os/                    base.py (OsFamily) rhel.py debian.py packages.py
src/adminsys/resources/             package.py service.py firewall.py sshd.py pixi.py
                                    account.py directory.py authorized_key.py omniscience.py
src/adminsys/engine/                plan.py apply.py
src/adminsys/roles/                 role.py base.py build.py ssh_harden.py gate.py twin_host.py
src/adminsys/gate/                  schema.py load.py
tests/                              fakes.py conftest.py test_*.py containers/ guards/
```

- **`pyproject.toml`**: `[project] name = "adminsys"`, `requires-python = ">=3.11,<3.14"`,
  `dependencies = []` (the runtime is the standard library only; `tomllib` is stdlib),
  `[project.scripts] asys = "adminsys.cli:main"`, build backend `hatchling`, wheel
  `packages = ["src/adminsys"]`, `[tool.pytest.ini_options] testpaths = ["tests"]` with the
  marker `container` (needs podman, skipped when absent), `[tool.ruff]`
  `line-length = 100`, `src = ["src", "tests"]`, and an explicit
  `[tool.ruff.lint] select = ["E", "F", "I", "UP", "B"]` so the lint gate does not move
  with the ruff version. Its `version` equals `pixi.toml`'s on HT-BETA (0.1.7 at the time of
  wave A) when C0 writes it; only a gate changes it, and at gate A the orchestrator adds
  `pyproject.toml` as a fourth target of `bump_version.sh`.
- **`pixi.toml`**, written by C0 and by nobody else until gate A: the default
  `[dependencies]` is untouched (git, git-crypt, gnupg, openssh, shellcheck: **no Python**).
  New: `[feature.py.dependencies]` `python = ">=3.11,<3.14"`, `pytest = "*"`, `ruff = "*"`,
  `hatchling = "*"`; `[feature.py.pypi-dependencies]`
  `adminsys = { path = ".", editable = true }`; `[feature.py.tasks]`
  `asys = "asys"`, `test = "pytest"`, `lint-py = "ruff check src tests"`,
  `fmt-check = "ruff format --check src tests"`; `[environments]` gains `py = ["py"]`
  beside `cgs = ["cgs"]`. The `lint` task stays the bash one. The lanes need nothing else:
  a harness runs podman through `subprocess`, and podman is the machine's, not pixi's.
- **`pixi.toml` and `.gitignore` are edited on HT-BETA's version**, not on the 0.1.4 base
  the worktrees were cut from: HT-BETA's `pixi.toml` carries the `agentic` task and its
  comment block, and its `.gitignore` the renamed `.config/asys*.cgs` comments. C0 adds its
  blocks to those files and drops nothing.
- **`pixi install -e py`** builds `.pixi/envs/py/bin/asys` (the editable console script);
  that path is what `bin/sys` runs as `asys` (§8.9, lane L7) and what the root-owned
  install of D4 uses at `/opt/adminSys/.pixi/envs/py/bin/asys`.
- **Tests (the convention of every lane).** `pytest` runs with
  `pythonpath = ["src", "tests"]` and **no `__init__.py` in `tests/`** (C0 writes both):
  a test imports the fakes as `from fakes import FakeOsFamily, FakeRunner, FakeRootFs,
  make_host`, and gets `fake_fs`, `fake_runner`, `fake_host` from `tests/conftest.py`. Test
  files have unique base names across the whole `tests/` tree (no packages). **No test
  edits `sys.modules`, builds a local `FakeRunner` or a stand-in for `adminsys.core`**: a
  lane that coded against its own stub re-points its tests to the real fakes. A test that
  needs a role module not in the tree builds it in `tmp_path` and puts that on `sys.path`.
- **`asys`** is `adminsys.cli:main`; `pixi run asys` selects the `py` environment because
  the task exists there alone, as `cgitsync` does for `cgs`.
- **Imports**: absolute (`from adminsys.core.change import Change`); no module imports a
  sibling lane's module except through the names of this section.
- **`packages.ini` and `os/<family>/`** at the repository root stay data and stay where
  they are; `os/packages.py` finds the repository root by `ADMINSYS_ROOT`, else
  `Path(__file__).resolve().parents[3]`.

### 8.2 The command line (`cli.py`, lane C0)

```python
def main(argv: Sequence[str] | None = None) -> int: ...
def cmd_detect(args: argparse.Namespace) -> int: ...   # calls host.detect_host, host.render_detect
def cmd_plan(args: argparse.Namespace) -> int: ...     # load gate/roles -> engine.plan.build_plan -> render_plan
def cmd_apply(args: argparse.Namespace) -> int: ...    # same, then engine.apply.apply_plan
```

| Command | Options | Does |
|---|---|---|
| `asys detect` | `--root PATH` | prints `render_detect(detect_host(...))`, the lines of `bin/sys detect` |
| `asys plan [GATE.toml]` | `--role NAME` (repeatable), `--root PATH` | prints `render_plan(build_plan(...))`; changes nothing, needs no root; exit 0 |
| `asys apply [GATE.toml]` | `--role NAME` (repeatable), `--root PATH`, `--yes` | prints the same plan, then runs it through `apply_plan`; needs root |
| `asys users GATE.toml` | `--root PATH`, `--yes` | profiles, logins, groups, ACLs: prints its plan, asks, applies (§8.16.7) |
| `asys system GATE.toml` | `--root PATH`, `--yes` | the system roles of the declaration (`base`, `build`, `ssh-harden`) |
| `asys rebuild host --ref REF` | `--dir PATH`, `--root PATH`, `--yes` | `/opt/adminSys` at `REF`, `pixi install -e py`, root-only rights |
| `asys rebuild twin ACCOUNT GATE.toml` | `--dev STR`, `--root PATH`, `--yes` | the twin's environment, bootstrapped as its account (§8.17.10) |
| `asys twin-ready GATE.toml [ACCOUNT]` | `--deep`, `--root PATH` | read-only: ORX, DEVX and USRX readiness; exit 4 when not ready |
| `asys tw-connect NAME`, `asys twin install NAME` | `--dry-run` | serve a twin on a serving GATE (§8.17.9) |
| `asys register FILE\|-`, `asys unregister LOGIN` | `--gate`, `--dry-run`, `--yes`; `register`: `--profile`, `--login` | add or remove a login of the GATE (§8.17.9) |
| `asys --help`, `-h` | | usage of the commands above |
| `asys --version` | | `adminsys.__version__` |

- `GATE.toml` and `--role` combine: roles are `Gate.roles`, then each `--role`; neither
  given is a usage error. Without a gate file the level is `None`.
- `--root PATH` points `Fs` at a fake root (tests); the default is `/`. Commands are still
  run by a real `Runner`, so a test passes a `FakeRunner` to `main` through the **frozen
  test hook** `cli.RUNNER_FACTORY: Callable[[], Runner]`, a module variable of `cli.py`,
  default `Runner` (a test replaces it with `monkeypatch.setattr`).
- **`main` never raises `SystemExit`**: `--help` and `--version` return 0, an argparse usage
  error returns 2. It maps `UsageError` to 2, `NotRootError` and `SafetyRefusal` to 3, and
  any other `AdminSysError`, `ValueError` (a resource refusing its arguments at
  construction) and `OSError` (a file that cannot be read, e.g. by a non-root `plan`) to
  1, with one line `asys: error: <message>` on stderr and no traceback.
- **Role options.** For the role `gate` the command line builds `load_role("gate",
  gate=<Gate>)`, for `twin-host` `load_role("twin-host", twins=<Gate>.twins)`, for every
  other role `load_role(name)`; `gate` and `twin-host` without a GATE.toml are a usage
  error. `cmd_plan` exits 3 after printing the plan when it holds a refusal (§8.7).
- Exit codes: `0` done, `1` error (`AdminSysError`), `2` usage, `3` refused (`NotRootError`,
  `SafetyRefusal`), `4` not ready (`twin-ready` only, §8.16.7).
- **The four verbs** (AccessProfiles, §8.16.7) select roles as `--role` does and add no engine
  code; `plan` and `apply` still run every role. For the role `twin-host` the command line passes
  `twins`, `profiles` and `orx`, for `tw-connect` `twins` (what a serving GATE and `host-entry`
  add is §8.17.9); `gate`, `twin-host`, `tw-connect` and `host-entry` need a GATE.toml.
- `apply` without `--yes` shows the plan and asks `[y/N]` on a terminal; with no terminal
  and no `--yes` it refuses (exit 3).
- `pixi run asys --help` and the installed `asys` print the same, by construction: one
  parser, built in `cli.build_parser() -> argparse.ArgumentParser`.

### 8.3 The core (`core/`, lane C0)

```python
# core/errors.py
class AdminSysError(Exception): ...
class NotRootError(AdminSysError): ...
class SafetyRefusal(AdminSysError): ...        # e.g. ssh-harden would lock an account out
class CommandFailed(AdminSysError):            # Runner.run with check=True
    command: str; returncode: int; stderr: str
class GateError(AdminSysError): ...            # invalid gate TOML (raised by gate/)
class UnsupportedFamily(AdminSysError): ...

# core/types.py
ChangeKind = Literal["+", "~", "="]
class HostProtocol(Protocol):                  # what a Resource may touch of a host
    name: str
    os: OsFamily
    runner: Runner
    fs: Fs
    level: Level | None

# core/change.py
@dataclass(frozen=True)
class Change:
    kind: ChangeKind              # "+" to add, "~" to change, "=" already as wanted
    label: str                    # "package fail2ban", "directory /var", "sshd PasswordAuthentication no"
    command: str                  # the EXACT shell command apply runs; "" when kind == "="
    detail: str = ""              # optional second column of the plan, "" if none
    def runs(self) -> bool: ...   # True iff kind != "="

# core/runner.py
@dataclass(frozen=True)
class RunResult:
    command: str; returncode: int; stdout: str; stderr: str
    def ok(self) -> bool: ...

class Runner:                     # local only (D7): subprocess, never ssh
    def __init__(self, log: TextIO | None = None, shell: str = "/bin/bash") -> None: ...
    def run(self, command: str, *, check: bool = True, input: str | None = None) -> RunResult: ...
        # changes the machine; writes "$ <command>" to the log before running; raises CommandFailed
    def query(self, command: str) -> RunResult: ...
        # read-only, never raises, never logged as a change
    def is_root(self) -> bool: ...

# core/fs.py
class Fs:                         # reads the machine; real root "/" or a fake root
    def __init__(self, root: Path = Path("/")) -> None: ...
    def path(self, p: str) -> Path: ...                 # p is absolute; returns root / p
    def exists(self, p: str) -> bool: ...
    def read_text(self, p: str) -> str: ...             # FileNotFoundError if absent
    def listdir(self, p: str) -> list[str]: ...         # sorted names; [] if absent
    def stat_mode(self, p: str) -> int | None: ...      # st_mode & 0o7777, None if absent
    def owner(self, p: str) -> tuple[str, str] | None: ...  # (user, group) names, None if absent

# core/resource.py
class Resource(ABC):
    kind: ClassVar[str]           # "package", "service", ...  (label prefix)
    @abstractmethod
    def check(self, host: HostProtocol) -> ResourceState: ...   # reads the machine, changes nothing
    @abstractmethod
    def plan(self, host: HostProtocol) -> list[Change]: ...     # [] never; one "=" Change if satisfied
    def apply(self, host: HostProtocol) -> list[Change]: ...    # provided by C0: plan(), run each
        # Change with runs() through host.runner.run, return the ones run; idempotent
    def describe(self) -> str: ...                              # "package fail2ban"

@dataclass(frozen=True)
class ResourceState:
    present: bool                 # the thing exists as wanted
    current: Mapping[str, str] = field(default_factory=dict)   # what was read, for the plan label
```

Promises: `check` and `plan` call `host.runner.query` and `host.fs` only, never
`host.runner.run`; `plan` is pure given the machine; `apply` twice leaves the second run
with only `"="` changes; a `Resource` never names a package manager, a firewall, a service
unit or a sudo group, it asks `host.os` (§8.4).

### 8.4 The host and the OS family

```python
# host.py  (lane L1)
@dataclass
class Host:                       # satisfies HostProtocol
    name: str
    os: OsFamily
    runner: Runner
    fs: Fs
    level: Level | None = None
    pretty_name: str = ""         # PRETTY_NAME of /etc/os-release

def detect_host(fs: Fs | None = None, runner: Runner | None = None, name: str | None = None,
                level: Level | None = None, family: str | None = None) -> Host: ...
    # family: override, as ADMINSYS_FAMILY does; else ID / ID_LIKE of fs /etc/os-release;
    # name defaults to the hostname; raises UnsupportedFamily
def render_detect(host: Host) -> str: ...
    # the eight lines of `bin/sys detect`: adminSys, family, pretty name, pkg manager,
    # admin group, ssh service, MAC, os layer; same labels, same column

# os/base.py  (lane C0)
class OsFamily(ABC):
    family: ClassVar[str]         # "rhel" | "debian"
    label: ClassVar[str]          # OS_LABEL
    pkg_manager: ClassVar[str]    # OS_PKG_MANAGER
    mac: ClassVar[str]            # OS_MAC
    admin_group: ClassVar[str]    # OS_ADMIN_GROUP: "wheel" | "sudo"
    ssh_unit: ClassVar[str]       # OS_SSH_SERVICE: "sshd" | "ssh"

    # packages: commands are returned, never run
    @abstractmethod
    def pkg_installed_cmd(self, pkg: str) -> str: ...      # exit 0 iff installed (os_pkg_installed)
    @abstractmethod
    def pkg_install_cmd(self, pkg: str) -> str: ...        # os_pkg_install, non-interactive
    @abstractmethod
    def pkg_refresh_cmd(self) -> str: ...                  # os_pkg_refresh
    @abstractmethod
    def upgrade_cmd(self) -> str: ...                      # os_upgrade
    @abstractmethod
    def autoremove_cmd(self) -> str: ...                   # os_autoremove
    @abstractmethod
    def list_updates_cmd(self) -> str: ...                 # os_list_updates
    @abstractmethod
    def needs_reboot_cmd(self) -> str: ...                 # os_needs_reboot, exit 0 iff needed
    @abstractmethod
    def extra_repos_cmds(self) -> list[str]: ...           # os_extra_repos ([] on debian)
    @abstractmethod
    def fix_context_cmd(self, path: str) -> str | None: ...  # os_fix_context (None on debian)

    # package data (packages.ini): concrete, here, no distribution name in the code
    def groups(self) -> list[str]: ...                     # every [section]
    def default_groups(self) -> list[str]: ...             # DEFAULT_GROUPS of os/packages.py that exist
    def packages(self, group: str) -> list[str]: ...       # names of one group; KeyError if unknown

    # services: a resource gives a LOGICAL id, never a unit. The unit names AND every
    # systemctl command are written in os/rhel.py and os/debian.py only.
    SERVICE_IDS: ClassVar[tuple[str, ...]] = ("ssh", "firewall", "intrusion-guard", "time-sync", "auto-update")
    SERVICE_UNITS: ClassVar[Mapping[str, str]]             # EVERY id of SERVICE_IDS -> unit, set by
                                                           # each family (no default, no special case)
    def service_unit(self, service_id: str) -> str: ...    # concrete: SERVICE_UNITS lookup; KeyError if unknown
    @abstractmethod
    def service_enabled_cmd(self, service_id: str) -> str: ...   # exit 0 iff enabled and active
    @abstractmethod
    def service_enable_cmd(self, service_id: str) -> str: ...    # enable and start; must never cut the session
    @abstractmethod
    def service_disable_cmd(self, service_id: str) -> str: ...   # stop and disable (idempotent)
    @abstractmethod
    def service_reload_cmd(self, service_id: str) -> str: ...    # reload, restart when it cannot reload

    # firewall
    @abstractmethod
    def firewall_rule_present_cmd(self, rule: FirewallRule) -> str: ...   # exit 0 iff open
    @abstractmethod
    def firewall_rule_add_cmd(self, rule: FirewallRule) -> str: ...       # permanent, then reload

    # accounts and sshd
    def sudo_group(self) -> str: ...                       # == admin_group
    def sshd_validate_cmd(self) -> str: ...                # sshd -t (concrete)
    def sshd_dropin_dir(self) -> str: ...                  # "/etc/ssh/sshd_config.d" (concrete)
```

**One design for the OS boundary** (amended after wave A; the first draft put systemctl in
`os/base.py` and wrote the unit names twice). `os/base.py` and `os/packages.py` name no
package manager, firewall, service unit or init command; the guard of lane L8 scans them.
Whatever names one is declared **abstract** in `OsFamily` and written in `os/rhel.py` and
`os/debian.py`, even when the two bodies are alike: that duplication is the price of the
rule. There is **no mixin and no shared stub class**: `Rhel(OsFamily)` and
`Debian(OsFamily)` subclass the base directly. `DEFAULT_GROUPS` lives once, in
`os/packages.py` (the `GROUPS_DEFAULT` of `common/base.sh`), and `OsFamily.default_groups`
imports it. What every family does the same and without a name stays concrete in the base:
the package data, `service_unit`, `sudo_group`, `sshd_validate_cmd`, `sshd_dropin_dir`.

- **C0** makes the four `service_*_cmd` abstract and `SERVICE_UNITS` a bare annotation,
  removes the `"ssh"` special case of `service_unit`, imports `DEFAULT_GROUPS` from
  `os/packages.py`, and gives `FakeOsFamily` the four methods and a full `SERVICE_UNITS`.
- **L1** deletes `FamilyMixin`, `StubOsFamily` and the `try/except ImportError` fallbacks in
  `os/rhel.py`, `os/debian.py` and `host.py`, and writes in each family file the full
  `SERVICE_UNITS`, the four `service_*_cmd` (`systemctl enable --now`, `systemctl disable
  --now`, `systemctl reload-or-restart`, `is-enabled` and `is-active`) and its special
  cases (RHEL `dnf-automatic.timer`; Debian firewall and unattended-upgrades).
- **The session must never be cut.** On Debian, `service_enable_cmd("firewall")` opens the
  sshd port itself before `ufw --force enable` (as `os/debian/os.sh` does); on RHEL the
  firewall rule needs the daemon running. So a role lists `Service("firewall")` **before**
  its `FirewallRule`s, on both families.
- **Disabling.** `service_disable_cmd("ssh")` would cut the session and no role may call
  it (`Service("ssh", enabled=False)` is for tests only). Disabling a unit whose package is
  not installed fails, so a role lists `Package` before the `Service` of that package.
  `service_disable_cmd("firewall")` on Debian runs `ufw --force disable` then
  `systemctl disable --now`.
- Both families' `service_enabled_cmd` are queries (no side effect), as `Resource.check`
  requires.

`OsFamily` subclasses: `Rhel` (`os/rhel.py`), `Debian` (`os/debian.py`), both with a
no-argument constructor. The registry is `FAMILIES: dict[str, type[OsFamily]]` and
`get_family(name: str) -> OsFamily`, both in `os/__init__.py` (C0), which imports the two
modules (the registry tolerates a missing module only until merge). `os/packages.py` (L1) exposes `read_packages_ini(path: Path) -> dict[str, list[str]]`
(the format `pkg_group` of `lib/common.sh` reads) and `packages_ini_path(family: str) ->
Path`. The service ids of the five logical services map as: `ssh` -> `ssh_unit`;
`firewall` -> firewalld | ufw; `intrusion-guard` -> fail2ban; `time-sync` -> chronyd |
chrony; `auto-update` -> dnf-automatic.timer | unattended-upgrades. Only these two files
write those names.

### 8.5 The resources

Every constructor takes keyword-friendly arguments exactly as below, is a frozen
dataclass, and subclasses `Resource`. `kind` is the label prefix.

```python
# resources/package.py   (L2a)
@dataclass(frozen=True)
class Package(Resource):   name: str                                    # kind "package"
@dataclass(frozen=True)
class Service(Resource):   service_id: str; enabled: bool = True        # kind "service"; one of OsFamily.SERVICE_IDS

# resources/firewall.py  (L2b)
@dataclass(frozen=True)
class FirewallRule(Resource):                                           # kind "firewall"
    rule_kind: Literal["service", "port"]; value: str; proto: str = "tcp"
    # ("service", "ssh") or ("port", "8443"); the family turns it into a command

# resources/sshd.py  (L2c)
@dataclass(frozen=True)
class SshdSetting(Resource):                                            # kind "sshd"
    key: str; value: str
    dropin: str = "01-adminsys-hardening.conf"     # file name under os.sshd_dropin_dir()
    guard: bool = True        # refuse (SafetyRefusal) when an account has no authorized key
    # label "sshd <key> <value>"; apply validates with os.sshd_validate_cmd() then reloads

# resources/pixi.py  (L2d)
@dataclass(frozen=True)
class PixiInstall(Resource): prefix: str = "/usr/local/bin"             # kind "pixi"

# resources/account.py  (L3a)
@dataclass(frozen=True)
class Group(Resource):                                                  # kind "group"
    name: str; gid: int | None = None; system: bool = False
@dataclass(frozen=True)
class User(Resource):                                                   # kind "user"
    name: str; groups: tuple[str, ...] = (); shell: str = "/bin/bash"
    home: str | None = None; uid: int | None = None; system: bool = False
    create_home: bool = True

# resources/directory.py (L3b)
@dataclass(frozen=True)
class AclEntry:  principal_kind: Literal["user", "group"]; principal: str; perms: str; default: bool = False
@dataclass(frozen=True)
class Quota:     soft: str; hard: str                                   # "10G", "12G"; filesystem quota
@dataclass(frozen=True)
class Directory(Resource):                                              # kind "directory"
    path: str; owner: str = "root"; group: str = "root"; mode: str = "0755"
    acl: tuple[AclEntry, ...] = (); quota: Quota | None = None

# resources/authorized_key.py (L3c)
@dataclass(frozen=True)
class AuthorizedKey(Resource):                                          # kind "authorized_key"
    user: str; public_key: str; path: str | None = None   # default ~user/.ssh/authorized_keys
    # public_key is one public-key line; a private key is refused (SafetyRefusal)

# resources/omniscience.py (L3c)
@dataclass(frozen=True)
class PublicKey:  identity: str; key: str; comment: str = ""
def read_public_keys(omniscience_dir: Path, identity: str | None = None) -> list[PublicKey]: ...
    # reads the published *.pub files only; never a private key, UniversalKey or token
```

`Directory` creates the directory when absent (`install -d`), then owner, group, mode, ACL
(`setfacl`), quota; its label is `directory <path>`; the plan example of §3.1
(`chmod 2770 /data/twin/x ; chgrp devx-x /data/twin/x`) is one `~` change whose command joins its parts
with ` ; `.

Promises added after wave A (they describe what the lanes built and what a role may rely on):

- **Arguments are validated at construction** and a bad one raises `ValueError`
  (`FirewallRule` kind, port, protocol and service name; `SshdSetting` keyword, value and
  drop-in name; `Directory` path and mode; `AclEntry`; `Quota`; `AuthorizedKey` user and
  path). A role therefore builds resources inside `resources(host)`, where the command line
  turns the error into exit 1 (§8.2). `AuthorizedKey` raises `SafetyRefusal` at construction
  for a private key or anything that is not one public-key line, and stores the normalised
  line (`type blob comment`).
- **`Service(service_id, enabled=False)`** plans one `~` change running
  `host.os.service_disable_cmd(service_id)` when the service is enabled or active, and `=`
  otherwise. `enabled=True` plans `+` with `service_enable_cmd`.
- **`SshdSetting.plan` may raise `SafetyRefusal`** (the lockout guard of docs/02): it
  reads `/etc/passwd` and each login account's `~/.ssh/authorized_keys` through `host.fs`,
  refuses when one has no key, and checks that `sshd_config` includes the drop-in
  directory. **Known limits, for the `ssh-harden` role (J1):** it ignores a custom
  `AuthorizedKeysFile`, `AllowUsers`/`AllowGroups` and an earlier drop-in that already sets
  the keyword (sshd keeps the first value it reads, so `01-` must stay first); `check` reads
  only its own drop-in.
- **`PixiInstall`** is satisfied by an executable `prefix/pixi` and `/etc/profile.d/pixi.sh`;
  it does not upgrade (question for the owner, §8.11).
- **`User`** only adds groups, never removes one, has no primary-group argument, and sets
  the login shell to `shell` (default `/bin/bash`) on an existing account: a role that must
  not change a service account passes its current shell. **`Group`** compares `gid` only.
- **`Directory.quota`** is a **group quota** on the directory's group
  (`setquota -g <group> ... -a`, read with `repquota -g -a`), not a per-directory limit
  (question for the owner, §8.11); no level uses it.
- **`read_public_keys`**: the identity is the first folder under `omniscience_dir`, or the
  file stem of a `*.pub` placed directly in it; hidden folders and symlinks are skipped;
  a `*.pub` holding private-key material raises `SafetyRefusal`. This layout is the lane's
  assumption (question for the owner, §8.11).
- **Reading as non-root.** `check` and `plan` never raise on a file they cannot read:
  they treat it as unproven (`AuthorizedKey.check` must catch `OSError`, as
  `SshdSetting` does).

### 8.6 Role, Level, Gate

```python
# roles/role.py   (lane L4)
class Role(ABC):
    name: ClassVar[str]           # "base", "build", "ssh-harden", "gate", "twin-host"
    description: ClassVar[str]
    @abstractmethod
    def resources(self, host: HostProtocol) -> list[Resource]: ...   # order matters

def load_role(name: str, **options: Any) -> Role: ...
    # imports adminsys.roles.<name with "-" -> "_">, takes its module attribute ROLE (a Role
    # subclass), builds it with **options; ValueError("unknown role") otherwise.
    # No shared registry file: adding a role is adding a module.
def available_roles() -> list[str]: ...                  # module names under roles/, "-" restored

# roles/base.py, build.py, ssh_harden.py   (wave B, lane J1; each exposes ROLE)
class Base(Role):       def __init__(self, groups: Sequence[str] | None = None,
                                     with_groups: Sequence[str] = (), services: bool = True) -> None: ...
class Build(Role):      def __init__(self, with_autotools: bool = False) -> None: ...
class SshHarden(Role):  def __init__(self, settings: Mapping[str, str] | None = None, guard: bool = True) -> None: ...

# roles/gate.py, twin_host.py   (wave B, lane J2; each exposes ROLE; signatures amended by §8.13.5)
class GateRole(Role):     def __init__(self, gate: Gate) -> None: ...        # name "gate"; resources =
    # ORX.resources(host.os), TwinHostRole(gate.twins, gate.profiles, gate.orx).resources(host),
    # then TwConnectRole(gate.twins) (amended by §8.16.5),
    # so that roles = ["base", "ssh-harden", "gate"] of the GATE file also makes the TWIN places
class TwinHostRole(Role): def __init__(self, twins: Sequence[Twin], profiles: Profiles = Profiles(),
                                        orx: Sequence[str] = ()) -> None: ...  # name "twin-host"

# levels.py and gate/schema.py: amended by ticket HostLevels, frozen in §8.13.3 and §8.13.4
# (the levels are ORX, DEVX and USRX; Gate has no `level`; Twin, PRIVATE_ROOT and PUBLIC_ROOT stay).
# gate/load.py
def load_gate(path: Path) -> Gate: ...                    # tomllib, then validate
```

- The TOML of the declaration is §8.13.4's. `gate/schema.py` no longer imports `levels.py`.
- **Name resolution.** The ticket calls both the parsed declaration and the J2 role
  `Gate`. Frozen: `gate.schema.Gate` is the declaration; J2's role class is `GateRole`,
  its role name `"gate"`. `TwinHostRole` is the role named `"twin-host"`.
- **TWIN places.** `<account>` is the TWIN's name. What `TwinHostRole` makes, with the
  groups, the modes and the three data places, is §8.13.2 and §8.13.5; the table there
  replaces the `as-dev` public group, the `/data` and `/data/twin` modes and the rule
  that adminSys makes nothing in a user's home, which this section held until 0.3.0.
  The private area `Twin.area` (default `/var/twin/<account>`), `account:account`, `0750`;
  `/home/<account>/.cgs`, made with the account's default mode (owner `account:account`), and
  inside it `/home/<account>/.cgs/.ukey`, an **empty** directory, `account:account`, `0700`, the
  only UniversalKey place (genkey's `~/.cgs/.ukey`; Molo1Takeover D7, frozen 2026-12-16; no host
  was applied with the old `/home/<account>/.ukey`, so nothing migrates); and the one-level parent of each private area (`root:root`, `0755`,
  left out when a level owns it) are unchanged. **Nothing is created in `/run`**. No key
  is created, read or written (D6 of AsPackage: `asys apply` makes accounts and areas,
  never calls `cgitsync bootstrap`).
- **Private-area validation** (`gate/schema.py`): a private area may not equal the public
  area of any TWIN (`/data/twin/<account>`), nor be `/data/twin` or below it. The message
  names the TWIN whose account derives the public path. `roles/twin_host.py` takes
  `PUBLIC_ROOT` from `gate/schema.py`.
- `Level` directories (§3.3) are frozen as paths; the modes are `levels.py`'s data (§8.13.3).
  There is no `/dat`: it was a typo of §3.3 and is gone.

### 8.7 The engine (lane L4)

```python
# engine/plan.py
@dataclass(frozen=True)
class PlanEntry:
    resource: Resource
    changes: tuple[Change, ...]       # () when the resource refused
    refusal: str = ""                 # the SafetyRefusal message, "" when none
@dataclass(frozen=True)
class Totals:     add: int; change: int; unchanged: int
@dataclass(frozen=True)
class Plan:
    host: HostProtocol; role_names: tuple[str, ...]; entries: tuple[PlanEntry, ...]
    def totals(self) -> Totals: ...         # counts "+", "~", "=" Changes
    def changes(self) -> list[Change]: ...  # every Change with runs()
    def refusals(self) -> list[PlanEntry]: ...   # entries whose refusal is not empty
def build_plan(host: HostProtocol, roles: Sequence[Role]) -> Plan: ...
    # level resources first when host.level is not None, then each role in order;
    # a resource listed twice is planned once (equal frozen dataclasses);
    # a SafetyRefusal raised by a resource's plan does not stop the plan: it becomes that
    # entry's refusal and the other resources are still planned
def render_plan(plan: Plan) -> str: ...
    # the display of §3.1: a header "host <name> (<family>, <pretty name>) — level <L>",
    # one line per Change "<kind> <label>   <command>", with the optional detail AFTER the
    # command as a shell comment ("<command>  # <detail>") so a line can be pasted into a
    # shell; a refusal is "! <label>   refused: <message>"; the footer
    # "<n> to add, <n> to change, <n> unchanged" plus ", <n> refused" when there is one;
    # header "level none" when the host has no level

# engine/apply.py
@dataclass(frozen=True)
class ApplyResult:  applied: tuple[Change, ...]; failed: Change | None = None; error: str = ""
def require_root(host: HostProtocol) -> None: ...   # NotRootError unless host.runner.is_root()
def apply_plan(plan: Plan) -> ApplyResult: ...
    # require_root; raises SafetyRefusal when plan.refusals() is not empty (nothing runs);
    # then runs EXACTLY the Changes of plan.changes(), in order, through host.runner.run,
    # each logged by the Runner before it runs: what the admin confirmed is what runs, the
    # plan is never recomputed. Stops at the first CommandFailed; ApplyResult.failed is that
    # very Change (no matching on the command text). Resource.apply stays for direct use.
```

### 8.8 The fakes (`tests/fakes.py` and `tests/conftest.py`, lane C0)

```python
class FakeOsFamily(OsFamily):
    # family "fake"; every *_cmd returns a recognisable string, e.g. pkg_install_cmd("x") ==
    # "fake-install x"; groups from a dict given to the constructor; implements the four
    # service_*_cmd and a full SERVICE_UNITS (ssh included) like any family
    def __init__(self, groups: Mapping[str, Sequence[str]] | None = None) -> None: ...

class FakeRunner(Runner):        # no subprocess
    def __init__(self, responses: Mapping[str, RunResult | int] | None = None,
                 default_returncode: int = 0, root: bool = True,
                 default_query_returncode: int | None = None) -> None: ...
        # default_returncode answers run(); default_query_returncode answers query() and is
        # default_returncode when None. 0 means "present / succeeded": a test that wants an
        # absent resource passes default_query_returncode=1 (run() then still succeeds)
    calls: list[str]             # every run() command, in order
    queries: list[str]           # every query() command, in order
    def set_state(self, command: str, returncode: int, stdout: str = "") -> None: ...
        # what a later run()/query() of exactly that command returns
    # a run() whose command is a key of the "installed" map flips the matching query to 0:
    def mark_applied(self, run_command: str, query_command: str) -> None: ...

class FakeRootFs(Fs):            # an Fs over a temporary directory
    def __init__(self, root: Path) -> None: ...
    def put(self, p: str, text: str = "", mode: int = 0o644,
            owner: tuple[str, str] = ("root", "root")) -> None: ...   # owner is recorded, not chowned
    def os_release(self, id: str, id_like: str = "", pretty: str = "") -> None: ...

def make_host(family: OsFamily | None = None, level: Level | None = None, root: bool = True,
              fs_root: Path | None = None) -> Host: ...     # a Host built from the fakes

@pytest.fixture  def fake_fs(tmp_path) -> FakeRootFs
@pytest.fixture  def fake_runner() -> FakeRunner
@pytest.fixture  def fake_host(fake_fs, fake_runner) -> Host
```

`make_host` returns a `Host` (L1's class; the `SimpleNamespace` fallback is dropped at the
merge). A lane's tests use only these names and the convention of §8.1.
`FakeRunner` is how idempotence is tested: a resource's `apply` calls
`mark_applied`-registered commands, and the second `plan` must return only `"="`.

### 8.9 Which lane owns which file

No two lanes write the same file. A path under `src/adminsys/` unless it starts with
`tests/`, `.config/`, `bin/`, `TUTOS/`, `docs/` or is a root file. Each lane also owns
`tests/test_<module>.py` for each module it owns.

**Wave A**

| Lane | Owns |
|---|---|
| **C0** | `pyproject.toml`, `pixi.toml`, `.gitignore` (adds `__pycache__/`, `*.egg-info/`, `.pytest_cache/`, `.ruff_cache/`, `dist/`), `__init__.py` and `__main__.py` of every package directory, `cli.py`, `core/*`, `os/base.py`, `os/__init__.py`, `tests/fakes.py`, `tests/conftest.py`, `tests/test_core.py`, `tests/test_cli.py` |
| **L1** | `os/rhel.py`, `os/debian.py`, `os/packages.py`, `host.py`, `tests/test_rhel.py`, `tests/test_debian.py`, `tests/test_packages.py`, `tests/test_host.py` |
| **L2a** | `resources/package.py`, `resources/service.py`, `tests/test_package.py`, `tests/test_service.py` |
| **L2b** | `resources/firewall.py`, `tests/test_firewall.py` |
| **L2c** | `resources/sshd.py`, `tests/test_sshd.py` |
| **L2d** | `resources/pixi.py`, `tests/test_pixi.py` |
| **L3a** | `resources/account.py`, `tests/test_account.py` |
| **L3b** | `resources/directory.py`, `tests/test_directory.py` |
| **L3c** | `resources/authorized_key.py`, `resources/omniscience.py`, `tests/test_authorized_key.py`, `tests/test_omniscience.py` |
| **L4** | `engine/plan.py`, `engine/apply.py`, `roles/role.py`, `tests/test_plan.py`, `tests/test_apply.py`, `tests/test_role.py` |
| **L5** | `gate/schema.py`, `gate/load.py`, `tests/test_schema.py`, `tests/test_load.py` |
| **L6** | `levels.py`, `tests/test_levels.py` |
| **L7** | `.config/asys.cgs` (the file was `as.cgs` until HT-BETA 0.1.7), `bin/sys` |
| **LH** | `tests/containers/` (all files); LH keeps the folder in wave B |
| **L8** | `tests/guards/` (all files) |
| **L9** | `TUTOS/Install-a-GATE.md` (new), `TUTOS/Config-server-Infra-DigitalTwin.md`, the `asys` section of `README.md` (its other sections are not L9's) |

**`bin/sys`, as L7 froze it** (amended): `detect` and every other existing command stay
bash. `plan` and `apply` exec `asys`. When `id -u` is 0 (whatever the command, so
`sudo bin/sys plan` too) only the root-owned install is run: `$ADMINSYS_ASYS_ROOT` or
`/opt/adminSys`, file `.pixi/envs/py/bin/asys`, refused unless every component of its real
path is root-owned and not group- or world-writable. Otherwise it tries that path, then the
project's `.pixi/envs/py/bin/asys`, then `asys` on `PATH`. The rest of the tree under
`/opt/adminSys` is made root-owned by the install steps of `.config/asys.cgs`.

**Wave B**

| Lane | Owns |
|---|---|
| **J1** | `roles/base.py`, `roles/build.py`, `roles/ssh_harden.py`, `tests/test_role_base.py`, `tests/test_role_build.py`, `tests/test_role_ssh_harden.py`, `tests/parity/` |
| **J2** | `roles/gate.py`, `roles/twin_host.py`, `tests/test_role_gate.py`, `tests/test_role_twin_host.py` |
| **J3** | `TUTOS/Install-a-GATE.md`, `TUTOS/Config-server-Infra-DigitalTwin.md`, `README.md`, `docs/`, `CLASSIFICATION.md`, `bin/sys` (retirements per D2), and this file outside §8 |

Shared files written only at a gate, by the orchestrator: `CHANGELOG.md`, the version
fields (`pixi.toml`, `pyproject.toml`, `lib/common.sh`, the README title), `pixi.lock`,
`.agent/.local/.dev/scripts/bump_version.sh`, and §8 of this file. A worker that needs a
change in one of them, or in a signature above, stops and reports it.

### 8.10 What the freeze does not decide

- The text of a plan line beyond §8.7's shape, and the commands each `OsFamily` method
  returns, are the lanes' (L1, L2, L3, L4), tested against `bin/sys` and `os/<family>/os.sh`.
- Roles and resources outside the lists above (a `Role` for `update`, a `Service` for
  timers) are not part of AsPackage.
- Nothing here reads a private key, a UniversalKey or a token; L8 tests it on the imports
  and the file accesses.

### 8.11 Amendments after wave A (2026-12-08)

The orchestrator quoted each lane against the merged files of all of them. These amend
§8.1 to §8.9 above (the text there is already the amended one); this list says why, and
which lane changes.

| # | Amendment | Lane that changes |
|---|---|---|
| 1 | One OS boundary design: `service_*_cmd` abstract, `SERVICE_UNITS` complete in each family file, no mixin, no stub base, `DEFAULT_GROUPS` once (§8.4) | C0, L1 |
| 2 | Tests use the real fakes through `from fakes import ...`, no `sys.modules` edits, no local runner or core stand-in, no `tests/__init__.py` (§8.1) | every lane with tests |
| 3 | `main` never raises `SystemExit`; `ValueError` and `OSError` exit 1; `RUNNER_FACTORY` is a module variable (§8.2) | C0 |
| 4 | `OsFamily.service_disable_cmd` added; `Service(enabled=False)` plans a `~` change (§8.4, §8.5) | C0, L1, L2a |
| 5 | A `SafetyRefusal` in a resource's plan becomes a refusal line of the plan, exit 3, and `apply_plan` refuses (§8.5, §8.7) | L4, C0 |
| 6 | `apply_plan` runs the displayed Changes, never recomputes; `failed` is the Change itself (§8.7) | L4 |
| 7 | A plan line shows `command  # detail`, never the detail bare after the command (§8.7) | L4 |
| 8 | `FakeRunner(default_query_returncode=...)`; `FakeOsFamily` follows 1 and 4 (§8.8) | C0 |
| 9 | `pyproject.toml` version is HT-BETA's (0.1.7) and ruff selects its rules; `pixi.toml` and `.gitignore` are edited on HT-BETA's versions (§8.1) | C0 |
| 10 | Config files are `.config/asys.cgs` and `.config/asys-dev-beta.cgs`; `pixi install -e py` yields `.pixi/envs/py/bin/asys` (§2, §8.1, §8.9) | L7 |
| 11 | `bin/sys` trusts only the root-owned install whenever it runs as root, `plan` included (§8.9) | L7 |
| 12 | Debian opens the sshd port before `ufw --force enable`; roles list `Service("firewall")` before the rules (§8.4) | L1 (J1 later) |
| 13 | Guards skip docstrings, and allow the refusal markers only in `resources/omniscience.py` and `resources/authorized_key.py` (comparisons, never a file access) | L8 |
| 14 | The containers run systemd (`/sbin/init`, podman `--systemd=always`) and match the tested target (AlmaLinux 10); the copy of the tree excludes `.claude` | LH |

| 15 | Roles list `Package` before its `Service`, and `Service("firewall")` before the `FirewallRule`s; no role disables `ssh` (§8.4) | J1 (rule), L1 (done) |
| 16 | `FakeRunner.mark_applied` stays "flip a query to 0": a returncode argument is not needed by any lane yet | none |
| 17 | The command log "written before the command runs" is tested on the real `Runner` (`test_core.py`); `FakeRunner` records `calls` and `queries` but writes no log | none |

| 18 | Guards: the OS-name guard ignores the module path `adminsys.resources.service` (and `resources.service`) and still flags a unit such as `sshd.service`; the secret guard allows the one string `.ukey` in `roles/twin_host.py` only, now reached as `.cgs/.ukey` (an empty directory name, never a file read), and still flags any other `.ukey` string anywhere | L8 |
| 19 | `roles/base.py` imports `Service` normally (`from adminsys.resources.service import Service`); the `vars()` workaround goes once the guard of 18 is merged | J1 |
| 20 | `GateRole` includes the TWIN places (`TwinHostRole(gate.twins)`); `twin-host` stays usable alone, duplicates are planned once | J2 |
| 21 | The roles are delivered without the system upgrade, the package index refresh, the extra repositories, a file resource (intrusion-guard jail, tmpfiles) and the skip-a-missing-package behaviour of `sys base`: parity with `bin/sys base` is not claimed; follow-up ticket (the `OsFamily` commands exist, resources must wrap them) | none, new ticket |
| 22 | `tests/parity/` cannot pass on a fresh container until the harness installs the package inside it (`run_asys`); it is a skeleton until then | follow-up ticket |

| 23 | Owner: the agent-socket directory `/run/adminsys/agent/<account>` is dropped (nothing in `/run`); `.cgs/.ukey` is the only UniversalKey place (§8.6, §8.13.2) | J2 (done), J3 (done) |
| 24 | Owner: `Twin.area` is optional and means the private area, default `/var/twin/<account>`; the public area `/data/twin/<account>` is derived by the role. Its group and the parents' modes are amended by §8.13 (`account:devx-<account>` `2770`, `/data/twin` `root:root` `0755`) | L5, J2 (done) |
| 25 | `roles/twin_host.py` imports `PUBLIC_ROOT` from `gate/schema.py` (one source), its description holds no phrase the secret guard reads as a key, and the schema refuses a private area at or below `/data/twin` | J2, L5 |

**Owner answers (wave A).** `Directory.quota` stays a group quota. The `.omniscience`
layout of `read_public_keys` stays the lane's layout, an assumption to verify against the
real ledger before J2 relies on it. `PixiInstall` never upgrades.

**Owner answers (wave B).** Area mode `0750` `account:account` and no `Group` resource for
the account are kept. The agent-socket directory is dropped, so reboot persistence is moot.
The TWIN layout is the one of §8.6: private data in `/var/twin/<account>`, public data in
`/data/twin/<account>`. The quota, the `.omniscience` layout and `PixiInstall` answers are
unchanged.

### 8.13 Host levels and data places

*Frozen: 2026-12-14, by the orchestrator of ticket `HostLevels` (its F0, the gate G1 of the
roadmap `TowardsHTBS`). Names, signatures and promises, no logic. HTBS's `htbs-dev-beta.cgs`
is written against §8.13.2, and the four lanes of `HostLevels` (LV, GT, TH, JA) code against
§8.13.3 to §8.13.5. It amends §8.6 and §8.11 row 24; where they differ, this section wins.
Owner answers of 2026-12-14 (D1 to D6) are settled in §8.13.7. **Amended by §8.16 on
2026-12-22**: the levels are host-wide profiles, `[[person]]` is gone, and the places gain ACLs;
where §8.13.1, §8.13.2, §8.13.4, §8.13.5 and §8.16 differ, §8.16 wins.*

```mermaid
graph TD
    TOML["GATE.toml<br/>[gate] [host] orx · [[twin]] · [[person]]"] -->|"gate.load.load_gate"| G["schema.Gate<br/>orx · twins · persons"]
    G --> GR["GateRole"]
    GR -->|"ORX.resources"| OL["as-orx · sudo group<br/>/var · /home"]
    GR --> TH["TwinHostRole(twins, persons, orx)"]
    TH --> PT["per twin: devx-ACCOUNT, usrx-ACCOUNT,<br/>account, three data places"]
    TH --> PP["per person: account (locked),<br/>GroupMembers, /home/LOGIN/twin/ACCOUNT"]
    LV["levels.twin_group"] -.->|"names the groups"| TH
```

#### 8.13.1 Names

ORX, DEVX and USRX are the machine axis of atCGS's plan `RolesClarification`: the three
levels a person holds on a host. adminSys **cites** them and owns only what each holds on a
machine: groups, directories, modes and ACLs. It never decides a person's level beyond what
the declaration says. `DEV` and `USR` were adminSys's spelling until 0.3.0 and are refused
(§8.13.4); no machine level is spelled so in `src/`, `tests/` or a user document. A twin's
**account** is the Unix account named by `[[twin]] account`; a **login** is a person's.

**Since AccessProfiles (§8.16) the three levels are held for the whole host**, through three
profiles, each a locked user and a group, and a login is given one level for every twin. A twin's
groups remain, and their members are derived from the profiles.

| Level | Held by | Unix group | Holds |
|---|---|---|---|
| **ORX** | the logins of `[host] orx` | `as-orx`, and the server's administrative group (`wheel` or `sudo`) | runs the host; the twin's pipeline runs as the ORX account |
| **DEVX** | the logins of `[host] devx`, and ORX | `as-devx`; on each twin `devx-<account>` | develops every twin: reads and writes `/data/twin/<account>` |
| **USRX** | the logins of `[host] usrx`, and DEVX and ORX | `as-usrx`; on each twin `usrx-<account>` | uses every twin: receives its answer in `/home/<login>/twin/<account>`; **never reads `/data`** |

A group name is at most 32 characters, so an account is at most **27** (32 minus the 5 of
`devx-`).

#### 8.13.2 The data places, and the rule a twin's `.cgs` follows

| Path | Owner:group, mode | Holds | Who |
|---|---|---|---|
| `/var`, `/home` | `root:root`, `0755` | level directories, made by ORX | everyone |
| `/var/twin/<account>` (`Twin.area` when declared) | `<account>:<account>`, `0750` + ACL `g:as-orx:r-x` | the twin's **sensitive** data (N2) | the account, and ORX reading; never DEVX or USRX |
| `/data`, `/data/twin` | `root:root`, `0755`, made with the first twin | parents only | traverse only |
| `/data/twin/<account>` | `<account>:devx-<account>`, `2770` + ACL `as-orx` and `as-devx` `rwx`, access and default | **development** data, and the outputs the pipeline publishes (`.bin`) (N4) | the account, DEVX and ORX; **no USRX access**: no mode or ACL names `usrx-<account>` or `as-usrx` |
| `/home/<login>`, `/home/<login>/twin` | `<login>:<login>`, `0710`, with ACL `u:<account>:--x` for each twin the person holds | traverse path only, so the account can reach its leaf | the person; each account may traverse |
| `/home/<login>/twin/<account>` | `<login>:<account>`, `2770` | the twin's **answer** to that person (the HTAS API answer), for **every** login and **every** twin (§8.16 D3) | the person (owner); the account writes (group) |
| `/home/<account>` | `<account>:<account>`, `0750` (the ACL mask) + ACL of `as-devx`, `as-usrx` (§8.16.5) | the twin's home, N5: its content to the first level is `rwx` for DEVX and `r-x` for USRX; `.ssh`, `.gnupg` and `.cgs` have **no ACL** (N1) | the account; DEVX writes, USRX reads |
| `/var/lib/twin-keys/<account>` | `<account>:as-orx`, `2750` | N3, made by the role `tw-connect` | the account; ORX reads |
| `/home/as-orx`, `/home/as-devx`, `/home/as-usrx` | `<profile>:<profile>`, `0700` | the homes of the profile users (D2) | nobody |
| `/usr/local/bin/tw-connect`, `/usr/local/lib/tw/{tw-gate,tw-keys}`, `/etc/sudoers.d/tw-connect` (serving GATE only) | `root:root`, `0755`, `0755`, `0440` | the connection of a profile to a twin (§8.16.6) | root writes; profiles run |
| `/home/<account>/.cgs` | `<account>:<account>`, the account's default mode (not forced) | parent of the UniversalKey place; also holds the Operating Spaces the account installs | the account |
| `/home/<account>/.cgs/.ukey` | `<account>:<account>`, `0700` | an empty folder, the only UniversalKey place (genkey's `~/.cgs/.ukey`; was `/home/<account>/.ukey` until Molo1Takeover) | the account |
| `/data/twin/<account>/dvc-store/`, `/data/twin/<account>/.dvc-cache/` | inside the `2770` place above | a twin's DVC remote store and cache on a host (Molo1Takeover D3); no shared cache across twins | the account and the twin's DEVX group |

Nothing else is made in a person's home. `/dat` does not exist, and `/data` is no longer
`as-dev`.

**The rule a twin's `.cgs` follows** (the one HTBS's `htbs-dev-beta.cgs` applies): sensitive data, and anything that must never reach a DEVX or a
USRX, mount at `/var/twin/<account>`; development data and the outputs the pipeline publishes
(`.bin`) at `/data/twin/<account>`; the answer to a user at
`/home/<login>/twin/<account>`. adminSys writes the rule and the places; it never writes a
`.cgs` of another project.

**The toolchain a twin builds with (CawaqsToolchain).** A twin builds its compiled code in the
pixi environment of the project that declares it: `pixi run -m <path> <task>` for a mounted
project such as cawaqs, with the toolchain (gcc, gfortran, make, bison, flex) from conda-forge,
never the host's compilers. A GATE's host therefore needs only what the role `base` installs
(git, pixi). adminSys writes this rule; it never writes the twin's task.

**What a profile runs as.** A profile never gets a shell as an account or as another user; on a
serving GATE it runs one command through `sudo`, `tw-gate` (§8.16.6).

**What runs as whom.** The pipeline runs as the twin's account, called by the ORX account. It
reads `/var/twin/<account>` and `/data/twin/<account>`, writes its outputs to
`/data/twin/<account>`, and writes the answer of a request into `/home/<login>/twin/<account>`
of the person who asked. Calling the pipeline as the account (`sudo -iu`) and keys per level
belong to the plan `GateLevels`, not to adminSys's step 1 (a profile's own entry is §8.16.6). adminSys runs as root and makes only
what the table lists.

#### 8.13.3 `levels.py` (lane LV)

```python
@dataclass(frozen=True)
class LevelDir:  path: str; owner: str; group: str; mode: str; acl: tuple[AclEntry, ...] = ()
@dataclass(frozen=True)
class Level:
    name: Literal["ORX", "DEVX", "USRX"]
    groups: tuple[str, ...]      # ORX: ("as-orx",); DEVX and USRX: () because their groups are per twin
    directories: tuple[LevelDir, ...]
    per_twin: bool = False       # True for DEVX and USRX: the groups come from twin_group
    def resources(self, os: OsFamily) -> list[Resource]: ...
        # unchanged algorithm: Group per group, then Directory per directory; ORX adds
        # os.sudo_group() to its groups; a per_twin level returns []
ORX: Level    # groups ("as-orx",); directories /var and /home, both root:root 0755; no /dat
DEVX: Level   # per_twin=True, groups=(), directories=()
USRX: Level   # per_twin=True, groups=(), directories=()
GROUP_MAX = 32                # a Unix group name
def twin_group(level: str, account: str) -> str: ...
    # "DEVX" -> f"devx-{account}", "USRX" -> f"usrx-{account}"
    # ValueError for "ORX" (its group is not per twin), for any other level, for an empty
    # account, and when the name exceeds GROUP_MAX characters
def get_level(name: str) -> Level: ...
    # "ORX" | "DEVX" | "USRX"; ValueError otherwise; "DEV" and "USR" raise a ValueError whose
    # message names DEVX or USRX
```

`/data`, `/data/twin` and the public area are not level directories: `TwinHostRole` makes
them (§8.13.5). `DEV` and `USR` are not exported.

#### 8.13.4 The declaration (lane GT)

```toml
[gate]
name  = "htb1"                       # letters, digits, . _ -
roles = ["base", "ssh-harden", "gate"]

[host]
orx  = ["alice"]                     # logins; optional, default []
devx = ["bob"]                       # §8.16.3: devx and usrx, a login written once
usrx = ["carol"]

[[twin]]
cgs     = "github:org/Twin:twin.cgs"
account = "htas"                     # 1 to 27 characters
# area  = "/var/twin/htas"           # optional private area

# [[person]] is refused since 2026-12-22 (§8.16.3); it was one line per (login, twin)
```

*Amended by §8.16.3: the `[[person]]` table, `Person`, `Gate.persons` and the person rules
below are gone; `[host]` reads `orx`, `devx` and `usrx`, `Gate.profiles` replaces
`Gate.persons`, and the names starting with `as-` are reserved. The text below is kept as it
stood for the part that still holds (accounts, areas, `orx`).*

```python
# gate/schema.py
ACCOUNT_MAX = 27                     # 32 minus len("devx-")
LOGIN_MAX = 32
@dataclass(frozen=True)
class Person:  login: str; twin: str; level: Literal["DEVX", "USRX"]   # twin = the twin's account
@dataclass(frozen=True)
class Twin:  cgs: str; account: str; area: str       # unchanged (PRIVATE_ROOT, PUBLIC_ROOT too)
@dataclass(frozen=True)
class Gate:
    name: str
    orx: tuple[str, ...] = ()        # logins of [host] orx
    roles: tuple[str, ...] = ()
    twins: tuple[Twin, ...] = ()
    persons: tuple[Person, ...] = () # in file order
def validate(data: Mapping[str, Any]) -> Gate: ...   # GateError, the message names the key
```

Rules, each a `GateError` that names the key. There is no `Gate.level` and no `get_level`
call in this module.

- **Keys.** Top-level tables are `gate`, `host`, `twin`, `person`; `[gate]` keys `name` and
  `roles`; `[host]` key `orx`; `[[person]]` keys `login`, `twin`, `level`; unknown keys are
  an error.
- **`[gate] level` is refused** with a message that says why: a level is no longer one per
  host; give DEVX or USRX per twin with `[[person]]`, and ORX with `[host] orx`.
- **Person level.** Only `DEVX` or `USRX`. `DEV` or `USR` is refused with the new name in the
  message. `ORX` is refused with "ORX is given by [host] orx".
- **Persons.** `twin` names a declared account; one line per `(login, twin)`, a repeat is an
  error. A login is `^[a-z_][a-z0-9_-]{0,31}$`; it is never an account of a declared twin.
- **Orx.** A list of distinct logins of the same form; a login may be listed in `orx` and in
  `[[person]]`, and may not be the account of a declared twin.
- **Account.** `^[a-z_][a-z0-9_-]{0,26}$` (27 characters at most, the message says why: the
  group `devx-<account>` is limited to 32), and it never starts with `devx-` or `usrx-`, and
  is not `as-orx`: such an account's own group would collide with a per-twin group. A login
  never starts with `devx-` or `usrx-`, nor is `as-orx`.
- The existing rules (account uniqueness, private area checks) stay.

`load_gate(path) -> Gate` is unchanged. `cli.py` stops passing a level to `detect_host`:
`Host.level` stays an optional field, `None` for `asys`, and `render_plan` omits the
` — level …` part of its header when it is `None`.

#### 8.13.5 The roles (lane TH)

*Amended by §8.16.5: `TwinHostRole(twins, profiles, orx)`, the profiles first, the ACLs before
`GroupMembers`, and `TwConnectRole` after it in `GateRole`. The list below is the order of
0.6.x and is replaced by §8.16.5.*

```python
# resources/group_members.py   (new, TH)
@dataclass(frozen=True)
class GroupMembers(Resource):
    group: str
    members: tuple[str, ...]          # the logins that must be in the group, and only these
    kind: ClassVar[str] = "group-members"
    # describe(): f"members of {group}"
    # plan(): reads `getent group <group>`. Logins wanted and missing, and members present
    # and not wanted, make ONE "~" Change joining ` ; `-separated `gpasswd -a <l> <g>` and
    # `gpasswd -d <l> <g>`, detail "+a,b -c" (the logins added, then the logins removed). Nothing to do: "=". A group not yet made: every
    # wanted login is added and nothing removed. It never touches an account.

# roles/twin_host.py
class TwinHostRole(Role):
    def __init__(self, twins: Sequence[Twin], persons: Sequence[Person] = (),
                 orx: Sequence[str] = ()) -> None: ...
    # ValueError for a duplicate account; a person on an unknown twin
# roles/gate.py
class GateRole(Role):
    def __init__(self, gate: Gate) -> None: ...
    # resources = ORX.resources(host.os) + TwinHostRole(gate.twins, gate.persons, gate.orx)
    #   .resources(host); a resource listed twice is planned once
```

`TwinHostRole.resources(host)` lists, in this order, and returns `[]` when there are no
twins and no `orx`:

1. When `orx` is not empty: `Group("as-orx")`, `Group(host.os.sudo_group())`, then for each
   login `User(login, groups=("as-orx", sudo_group), shell="")`.
2. When there are twins: `Directory("/data", root, root, "0755")`, `Directory("/data/twin",
   root, root, "0755")`, and the one-level parent of each private area as today.
3. Per twin: `Group(twin_group("DEVX", a))`, `Group(twin_group("USRX", a))`,
   `User(a, shell="/bin/bash")`, the private area (`a:a`, `0750`), the public area
   (`a:devx-a`, `2770`), `/home/a/.cgs` (`a:a`, default mode), `/home/a/.cgs/.ukey` (`a:a`, `0700`).
4. For each login that holds a level and is not in `orx`: `User(login, shell="")`. An empty
   `shell` makes `User` leave an existing login shell alone and use the system default for a
   new account. No sudo group, no key, no password.
5. Per twin: `GroupMembers(devx-a, logins DEVX on a)` and `GroupMembers(usrx-a, logins USRX
   on a)`, always listed, even with no member (so a removal is seen).
6. Per login holding a level: `Directory("/home/<login>", login, login, "0710",
   acl=(AclEntry("user", account, "--x") per twin held))`, `Directory("/home/<login>/twin",
   same owner, mode and acl)`, then per twin held `Directory("/home/<login>/twin/<account>",
   login, account, "2770")`.

A `Directory` with `mode=""` leaves the mode as found: `install -d` has no `-m`, no `chmod` is
planned, and the mode is not checked (owner and group still are; `private`, below, closes the
group and other bits). The role uses it for
`/home/<a>/.cgs` only (Molo1Takeover D7(b)); every other directory keeps its mode.

*Amended 2026-12-24 (found by `tests/sandbox`).* `/home/<a>/.cgs` is also `private=True`. The
home's default ACL was handed down to it at creation, and its mode was `0755`, so as-devx could
write it and as-usrx read it. `Directory(private=True)` creates the folder with no ACL and no
group or other bit (`setfacl -b` then `chmod go=`), and closes one found open. The owner's bits
are still left as found. `private` refuses an `acl` and an open `mode`.

Module constants of `twin_host.py`: `PUBLIC_MODE = "2770"`, `AREA_MODE = "0750"`,
`PRIVATE_MODE = "0700"`, `HOME_MODE = "0710"`, `HOME_PLACE_MODE = "2770"`,
`DATA_ROOT_MODE = "0755"`; `PUBLIC_GROUP` is gone. The guards still allow the one string
`.ukey` there (§8.11 row 18) and no word of the role's text may read as a key to the secret
guard.

**The role `build` (CawaqsToolchain).** `build` installs the group `build` of `packages.ini` (gcc,
g++, gfortran, flex, bison, make and their companions) and is for a project installed outside
pixi. A GATE's recipe stays `base`, `ssh-harden`, `gate` (§8.13.2). Until the owner's condition is
met, `build` is also the safety net of MOLO1 and HTB1: it is declared on both. The condition: the
twin builds through cawaqs's pixi environment on both hosts. Then `build` is dropped from both
declarations, after the demonstration of 2027-01-06 (GD). The packages stay installed, because
`asys` removes nothing. The group `build` must keep the commands gcc, gfortran, make, bison and
flex on every family; `tests/test_role_build.py` fails when one is dropped.

#### 8.13.6 Files and promises

- Frozen across lanes: `levels.twin_group`, `levels.get_level`, `levels.ORX`, `Level.per_twin`;
  `schema.Person`, `schema.Gate` (`orx`, `persons`), `schema.ACCOUNT_MAX`; `GroupMembers`;
  the two role signatures above. GT needs nothing from `levels.py`. TH needs `twin_group`
  and `ORX` from LV, `Person` and `Gate` from GT: stubs until they merge.
- A host applied with 0.3.0 keeps its `as-dev` and `as-usr` groups, `/dat` and its old
  modes: adminSys removes nothing. The first apply of 0.4.0 changes `/data` and `/data/twin`
  to `root:root` `0755` and the public areas to `devx-<account>`.
- The only `/dat` left outside the CHANGELOG are examples of a path or assertions that it is
  absent: `tests/test_directory.py`, `tests/test_rhel.py`, and the "no `/dat`" assertions of
  `tests/test_levels.py` and `tests/test_role_gate.py`.
- `Directory` makes a directory but not its parents: each directory above is listed before
  its child.

#### 8.13.7 The owner's decisions, settled (2026-12-14)

| # | Decision | Settled as |
|---|---|---|
| D1 | How persons are declared (superseded by §8.16, 2026-12-22) | `[[person]]` `login`, `twin`, `level` (DEVX or USRX), one line per `(login, twin)`; ORX in `[host] orx = [logins]` |
| D2 | Names of the per-twin groups | `devx-<account>` and `usrx-<account>`, no `as-` prefix; the account is at most 27 characters; `as-orx` stays |
| D3 | `[gate] level` | removed; the declaration always makes the ORX structure and each twin's groups; a file that still has `level` is refused, with the reason |
| D4 | `/home/<login>/twin` (amended by §8.16 D3: every login, every twin) | `asys` makes `/home/<login>/twin/<account>`, `<login>:<account>`, `2770`, for each person holding DEVX or USRX on that twin; nothing else in their home beyond the traverse-only path of §8.13.2 |
| D5 | The accounts of persons (superseded by §8.16, 2026-12-22) | `asys` makes the account of a listed person if missing: locked (no password is ever set, no key), with its home and its group memberships, in `sudo` or `wheel` only if listed in `orx`. The public key is put by hand later. adminSys never makes or stores a password, a key or a secret |
| D6 | Revocation (superseded by §8.16, 2026-12-22) | a person removed from the declaration is removed from the twin's groups by a `~` change (`GroupMembers`); the account is kept. A login removed from `orx` stays in `as-orx` and the administrative group until it is removed by hand: the plan only adds there |

D4's traverse-only path is how the twin's account reaches the leaf when a home is `0700`: the
account gets `--x` and nothing else on `/home/<login>` and `/home/<login>/twin`, and the
home's group `<login>` is the person's own private group (the default of `useradd`).

### 8.15 The host inventory

*Frozen: 2026-12-14, by the orchestrator of ticket `HostInventory` (its F0). Names,
signatures, formats and refusal texts, no logic. Lane IV codes `src/adminsys/hosts.py`
against §8.15.2 to §8.15.5, and lane SC writes the secrets repository's first content and
the docs against §8.15.1 and §8.15.6. sshKeyGen's request cites §8.15.1. Owner answers of
2026-12-14 (D1 to D4) are settled in §8.15.7. (There is no §8.14: the number is not used.)*

```mermaid
graph TD
    REPO["secrets repository adminSys-secrets<br/>git-crypt, mounted at secrets/"] --> HT["secrets/hosts.toml"]
    REPO --> HD["secrets/hosts/NAME.toml"]
    HT -->|"hosts.load_inventory"| INV["dict name to Host"]
    INV -->|"asys hosts list"| L["names and families"]
    INV -->|"asys hosts env"| E["export NAME=address"]
    E -->|"--write"| F["~/.config/adminsys/hosts.env<br/>0600, sourced by ~/.bashrc"]
    HT -.->|"read, never written"| GK["genkey (sshKeyGen)<br/>writes the Host blocks"]
```

#### 8.15.1 The files

The inventory lives in a repository of its own, `adminSys-secrets`, encrypted by git-crypt
and mounted by `.config/asys-dev-beta.cgs` at `secrets/` as `private/local`. adminSys
tracks nothing under `secrets/` (`.gitignore`). The reader works on any directory with this
layout, so a test uses a fixture directory.

`secrets/hosts.toml`: **one table per host**, the table name being the host's name.

```toml
[HTB1]                      # name: upper case, a valid shell identifier (8.15.2)
address = "192.0.2.10"      # hostname, IPv4 or IPv6 literal; documentation range here
port    = 22                # optional, 1 to 65535, default 22
login   = "admin"           # the account used to reach it
family  = "rhel"            # "rhel" or "debian"
```

| Key | Required | Rule |
|---|---|---|
| table name | yes | `NAME_RE`, at most 32 characters, not in `RESERVED_NAMES`; already upper case (no folding) |
| `address` | yes | non-empty string of `A-Z a-z 0-9 . : -` only (so no space, quote, `$`, `;` or backtick); at most 253 characters |
| `port` | no | integer, 1 to 65535; default `22`; a string or a boolean is refused |
| `login` | yes | `^[a-z_][a-z0-9_-]{0,31}$` |
| `family` | yes | one of `FAMILIES = ("rhel", "debian")` |

Any other key, any non-table top-level entry and an empty file are refused. A host is
**never** declared twice (TOML itself refuses a repeated table).

`secrets/hosts/<NAME>.toml`: the declaration of host `NAME`, one file per host, the
`GATE.toml` of §8.13 and `gate/schema.py`. This section fixes only the **path**
(`declaration_path`); what a declaration holds is §8.13.4's. Molo1Takeover D1 (2026-12-16): the
declarations of the hosts of PUBLIC twins live here, in the git-crypt secrets repository; a
repository for private twins' declarations is not built (a later idea). A host without a
declaration file is a valid inventory entry. The file may hold no address of another host.

The admin's own `secrets/README.md` is the repository's one clear file, with `.gitattributes`.
**No address, in clear, in any tracked file of adminSys, in a commit message, in the
CHANGELOG or in a ticket**: a public document writes `$HTB1`. Fixtures and examples use only
the documentation ranges `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` and `2001:db8::/32`.

#### 8.15.2 Names

A name matches `NAME_RE = ^[A-Z][A-Z0-9]*(_[A-Z0-9]+)*$`, so it is a valid shell identifier
and can be exported as it stands. It is refused when it is in `RESERVED_NAMES` (`PATH`,
`HOME`, `SHELL`, `USER`, `LOGNAME`, `PWD`, `OLDPWD`, `IFS`, `TERM`, `LANG`, `EDITOR`,
`DISPLAY`) or starts with `BASH`, `LD_` or `SSH_`, which a shell or a library reads. `HTB1`
and `MOLO1` are the names of the proof of concept.

#### 8.15.3 The Python interface (`src/adminsys/hosts.py`, lane IV)

```python
from __future__ import annotations
import re
from collections.abc import Mapping
from dataclasses import dataclass, field
from pathlib import Path
from adminsys.core.errors import AdminSysError

DOC = "docs/04-secrets-git-crypt.md"          # named by every refusal about secrets/
ENV_DIR_VAR = "ADMINSYS_SECRETS"              # overrides default_secrets_dir(); tests, relocated mounts
HOSTS_FILE = "hosts.toml"
DECLARATIONS_DIR = "hosts"
FAMILIES: tuple[str, ...] = ("rhel", "debian")
DEFAULT_PORT = 22
LOCKED_MAGIC = b"\x00GITCRYPT"                # first bytes of a file git-crypt has not decrypted
NAME_RE: re.Pattern[str]                      # 8.15.2
RESERVED_NAMES: frozenset[str]                # 8.15.2
ENV_FILE_MODE = 0o600
ENV_DIR_MODE = 0o700

class InventoryError(AdminSysError): ...                       # base; the CLI prints it, exit 1
class SecretsMissing(InventoryError): ...                      # no secrets/, empty, or no hosts.toml
class SecretsLocked(InventoryError): ...                       # hosts.toml (or a declaration) is still git-crypt ciphertext
class InventoryInvalid(InventoryError): ...                    # TOML or schema refusal

@dataclass(frozen=True)
class Host:
    name: str
    address: str = field(repr=False)          # never in repr, so a traceback or a log never shows it
    port: int
    login: str
    family: str                               # one of FAMILIES

def default_secrets_dir() -> Path: ...        # $ADMINSYS_SECRETS if set, else <repository root>/secrets,
                                              # the root being the parent of src/ (Path(__file__).parents[2])
def is_locked(path: Path) -> bool: ...        # True when the file starts with LOCKED_MAGIC; False when absent
def load_inventory(secrets_dir: Path | None = None) -> dict[str, Host]: ...
def declaration_path(name: str, secrets_dir: Path | None = None) -> Path: ...
def render_list(hosts: Mapping[str, Host]) -> str: ...
def render_env(hosts: Mapping[str, Host]) -> str: ...
def env_file_path() -> Path: ...              # Path.home() / ".config" / "adminsys" / "hosts.env"
def write_env_file(hosts: Mapping[str, Host], path: Path | None = None) -> Path: ...
```

**The order of the guards of `load_inventory`** (first one that fails raises; none reads a
later file):

1. `secrets_dir` (default `default_secrets_dir()`) is not a directory, or holds no entry
   at all (an empty mount point): `SecretsMissing`.
2. `secrets_dir/hosts.toml` is not a regular file: `SecretsMissing`.
3. `is_locked(hosts.toml)`: `SecretsLocked`. This is checked **before** any parse, because
   ciphertext is not TOML and must never be reported as a syntax error.
4. The bytes are not UTF-8 or not TOML: `InventoryInvalid`.
5. The table is empty, a top-level entry is not a table, a name breaks 8.15.2, a key is
   unknown, missing or breaks 8.15.1: `InventoryInvalid`, tables checked in sorted name order.

The result is a `dict` whose keys are in sorted order. `declaration_path(name)` checks
`NAME_RE` (`InventoryInvalid`), then that `secrets_dir/hosts/<name>.toml` exists
(`SecretsMissing`) and is not locked (`SecretsLocked`), and returns the path; it does not
parse it and does not check that `name` is in the inventory. No function creates, edits or
deletes anything under `secrets/`.

**Refusal messages** (frozen; `<dir>` is the secrets directory, never an address; each
message is one line and **names `docs/04-secrets-git-crypt.md`**, the tests assert both
the class and `DOC in str(exc)`):

| Class | Text |
|---|---|
| `SecretsMissing` | `host inventory missing: <path> is not there or is empty; mount the secrets repository at secrets/ (see docs/04-secrets-git-crypt.md)` |
| `SecretsLocked` | `host inventory locked: <path> is still encrypted by git-crypt; unlock the secrets repository on this machine (see docs/04-secrets-git-crypt.md)` |
| `InventoryInvalid` | `host inventory invalid: <path>: <reason> (see docs/04-secrets-git-crypt.md)` |

`<path>` is the file or directory that failed; `<reason>` names the host and the key
(`[HTB1] port: must be an integer from 1 to 65535`) and **never repeats a value read from
the file** (no address in an error, a log or a traceback). A `tomllib` error is reported by
its position only (`line 3, column 5`), never by its text.

**Rendering.** `render_list` returns one line per host, `NAME  family`, the two columns
separated by two spaces, names padded to the longest, no trailing newline, the empty string
for an empty mapping; no address, no port, no login. `render_env` returns one line per
host, `export NAME=<address>` with the address passed through `shlex.quote`, in sorted
order, no trailing newline. `write_env_file` writes `# written by asys hosts env --write;
overwritten at every run, do not edit`, then the lines of `render_env`, then a newline.

**`write_env_file`** creates the directory (and its parents) with mode `0700`, and
`chmod`s an existing one to `0700` only when `path` is the default; it writes a temporary
file in the same directory opened with `os.open(..., O_WRONLY | O_CREAT | O_EXCL, 0o600)`,
then `os.replace`s it over the target, so the file never exists with a wider mode and a
reader never sees half of it. It returns the path. The whole file is rewritten at each run:
a removed host disappears from it. It never touches `~/.bashrc`.

#### 8.15.4 The command line (`cli.py`, lane IV)

```python
def cmd_hosts(args: argparse.Namespace) -> int: ...   # dispatches on args.hosts_action
```

| Command | Does |
|---|---|
| `asys hosts list` | prints `render_list(load_inventory(...))`; exit 0 |
| `asys hosts env` | prints `render_env(...)` on stdout, nothing else, so `eval "$(asys hosts env)"` works; exit 0 |
| `asys hosts env --write` | calls `write_env_file`; prints on stdout only `wrote <path>` and, on stderr, the one line to put in `~/.bashrc` (`[ -f ~/.config/adminsys/hosts.env ] && . ~/.config/adminsys/hosts.env`); no address on either stream |
| `asys hosts ... --secrets PATH` | `--secrets` belongs to `hosts` and precedes the action; it replaces `default_secrets_dir()` (tests, a mount elsewhere) |

- No root needed, and none asked: these commands change nothing on the machine, only the
  admin's own `~/.config/adminsys/`.
- The subparser is `hosts`, with a required `hosts_action` among `list` and `env`; `hosts`
  alone is a usage error (exit 2).
- Every `InventoryError` is an `AdminSysError`: `main` prints `asys: error: <message>` on
  stderr and exits **1**, with no traceback and nothing on stdout. A refusal never prints
  a partial list.
- `asys --help` lists `hosts`; the `help` of `hosts` says that it needs the unlocked
  secrets repository.

#### 8.15.5 How the names reach a shell, and genkey

`~/.config/adminsys/hosts.env` holds `export` lines and is sourced by the admin's
`~/.bashrc` (one line, shown by `--write`, added by the admin by hand), so a shell starts
without running `asys` and without needing the secrets repository unlocked. The file is
the only place an address is written in clear on the admin's machine, and it has mode `0600`
in a `0700` directory. It is refreshed by running `asys hosts env --write` again after the
inventory changed.

sshKeyGen's genkey reads the same `secrets/hosts.toml` (§8.15.1) to write its own `Host`
blocks. **adminSys writes no SSH `Host` block**, no `known_hosts` entry and no
`~/.ssh/config`. A document writes `ssh $HTB1`, `scp file $MOLO1:` or `ssh htb1`, never the
address.

**Unlocking and reaching a host** (Molo1Takeover D6, 2026-12-16). The secrets repository is
unlocked on the admin's machine by genkey (the pixi task `pixi run genkey`): `pixi run genkey crypt-add secrets` once, then
`pixi run genkey crypt-unlock secrets` and `pixi run genkey crypt-lock`; `git-crypt unlock <keyfile>` is only the
way back. `pixi run genkey create --server molo1 --hosts-file secrets/hosts.toml` writes the `Host molo1`
block (address, port, login), then `ssh molo1`. `$MOLO1` stays the bare address; nothing in
`src/adminsys/hosts.py` changes.

#### 8.15.6 Files and promises

- Frozen across lanes: §8.15.1 (the TOML format and the key rules), the names, signatures,
  constants and the refusal texts of §8.15.3, the CLI of §8.15.4. IV never edits
  `.config/`, `.gitignore`, `.gitattributes`, `docs/` or `secrets/`; SC never edits `src/`
  or `tests/`.
- `tests/test_hosts.py` builds its inventory in `tmp_path` from documentation addresses (or
  from placeholders assembled at run time), never reads the real `secrets/`, and sets
  `HOME` with `monkeypatch` before any `env_file_path()` call. A locked fixture is a file
  whose first bytes are `LOCKED_MAGIC`.
- The guards of §8.11 row 13 and 18 apply to `hosts.py`: no OS-specific name (`rhel` and
  `debian` as family labels are not one), no `token`, `ukey`, `private key` or `universal key`
  in a name or a string; the docstring may say "git-crypt".
- `secrets/**` stays in adminSys's `.gitattributes` for **one release** as a guard, with
  `secrets/README.md` marked readable; it is removed in the release after `HostInventory`
  (planned in the CHANGELOG), once nothing is tracked under `secrets/` any more.
- Acceptance rows 1 to 6 of the ticket: IV gives row 3 (with a real host, by the owner)
  and row 4; SC gives rows 1, 2 and 6; row 5 is the gate.

#### 8.15.7 The owner's decisions, settled (2026-12-14)

| # | Decision | Settled as |
|---|---|---|
| D1 | How the names reach a shell | `asys hosts env --write` writes `~/.config/adminsys/hosts.env` (`0600`, directory `0700`), sourced by `~/.bashrc`; plain `asys hosts env` prints the `export` lines; `asys hosts list` prints names and families, never an address |
| D2 | The repository | `adminSys-secrets`, same forge and account as adminSys's private repositories; **the owner creates it**, no agent creates or pushes a repository; mounted at `secrets/` as `private/local` |
| D3 | adminSys's own `secrets/**` rule | kept one release as a guard in `.gitattributes`, then removed |
| D4 | Where an unlocked clone lives | on the admin's own machine only, never on a host: a host holds its own declaration, handed over by the run, not the addresses of the others |

### 8.16 Access profiles, ACLs and tw-connect

*Frozen: 2026-12-22, by the orchestrator of ticket `AccessProfiles` (its F0). Names, signatures,
promises and orders, no logic. Five wave-A lanes (PF, RS, TH, TW, CV) code against this section
and stub each other (§8.16.9). It amends §8.2, §8.6 and §8.13; where they differ, this section
wins. Owner answers of 2026-12-22 (D1 to D10 and the naming of twins) are settled in §8.16.10.
The tutorial and the security levels are published as `TUTOS/Groups-logins-ACL.md` and
`TUTOS/Host-security-levels.md`; they cite this section and repeat none of it.*

*Amended on 2026-12-24 by §8.17 (ticket `GateServe`): rule 6 of §8.16.1, `TwConnectRole` and
`GateRole` of §8.16.5, all of §8.16.6, the `serve-*` checks and `rebuild twin` of §8.16.7. Where
they differ, §8.17 wins.*

```mermaid
graph TD
    TOML["GATE.toml<br/>[host] orx · devx · usrx · [[twin]]"] -->|"load_gate"| G["Gate<br/>profiles · orx · twins"]
    G --> GR["GateRole"]
    GR --> TH["TwinHostRole(twins, profiles, orx)<br/>profiles, logins, groups, ACLs, members"]
    GR --> TC["TwConnectRole(twins)<br/>scripts, sudoers, twin-keys"]
    TH --> TA["TreeAcl · Directory ACLs · GroupMembers"]
    TC --> FI["File(check_cmd)"]
    CLI["asys users · system · rebuild · twin-ready"] -->|"roles"| TH
    CLI --> RD["readiness.twin_ready"]
```

#### 8.16.1 The model and its rules

Three nested **profiles** are held for the whole host. Linux cannot nest groups, so the nesting
is a cascade of memberships, derived from one list per login (the highest profile).

| Profile | Cascade | Is also |
|---|---|---|
| `as-orx` | the logins of `[host] orx` | a locked user, primary group `as-orx`, member of `as-devx` and `as-usrx` |
| `as-devx` | the logins of `orx` and `devx` | a locked user, primary group `as-devx`, member of `as-usrx` |
| `as-usrx` | the logins of `orx`, `devx` and `usrx` | a locked user, primary group `as-usrx` |

A twin has **account** `a`: `ht-$TW-$i` for the generation `$i` of the twin `$TW`, or `ht-$TW`
for its latest generation (§8.16.6). Its groups:

| Group | Members, and only these | Gives |
|---|---|---|
| `a` | the account (its primary group); **no human login, ever** | `/var/twin/a` |
| `devx-a` | the account `a`, and `profiles.devx` | `/data/twin/a`; `tw-connect` in dev mode |
| `usrx-a` | `profiles.usrx` | `tw-connect` in usr mode |

The rules, each a test of its lane:

1. **Profiles are locked.** A profile user has no password and no key, and its shell is
   `/usr/sbin/nologin`; nobody logs in as a profile. asys never sets a password.
2. **No human login in a twin's own group** `a`: no `GroupMembers` of `a` is ever listed.
3. **No group write on a home.** `/home/<account>` and `/home/<login>` are never group-writable,
   and an ACL mask never makes them so (sshd StrictModes). A test reads every mode and ACL the
   role plans.
4. **No ACL on `.ssh`, `.gnupg` or `.cgs`** of a twin's home. They are excluded from `TreeAcl`,
   and a plan that finds an ACL on one removes it (`setfacl -R -b`).
5. **ACLs before removals.** In the order of §8.16.5 every resource that sets an ACL or a mode is
   listed before every `GroupMembers`.
6. **A profile reaches a served twin only through `tw-connect`**, whose one sudo rule runs
   `tw-gate` (§8.16.6). No profile gets a shell as an account, and no rule gives `ALL`.
7. **`as-` is reserved**, as login and as account (§8.16.3).
8. **`[[person]]` is refused**, with its reason (§8.16.3).
9. **USRX never reads `/data`**: no mode or ACL of `/data/twin/a` names `as-usrx` or `usrx-a`.
10. **D3**: every login gets `/home/<login>/twin/<account>` for every twin of the host.

#### 8.16.2 The security levels

N0 to N7, cited by `TUTOS/Host-security-levels.md`. The model (§8.16.1) only touches N1 to N6.

| Level | Is | Places | In this section |
|---|---|---|---|
| N0 system | root's | `/etc`, `/etc/sudoers.d`, `/usr/local/bin`, `/usr/local/lib/tw` | the scripts and the sudoers rule, `root:root` |
| N1 twin secrets | the account's | `/home/<account>/.ssh`, `.gnupg`, `.cgs` | `0700`, never an ACL |
| N2 twin sensitive data | the account; ORX reads | `/var/twin/<account>` | `0750` + `g:as-orx:r-x` |
| N3 twin keys | the account; ORX reads | `/var/lib/twin-keys/<account>` | `2750`, group `as-orx` |
| N4 twin development data | the account, DEVX, ORX | `/data/twin/<account>` | `2770` + ACL of `as-orx` and `as-devx`; **never `as-usrx`** |
| N5 twin home | the account; DEVX writes, USRX reads | `/home/<account>` | `0750` (the ACL mask) + ACL, §8.16.5 |
| N6 logins and profiles | the login | `/home/<login>`, `/home/as-*` | `0710` + `u:<account>:--x` for a login (it is `0700` in effect: its group is the login's own); `0700` for `as-*` (D2) |
| N7 public | all | `/tmp` | not made by asys |

The hardening the security map proposes (D8) is documented as proposed and not made by asys.

#### 8.16.3 The declaration and `gate/schema.py` (lane PF)

```toml
[host]
orx  = ["alice"]        # logins; optional, default []
devx = ["bob"]
usrx = ["carol"]
```

```python
# gate/schema.py   (Person and PERSON_LEVELS are removed)
PROFILE_NAMES = ("as-orx", "as-devx", "as-usrx")
RESERVED_PREFIX = "as-"                      # D7; devx- and usrx- stay reserved too
RESERVED_PREFIXES = ("as-", "devx-", "usrx-")
PERSON_REFUSAL: str                          # the text below, one constant
def is_reserved(name: str) -> bool: ...      # startswith any of RESERVED_PREFIXES

@dataclass(frozen=True)
class Profiles:
    orx: tuple[str, ...] = ()                # the cascade, already resolved:
    devx: tuple[str, ...] = ()               #   orx  = declared orx
    usrx: tuple[str, ...] = ()               #   devx = orx + declared devx
    #                                        #   usrx = orx + declared devx + declared usrx
    #                                        # declaration order within a list, orx first, no repeat
    @classmethod
    def from_declared(cls, orx, devx, usrx) -> "Profiles": ...   # applies the cascade
    @property
    def logins(self) -> tuple[str, ...]: ... # = usrx: every login of the host, once

@dataclass(frozen=True)
class Gate:
    name: str
    orx: tuple[str, ...] = ()                # = profiles.orx, kept for the sudo group
    roles: tuple[str, ...] = ()
    twins: tuple[Twin, ...] = ()
    profiles: Profiles = Profiles()          # replaces `persons`
```

Rules, each a `GateError` that names the key:

- **Keys.** Top-level tables are `gate`, `host`, `twin`; `[host]` keys are `orx`, `devx`, `usrx`
  (each a list of distinct logins of the form `^[a-z_][a-z0-9_-]{0,31}$`).
- **A login is written once**, in its highest profile: a login in two lists is an error naming
  both keys.
- **Reserved (D7).** A login or an account starting with `as-`, `devx-` or `usrx-` is refused,
  and the message says why: an `as-` name is a profile, `devx-` and `usrx-` are per-twin groups.
  A login is never the account of a declared twin. The account rules of §8.13.4 stay (1 to 27
  characters); the account **need not** match `ht-$TW(-$i)`: only `tw-connect` resolves that form.
- **`[[person]]` is refused**, before the unknown-key check, with this text
  (`PERSON_REFUSAL`): *person: [[person]] is no longer accepted: a profile is held for the
  whole host, not per twin, so a login in devx is DEVX on every twin. Write each login once in
  [host] orx, devx or usrx, in its highest profile*.
- **`[gate] level` is refused** as before; its text now ends *write each login in [host] orx,
  devx or usrx*.

`levels.py` (lane PF) gains `profile_group(level: str) -> str` (`"ORX"` to `"as-orx"`, `"DEVX"`
to `"as-devx"`, `"USRX"` to `"as-usrx"`; `ValueError` otherwise); `ORX`, `DEVX`, `USRX`,
`twin_group`, `get_level` and `Level.per_twin` are unchanged. A test pins that `profile_group`
and `PROFILE_NAMES` agree.

#### 8.16.4 The resources (lane RS, and `User` by lane TH)

```python
# resources/tree_acl.py   (new, RS)
@dataclass(frozen=True)
class TreeAcl(Resource):
    path: str                                    # absolute directory
    entries: tuple[AclEntry, ...] = ()           # access entries, default=False; ValueError otherwise
    default_entries: tuple[AclEntry, ...] = ()   # default ACL, entries with default=True; ValueError otherwise
    exclude: tuple[str, ...] = ()                # names of first-level entries
    depth: int | None = 1                        # 1 = first level (D9); None = the whole tree; ValueError for 0 or below
    kind: ClassVar[str] = "tree-acl"
    # describe(): f"tree-acl {path}"
```

- `TreeAcl` is for **the content** of `path`: it never changes `path`'s own owner, mode or ACL
  (a `Directory` does). `perms` are lowercase as `AclEntry` has them.
- **Check.** Reads with `fs.listdir` and, per entry, exactly `getfacl -P -p -c <path>` (this
  option order is frozen: tests of other lanes key their fake answers on it). Every non-excluded entry to `depth`
  must carry `entries` (access) and, when it is a directory, `default_entries`. For a
  non-directory the `x` bit is not compared. An excluded first-level entry that carries any
  extended entry is planned for removal.
- **Plan.** One `~` Change per entry out of order, never one per file; `=` otherwise (and when
  `path` is absent: `=` with detail `absent`, nothing to do). **Apply forms**, recursive on an
  entry whatever `depth` reads: `setfacl -R -P -m <specs> <entry>`, `setfacl -R -P -d -m <specs>
  <entry>` (directories), and `setfacl -R -P -b <excluded entry>`; each `x` of a spec is written
  `X` so that a file is never made executable. The specs of a `-d` command carry **no `d:`
  prefix**: the option makes them default entries, and `default_entries` hold `default=True`
  entries only to be told apart in the check.
- **Symbolic links are never followed.** A symbolic link at the first level, or below it,
  is skipped by the check and never planned (it is not a directory, and not an excluded entry
  to clear); every `setfacl -R` and every `getfacl` of this resource carries `-P`. Otherwise a
  link made in a twin's home would give `as-devx` or `as-usrx` an ACL on a file of root's.

```python
# resources/file.py   (new, RS)
@dataclass(frozen=True)
class File(Resource):
    path: str                                    # absolute; its directory must exist (listed before)
    content: str                                 # text; ValueError on a NUL
    owner: str = "root"
    group: str = "root"
    mode: str = "0644"                           # octal, as Directory's
    check_cmd: str = ""                          # "{path}" is replaced by the temporary copy
    kind: ClassVar[str] = "file"
    # describe(): f"file {path}"
```

- Satisfied when content, owner, group and mode all match. `+` when absent, `~` otherwise. The
  command writes `content` to a temporary file (`mktemp`), runs `check_cmd` on it, and only when
  it succeeds installs it with `install -o -g -m`; the temporary file is removed in every case.
  **A failing check never touches the real file.** No parent directory is made.

```python
# resources/run.py   (new, CV)
@dataclass(frozen=True)
class Run(Resource):
    label: str
    command: str
    requires: tuple[str, ...] = ()               # paths that must exist, else the plan refuses
    kind: ClassVar[str] = "run"
    # describe(): f"run {label}". plan(): always one "~" Change with `command`; never "=".
    # A missing path of `requires` raises SafetyRefusal naming it. check(): present=False.
```

`resources/account.py` (lane TH): `User` gains `group: str | None = None`, the primary group,
passed as `useradd -g <group>` **at creation only**; an existing account's primary group is never
changed. Nothing else in `User` moves.

#### 8.16.5 The roles (lanes TH, TW, CV)

```python
# roles/twin_host.py   (TH)
class TwinHostRole(Role):
    def __init__(self, twins: Sequence[Twin], profiles: Profiles = Profiles(),
                 orx: Sequence[str] = ()) -> None: ...
    # name "twin-host". `orx` is the logins given the administrative group; empty means
    # profiles.orx. ValueError: a duplicate account; a login that is a twin account.
# roles/gate.py   (TH)
class GateRole(Role):       # resources = ORX.resources(host.os)
    #   + TwinHostRole(gate.twins, gate.profiles, gate.orx).resources(host)
    #   + TwConnectRole(gate.twins).resources(host)         # after twin-host
# roles/tw_connect.py   (TW)
class TwConnectRole(Role):
    def __init__(self, twins: Sequence[Twin]) -> None: ...   # name "tw-connect"; ROLE = TwConnectRole
# roles/rebuild_host.py, roles/rebuild_twin.py   (CV)
class RebuildHost(Role):   def __init__(self, ref: str, path: str = "/opt/adminSys") -> None: ...  # "rebuild-host"
class RebuildTwin(Role):   def __init__(self, twin: Twin, dev: str = "") -> None: ...                # "rebuild-twin"
```

**`TwinHostRole.resources(host)`**: `[]` when there are no twins and `profiles.logins` is empty.
Otherwise, in this order (constants of `twin_host.py`: `PROFILE_SHELL = "/usr/sbin/nologin"`,
`AREA_MODE = "0750"`, `PUBLIC_MODE = "2770"`, `HOME_MODE = "0710"`, `HOME_PLACE_MODE = "2770"`,
`TWIN_HOME_MODE = "0750"`, `PROFILE_HOME_MODE = "0700"`, `KEYS_MODE = "2750"`,
`HOME_ACL_EXCLUDE = (".ssh", ".gnupg", ".cgs", ".bash_history", ".lesshst", ".viminfo")`; the
others of §8.13.5 stay):

1. **Profiles.** `Group("as-orx")`, `Group("as-devx")`, `Group("as-usrx")`; when `orx` is not
   empty `Group(host.os.sudo_group())`; then `User(p, group=p, shell=PROFILE_SHELL)` for each
   profile, and `Directory("/home/<p>", p, p, PROFILE_HOME_MODE)` (D2).
2. **Logins.** For each login of `profiles.logins`: `User(login, groups=(sudo,), shell="")` for
   an ORX login, `User(login, shell="")` for the others.
3. **Data roots.** `/data`, `/data/twin`, the parents of the private areas, as §8.13.5.
4. **Per twin** (`a` the account): `Group(devx-a)`, `Group(usrx-a)`, `User(a, shell="/bin/bash")`,
   then `Directory(area, a, a, "0750", acl=(g:as-orx:r-x,))`;
   `Directory("/data/twin/a", a, devx-a, "2770", acl=(g:as-orx:rwx, g:as-devx:rwx` and the same
   two as defaults`))`; `Directory("/home/a", a, a, TWIN_HOME_MODE, acl=(g:as-devx:r-x,
   g:as-usrx:r-x, d:g:as-devx:rwx, d:g:as-usrx:r-x))`; `Directory("/home/a/.cgs", a, a, "")`;
   `Directory("/home/a/.cgs/.ukey", a, a, "0700")`;
   `TreeAcl("/home/a", entries=(g:as-devx:rwx, g:as-usrx:r-x), default_entries=(d:g:as-devx:rwx,
   d:g:as-usrx:r-x), exclude=HOME_ACL_EXCLUDE, depth=1)`.
5. **Per login, for every twin** (D3), only when the declaration holds a twin: `Directory("/home/<login>", login, login, HOME_MODE,
   acl=(u:<account>:--x per twin))`, `Directory("/home/<login>/twin", same)`, and
   `Directory("/home/<login>/twin/<account>", login, account, "2770")`.
6. **Members, last** (rule 5 of §8.16.1), each `GroupMembers`: `as-orx` = `profiles.orx`;
   `as-devx` = (`as-orx` user) + `profiles.devx`; `as-usrx` = (`as-orx`, `as-devx` users) +
   `profiles.usrx`; per twin `devx-a` = (`a`,) + `profiles.devx`, `usrx-a` = `profiles.usrx`. Always
   listed, even empty, so a removal is seen. The administrative group stays add-only (through
   `User.groups`); a login removed from `orx` keeps it until removed by hand.

`orx`, when given and not empty, only adds logins to the administrative group (and makes their
users); they join `as-orx` only through `profiles.orx`. `HOME_ACL_EXCLUDE` keeps `.ssh`, `.gnupg`
and `.cgs` as its first three values, in that order (`readiness.py` reads them so; a test pins
it). `TwinHostRole` never lists `/var/lib/twin-keys` (TW's) nor a file. A test asserts rules 2 to 5 of
§8.16.1 on the returned list.

**`TwConnectRole`**: its resources are §8.16.6 (rewritten for `GateServe`). The sudoers check
lives in the role, not in `os/<family>/`: `visudo` and `/etc/sudoers.d` are the same on both
families, so `CLASSIFICATION.md` and `os/` do not change. It needs `twin-host` before it;
`GateRole` lists it so.

**`RebuildHost.resources`** (D4): `Run("host checkout", "git -C <path> fetch --quiet && git -C <path>
checkout --detach <ref>", requires=(<path>/.git,))`, `Run("host environment", "cd <path> && pixi
install -e py")`, `Run("host rights", "chown -R root:root <path> && chmod -R go-w <path>")`. `ref` is
`^[A-Za-z0-9][A-Za-z0-9._/-]*$`, else `ValueError`. **`RebuildTwin.resources`** (D4): one `Run("twin <a>", ...)`, the twin's recipe bootstrapped as
its account (§8.17.10; `--dev STR` picks the dev recipe); it requires that `.cgs`. asys never
writes the twin's tasks.

#### 8.16.6 tw-connect, tw-gate and the sudoers rule (ticket GateServe, lane WAY)

*Rewritten 2026-12-24 by the F0 of ticket `GateServe`. It replaces `tw-serve`, the per-account
sudoers lines and the forms `tw-connect $TW $i` and `dev <str>` of 0.7.0. The owner's words
and HTBS 0.7.0 (`docs/tw-connect.md`) win: htbs sends `tw-connect NAME` and nothing else. The
rest of the server side is §8.17.*

```mermaid
graph LR
    X["X's login<br/>in as-usrx"] -->|"tw-connect NAME"| C["/usr/local/bin/tw-connect"]
    C -->|"sudo -n, one command"| G["/usr/local/lib/tw/tw-gate NAME<br/>root"]
    G --> A["asys tw-connect NAME<br/>root"]
    A -->|"runuser"| O["as-orx: keys, cgitsync,<br/>every read and write in /var/.cgs"]
```

Scripts, bash, shellcheck-clean, in `share/tw/`, installed `root:root`:

| Source | Installed as | Mode |
|---|---|---|
| `share/tw/tw-connect` | `/usr/local/bin/tw-connect` | `0755` |
| `share/tw/tw-gate` (template, `@ADMINSYS_ROOT@`) | `/usr/local/lib/tw/tw-gate` | `0755` |
| `share/tw/tw-keys` (template, `@ADMINSYS_ROOT@`) | `/usr/local/lib/tw/tw-keys` | `0755` |

`share/tw/tw-serve` is removed. asys removes nothing from a host.

- **`tw-connect NAME`.** Exactly one argument matching `^[a-z][a-z0-9]*$`, else exit 2. A caller
  not in `as-usrx` exits 3, with a message. Then `exec sudo -n /usr/local/lib/tw/tw-gate "$1"`.
  Nothing on stdout but what `tw-gate` prints.
- **`tw-gate NAME`** (root). Checks the argument count and the same pattern again (sudo's `*`
  matches anything), then `exec @ADMINSYS_ROOT@/.pixi/envs/py/bin/python -I -B -m adminsys
  tw-connect "$1"`. It takes no path, option or variable from the caller; `-I` ignores the
  caller's environment and folder, and sudo resets the environment.
- **The sudoers file** `/etc/sudoers.d/tw-connect`, `0440`, checked by `visudo -cf`, holds exactly:

```
# Managed by adminSys (role tw-connect): do not edit.
Defaults!/usr/local/lib/tw/tw-gate env_reset
%as-usrx ALL=(root) NOPASSWD: /usr/local/lib/tw/tw-gate *
```

Every profile is in `as-usrx` by the cascade. ORX keeps full sudo. No profile gets a shell as
another user. No regular expression is used in sudoers (the RHEL family's sudo has none).

```python
# roles/tw_connect.py  (WAY)
class TwConnectRole(Role):      # name "tw-connect"; ROLE = TwConnectRole
    def __init__(self, twins: Sequence[Twin] = (), serve: ServeConfig | None = None) -> None: ...
def render_serve_toml(serve: ServeConfig, root: Path) -> str: ...
```

`resources(host)`, in order: when `twins` is not empty, `/var/lib/twin-keys` and one folder per
twin, as in 0.7.0. When `serve` is not None: `Directory("/usr/local/lib/tw")`, `File` of
`tw-gate`, `File` of `tw-keys`, `File` of `tw-connect`, `Directory("/etc/adminsys", root, root,
"0755")`, `File("/etc/adminsys/serve.toml", render_serve_toml(...), "root", "root", "0644")`,
and last the sudoers `File`. Both empty: `[]`. `@ADMINSYS_ROOT@` is the checkout the role runs
from (`ADMINSYS_ROOT`, else `parents[3]`). When `serve` is not None, the role raises
`SafetyRefusal` unless only root can change what serving runs: no entry that is not owned by
root, or is writable by others, or by a group other than root, (a) in the checkout folder
itself and each folder above it (a sticky folder passes the write test), and (b) anywhere
under its `src`, `.pixi/envs/py`, `.pixi/envs/cgs` and `sshKeyGen` (links not followed; an
absent one of the last two is not an error). `py` is what root runs for any registered login;
`cgs` and `sshKeyGen` run as as-orx with its keys. One read-only `find` (`-print -quit`), and
the refusal names the path found. The checkout path is resolved first; `.pixi` and
`.pixi/envs` are looked at alone, not through. Since links are not followed, a tree that root
itself replaced by a link (detached environments) is not looked into.

#### 8.16.7 The four verbs, and `twin-ready` (lane CV)

Each verb is a thin front on the engine: it names the roles, builds the plan as `plan` does,
prints it, asks `[y/N]` (or `--yes`), then applies. `plan` and `apply` keep running every role of
the declaration. Exit codes are §8.2's, plus **4**, not ready.

| Command | Roles it selects | Does |
|---|---|---|
| `asys users GATE.toml` | `twin-host` (options: `twins`, `profiles`, `orx` of the Gate) | profiles, logins, groups and members, ACLs, answer places |
| `asys system GATE.toml` | the roles of `[gate] roles` among `base`, `build`, `ssh-harden`, in the declared order | the system level; none of them declared is a usage error |
| `asys rebuild host --ref REF [--dir PATH]` | `rebuild-host` | `/opt/adminSys` at `REF`, `pixi install -e py`, root-only rights; no GATE.toml |
| `asys rebuild twin ACCOUNT GATE.toml [--dev STR]` | `rebuild-twin` | the account's environment, bootstrapped as the account (§8.17.10) |
| `asys twin-ready GATE.toml [ACCOUNT] [--deep] [--root PATH]` | none: read-only | the readiness of each declared twin, or of ACCOUNT |

`users`, `system`, `rebuild` take `--root PATH` and `--yes` as `apply`. `role` options of the
CLI: `twin-host` gets `twins`, `profiles` and `orx`; `tw-connect` gets `twins`; both need a
GATE.toml. §8.17.9 adds to these on a serving GATE. A role name `gate`, `twin-host` or `tw-connect` without one is a usage error.

Each probe of a place is `runuser -u <profile> -- bash -c 'test ...'`: the builtin asks the kernel.
An external `test` that reads mode bits only (uutils, on Ubuntu) ignores every ACL.

```python
# readiness.py   (new, CV)
Side = Literal["ORX", "DEVX", "USRX"]
@dataclass(frozen=True)
class Check:  side: Side; name: str; ok: bool; detail: str = ""
@dataclass(frozen=True)
class Readiness:
    account: str
    checks: tuple[Check, ...]
    def ok(self) -> bool: ...                                  # every check ok
def twin_ready(host: HostProtocol, gate: Gate, accounts: Sequence[str] = (),
               deep: bool = False) -> list[Readiness]: ...     # ValueError for an undeclared account
def render_readiness(reports: Sequence[Readiness]) -> str: ...
```

On a serving GATE, when no ACCOUNT is asked, one more report, `(serve)`, holds the host checks
`plan-empty`, `gate-usr`, `cgs-env` and `genkey-env` (§8.17.10).

`twin_ready` changes nothing and only reads (`runuser -u <profile user> -- bash -c 'test ...'`, `sudo -l -U
<profile user> ...`, `getfacl`); it needs root to act as the profile users, and raises
`NotRootError` otherwise (exit 3). Its checks, by `name`:

- **ORX**: `plan-empty` (the plan of `twin-host` and `tw-connect` holds no `+` and no `~`),
  `var-readable` (`as-orx` reads `/var/twin/a`), `keys-readable` (`/var/lib/twin-keys/a`),
  `acl-tree` (the `TreeAcl` is `=`, at `depth=None` with `deep`).
- **DEVX**: `data-writable` (`as-devx` writes `/data/twin/a`), `home-readable`, `home-secrets-denied`
  (`.ssh`, `.gnupg`, `.cgs` of the home are refused), `var-denied`.
- **USRX**: `data-denied` (`as-usrx` is refused `/data/twin/a`), `var-denied`, `home-readable`,
  `home-not-writable`. The serving checks are §8.17.10.

A check that cannot run is `ok=False` with its reason. An undeclared account is a `ValueError`
of `twin_ready` (exit 1); for `rebuild twin` it is a usage error (exit 2). **Output**: per account a line `twin <a>`,
then one line per check, `  <SIDE>  <ok|FAIL>  <name>  <detail>`, then one last line `ready: <n>
of <m> twin(s)`. Exit **0** when every check of every report is ok, **4** otherwise.

#### 8.16.8 Files, guards, lint

- New files of `AccessProfiles` (`tw-serve` was removed by `GateServe`): `share/tw/tw-connect`, `src/adminsys/resources/{tree_acl,file,run}.py`,
  `src/adminsys/roles/{tw_connect,rebuild_host,rebuild_twin}.py`, `src/adminsys/readiness.py`, and
  their tests. Removed: `Person`, `PERSON_LEVELS`, `Gate.persons`. `docs`-side names:
  `TUTOS/Groups-logins-ACL.md` and `TUTOS/Host-security-levels.md`.
- **Guards.** One widening, F0's: the string `.gnupg` is allowed in `roles/twin_host.py` only, as
  the exact value `".gnupg"` (the constant `HOME_ACL_EXCLUDE`), as `.ukey` is (§8.11 row 18).
  `tree_acl.py`, `tw_connect.py` and every other file name no such path. `visudo`, `setfacl`,
  `getfacl` and `runuser` are not OS names. The `.ukey` allowance stays.
- **Lint.** `pixi run lint` runs `common/check-syntax.sh`, which finds scripts under `bin`,
  `lib`, `common` and `os` only: it must reach `share/tw` (the files have no extension). The
  orchestrator changes that script at Gate A, with the version bump; `pixi.toml` is not edited
  and no lane touches it.
- **Lane ownership amended.** TH also owns `src/adminsys/resources/account.py` and
  `tests/test_account.py`; CV also owns `resources/run.py`, `roles/rebuild_host.py`,
  `roles/rebuild_twin.py` and their tests; TW owns `share/tw/`.

#### 8.16.9 What each lane may stub, and the merge order

| Lane | Needs | Stubs it may use until the merge |
|---|---|---|
| PF | nothing | none |
| RS | `AclEntry` (exists) | none |
| TH | `Profiles` (PF), `TreeAcl` (RS), `TwConnectRole` (TW) | the frozen dataclasses above, in the test files; `GateRole` imports `TwConnectRole` inside `resources()` and its test patches it |
| TW | `File`, `Directory` (RS, exists), `Twin` | a `File` stub with the signature of §8.16.4 in its test |
| CV | `Gate.profiles` (PF), `TwinHostRole` (TH), `TwConnectRole` (TW), `Run` (own) | stub `Gate`/`Profiles`, and a stub role for each of `twin-host` and `tw-connect` |

Merge order, each after the orchestrator passes it: PF, RS, TW, TH, CV.

#### 8.16.10 The owner's decisions, settled (2026-12-22)

| # | Decision | Settled as |
|---|---|---|
| D1 | Where the profile members are declared | in `[host]`: `orx`, `devx`, `usrx`; a login written once; cascade derived |
| D2 | `/home/as-devx`, `/home/as-usrx` | `0700` (N6) |
| D3 | The answer place | every as-usrx member, so every login: `/home/<login>/twin/<account>` for every twin |
| D4 | Environment rebuild | both: `asys rebuild host` and `asys rebuild twin <account>` |
| D5 | The verbs | `users`, `system`, `rebuild`, `twin-ready` |
| D6 | tw-connect's arguments | `tw-connect $TW [$i] [dev <str>]` (owner's correction of the first answer: not the account); MOLO1's `<name> <i>` still accepted |
| D7 | Reserved names | any name starting with `as-`, login and account |
| D8 | The hardening of the security map | documented as proposed, not applied |
| D9 | Depth of `TreeAcl` | the directory (a `Directory`), its default ACL, the first level; `twin-ready --deep` the whole tree |
| D10 | `molo1-groups.sh` | the owner deletes it from MOLO1 after the closure row holds |
| — | Profiles | host-wide; `[[person]]` refused; §8.13.7 D1, D5, D6 superseded; asys takes over tw-connect, tw-serve, `/etc/sudoers.d/tw-connect`, `/usr/local/lib/tw` and `/var/lib/twin-keys/<account>` |

### 8.17 GateServe: a GATE serves `tw-connect NAME`

*Frozen: 2026-12-24, by the orchestrator of ticket `GateServe` (its F0). Names, signatures,
formats and promises, no logic. Lanes WAY, SERVE, REG, HOST and CLI code against this section
and §8.16.6. The owner's answers at the head of the ticket win over its body; where HTBS
differs, HTBS wins. Amended the same day by the owner's second answers: `.local` is in
`/data/<TWX>`, the project part in `/home/<TWX>`, the `orx` key writes both repositories, the
environment is installed at delivery, and the GATE keeps its own copy of the declaration.*

```mermaid
graph TD
    D["declaration<br/>[host] · [keys] · [serve]"] -->|"asys apply --role gate"| H["GATE: places, tw scripts,<br/>/etc/adminsys/serve.toml, sshd AllowGroups"]
    R["htbs request"] -->|"asys register"| D
    X["tw-connect NAME"] --> S["serve(): lock, keys, install,<br/>pull, deliver, freeze, record"]
    H --> S
    S --> A["one TOML answer"]
```

#### 8.17.1 Privileges

`asys tw-connect NAME` **runs as root** (§8.16.6): as-orx is a locked user and cannot create
`/home/TWX` or `/data/TWX`, give them away or set ACLs. (The ticket's §2.2 said "as as-orx";
this replaces it.)

| Runs as | What |
|---|---|
| root | reads `SUDO_USER`, its groups and `/etc/adminsys/serve.toml`; holds the locks in `/run/asys/` (`0700`); writes the log `/var/log/asys-serve-<TW>.log` (`0600`); makes the folders `/home/TWX` and `/data/TWX` (owner, mode, ACL) |
| as-orx | `tw-keys`, every `cgitsync` call, **every read, write and removal under `/var/.cgs`** (root never opens a path there: a link would be followed), and **everything written inside `/home/<TWX>`**, `pixi install` included |
| as-devx | **every command that reads or writes under `/data`**: each git command of `.local` (clone, init, first commit, config), the `chmod` of its folders, `pixi.toml`. DEVX can write there, so nothing that can read `/var/.cgs` or a person's home ever opens a path there |
| the login | the links of §8.17.3 in its own home, and its `git config --global` |

The as-orx calls are `runuser -u as-orx -- env -i HOME=/home/as-orx
PATH=/usr/local/bin:/usr/bin:/bin [GIT_CONFIG_GLOBAL=<tw-keys line>] <argv>`, argv built by
asys, never a shell string holding input. The login comes from `SUDO_USER` only; empty, unknown
or `root` is refused. Profile from its groups: `as-orx` or `as-devx` gives role `devx`,
`as-usrx` gives `usrx`, none is refused (exit 3). Never from an argument. Root only makes the
two places (`mkdir`, owner, mode, ACL) and writes no file in them; an existing place that is a
link, or not an `as-orx` folder, is an error. The login's calls are `runuser -u <login> -- env
-i HOME=<its passwd home> PATH=/usr/bin:/bin <argv>`.

`asys` finds the declaration **not** at run time: the apply renders what serving needs into
`/etc/adminsys/serve.toml` (no login, key or address).

**The GATE's copy of the declaration** (owner): `/etc/adminsys/gate.toml`, `root:root` `0600`,
is the reference for logins and keys on that host. ORX copies it there the first time; `asys
register` and `unregister` edit it; the owner copies it back to `adminSys-secrets`. No role
writes it, and asys pushes it nowhere.

#### 8.17.2 The declaration and `serve.toml`

```toml
[keys]                                   # public keys of declared logins
carol = ["ssh-ed25519 AAAA... you@laptop"]

[serve]                                  # present: this host is a serving GATE
gate = "MOLO1"                           # the ssh alias written in `local`
prefix = "ht"
transfer = "gitlab:htas1"                # provider:owner of the twins
branch = "HT-BETA"
fallback_branch = "main"
twins = ["synthcase"]                    # the NAMEs served
```

```python
# gate/schema.py  (REG)
@dataclass(frozen=True)
class ServeConfig:
    gate: str; prefix: str; transfer: str; branch: str; fallback_branch: str
    twins: tuple[str, ...] = ()
# Gate gains:  keys: tuple[tuple[str, tuple[str, ...]], ...] = ()   # (login, public lines)
#              serve: ServeConfig | None = None
```

All `[serve]` keys are required. Rules (`GateError` naming the key): `gate`
`^[A-Z][A-Z0-9_]*$`; `prefix` and each of `twins` `^[a-z][a-z0-9]*$`, twins distinct;
`transfer` `^(github|gitlab|codeberg):[A-Za-z0-9][A-Za-z0-9._-]*$`; branches
`^[A-Za-z0-9][A-Za-z0-9._-]*$`. `[keys]`: every name is a login of `[host]`, every line one
public ssh key (`parse_public_key`). No `[host]` list holds `root` or `nobody`. `twins` holds
at least one name. With `[serve]`, no login or account matches
`^(<twins>)-[0-9]+$` (it would be a delivered place).

`serve.toml` (WAY writes, SERVE reads): the six `[serve]` keys at top level, `twins` as a list,
then `cgitsync = "<ADMINSYS_ROOT>/.pixi/envs/cgs/bin/cgitsync"` and
`tw_keys = "/usr/local/lib/tw/tw-keys"`. The `cgs` environment and the one of
`<ADMINSYS_ROOT>/sshKeyGen` are installed by ORX (`pixi install -e cgs` in the checkout, `pixi
install` in `sshKeyGen`), and again after they change: `rebuild host` renews `py` only.

#### 8.17.3 Places

| Path | Owner:group, mode | Holds | Made by |
|---|---|---|---|
| `/var/.cgs` | `as-orx:as-orx`, `0700` | the back end, ORX only | role `twin-host` |
| `/var/.cgs/.tempkeys` | `as-orx:as-orx`, `0700` | genkey's temporary keys, sockets, `<name>.ssh_config`, `<name>.gitconfig` | role `twin-host` |
| `/var/.cgs/htbs-<TS>/` | `as-orx`, `0700` | GATE's HTBS space; `<TS>` UTC `YYYYMMDDhhmmss`, made once by the first serve; two such folders are an error | serve |
| `…/htbs-<TS>/.config/<NAME>.cgs` | `as-orx`, `0600` | the recipe of the install | serve |
| `…/htbs-<TS>/<TW>/` | `as-orx` | the twin's tree (CGSHOME) and its `.cgitsync` | cgitsync |
| `…/htbs-<TS>/.state/` | `as-orx`, `0700` | `<TW>.installed`, `<TW>.toml`, `<TW>.pending`, `<TW>-<i>.gts`, `<TWX>.front`, `<TWX>.local` | serve |
| `/home/<TWX>` | `as-orx:as-usrx`, `2750` | **the project part**: the tracked files of the twin's root repository, and the installed pixi environment; read-only to people (ORX, DEVX, USRX) | serve, for every role |
| `/data/<TWX>` | `as-orx:as-devx`, `2770`, default ACL `g:as-devx:rwx`, `u:as-orx:rwx` | DEVX's results, `.local.git`, `pixi.toml` (the `htas-dev` one, `0640`); **never `as-usrx`** | serve, for a DEVX |
| `~<login>/htbs-<TS>/<TW>` and `<TW>.git` | the login's | two links to `/data/<TWX>/.local.git`, DEVX and ORX logins only | serve, as the login |

Neither place holds a hypercube, a key, a private or distant repository of the twin (`.pipeline`
and the others stay in `/var/.cgs`; `.local` is the one exception, in `/data/<TWX>`) or a
`.cgitsync`. Every state's folder is kept (D5). `TWX` is `NAME-i`.

**The front** (once per `TWX`, marker `<TWX>.front` written last; without it the content is
removed and made again), all as as-orx with `umask 022`:

1. `git archive HEAD` of the root repository of `<TW>/`, extracted into `/home/<TWX>`: tracked
   files only, no `.git`, no nested repository.
2. When the tree holds `.config/htas.pixi.toml`, it is copied over `pixi.toml`. No `pixi.toml`
   at all: exit 1.
3. `pixi install` in `/home/<TWX>` (`/usr/local/bin/pixi`, `HOME=/home/as-orx`), inside the
   300 s: it is never killed, and the next call finishes it.

A person then runs `pixi run htas` there as usual: with the environment installed and its lock
up to date, pixi writes nothing in the folder (tried on 2026-12-24 with pixi 0.66.0, write
bits removed, same user; the sandbox cannot prove it for a real environment and another
user). Changing that environment is a new state, never an edit of the front. The task `htas`
is declared by the twin, not by asys. `pixi install` runs the twin's packages' install code as
as-orx: only a declared twin is installed.

**The front refuses** (`ServeError`, whatever the role) a tree whose `.config`,
`.config/htas.pixi.toml`, `pixi.toml`, `pixi.lock` or `.pixi` is a symbolic link: a committed
link must not copy a private file into a folder that USRX reads, and `pixi install`, run as
as-orx beside its keys, must not write its lock or environment through one.

**`.local`** (made at the first DEVX delivery of a `TWX`, marker `<TWX>.local`, which SERVE
writes as as-orx), as **as-devx** (`runuser -u as-devx -- env -i HOME=/home/as-devx ...`):

- the previous one is the `.local.git` of the highest `NAME-j`, `j < i`, that has one. It is
  carried on: `git -c safe.directory=<it> clone --bare --no-local <it> /data/<TWX>/.local.git`
  (`--no-local`, since DEVX can write the source). as-devx holds no private file, so a link,
  `alternates` or `commondir` planted there leads nowhere that DEVX cannot already read, and a
  race wins nothing; a refusal of them may stay as a second guard, it is not relied on;
- with none: `git init --bare --shared=group -b <fallback_branch>`, then one empty first commit
  (cgitsync refuses to clone an empty repository);
- then `core.sharedRepository = group`, and the folders group-writable and setgid.

**How `<gate>:htbs-<TS>/<TW>` reaches it.** ssh resolves the path from the home of the login
the alias names. At each DEVX delivery, as the caller: `~/htbs-<TS>/` (`0700`), the links
`<TW>` and `<TW>.git` (`ln -sfn`; a path there that is not a link is an error), and
`safe.directory` for `/data/<TWX>/.local.git` in its global git config. The same is done, as
each of them, for every other `as-devx` login that already has the link, so that nobody keeps
pushing to the previous state. The string never changes with `i`; only the links do. A USRX
gets no link and reaches nothing under `/data` (see **Open for M1** below).

**Open for M1, not decided.** htbs writes `.local` (`private`, `writable`) into the `.cgs` of
both profiles. Measured with cgitsync 9.6.0 and local stand-in remotes: a private repository
that cannot be read makes the whole `cgitsync bootstrap` fail (exit 1, tree half made, nothing
skipped), so **a USRX's bootstrap fails** and htbs exits 2. Also measured: 9.6.0 refuses the
provider `MOLO1` itself (`choose from: codeberg, custom, github, gitlab`), for both profiles
(D7, asked of ComplexGitSync). asys invents no `.local` for a USRX.

Constants. `roles/twin_host.py` (HOST): `CGS_ROOT = "/var/.cgs"`, `TEMPKEYS_DIR =
"/var/.cgs/.tempkeys"`, `CGS_ROOT_MODE = "0700"`. `gate/serve.py` (SERVE): `SERVE_USER =
"as-orx"`, `CGS_ROOT = "/var/.cgs"`, `TEMPKEYS_DIR`, `FRONT_ROOT = "/home"`, `FRONT_MODE =
"2750"`, `DATA_PARENT = "/data"`, `DATA_MODE = "2770"`. A merged sandbox test pins the two
equal.

`TwinHostRole(twins, profiles, orx, serve: bool = False)`: with `serve` it lists the profiles
even with no login and no twin, lists `/data` (`root:root` `0755`) even with no `[[twin]]`
(a served DEVX's place is made inside it), and, after the data roots, `/var/.cgs` and
`.tempkeys`. The rest of §8.16.5 is unchanged.

#### 8.17.4 Serving (`gate/serve.py`, lane SERVE)

```python
class ServeError(AdminSysError):  code: int
@dataclass(frozen=True)
class Settings:  gate, prefix, transfer, branch, fallback_branch, twins, cgitsync, tw_keys
def load_settings(fs: Fs, path: str = "/etc/adminsys/serve.toml") -> Settings: ...
@dataclass(frozen=True)
class Served:  answer: str; role: str; twx: str; home: str; data: str   # data "" for a usrx
def serve(name: str, login: str, host: HostProtocol, *, settings: Settings | None = None,
          now: Callable[[], datetime] | None = None) -> Served: ...
def install(name: str, host: HostProtocol, *, settings: Settings | None = None,
            now: Callable[[], datetime] | None = None) -> None: ...          # asys twin install
def serve_script(name: str, settings: Settings) -> str: ...                  # --dry-run, bash -n
```

`TW = <prefix>-<NAME>`. A NAME not in `twins` is refused (exit 5), message naming it. Order,
under a `flock` per twin (`/run/asys/serve-<TW>.lock`, wait at most 240 s, then exit 6; a
second lock `/run/asys/serve.lock` only to make `htbs-<TS>`):

1. **Keys.** `tw-keys orx`; its line is `GIT_CONFIG_GLOBAL` of every later call.
2. **Install** when `.state/<TW>.installed` is absent (D3): remove a half-made `<TW>/`, write
   the recipe, `cgitsync bootstrap <recipe> <TW> --cgs-path <htbs-TS>`, then the marker. The
   install is never killed for time: asys ignores `SIGHUP` and `SIGPIPE`, sends every child's
   output to the log, and the next call waits on the lock or finishes it.
3. **Update.** `cgitsync pull --search-dir <TW>`, then read the current State (that of the
   highest ledger entry of the tree) and its `[tree_integrity] merkle_root`. Then **finish an
   unfinished record**: when `.state/<TW>.pending` holds `n` and `release list` shows
   `<TW>-<n>`, record `n` from the State **that release names** (its `state` field, read from
   the tree's `.cgitsync`), never from the current one, and remove `.pending`. Everything that
   can refuse (the pixi files, the branch, the links of the front, a `pixi.toml` to install) is
   checked here, before any release.
4. **Which `i`.** `.state/<TW>.toml` holds `i` and `merkle_root`. Same root: that `i`, and the
   saved `<TW>-<i>.gts`, byte for byte. New root or no record: `i + 1` (first: 1).
5. **Record first**, only for a new `i`: write `<TW>.pending`; `cgitsync release freeze
   "state <i>" --force-tag <i> --search-dir <TW>` (tag `<TW>-<i>`); read the State again;
   write `<TW>-<i>.gts`, then `<TW>.toml` (temporary file and rename) with **that** root;
   remove `.pending`. `freeze` commits what is pending in the tree and pulls before it tags,
   so the State and the commit differ from those of step 3.
6. **Deliver** for that `i` (idempotent), only now, from the tree the record names: the front;
   then for a DEVX `/data/<TWX>`, `.local`, its `pixi.toml` and the links, all as §8.17.3. The
   pixi texts of the answer are read again here. A delivery that fails leaves `i` recorded and
   is finished by the next call.
7. **Answer.**

Any failure prints nothing on stdout; `<TW>.toml` changes only once a release is made. A
partial `freeze` (a tag on one repository, then the pipeline moved) can leave `i` refused as
taken: ORX removes that tag by hand, asys never deletes one.

**What the twin's repositories must have** (tried on 2026-12-24, cgitsync 9.6.0, local
stand-in remotes): `release freeze` refuses a private repository that is not on its own branch,
so `<TW>-pipeline` needs the branch `<TW>_<branch>` before the first `tw-connect`. **ORX
creates it by hand, once per twin** (owner, 2026-12-24); asys creates no branch. Two pulls after a freeze keep the same Merkle root.

**What the verb leaves to SERVE:** `serve` and `install` load `serve.toml` themselves when
`settings` is `None`; they set `SIGHUP` and `SIGPIPE` to ignored; and no child writes on the
caller's stdout or stderr descriptors (each is captured or sent to the log), so stdout holds
only the answer the verb prints. The verb's redirection of Python's stdout does not reach a
child.

The recipe written by asys (the GATE's own, with no `.local` until ComplexGitSync answers D7):

```toml
project = { name = "<TW>", default_branch = "<branch>" }
repos = [
    { repository = "<transfer>/<TW>", fallback_branch = "<fallback_branch>" },
    { repository = "<transfer>/<TW>-pipeline", relative_path = ".pipeline", fallback_branch = "<fallback_branch>", private = true, writable = true },
]
```

The answer's `pixi` texts (htbs places them on X) are read **as as-orx** from the tree: `<TW>/.config/htas.pixi.toml` and
`htas-dev.pixi.toml`. A file must hold a `[tasks]` table with that one task, else exit 1. An
absent file omits the key `pixi` (and leaves `/data/<TWX>` without `pixi.toml`), with a
warning. These rules concern the answer and `/data`; the front's `pixi.toml` is §8.17.3.

#### 8.17.5 The answer (`gate/answer.py`, lane SERVE)

```python
@dataclass(frozen=True)
class Answer:
    tw, twx: str; i: int; branch, pipeline, local, cgs, home, host_ts, state,
    merkle_root, gts: str; role: str = "usrx"; pixi: str = ""
    def to_toml(self) -> str: ...
```

stdout holds this one document and nothing else, keys in this order: `tw`, `twx`, `i` (bare
integer), `branch`, `pipeline`, `local`, `cgs`, `home`, `host_ts`, `state`, `merkle_root`,
`gts`, `role` (always sent), `pixi` (when there is one). Every string is one TOML basic string
with escapes (quotes, backslash, control characters and `DEL` escaped; other characters as they
are), so `tomllib` gives `gts` back byte for byte.

| Key | Value |
|---|---|
| `tw`, `twx`, `i` | `<prefix>-<NAME>`, `<NAME>-<i>`, `i` |
| `branch` | the root's branch in the State; `branch` or `fallback_branch`, else exit 1 |
| `pipeline`, `cgs` | `<transfer>/<TW>-pipeline`, `<transfer>/<TW>` |
| `local` | `<gate>:htbs-<TS>/<TW>` (frozen string only: D7) |
| `home` | `/home/<TWX>`, for both roles |
| `host_ts` | `htbs-<TS>` |
| `state`, `gts` | `<TW>-<i>.gts`, its text |
| `merkle_root` | the State's `[tree_integrity] merkle_root` |

A DEVX is also told `/data/<TWX>` on stderr, once: `serve()` says it, `cli.py` does not.

**The request** (htbs prints it, `#` comment lines included): `kind = "tw-connect"`, `name`,
`gate`, `login` (optional), `public_keys` (list of one-line strings). Unknown keys are ignored.

#### 8.17.6 `tw-keys` (lane WAY) and `genkey temp` 2.7.0

genkey 2.7.0 has `temp create | list | agent | revoke | expire | unlock | run`; there is no
`serve` and no `twin-key`. ORX makes the keys by hand, as as-orx: `genkey temp create --name
orx --provider gitlab --repo OWNER/<TW> --repo OWNER/<TW>-pipeline --dir /var/.cgs/.tempkeys`,
and registers the printed public keys at the provider **with write access on both** (owner):
`release freeze` tags the project repository and the pipeline one. asys never makes or reads a
private key.

**The keys end.** `temp create` gives 12 hours unless `--lifetime` says more, and at most 30
days. Serving stops when they end, until ORX runs `temp revoke --name orx`, creates them again,
registers the new public keys and deletes the old ones at the provider; `temp create` refuses
while the old key files are there, and `temp list` shows the end dates. `twin-ready` does not
check the end date. `TUTOS/Serve-a-twin.md` step 3 says so.

**Host keys.** genkey's `ssh_config` names no `known_hosts`, so ssh uses
`/home/as-orx/.ssh/known_hosts`. **ORX fills it by hand**, with the keys the provider
publishes, checked against its published fingerprints, before the first `tw-connect`; asys
neither writes it nor relaxes `StrictHostKeyChecking`. Without it the first ssh fails.

`tw-keys [--dry-run] NAME`, run as as-orx; NAME `^[a-z0-9]{1,16}$`:

1. `genkey temp list --name NAME --dir D --json` (rows: `name`, `repo` = `OWNER/NAME`,
   `provider`, `kind`, `state`).
2. `genkey temp agent --name NAME --dir D --ssh-config D/NAME.ssh_config` (aliases
   `<provider>-<name>-<owner>-<repo>`, lower case).
3. Writes `D/NAME.gitconfig` (`0600`): `user.name = as-orx`, `user.email = as-orx@<hostname>`,
   `core.sshCommand = ssh -F D/NAME.ssh_config`, and for each live ssh key
   `url."<alias>:OWNER/NAME.git".insteadOf = git@<host>:OWNER/NAME.git`.
4. Prints **one line**, the path `D/NAME.gitconfig`.

`D` is `/var/.cgs/.tempkeys`, genkey is
`@ADMINSYS_ROOT@/sshKeyGen/.pixi/envs/default/bin/python -I -m sshKeyGen`; a test overrides them
with `TW_KEYS_DIR` and `TW_GENKEY` (asys passes neither). Exit 0; 1 genkey or a write failed;
2 usage; 3 no live ssh key of NAME; 5 not as-orx. `--dry-run` prints the bash and runs nothing.

#### 8.17.7 Registration (`gate/register.py`, lane REG)

```python
@dataclass(frozen=True)
class Request:  name: str; gate: str; public_keys: tuple[str, ...]; login: str = ""
    @classmethod
    def from_toml(cls, text: str) -> "Request": ...          # ValueError
@dataclass(frozen=True)
class Edit:  path: Path; login: str; profile: str; fingerprints: tuple[str, ...]; text: str
             base: str = ""                                   # sha256 hex of the bytes read
def fingerprint(public_key: str) -> str: ...                 # "SHA256:..." as ssh-keygen -l
def register(path: Path, request: Request, profile: str = "usrx", login: str = "") -> Edit: ...
def unregister(path: Path, login: str) -> Edit: ...
def save(edit: Edit) -> None: ...                            # locked; temporary file and rename, mode kept
class UnregisterRole(Role):
    def __init__(self, login: str) -> None: ...              # name "unregister"
```

`register` and `unregister` write nothing: they return the new declaration text, the rest of the
file unchanged, already accepted by `validate`. `register` refuses (`ValueError`): `kind` not
`tw-connect`, no login (neither `--login` nor the request), a reserved name, a login already
declared (naming its profile), no key, a line that is not a public ssh key, a `GateError` of the
new text. It adds the login to `[host] <profile>` and `[keys]`. `unregister` removes it from
both and refuses an undeclared login. No message says "private key" (the secret guard).

**The login is the requester's word, so it binds no account that exists.** `register` refuses a
login taken from the request (no `login` argument) when the machine already has an account of
that name (`pwd`), whoever it is: the installing administrator, a colleague, an account
`unregister` left behind. The message says so and names `--login`: only ORX's own `--login L`
gives a key to an existing account, after ORX has checked that the requester is that person.
System and reserved names stay refused with or without it.

**`unregister` never removes who is needed to get back in.** It refuses (`ValueError`) the login
in `SUDO_USER` (nobody removes themselves); the last `[host] orx` login; and an `orx` login
that has `[keys]` when no other `orx` login has any. Changing that is a hand edit.

**The request against `[serve]`.** When the declaration has `[serve]`, `register` refuses a
request whose `name` is not in `serve.twins`. Its `gate` is **not** compared: it is the ssh
alias the requester used, their own word.

`UnregisterRole` alone does not repeat these refusals: it is only built after `unregister` has
accepted the login, which the verb does first.

**One writer.** `register` and `unregister` put the digest of the bytes they read in `Edit.base`;
`save` holds an exclusive `flock` on the folder of the declaration while it reads the file
again, refuses (`ValueError`, run the command again) when the digest differs, and renames.

`UnregisterRole.resources` is three idempotent `Run`s: lock and expire (`usermod -L -e 1`),
remove from the administrative group if in it, and remove `~login/.ssh/authorized_keys`, run
**as the login**. The `as-*` groups drop it through `GroupMembers`. The account and its home
are kept. An open session is not cut.

#### 8.17.8 sshd, the profile and the keys (lane HOST)

```python
# roles/host_entry.py
class HostEntryRole(Role):   # name "host-entry"
    def __init__(self, serve: bool, profiles: Profiles = Profiles(),
                 keys: Sequence[tuple[str, Sequence[str]]] = ()) -> None: ...
# resources/allow_groups.py
@dataclass(frozen=True)
class AllowGroups(Resource):  groups: tuple[str, ...]; keyed: tuple[str, ...]; orx: tuple[str, ...]
                              usrx: tuple[str, ...] = ()    # the logins left in as-usrx
```

- One `AuthorizedKey` per (login, key); a login whose account is expired is unexpired (`~`,
  `usermod -e ''`) first. `AuthorizedKey` now **writes as the user** (`runuser -u <login>`), so
  that a link in a home is never followed by root (`resources/authorized_key.py`, HOST's).
- With `serve`: `File("/usr/local/bin/asys-profile", share/host/asys-profile, 0755)`, then
  **last** `AllowGroups(("as-usrx", os.sudo_group()), keyed, profiles.orx, profiles.logins)`, written as
  `AllowGroups as-usrx <sudo group>` through the `SshdSetting` drop-in (`sshd -t`, then reload).
  It refuses (`SafetyRefusal`) unless an ORX login or a member of the administrative group has
  a key, on disk or in `keyed`, and when `SUDO_USER` is set and would be in neither group
  (a login of `usrx` counts as in `as-usrx`). `SUDO_USER=root` counts as unset, in the plan
  and in the command: it is a root shell, and AllowGroups cuts root's ssh login on purpose.
- `GateRole` = ORX + `TwinHostRole(…, serve=serving)` + `TwConnectRole(twins, serve)` +
  `HostEntryRole(serving, profiles, keys)`, the last only when serving or keys are declared.
  A host with no `[serve]` gets no `AllowGroups`. Until Gate A, read `getattr(gate, "serve",
  None)` and `getattr(gate, "keys", ())`.
- `asys-profile`: no argument; from `id -nG` prints `orx`, `devx` or `usrx` (exit 0), else
  `unregistered` (exit 3); any argument exit 2.

#### 8.17.9 The verbs and exit codes (`cli.py`, lane CLI)

| Command | Does |
|---|---|
| `asys tw-connect NAME [--dry-run]` | root (else 3); login = `SUDO_USER`; prints `Served.answer` and nothing else on stdout. `--dry-run` prints `serve_script`, needs no root |
| `asys twin install NAME [--dry-run]` | root; `install()`: the same steps 1 and 2, ahead of the first call |
| `asys register FILE\|- [--gate GATE.toml] [--profile usrx\|devx\|orx] [--login L] [--dry-run] [--yes]` | shows login, profile, fingerprints; plans the role `gate` of the new file; confirms; `save`; applies |
| `asys unregister LOGIN [--gate GATE.toml] [--dry-run] [--yes]` | confirms; applies the role `unregister` alone; `save`; plans and applies the role `gate` of the new file |

`--gate` defaults to `/etc/adminsys/gate.toml` (§8.17.1); a missing file is a usage error that
names it. After a save, both verbs print that the file is to be copied back to
`adminSys-secrets`. With `FILE` `-`, `--yes` or `--dry-run` is required. `--dry-run` writes nothing: it validates the
new text in memory and prints the commands as bash, in the order they would run.

**Every step can be run again.** `register`: a refusal in the plan saves nothing and runs
nothing (exit 3). `unregister` cuts access **first**, so no refusal of the `gate` role can leave
a removed person in; if `UnregisterRole` fails nothing is saved and the same command is run
again. After a save, when the `gate` role refuses or fails, the verb also prints how to finish:
`asys apply <the declaration> --role gate`.

`_role_options`: `tw-connect` gets `twins` and, when not None, `serve`; `twin-host` also gets
`serve=True` when `gate.serve` is not None; `host-entry` gets `serve` (a bool: `gate.serve` is
not None), `profiles` and `keys`, and is in `NEEDS_GATE`.
`cli` reaches SERVE and REG only through `_serve_api()` and `_register_api()`, which import
the module and return it; its tests replace those two functions.

Exit codes of `tw-connect` and `twin install`: 0 served; 1 failed; 2 usage or bad NAME; 3 refused
(not root, no login, no profile); 5 unknown twin; 6 busy, run again. Never 255 (ssh's).

#### 8.17.10 What follows elsewhere (lane WAY)

- `rebuild twin` keeps its verb: one `Run`, `sudo -u <a> -g usrx-<a> -H sh -c 'cd "$HOME" &&
  PATH="/usr/local/bin:$PATH" exec pixi run cgitsync bootstrap .config/<recipe>.cgs <recipe>'`
  (`devx-<a>` and `<recipe>-dev-<str>` with `--dev`); `requires` is the `.cgs` file.
- `readiness.py`: `serve-usr`, `serve-dev`, `serve-dev-denied` are removed. On a serving GATE,
  when no ACCOUNT is asked, `twin_ready` adds **one host report**, account `(serve)`, with
  `plan-empty` (ORX), `gate-usr` (USRX: `sudo -l -U as-usrx` lists `tw-gate`), `cgs-env`
  (ORX: as-orx can run `<ADMINSYS_ROOT>/.pixi/envs/cgs/bin/cgitsync`) and `genkey-env` (ORX:
  `<ADMINSYS_ROOT>/sshKeyGen` is there and as-orx can import `sshKeyGen` with its python), with or
  without a `[[twin]]`, so that a serving GATE with none is never "ready" with nothing checked.
  The last three are in no per-twin list; a failed one names the
  command that repairs it. It prints like a twin (`twin (serve)`) and counts in
  `ready: n of m twin(s)`. `plan-empty` plans `twin-host` (with `serve=True` when
  serving), `TwConnectRole(gate.twins, gate.serve)`, and `host-entry` when serving or `[keys]`
  are declared.
- **A host that ran 0.7.0** keeps `/usr/local/lib/tw/tw-serve`, and, when it is not a serving
  GATE, the old `tw-connect` and sudoers file: asys removes nothing. None was ever applied by
  asys on a real host, so no migration code; `Install-a-GATE` names the three files to remove
  by hand (lane DOC).

#### 8.17.11 Files, lanes, stubs

One owner per file; the list is closed (a file not listed is nobody's).

| Lane | Owns |
|---|---|
| **WAY** | `share/tw/*` (`tw-serve` removed; new `tw-gate`, `tw-keys`), `roles/tw_connect.py`, `roles/rebuild_twin.py`, `readiness.py`, `tests/test_role_tw_connect.py`, `tests/test_role_rebuild.py`, `tests/test_readiness.py`, `tests/sandbox/test_sandbox_tw_connect.py` |
| **SERVE** | `gate/serve.py`, `gate/answer.py`, `tests/test_serve.py`, `tests/test_answer.py`, `tests/sandbox/test_sandbox_serve.py` |
| **REG** | `gate/register.py`, `gate/schema.py`, `tests/test_register.py`, `tests/test_schema.py`, `tests/sandbox/test_sandbox_register.py` |
| **HOST** | `share/host/asys-profile`, `roles/host_entry.py`, `roles/gate.py`, `roles/twin_host.py`, `roles/ssh_harden.py`, `resources/allow_groups.py`, `resources/authorized_key.py`, `resources/sshd.py`, `tests/test_role_host_entry.py`, `tests/test_role_gate.py`, `tests/test_role_twin_host.py`, `tests/test_role_ssh_harden.py`, `tests/test_authorized_key.py`, `tests/test_sshd.py`, `tests/sandbox/test_sandbox_gate.py`, **`tests/sandbox/boot.sh`, `conftest.py`, `sandbox_harness.py`** |
| **CLI** | `cli.py`, `tests/test_cli.py`, `tests/sandbox/test_sandbox_cli.py` |
| **DOC** (wave B) | `TUTOS/Serve-a-twin.md`, `TUTOS/Install-a-GATE.md`, `TUTOS/Groups-logins-ACL.md`, `TUTOS/Host-security-levels.md`, `docs/02-accounts-and-access.md`, `README.md` |

- **Stubs.** WAY: any object with the six `ServeConfig` attributes (the type imported under
  `TYPE_CHECKING` only); `tw-gate` judged with a stand-in `python`; `tw-keys` with a stand-in
  genkey. SERVE: a `Settings` built in the test, stand-in `cgitsync` and `tw-keys` scripts or
  fake runner answers. REG: `Run` and `Role` exist. HOST: a stub gate object; `TwConnectRole`
  patched in `test_role_gate.py`. CLI: the two `_*_api` functions.
- **Sandbox.** A lane's sandbox file uses the fixtures as they are and appends `[keys]` and
  `[serve]` to `declaration()` itself. A test that needs another lane skips with that reason
  until the merge; no such skip is left at Gate A. `boot.sh` gives stand-ins for `sshd` and the
  service manager in `/usr/local/sbin`, and a `sshd_config` with its `Include` (HOST).
- **End to end** (SERVE's sandbox file, at Gate A): apply a serving declaration, `register` a
  login from an htbs request, `tw-connect` as that login through real sudo, check the answer
  by the table of HTBS's §7, the modes of the places, an unchanged `i`, a new root giving
  `i + 1`, and that a USRX reads neither `/data/<TWX>` nor `/var/.cgs` and cannot write
  `/home/<TWX>`; that a DEVX clones and pushes `~/htbs-<TS>/<TW>`, still after `i + 1`, with the
  history kept. `git` there is real; `pixi` and `cgitsync` are stand-ins.
- **Merge order:** REG, then HOST **and WAY together** (HOST's `GateRole` calls WAY's new
  `TwConnectRole`), then SERVE, then CLI, each after the orchestrator passes it.
- **Guards** unchanged: no identifier or string with `ukey` or `token`, no "private key" text,
  no OS tool name in `src/`.
- **Lint.** `common/check-syntax.sh` reaches `share/tw` and `share/host` (added at Gate A).

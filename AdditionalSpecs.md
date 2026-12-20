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
`HostInventory`.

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
  `SafetyRefusal`).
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
    # ORX.resources(host.os) then TwinHostRole(gate.twins, gate.persons, gate.orx).resources(host),
    # so that roles = ["base", "ssh-harden", "gate"] of the GATE file also makes the TWIN places
class TwinHostRole(Role): def __init__(self, twins: Sequence[Twin], persons: Sequence[Person] = (),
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
Owner answers of 2026-12-14 (D1 to D6) are settled in §8.13.7.*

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

| Level | Held by | Unix group | Holds |
|---|---|---|---|
| **ORX** | the logins of `[host] orx`, for the whole host | `as-orx`, and the server's administrative group (`wheel` or `sudo`) | runs the host; the twin's pipeline runs as the ORX account |
| **DEVX** | a login, **for one twin** | `devx-<account>` | develops that twin: reads and writes `/data/twin/<account>` |
| **USRX** | a login, **for one twin** | `usrx-<account>` | uses that twin: receives its answer in `/home/<login>/twin/<account>`; **never reads `/data`** |

DEVX or USRX on one twin gives nothing on another. A group name is at most 32 characters,
so an account is at most **27** (32 minus the 5 of `devx-`).

#### 8.13.2 The data places, and the rule a twin's `.cgs` follows

| Path | Owner:group, mode | Holds | Who |
|---|---|---|---|
| `/var`, `/home` | `root:root`, `0755` | level directories, made by ORX | everyone |
| `/var/twin/<account>` (`Twin.area` when declared) | `<account>:<account>`, `0750` | the twin's **sensitive** data | the account; never DEVX or USRX |
| `/data`, `/data/twin` | `root:root`, `0755`, made with the first twin | parents only | traverse only |
| `/data/twin/<account>` | `<account>:devx-<account>`, `2770` | **development** data, and the outputs the pipeline publishes (`.bin`) | the account and the twin's DEVX group; **no USRX access**: no mode or ACL names `usrx-<account>` |
| `/home/<login>`, `/home/<login>/twin` | `<login>:<login>`, `0710`, with ACL `u:<account>:--x` for each twin the person holds | traverse path only, so the account can reach its leaf | the person; each account may traverse |
| `/home/<login>/twin/<account>` | `<login>:<account>`, `2770` | the twin's **answer** to that person (the HTAS API answer) | the person (owner); the account writes (group) |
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

**What runs as whom.** The pipeline runs as the twin's account, called by the ORX account. It
reads `/var/twin/<account>` and `/data/twin/<account>`, writes its outputs to
`/data/twin/<account>`, and writes the answer of a request into `/home/<login>/twin/<account>`
of the person who asked. Calling the pipeline as the account (`sudo -iu`) and keys per level
belong to the plan `GateLevels`, not to adminSys's step 1. adminSys runs as root and makes only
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
orx = ["alice"]                      # logins; optional, default []

[[twin]]
cgs     = "github:org/Twin:twin.cgs"
account = "htas"                     # 1 to 27 characters
# area  = "/var/twin/htas"           # optional private area

[[person]]                           # one line per (login, twin)
login = "bob"
twin  = "htas"                       # the account of a declared [[twin]]
level = "DEVX"                       # DEVX or USRX
```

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
planned, and the mode is not checked (owner and group still are). The role uses it for
`/home/<a>/.cgs` only (Molo1Takeover D7(b)); every other directory keeps its mode.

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
| D1 | How persons are declared | `[[person]]` `login`, `twin`, `level` (DEVX or USRX), one line per `(login, twin)`; ORX in `[host] orx = [logins]` |
| D2 | Names of the per-twin groups | `devx-<account>` and `usrx-<account>`, no `as-` prefix; the account is at most 27 characters; `as-orx` stays |
| D3 | `[gate] level` | removed; the declaration always makes the ORX structure and each twin's groups; a file that still has `level` is refused, with the reason |
| D4 | `/home/<login>/twin` | `asys` makes `/home/<login>/twin/<account>`, `<login>:<account>`, `2770`, for each person holding DEVX or USRX on that twin; nothing else in their home beyond the traverse-only path of §8.13.2 |
| D5 | The accounts of persons | `asys` makes the account of a listed person if missing: locked (no password is ever set, no key), with its home and its group memberships, in `sudo` or `wheel` only if listed in `orx`. The public key is put by hand later. adminSys never makes or stores a password, a key or a secret |
| D6 | Revocation | a person removed from the declaration is removed from the twin's groups by a `~` change (`GroupMembers`); the account is kept. A login removed from `orx` stays in `as-orx` and the administrative group until it is removed by hand: the plan only adds there |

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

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
`AsPackage` (layout, command line, classes, fakes, the files each lane owns).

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
and `twin-host`; tested on fakes only, parity with `bin/sys base` not proven; continued by
`AsPackageFinal`). The package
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
  UniversalKey or a token.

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
    GATE --> LV["levels.Level<br/>ORX · DEV · USR"]
```

### 8.1 Package layout

```text
pyproject.toml                      distribution "adminsys", console script asys, src layout
pixi.toml                           feature "py", environment "py", tasks asys / test / lint-py
src/adminsys/__init__.py            __version__ (read from importlib.metadata)
src/adminsys/__main__.py            python -m adminsys  ->  cli.main
src/adminsys/cli.py                 main, cmd_detect, cmd_plan, cmd_apply
src/adminsys/host.py                Host, detect_host, render_detect
src/adminsys/levels.py              Level, LevelDir, ORX, DEV, USR, get_level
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
    label: str                    # "package fail2ban", "directory /dat", "sshd PasswordAuthentication no"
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
(`chmod 2770 /dat ; chgrp as-orx /dat`) is one `~` change whose command joins its parts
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

# roles/gate.py, twin_host.py   (wave B, lane J2; each exposes ROLE)
class GateRole(Role):     def __init__(self, gate: Gate) -> None: ...        # name "gate"; resources =
    # gate.level.resources(host.os) then TwinHostRole(gate.twins).resources(host), so that
    # roles = ["base", "ssh-harden", "gate"] of the GATE file also makes the TWIN places
class TwinHostRole(Role): def __init__(self, twins: Sequence[Twin]) -> None: ... # name "twin-host"

# levels.py   (lane L6)
@dataclass(frozen=True)
class LevelDir:  path: str; owner: str; group: str; mode: str; acl: tuple[AclEntry, ...] = ()
@dataclass(frozen=True)
class Level:
    name: Literal["ORX", "DEV", "USR"]
    groups: tuple[str, ...]       # Unix groups; first is the level group (as-orx, as-dev, as-usr)
    directories: tuple[LevelDir, ...]
    def resources(self, os: OsFamily) -> list[Resource]: ...  # Group + Directory resources;
        # ORX adds os.sudo_group() to its groups
ORX: Level; DEV: Level; USR: Level
def get_level(name: str) -> Level: ...                    # "ORX" | "DEV" | "USR"; ValueError otherwise

# gate/schema.py   (lane L5)
@dataclass(frozen=True)
class Twin:  cgs: str; account: str; area: str     # area = the PRIVATE area: the TOML value, or
                                                    # PRIVATE_ROOT/<account> when the key is absent
PRIVATE_ROOT = "/var/twin"      # private data of a TWIN, held by ORX
PUBLIC_ROOT = "/data/twin"      # public data (input, output): derived by the roles, never in the TOML
@dataclass(frozen=True)
class Gate:
    name: str
    level: Level                  # read from the TOML, never from the atCGS register (D3)
    roles: tuple[str, ...] = ()
    twins: tuple[Twin, ...] = ()
def validate(data: Mapping[str, Any]) -> Gate: ...        # raises GateError, message names the key
# gate/load.py
def load_gate(path: Path) -> Gate: ...                    # tomllib, then validate
```

- The TOML is that of the ticket's §3.5 (`[gate] name level roles`, `[[twin]] cgs account
  area`, `area` optional); `level` is spelled `ORX`/`DEV`/`USR` (D3), unknown keys are an error. `Gate`
  holds a `Level` object, so `levels.py` is imported by `gate/schema.py` (stub allowed
  until merge).
- **Name resolution.** The ticket calls both the parsed declaration and the J2 role
  `Gate`. Frozen: `gate.schema.Gate` is the declaration; J2's role class is `GateRole`,
  its role name `"gate"`. `TwinHostRole` is the role named `"twin-host"`.
- **TWIN places** (owner decision of wave B, as J2 built them). `<account>` is the TWIN's
  name. Per TWIN, `TwinHostRole` makes: `User(account, shell="/bin/bash")` (its private
  group comes from `useradd`; there is no per-account `Group` resource); the **private
  area** `Twin.area` (default `/var/twin/<account>`), `account:account`, `0750`, held by
  ORX; the **public area** `/data/twin/<account>`, derived and never declared,
  `account:as-dev`, `2770`; `/home/<account>/.ukey`, an **empty** directory, `account:account`,
  `0700`, the only UniversalKey place. Parents, made once and only when there is a TWIN:
  `Group("as-dev")` (made even when the level is not DEV), `/data/twin` (`root:as-dev`,
  `2775`), and the one-level parent of each private area (`root:root`, `0755`, left out
  when a level owns it). **Nothing is created in `/run`**: the shared agent-socket directory
  of the first freeze is dropped. adminSys creates nothing in a user's home (levels are read,
  never decided); users send requests to a TWIN and receive answers in their own space,
  delivery is atCGS's job. No key is created, read or written (D6: `asys apply` makes
  accounts and areas, never calls `cgitsync bootstrap`).
- **Private-area validation** (`gate/schema.py`): a private area may not equal the public
  area of any TWIN (`/data/twin/<account>`), nor be `/data/twin` or below it. The message
  names the TWIN whose account derives the public path. `roles/twin_host.py` takes
  `PUBLIC_ROOT` from `gate/schema.py`.
- `Level` directories (§3.3) are frozen as paths; the modes and ACLs are L6's data, with
  `/dat` and `/data` at `2770` and group the level group (§3.1), tested by L6.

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

| 18 | Guards: the OS-name guard ignores the module path `adminsys.resources.service` (and `resources.service`) and still flags a unit such as `sshd.service`; the secret guard allows the one string `.ukey` in `roles/twin_host.py` only (an empty directory name, never a file read), and still flags any other `.ukey` string anywhere | L8 |
| 19 | `roles/base.py` imports `Service` normally (`from adminsys.resources.service import Service`); the `vars()` workaround goes once the guard of 18 is merged | J1 |
| 20 | `GateRole` includes the TWIN places (`TwinHostRole(gate.twins)`); `twin-host` stays usable alone, duplicates are planned once | J2 |
| 21 | The roles are delivered without the system upgrade, the package index refresh, the extra repositories, a file resource (intrusion-guard jail, tmpfiles) and the skip-a-missing-package behaviour of `sys base`: parity with `bin/sys base` is not claimed; follow-up ticket (the `OsFamily` commands exist, resources must wrap them) | none, new ticket |
| 22 | `tests/parity/` cannot pass on a fresh container until the harness installs the package inside it (`run_asys`); it is a skeleton until then | follow-up ticket |

| 23 | Owner: the agent-socket directory `/run/adminsys/agent/<account>` is dropped (nothing in `/run`); `.ukey` is the only UniversalKey place (§8.6) | J2 (done), J3 (done) |
| 24 | Owner: `Twin.area` is optional and means the private area, default `/var/twin/<account>`; the public area `/data/twin/<account>` is derived by the role, `account:as-dev` `2770`, parent `/data/twin` `root:as-dev` `2775` (§8.6) | L5, J2 (done) |
| 25 | `roles/twin_host.py` imports `PUBLIC_ROOT` from `gate/schema.py` (one source), its description holds no phrase the secret guard reads as a key, and the schema refuses a private area at or below `/data/twin` | J2, L5 |

**Owner answers (wave A).** `Directory.quota` stays a group quota. The `.omniscience`
layout of `read_public_keys` stays the lane's layout, an assumption to verify against the
real ledger before J2 relies on it. `PixiInstall` never upgrades.

**Owner answers (wave B).** Area mode `0750` `account:account` and no `Group` resource for
the account are kept. The agent-socket directory is dropped, so reboot persistence is moot.
The TWIN layout is the one of §8.6: private data in `/var/twin/<account>`, public data in
`/data/twin/<account>`. The quota, the `.omniscience` layout and `PixiInstall` answers are
unchanged.

# Audit — findings and open risks in adminSys's spec tree

*Created: 2026-12-01*

## Abstract — read this first

**What this document is.** Findings that are not rules: places where the scripts, the
public docs and these specs disagree, and open risks, each with where it is tracked.

**Why it exists.** A finding noticed in passing and left in a report is lost. Here it
waits for a ticket or a fix.

**What you will find.** One table of open findings, then the findings closed, with the
change that closed them.

**Who it is for.** The orchestrator, when it ranks tickets or quotes a change.

**What you need to do with it.** Add a row when you find a disagreement you do not fix in
the same change; move it to *Closed* in the change that fixes it.

```mermaid
graph LR
    F["finding<br/>noticed in a change"] --> A["audit.md<br/>YOU ARE HERE"]
    A -->|"needs a plan"| T["DevTickets/openTickets/"]
    A -->|"fixed"| C["Closed"]

    classDef here fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class A here;
```

---

## Open findings (2026-12-01, seeding of the HT-BETA spec tree)

| # | Finding | Where | Tracked by |
|---|---|---|---|
| 1 | `pixi run lint` reports shellcheck findings that predate the Operating Space (SC2034 `ADMINSYS_VERSION` unused, SC2016, SC2020, …) | `lib/common.sh`, `common/*.sh` | none yet |
| 2 | `os/debian` ran once on a real machine (Debian 13, two applies, 0.6.3, Molo1Takeover); `os/rhel` has not, and the refusal of a group-writable `/opt/adminSys` is not shown on a host | `os/debian/` | `Molo1Takeover` (done for Debian); `Htb1Takeover` for AlmaLinux |
| 3 | No test suite: the gate is syntax, shellcheck and `sys detect`; nothing checks that a command reaches the state it claims | the repository | `AsPackage` delivered tests on fakes; `Molo1Takeover` (archived) ran them on a real Debian host; no container run |
| 4 | No `check-spectree` task: the agreement of `AgenticManifest.md` with `.config/as-dev-beta.cgs`, and of `digest.md` with its sources, is kept by hand | the Pixi tasks | none yet |
| 5 | The commit history carries several identities of the owner (`pm.me`, `minesparis`, `users.noreply`); `flipoyo@pm.me` is verified on no GitHub account, so those commits show unlinked | git history | sshKeyGen `GitIdentities` |
| 6 | The server install (`as.cgs`) clones adminSys through a git `insteadOf` rule to reach the deploy-key alias; nothing checks it is set before `bootstrap` | `TUTOS/Config-server-Infra-DigitalTwin.md` step 5 | sshKeyGen `GitIdentities` (aliases per account) |

## Closed

| # | Finding | Closed by |
|---|---|---|

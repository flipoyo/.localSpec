# Audit — atCGS's findings and open risks

*Created: 2026-12-01*

## Abstract — read this first

**What this document is.** What is known to be wrong, unproven or undecided in atCGS today.
Not rules: those are [AdditionalSpecs.md](AdditionalSpecs.md).

**Why it exists.** A risk written only in a ticket disappears when the ticket is archived.

**What you will find.** One table of findings, each with its state and where it is handled.

**Who it is for.** The orchestrator, when ranking tickets; the owner.

**What you need to do with it.** Close a row in the change that fixes it; add one when a
change finds a risk it does not fix.

```mermaid
graph LR
    F["finding"] -->|"planned"| T["DevTickets/openTickets"]
    F -->|"fixed"| X["row removed,<br/>same change"]
```

---

| # | Finding | Since | State | Handled by |
|---|---|---|---|---|
| A1 | Work up to 1.13.2-alpha was done by one agent with no orchestrator; its tickets are kept in `DevTickets/archive/.beforeHT-BETA/`, outside the commit gate | 1.0.0-alpha | accepted | owner, 2026-12-01 |
| A2 | Those tickets could be quoted after the fact (as sshKeyGen did for KeyGenPackage) and moved into `archive/` with their records | 1.14.0 | open | owner's call |
| A3 | The omniscience record the owner described on 2026-10-31 (sha256 of Python objects, `install.cgs` hashed, timestamps included) differs from ComplexGitSync's record hash (tagged canonical hashing, no who/when fields); which one atCGS follows is undecided | 2026-10-31 | open | closed short ticket `20261201_opx-agentic-mounts.md` (its first half, the agentic mount, is done) |
| A4 | The 1.14.0 move from `CGS-ALPHA` to `HT-BETA` needs `HT-BETA` pushed on `flipoyo/atCGS` before any `.atcgs` gate (`examples/molo_*.cgs`) or `OPX init` can use it | 1.14.0 | open | owner, at push |
| A5 | genkey's fixture is level 0 only; a cross-test at a higher level, and genkey reading atCGS 1.14.0's files, are not checked here | 1.14.0 | open | sshKeyGen's fixture tests |
| A6 | The tests rely on POSIX (ssh-agent, sshd, `pass_fds`); win-64 and osx-arm64 are declared platforms of the environment but untested | 1.8.0-alpha | accepted | not planned |

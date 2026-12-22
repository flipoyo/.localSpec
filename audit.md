# Audit — sshKeyGen's findings and open risks

*Created: 2026-12-01*

## Abstract — read this first

**What this document is.** What is known to be wrong, unproven or undecided in sshKeyGen
today. Not rules: those are [AdditionalSpecs.md](AdditionalSpecs.md).

**Why it exists.** A risk written only in a ticket disappears when the ticket is archived.

**What you will find.** One table of findings, each with its state and where it is
handled.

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
| A1 | Windows is untested: POSIX modes (S5) and `pass_fds` | 0.2.0 | open | not planned |
| A3 | S3's common-password list is a short built-in list, not 10 000 entries; length is the real defence | 0.2.0 | accepted | KeyGenPackage, deviation |
| A5 | The owner's workstation has two `Host github.com` blocks, a dead `IdentityFile`, and five commit e-mails across projects | 2026-12-01 | open | not part of sshKeyGen (owner, 2026-12-22: sshKeyGen is agnostic of git identities) |
| A6 | atCGS still holds its own copy of the derivation; C6's vectors and the atCGS files in `tests/fixtures/` keep the two equal | 0.2.0 | open | `DevTickets/Dependency/atCGS/rename-uKey.md` |
| A8 | atCGS still reads and writes `~/.cgs/.glyph/<uid>.glyph` and `ATCGS_GLYPHS`; genkey 1.0.0 uses `~/.cgs/.ukey/<uid>.ukey` and `ATCGS_UKEYS`, so the two do not find each other's file until atCGS is renamed | 1.0.0 | open | `DevTickets/Dependency/atCGS/rename-uKey.md` |
| A7 | Work up to 0.4.3 was done by one agent with no orchestrator; KeyGenPackage was quoted after the fact on 2026-12-01 (74/100), and the defects that quote found were fixed the same day, except what history cannot change (no orchestrator then, old commit messages) and A1, A3 | 0.2.0 | accepted | owner, 2026-12-01 |

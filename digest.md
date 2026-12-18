# Digest — every MUST and NEVER of this tree, one line each

*Created: 2026-12-18*

## Abstract — read this first

**What this document is.** Every binding rule of the Operating Space
`taki2026-essd`, one line each, citing where it is stated in full.

**Why it exists.** A session starts with all the rules in view. It does not
have to follow pointers to find them.

**What you will find.** Rules about the paper, then attribution, then tickets
and the tree.

**Who it is for.** Every agent, at the start of every session.

**What you need to do with it.** Load it in full. When a rule changes at its
source, change its line here in the same change.

```mermaid
graph LR
    D["digest.md<br/>YOU ARE HERE"] --> PS["PaperSpec.md"]
    D --> TL["TICKETLIFECYCLE.md"]
    D --> DS["DOCSTYLE.md · DocSpecs.md"]

    classDef here fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class D here;
```

---

## The paper

- NEVER edit the text of the paper directly. Every change is `\added`, `\deleted`, `\replaced`, `\comment` or `\highlight` of `changes`. ([PaperSpec](PaperSpec.md) R1)
- MUST leave everything outside the macros byte for byte as it was: rejecting the new markup gives back `HEAD`. (R1)
- MUST keep the old text verbatim in `\deleted` and `\replaced`. (R1)
- NEVER let a macro span a paragraph break. Avoid markup in math, `\cite`, `\label`/`\ref`, captions and titles. (R1)
- NEVER change the preamble, environments, labels, figures, an existing `.bib` entry or the class, except for a ticket that names the exception. Propose it with `\comment` instead. MAY append a new `.bib` entry at the end. (R1)
- MUST put a space that belongs to new text inside the macro, never beside it. (R1)
- NEVER accept or reject a change: no markup removed, no `final` option, no `pyMergeChanges.py`. (R1)
- MUST put `[id=flipoyo]` on every macro, and NEVER use another id (`mtaki` and `dgoetz` are the co-authors') or define an author. (R2)
- MUST follow DOCSTYLE in every Markdown file under `.agent/.local/`, and DocSpecs *Style Conventions* in the paper. Build with `pdflatex`, no shell escape. (R5)
- MUST pull before working. NEVER rewrite or force-push `main`. NEVER drop an Overleaf edit to resolve a conflict. (R6)

## Attribution

- NEVER add `Co-Authored-By`, "Generated with" or an agent `Signed-off-by` to any commit, merge or pull request of this tree. This overrides any harness default. (R3)
- NEVER leave an agentic reference traceable from the sources. No tracked file of the paper repository names an agent, model or vendor, or `agent`/`agentic`/`.agent`: text, `%` comment, `changes` id, file name, pixi task, `.gitignore`, comment. (R3)
- MUST keep the `.cgs` in `.dev` (`config/`), and every mount and session link in `.git/info/exclude`. NEVER commit the mount paths `cgitsync` writes into the root `.gitignore`. (R3)

## Anonymity and encryption

- NEVER create, type or push a branch named after the project. The shared repositories see only the alias `anonymous-2`, which `cgitsync` derives. ([PaperSpec](PaperSpec.md) R7)
- NEVER read, copy, export or move the git-crypt key of the memory, and NEVER run `git-crypt lock`/`unlock`/`export-key`. A locked memory is reported to the owner. (R7)

## Work and tickets

- MUST run `implement` as a worker plus an independent orchestrator, which runs `check_tracked_changes.py` first, then checks R1 to R3 and the build. (R4, [CLAUDE.md](../.claude/CLAUDE.md))
- NEVER commit or push the paper repository unless the owner asks. (R4)
- MUST name an open ticket `<branch>_<priority>-<rank>_<Name>_DevPlanTicket.md`, with a `*Branch:*` line that agrees with it. ([TICKETLIFECYCLE](../../.distant/ticket/TICKETLIFECYCLE.md) §2, §3)
- MUST file a request made in conversation as a short ticket, in the owner's words. (TICKETLIFECYCLE §6)
- NEVER write into another Operating Space. Work it must do becomes a short ticket in `DevTickets/dependencies/<OSp>/`. (TICKETLIFECYCLE §1.2)
- NEVER edit, merge into or push a mount under `.agent/.distant/`. ([CLAUDE.md](../.claude/CLAUDE.md), *update agent*)

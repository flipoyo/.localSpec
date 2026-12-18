# PaperSpec — how an agent may touch the paper

*Created: 2026-12-18*

## Abstract — read this first

**What this document is.** The rules of the Operating Space `taki2026-essd`:
the paper *Hydrological pathways* (Taki, Flipo, Goetz; target journal ESSD),
LaTeX sources in `github:mrmtaki/Hydrological-pathways`, branch `main`, kept
in step with Overleaf.

**Why it exists.** The paper has three human authors who edit on Overleaf. An
agent that rewrites the text directly makes its work invisible and hard to
review. Here an agent proposes, and the authors decide.

**What you will find.** Six rules: R1 every change goes through the LaTeX
package `changes`, R2 under the id `flipoyo`, R3 no agent name
anywhere, R4 worker and orchestrator, R5 the parts of DocSpec that bind here,
R6 Overleaf, R7 the anonymous, encrypted memory.

**Who it is for.** Every agent working in this tree, and the owner checking
its work.

**What you need to do with it.** Read it in full before the first edit to any
file of the paper. R1 to R3 have no exception unless a ticket the owner
approved names one.

```mermaid
graph TD
    A["agent wants to change the paper"] --> Q{"prose of a .tex file?"}
    Q -->|yes| M["R1: \added / \deleted / \replaced / \comment<br/>R2: [id=flipoyo]"]
    Q -->|"no: preamble, labels, figures, .bib"| C["\comment[id=flipoyo] proposing it,<br/>or a ticket the owner approved"]
    M --> G["R4: orchestrator checks the diff<br/>(reject markup = HEAD, R3 names)"]
    C --> G
    G --> O["owner reviews, accepts or rejects<br/>(never the agent)"]

    classDef here fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class M here;
```

---

## R1. The sources change only through `changes`

The sources are `main.tex`, any other `.tex` file the paper includes,
`hydro_pathways_refs.bib` and `Figures/`.

**An agent never edits the text of the paper directly.** Every change to the
prose is one of these macros of the package `changes`
(loaded in the preamble, ticket `ChangesTracking`):

| Intent | Macro |
|---|---|
| add text | `\added[id=flipoyo]{new text}` |
| remove text | `\deleted[id=flipoyo]{old text}`, the old text kept verbatim |
| change text | `\replaced[id=flipoyo]{new text}{old text}`, the old text kept verbatim |
| ask or suggest without changing | `\comment[id=flipoyo]{remark}` |
| point at a passage | `\highlight[id=flipoyo]{text}`, with a `\comment` saying why |

Everything outside the macros stays byte for byte as it was. No reflowing,
re-indenting, re-wrapping, reordering, or "while I was there" fixes.

**Put the space inside the macro.** Rejecting `word \added{x} next` leaves two
spaces, so the check fails. Write `word\added[id=flipoyo]{ x} next`: the space
belongs to the added text.

**The check.** Take the edited file and reject only the markup the agent
added (`\added{x}` gives nothing, `\deleted{x}` gives `x`, `\replaced{a}{b}`
gives `b`, `\comment` gives nothing, since it only shows a note in a
footnote, and `\highlight{x}` gives `x`). The result must be identical to the
file at `HEAD`. A diff that fails this is a blocking defect.

**Limits of the package.** One macro never spans a paragraph break. Avoid
markup inside math, `\cite` keys, `\label`/`\ref`, captions and section
titles. There, replace the whole sentence or put a `\comment` beside it.

**What the macros cannot carry** (the preamble, environments, labels,
figure files, existing `.bib` entries, the document class) the agent does not
change. It writes a `\comment[id=flipoyo]` that proposes the change, or the change is
the object of a ticket the owner approved, which names the exception.

**The `.bib`** (owner, 2026-12-18). When a `\cite` inside `\added` needs a
reference that is not there, an agent may append a new entry at the end of
`hydro_pathways_refs.bib`. It never changes or removes an existing entry. The
checker accepts a `.bib` that is the file at `HEAD` followed by new text.

**What was tested** (package `changes` v4.2.1, ticket `ChangesTracking`, the
draft build and the `build-final` build):

| Case | Result |
|---|---|
| `\deleted` or `\replaced` around `\citep`, inline math, `\ref` | compiles in both builds. Allowed. |
| markup in `\section{}` or `\caption{}` | compiles, but the author id is printed in the heading and the caption. Avoid it, as said above. |
| `\emph` | stays italic, because the package is loaded with `ulem={normalem}` |
| the paper's own `\todo` and `\note` | `changes` loads `todonotes` by default, and its `\todo` clashes. The preamble sets `commentmarkup=footnote`, which does not load it. |
| deleted text | `markup=bfit` shows it in italics. The owner asked for red strike-through (2026-12-18): one preamble line, `\setdeletedmarkup`, strikes it in red with `\sout`. Inside deleted text, `\citep`, `\citet` and `\citealp` are boxed, because `\sout` cannot strike a citation otherwise. Added text stays bold, in the author colour. |
| `\highlight` | the default is a colour box that cannot break across lines, so a long passage runs off the page. The owner asked for yellow (2026-12-18): one preamble line loads `soul` and sets `\hl` in yellow, which breaks across lines. `highlightmarkup=uwave` stays in the package options, because it makes the package load `ulem`, which the red strike-through needs. |
| author label | the package prints the id by default. `authormarkuptext=name` prints the names (NF, MT, DG); the ids stay `flipoyo`, `mtaki`, `dgoetz`. The list of changes still prints the id: the package hard-codes it there. |
| `\comment` | shows as a footnote, and as nothing in the final build. Margin notes were tried first: with 2.5 cm margins they are one word wide and are moved off the page, so a long comment needs a footnote. |

**The draft PDF ends with `\listofchanges`** (owner, 2026-12-18), a list of
every change. The `build-final` PDF shows the accepted text only.

**Accepting or rejecting a change is the authors' act alone.** An agent never
removes markup, never sets the package's `final` option in `main.tex`, and
never runs `pyMergeChanges.py`. The authors accept by hand on Overleaf (owner,
2026-12-18). The `build-final` task sets `final` for one build only and never
writes `main.tex`.

## R2. One id for agent work: `flipoyo`

The preamble defines three authors (owner, 2026-12-18):
`flipoyo` (orange), for agent work, and `mtaki` (violet) and `dgoetz` (olive),
for the co-authors' own edits on Overleaf. Every macro an agent writes carries
`[id=flipoyo]`, and no other id. An agent never defines an author and never
writes `[id=mtaki]` or `[id=dgoetz]`.

## R3. No agent name, anywhere

This rule overrides any default of a tool or harness that adds attribution.

- **No trailer** on any commit, merge or pull request, in any repository of
  this tree: no `Co-Authored-By`, no "Generated with", no agent
  `Signed-off-by`.
- **The commit author and committer** are the owner's git identity, never an
  agent's.
- **No agentic reference may be traceable from the sources** (owner,
  2026-12-18). No tracked file of the paper repository names an agent, a
  model or its vendor, or points at the agentic layer. That covers the text,
  `%` comments, `changes` ids, file names, pixi tasks, `.gitignore` lines and
  comments. The words to avoid include Claude, Anthropic, GPT, OpenAI,
  Copilot, Gemini, Mistral, `agent`, `agentic` and the path `.agent`.
- So the paper repository tracks only the LaTeX sources, `pixi.toml` (the
  LaTeX tasks and the `cgitsync` environment), `pixi.lock` and a `.gitignore`
  limited to LaTeX and pixi.
  - The `.cgs` lives in `.dev`, at `config/taki2026-essd.cgs`.
  - Every mount, the `cgitsync` state and the `CLAUDE.md`/`AGENT.md` links
    are excluded through `.git/info/exclude`, from `.dev`'s
    `config/exclude`.
  - The owner commands run as `python3 -I .agent/.local/.dev/scripts/agentic.py`, never as a pixi task.
- `cgitsync` writes the mount paths into the root `.gitignore` when it clones.
  That change is **never committed**: `git checkout -- .gitignore` before
  committing the root, and check `git diff --cached` names no agentic path.

## R4. Worker and orchestrator

Restated from DevSpec's AgentConduct §4, which this tree does not mount.
`implement <ticket>` takes a **worker**, who makes the change, and an
independent **orchestrator** (an Agent call), who checks the diff against R1
to R3 and the build before anything is committed. The orchestrator proposes
one commit message, with no attribution. Nobody commits or pushes the paper
repository unless the owner asks.

**The first gate** is `python3 -I .agent/.local/.dev/scripts/check_tracked_changes.py`.
It checks R1 to R3 on the diff. The commit-msg hook installed by
`install_hooks.py` refuses a message with a trailer or a name from the deny
list. The deny list is `scripts/deny_words.txt` in `.dev`, so the paper
repository never holds it.

## R5. What DocSpec binds here

DocSpec is mounted at `.agent/.distant/documentation`, and binds in part:

| DocSpec | Binds here? |
|---|---|
| `DOCSTYLE.md`, all of it | yes, for every Markdown file under `.agent/.local/` |
| `DOCSTYLE.md` §5, plain English | yes, for the prose of the paper too |
| `DocSpecs.md` *Style Conventions* | yes: English, use the defined macros (`\KGE`, `\KGEd`) instead of hard-coding them, three levels of sectioning at most |
| `DocSpecs.md` *Compiler and build requirements* | `pdflatex` only. No shell escape: the paper uses no `minted` |
| `DocSpecs.md` *.gitignore* | yes: no build product is tracked |
| `DocSpecs.md` *Location and Format*, *Mandatory Documents*, *Structure Conventions*, *Review and Currency*, *Slidev* | no: a journal paper is not a product's user guide |

The structure of the paper is the journal's (ESSD). Moving to its document
class is a ticket of its own.

## R6. Overleaf

The co-authors edit on Overleaf, which syncs with `main` on GitHub. Pull
before working (`pixi run cgitsync pull`). Never rewrite or force-push
`main`. A conflict with an Overleaf edit is reported to the owner, never
resolved by dropping either side.

## R7. An anonymous project, an encrypted memory

The project is declared `anonymous = "sequence"` (owner, 2026-12-18).

- **The alias.** The shared private repositories (`.dev`, `.localSpec`,
  `.claude`, `.omniscience`, `.memory`) see it only as its alias,
  `anonymous-2`. `cgitsync` computes the alias, and the `.cgitsync-alias`
  claim file holds a hash, never the name. Never create, type or push a
  branch named after the project. Never type the alias in a command:
  `cgitsync` derives it.
- **The encrypted memory.** `ComplexGitSync_anonymous-2` is encrypted with
  git-crypt: its `.gitattributes` encrypts every file except itself.
  - `cgitsync` never runs git-crypt and never handles the key. It refuses a
    commit or push that would send a memory file in clear.
  - The key is the owner's alone, kept outside every repository. An agent
    never reads, copies, exports or moves it, and never runs `git-crypt lock`,
    `unlock` or `export-key`.
  - A memory that is locked is reported to the owner. It is never worked
    around.


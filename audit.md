# Audit — MetaDevSpace's findings, gaps and open risks

*Created: 2026-05-14*

## Abstract — read this first

**What this is.** What is known to be missing, weak or deliberately different in MetaDevSpace
(repository protoTw), so that no agent mistakes a gap for a rule or a rule for a gap. It states no
rule: the rules are in `MetaDevSpace.md`, `MetaDevSpace-dev.md` and `CLAUDE.md`. This file was seeded
from ComplexGitSync (2026-12-18), and its ComplexGitSync findings stay on that project's own
planning branch.

**Who it is for.** The orchestrator quoting a change, and the owner choosing what to fix next.

```mermaid
graph LR
    G["Gaps<br/>no suite, no spec-tree check"] --> T["a ticket, when the owner says"]
    D["Deliberate departures<br/>lanes, messages per OSp"] --> K["kept, with their reason"]
    R["Open risks<br/>shared HT-BETA, git add -A"] --> W["watched at each change"]

    classDef here fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class G here;
```

---

## Gaps (2026-12-18)

- **No test suite for MetaDevSpace's scripts.** `xos.py`, `agentic.py` and `bump_version.py` are
  checked by their compile and dry runs only (`MetaDevSpace-dev.md`, step 1). `xos transfer` was
  tried once on a scratch clone of `.dev`. A suite in `.dev/tests/`, with a root pixi task, would
  close it.
- **No spec-tree or ticket check of its own.** The `check-spectree` and `check-tickets` tasks exist
  only in the member ComplexGitSync, and its `scripts/spec_tree.py` checks that member, not this
  tree. Here, only the owner commands are checked, by `pixi run agentic --check`. Digest citations,
  manifest rows and ticket names are checked by hand. The archived-ticket gate holds through
  `cgitsync commit --private`.
- **A member's commit message is checked by nobody.** `cgitsync commit` checks MetaDevSpace's
  messages, but `xos members commit` passes any message to git.
- **`xos members commit` stages with `git add -A`.** It has no integrity guard of its own:
  `tree_integrity.py --repo <member>` must run before it (`MetaDevSpace-dev.md`, step 8).
- **`dependencies/HTAS` has no target.** `scripts/xos.toml` maps no folder `HTAS` until the owner
  says which OSp it is (plan Molo1FirstDemo, lane LM).

## Facts an agent trips on

- A member's root `CLAUDE.md` and `AGENT.md` are links into its own `.agent/.local/.claude`, which is
  not cloned in protoTw: they dangle. Read them with `pixi run xos open <OSp> --repo .claude`.
- A member's `bump-version` task runs a script of its own `.dev`, which is not mounted here. It cannot
  run from protoTw, and by rule it does not (`MetaDevSpace.md` §5).
- `cgitsync status` warns at every run that the project is `MetaDevSpace` but its root repository is
  `protoTw`. That is intended: the project's name gives the branches and tags (`Versioning.md` §5).
- cawaqsviz and ht-synthcase-1 have no `HT-BETA`. They sit on their own line, are never written, and
  their tickets are hosted in `.dev`'s `DevTickets/hosted/`.
- `xos transfer` reads the ticket from `origin/<sending branch>`, so a dependency ticket must be
  pushed before it can be transferred.

## Deliberate departures from the shared patterns

- **Lanes without isolation** (owner, 2026-12-18). This departs from AgentConduct §4.3. The Agent
  tool's worktree copies only the light root, never a member. Lanes therefore work in the main tree,
  on disjoint files. The risk: a worker sees another lane's half-done edit in a file it reads but
  does not own. The orchestrator quotes each lane on its own files only.
- **One commit message per Operating Space touched** (2026-12-18). This departs from AgentConduct §1
  step 4, as `merge request` §3 step 4 already does: a member's history carries its own project's
  name and version, never `MetaDevSpace-`.
- **A member's version is owed, not bumped** (owner, 2026-12-18; `MetaDevSpace.md` §5). The
  orchestrator names the level, and the member's own OSp makes the bump, the CHANGELOG entry and the
  tag.

## Open risks

- **One `HT-BETA`, several writers.** The same branch of each member is checked out in its own OSp,
  by DEV1 and here. `xos members pull --rebase` absorbs what DEV1 pushed meanwhile, and
  `members push` refuses a member origin is ahead of, so a divergence never blocks or forces a push.
  A real conflict (the same lines changed on both sides) still stops that member and is settled by
  hand. A commit left unpushed for long makes that more likely.
- **Reach.** An agent in protoTw can see every OSp's planning. Only the orders of `CLAUDE.md` and
  the orchestrator's check (`MetaDevSpace.md` §2) keep a write from landing where no owner command
  named it.

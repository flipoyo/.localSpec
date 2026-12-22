# MetaDevSpace — what protoTw is, and how inter-Operating-Space tasks flow through it

*Created: 2026-12-18*

*Fills in: ../../.distant/dev-sync/AgentConduct.md §4.4; ../../.distant/ticket/TICKETLIFECYCLE.md §1.2, §9.1*

## Abstract — read this first

**The one-line version.** protoTw is the project **MetaDevSpace**, on `HT-BETA`: one tree that holds
every Operating Space (OSp) of the HT-BETA line, each **member** repository on its own `HT-BETA`.
Inter-OSp work goes through it: the owner command **`merge request`** transfers a dependency ticket
to the receiving OSp and writes its plan there, following the roadmap it belongs to; the work is then
done in the members, on `HT-BETA`. No branch is changed, nothing is merged.

**Why it exists.** A dependency ticket waits in its sender's `dependencies/` until the owner says
`transfer ticket`, then waits again in the receiver's `shortTickets/` until someone says
`write DevPlanTicket` there, in a session opened in that other OSp. On 2026-12-18, 14 of them waited
across adminSys, sshKeyGen, ComplexGitSync and cawaqs. MetaDevSpace does both steps from one session,
because it sees every OSp's planning and every member.

**What does not change.** Each OSp keeps its own tickets, roadmaps, rules and releases. TowardsHTBS
stays in adminSys. DEV1 keeps working on `HT-BETA` as before. AgentConduct §4.4's reasons still hold:
consent (§4), a record (§3), one decision at a time (§5).

**Who it is for.** Every agent launched in protoTw, and the owner who says `merge request`.

```mermaid
graph LR
    S["sender OSp<br/>DevTickets/dependencies/TO/x.md"] -->|"1 · transfer ticket<br/>pixi run xos transfer"| R["receiver OSp<br/>DevTickets/shortTickets/x.md"]
    S -->|"closed"| C["sender<br/>archive/.closedUserTicket/"]
    R -->|"2 · write DevPlanTicket<br/>following roadmap GOAL"| P["receiver<br/>openTickets/HT-BETA_p-r_ROLE_Name"]
    G["roadmap GOAL<br/>in its own OSp"] -.->|"read; its row updated<br/>by the owner as ORX"| P
    P -->|"3 · implement, later:<br/>pixi run xos members commit"| M["member repo<br/>on HT-BETA"]

    classDef here fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class R,P here;
```

---

## 1. What MetaDevSpace is

1. **A light root** (`github:flipoyo/protoTw`, on `HT-BETA`): its `.cgs`, pixi files, `.gitignore`,
   `README.md`; no product. The project is named `MetaDevSpace`, so its own branches are
   `MetaDevSpace_HT-BETA` (`.dev`, `.localSpec`, `.claude`, `.omniscience`) and
   `ComplexGitSync_MetaDevSpace_HT-BETA` (the memory): they meet no other project's. A project named
   `HT-BETA` was refused: its memory would have been `ComplexGitSync_HT-BETA`, ComplexGitSync's own.
2. **Members**: product repositories of other OSps, each mounted `private` with
   `default_branch = "HT-BETA"`, so each sits on **its own `HT-BETA`**. cgitsync gives another
   project's repository a branch of its own only when it may write it (`MetaDevSpace_HT-BETA`), which
   the owner refused; so for cgitsync a member is read-only: `status`, `fetch`, `pull` reach it,
   `commit` and `push` never do. Members are written with git, by `pixi run xos members`, which
   refuses any member not on `HT-BETA` and never switches a branch. A member with no `HT-BETA` yet
   (cawaqsviz) sits on its own line and is not written at all. ht-synthcase-1 has been on its own
   `HT-BETA` since 2026-12-22 (owner), a member like the others; its tickets stay hosted.
3. **Every OSp's planning, reachable**: MetaDevSpace's own is mounted; every other OSp's is the branch
   `<project>_HT-BETA` of the same repositories, opened as a git worktree under `.xos/` by
   `pixi run xos open <OSp>` (no mount changes branch).

| Member | Its OSp's planning branch | Line owner | Standing agreement for `merge request` step 2 |
|---|---|---|---|
| adminSys, sshKeyGen, atCGS (project `cgs`), ComplexGitSync | `adminSys_HT-BETA`, `sshKeyGen_HT-BETA`, `cgs_HT-BETA`, `ComplexGitSync_HT-BETA` | the owner | yes (the owner) |
| HydrologicalTwinAlphaSeries, HydrologicalTwinBetaSeries | `HydrologicalTwinAlphaSeries_HT-BETA`, `HydrologicalTwinBetaSeries_HT-BETA` | DEV1 | **asked of DEV1** |
| ht-synthcase-1 (on its own `HT-BETA` since 2026-12-22; no planning branch yet) | none: **hosted** in MetaDevSpace's `.dev`, `DevTickets/hosted/ht-synthcase-1/` | DEV1 | **yes (DEV1, 2026-12-18)** |
| cawaqsviz (no `HT-BETA` yet, never written) | none: **hosted** in MetaDevSpace's `.dev`, `DevTickets/hosted/cawaqsviz/` | DEV1 | **asked of DEV1** |
| cawaqs (`gitlab:cawaqs/cawaqs`, mounted 2026-12-20 on its own `HT-BETA`) | `cawaqs_HT-BETA` | the owner | yes (the owner) |

The receiving OSp of a `dependencies/<folder>` is read from `scripts/xos.toml`, never guessed from the
folder's name (AgentConduct §4.4 step 2): atCGS's project is `cgs`; a folder `HTAS` is
HydrologicalTwinAlphaSeries (owner, 2026-12-18).

## 2. Inside: what an agent may write

AgentConduct §4.4 reads, in protoTw: **an agent writes inside the MetaDevSpace it was launched in**,
which includes:
- every member on its `HT-BETA`, its changes committed and pushed by `pixi run xos members commit -m
  "..." [member ...]` and `pixi run xos members push`, on the owner's word; never a branch switch,
  never a merge;
- MetaDevSpace's own planning and memory, with cgitsync (`commit --private`, `push --private`);
- every OSp's planning branch, through an `.xos/` worktree, for what the owner command
  `merge request` (§3) or an owner's word names, and nothing else.

The orchestrator's check becomes: **a diff outside MetaDevSpace's mounts and `.xos/` worktrees, a
member on any branch but `HT-BETA`, or another OSp's planning that no owner command named, is a
blocking defect.**

The same `HT-BETA` is checked out in each member's own OSp and by DEV1. A member is written in this
order: `pixi run xos members pull` before writing; `members commit`; `members pull --rebase`, which
replays the commits not yet pushed on top of what DEV1 pushed meanwhile; then `members push`, soon
after. The push stays direct: no merge, no pull request (owner, 2026-12-18). `members push` refuses a
member origin is ahead of. `pull --rebase` moves only commits never pushed. On a conflict it aborts
and leaves the member as it was, and the owner settles it by hand: xos never resolves a conflict.

## 2.1 Committing from the tree

*Frozen 2026-12-20 for the plan `HT-BETA_1-1_XosCommit` (owner decisions D1 to D4). `xos.py`, its tests
and the docs follow this section; where they differ, this section wins.*

`pixi run xos commit <OSp> -m MSG [--push] [--dry-run]` commits everything one Operating Space holds in
the tree, with one message, and refuses before writing when a check fails. One space per call: an
agent repeats the call once per space it touched (AgentConduct §4.4 step 8 is unchanged). `--push` is
the owner's word: an agent never passes it.

### 2.1.1 What `<OSp>` means

Each repository comes from `xos.toml` and `.config/protoTw.cgs`, never from a folder name.

| `<OSp>` | Repositories committed | Branch expected | How |
|---|---|---|---|
| `MetaDevSpace` (also `protoTw`) | the root, `.agent/.local/{.dev,.localSpec,.claude}`, `.omniscience` | `cgitsync`'s own: `xos` makes no branch check here | `cgitsync commit -m MSG --all`: its pair gate, message policy and branch check still apply |
| a `[spaces]` key that is also a member (`adminSys`, `sshKeyGen`, `atCGS`, `ComplexGitSync`, `cawaqs`, `HydrologicalTwinAlphaSeries`, `HydrologicalTwinBetaSeries`); an alias such as `HTAS` resolves to its canonical key | the member, and each dirty `.xos/<repo>/<OSp>/` worktree of that space | `HT-BETA` for the member, `<project>_HT-BETA` for a worktree | `git add -A`, then `git commit -m MSG` |
| a `[spaces]` key with no member (none today; `cawaqs` was one until 2026-12-20) | none | none | refused (D2): it must first be mounted as a member |
| a `[hosted]` member (`cawaqsviz`, `ht-synthcase-1`) | none | none | refused: its tickets are MetaDevSpace's `.dev`; use `MetaDevSpace`. cawaqsviz is never written; ht-synthcase-1, on `HT-BETA` since 2026-12-22, is reached by `xos members pull` and `push`, and committed in it by its line owner |
| anything else | none | none | refused as unknown |

### 2.1.2 The checks, in order

All checks run for every repository before any commit. The first failing check stops the command: no
repository is written, even one that passed. A clean repository is not checked beyond 1 and 2.

1. **Space.** `<OSp>` is known and committable (the table above). For `MetaDevSpace`, no member is dirty:
   `cgitsync commit --all` would sweep a dirty member into this message, which is that member's own
   commit. The refusal is `refused: <member>: space: dirty, and cgitsync commit --all would sweep it into
   this message: run xos commit <member> first`, and it is checked first.
2. **Branch.** Each repository is on its expected branch.
3. **No operation in progress.** No rebase and no merge is under way in any of them.
4. **Message.** It holds no `'`, `"`, backtick or `$`; has at most three lines; and starts with
   `<project>-<version> ` (a single space after the version), where `<project>` is the `[spaces]`
   project name (`cgs` for atCGS, `MetaDevSpace` for MetaDevSpace) and `<version>` is the version of
   the member's `pixi.toml` (`[workspace]`, else `[project]`), or of the root `pixi.toml` for
   MetaDevSpace. A member with no readable version is refused.
5. **Tree integrity.** `tree_integrity.py --repo <repository>` exits 0 in each dirty repository about
   to be committed.

A usage error (no `-m`, no `<OSp>`, an unknown flag) is exit 2, before any check.

### 2.1.3 Exit codes

| Code | Meaning |
|---|---|
| 0 | every repository was committed or skipped clean (and pushed, with `--push`); with `--dry-run`, every check passed |
| 1 | a check refused, a push or rebase stopped on a repository, or (for `xos status`) something is not committed and pushed |
| 2 | usage error (argparse) |

### 2.1.4 Output, which a test may match

Every line is printed to stdout, except the refusal lines, which go to stderr. `<label>` is the
repository's path relative to the root, `.` for the root itself, for example `.`, `adminSys`,
`.agent/.local/.dev`, `.xos/.dev/adminSys` (a worktree is `.xos/<repo>/<OSp>`, `<repo>` being `.dev`, `.localSpec` or `.claude`). `<hash>` is the short hash. `<n>` is a decimal.

| Event | Exact line |
|---|---|
| a repository committed | `<label>: committed <hash> on <branch>` |
| a clean repository | `<label>: clean, skipped` |
| a refusal, one line per cause, and nothing else is written | `refused: <label>: <reason>` for a repository, or `refused: <reason>` for the space or the message |
| `--dry-run`, a repository that would be committed | `would commit <label> on <branch>: <n> changed file(s)` |
| `--dry-run`, last line | `dry run: nothing written` |
| nothing to commit in the space | `nothing to commit in <OSp>` (exit 0) |
| `--push`, a repository pushed | `<label>: pushed <n> commit(s) to <branch>` |
| `--push`, nothing to push | `<label>: nothing to push` |
| `--push`, a rebase conflict | `<label>: conflict with origin. Rebase aborted, <label> is as it was: settle it by hand`, then a line indented by two spaces: `in conflict: <files>` (or git's last error line when no file is named) |

The `<reason>` of a refusal starts with its check's key, so a test matches the key and not the prose:
`space:`, `branch:`, `in progress:`, `message:`, `integrity:`.

**`--push`.** After every repository is committed.
- Members and worktrees: `pull --rebase` (the rule of §2: only commits never pushed move), then push
  to the same branch. On a conflict, that repository is left as it was, named by the last line of the
  table, and the others still go; the exit code is 1.
- MetaDevSpace: `cgitsync push --all`; its own output follows and the exit code is its own.
- `--push` with `--dry-run` pushes nothing.

**`--dry-run`.** Runs checks 1 to 5, prints one `would commit` or `clean, skipped` line per
repository and `dry run: nothing written`, and writes nothing, not even a fetch.

### 2.1.5 `xos status`, extended (D1)

`xos status` keeps its worktree lines and then prints one block per Operating Space, MetaDevSpace
first, then the `[spaces]` keys in `xos.toml` order, each canonical key once. A space with no
repository in the tree is not printed. A block is:

```
<OSp>
  <label>  <branch>  <n> changed file(s), <n> to push, <n> to pull
```

with one indented line per repository (two spaces, then the label padded to 40 columns, the branch
padded to 40, then the counts, with the words exactly as shown). `to push` and `to pull` come after
a `git fetch` of each repository's own branch against `origin`; a repository with no upstream counts
0 and 0. Its last line is exactly one of:

```
everything committed and pushed: yes
everything committed and pushed: no (<OSp>, <OSp>)
```

The parentheses name every space with a changed file, a commit to push or a commit to pull, in the
order of the blocks. The memory (`.cgitsync/.memory`) is not in a block: it stays `cgitsync`'s own. Exit 0 on `yes`, exit 1 on `no`. `xos members status` is unchanged.

### 2.1.6 `xos transfer --apply --commit` (D3)

- Without `--commit`, `--apply` stages as today and prints complete commands: the version is filled
  in, and no `<x.y.z>` placeholder remains.
- With `--commit`, the message is `--message MSG` (checked as 2.1.2 check 4, its `<project>` being the
  receiver's), and it commits only the transfer's own paths, `git commit -m MSG -- <paths>`, in both
  worktrees, whatever else is staged there. When the receiver has no member to read a version from
  (a space with no member), the printed commands (without `--commit`) carry `<message>` and a note says to write the
  one message by hand: no version is invented. Each commit prints `<label>: committed <hash> on <branch>`.
  The same one message is used on both sides (AgentConduct §4.4 step 5).
- With `--commit --push`, each worktree is then pulled with `--rebase` and pushed as in 2.1.4.
- A failed check writes nothing, as above. Without `--apply`, `--commit` is a usage error (exit 2).

### 2.1.7 `xos members commit` (D4)

It stays for one minor version, unchanged, and prints first on stderr: `xos members commit is
replaced by xos commit <OSp>; it will be removed in the next minor version`. It is then removed.

## 3. The owner command `merge request`

```
merge request <FROM> <TO> <NAME> following roadmap <GOAL>
```

`<FROM>` the sending OSp, `<TO>` the folder under its `DevTickets/dependencies/`, `<NAME>` the ticket's
file there (e.g. `adminSys cawaqsviz 0-2_cawaqsviz-to-htbs following roadmap TowardsHTBS`). The request
is the permission, as for `transfer ticket` and `write DevPlanTicket` (TICKETLIFECYCLE §9). In order:

1. **Transfer** (AgentConduct §4.4 `transfer ticket`, for this one ticket):
   `pixi run xos transfer <FROM> <TO> <NAME>` (dry run), then `--apply`. It copies the ticket unchanged
   into `<TO>`'s `shortTickets/` (or its hosted place), closes the original in `<FROM>`'s
   `archive/.closedUserTicket/`, and stops on a name already taken or a target it does not know.
2. **Plan** (TICKETLIFECYCLE §9.1 `write DevPlanTicket`, in `<TO>`'s planning worktree), **only if
   `<TO>`'s line owner has a standing agreement** (§1's table) or gave it for this ticket; otherwise
   stop after step 1 and say who must say `write DevPlanTicket` there:
   - read `<TO>`'s own rules first: its `CLAUDE.md` and `.localSpec` from `pixi run xos open <TO> --repo
     .claude` and `--repo .localSpec`; where they and this file disagree, `<TO>`'s rules win for
     `<TO>`'s tickets;
   - find the roadmap: `pixi run xos roadmap <GOAL>`; read it whole, and `<TO>`'s whole pile;
   - write the plan as §9.1 says, its branch `HT-BETA` (the members' line), its role the one the
     roadmap gives the ticket's row, its lanes in the member's files; close the short ticket in the
     same change.
3. **The roadmap's row** (TICKETLIFECYCLE §8; TowardsHTBS §6 *A transferred dependency ticket*): in the
   roadmap's own OSp worktree, the row cites the plan's new name and status. The owner saying
   `merge request` acts as ORX for that one update, as `plan` does (§9.2 step 1).
4. **Report**: the files written in each worktree, the questions asked and their answers, and the
   commit messages: one for the transfer, used unchanged on both sides (AgentConduct §4.4 step 5), one
   for the plan in `<TO>`, one for the roadmap. **No commit and no push unless the owner asks**; then
   `git -C <worktree> commit` and `push origin <branch>`, as `xos` prints them.

Implementing the plan is a later, separate `implement` in protoTw, in the members, committed by
`pixi run xos members commit` (§2).

## 4. Consent

- A line owner's consent to work in their OSp is the **standing agreement** of §1's table, written
  once, or given ticket by ticket. Without it, `merge request` stops after the transfer, which is
  exactly what `transfer ticket` did.
- Nothing is pushed to a member, or to an OSp's planning branch, without the owner's word.
- A member's `HT-BETA` is written only by an `implement` run of a plan in that member's OSp.

## 5. One decision at a time

- A member's version bump, CHANGELOG release entry and release tag are made in its own OSp, never from
  protoTw.
- A plan written by `merge request` lives in its OSp, not in protoTw: MetaDevSpace's own `.dev` holds
  only hosted members' tickets and its own.
- `pixi run xos status` lists every worktree and what it holds uncommitted; `pixi run xos close <OSp>`
  removes a clean one. A session ends with no uncommitted worktree it did not report.

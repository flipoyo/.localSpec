# .localSpec — MetaDevSpace's own specs

*Created: 2026-08-31*

## Abstract — read this first

**What this is.** MetaDevSpace's `.localSpec`, on `MetaDevSpace_HT-BETA`. It holds what MetaDevSpace
is and who writes where, the agent roster, the audit findings, the digest and the manifest. How the
work gets done (the checklist, versioning, tickets) is in `.dev`. What an agent is handed at session
start is in `.claude`.

**Who it is for.** Any agent in protoTw; the owner.

```mermaid
graph LR
    L[".localSpec<br/>YOU ARE HERE"] --> M["MetaDevSpace.md<br/>what it is, who writes where,<br/>merge request"]
    L --> D["digest.md<br/>every MUST/NEVER"]
    L --> A["AgenticManifest.md<br/>mounts · specs · owner commands"]
    L --> R["AGENT.md · audit.md"]

    classDef here fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class L here;
```

---

- `MetaDevSpace.md`: the tree, the members, what an agent may write, the owner command `merge
  request`, consent, and one decision at a time. It fills in AgentConduct §4.4 and TICKETLIFECYCLE
  §1.2 and §9.1.
- `AGENT.md`: MetaDevSpace's instance of `DevSpec`'s generic `AGENT.md` template.
- `audit.md`: findings, gaps and open risks.
- `digest.md`: every MUST/NEVER of the spec tree, one line each, loaded every session.
- `AgenticManifest.md`: the mounts, their spec files with each file's level, and the owner commands.

This branch was seeded from ComplexGitSync's `ComplexGitSync_HT-BETA` (2026-12-18). Its product specs,
`AdditionalSpecs.md` and `MerkleCore.md`, were removed here: they bind ComplexGitSync's code. They
stay on ComplexGitSync's own planning branch, read with `pixi run xos open ComplexGitSync --repo
.localSpec`. Every other OSp's specs are reached the same way. The `main` branch of this repository
carries nothing project-specific.

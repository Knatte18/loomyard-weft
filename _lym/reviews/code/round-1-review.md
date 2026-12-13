---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/configcli/hubwide.go:83
    summary: "When sandboxWrite fails on a creel write, the refusal's way forward still offers resolving the cause and re-running, which can never let a creel write of a slug-named session through"
    fix: "In hubWriteRefusal's `err != nil` branch (internal/configcli/hubwide.go:82-84), when module == creelconfig.Module return the same prime-worktree-only refusal the new !permitted creel branch returns (hubwide.go:87) instead of the message offering 'resolve the cause above and re-run'. Keep the sandboxWrite call ahead of it, so the permitted-creel message at hubwide.go:92-94, which TestDispatchLayers asserts names creel.trusted_hubs, is unchanged. Extend the doc-comment line at hubwide.go:72 so it says a creel refusal names only the prime-worktree write. Add no new test row unless TestDispatchLayers' taskSessionGuard gains an erroring variant; unverified that an existing row reaches the error branch."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: internal/configcli/hubwide.go#hubWriteRefusal
    summary: The answer key asks to fix a bug, a refusal naming a way forward that cannot work, and no commit of the range carries a Root-Cause trailer
    fix: "The fixer's commit that settles F1 (or a commit of its own if F1 needs none) carries a trailer `Root-Cause: hubWriteRefusal's !permitted branch offered listing the hub in creel.sandbox_hubs for every module, though the creel module stays refused to a sandbox-permitted session` on a new commit; never amend bb28e692."
---

The diff makes the change the amended board entry asks for.
`hubWriteRefusal` leaves the sandbox suggestion out of a not-permitted `creel` refusal, and the overview's `internal/sandboxhub/` row names the exception.
The new `TestDispatchLayers` row reaches the new branch: before the change, the general refusal rendered `creel.sandbox_hubs`, so its negative check would have failed.
The other descriptions of the permit (`internal/configcli/doc.go:40-41`, `docs/overview.md:1163-1165`, `plugins/ly/skills/board/SKILL.md:152-154`, the `sandboxhub` package doc and the loom and burler stencils) already state the `creel` exception.
The change description's `two-way` door holds: the diff changes refusal text only, with no record format, config meaning or outward push.

### [LOW] Creel refusal on a sandbox-lookup failure still offers a futile re-run

**Location:** `internal/configcli/hubwide.go:83`
**Issue:** When `sandboxWrite` returns an error, the refusal tells the session to resolve the cause and re-run.
For a `creel` write a re-run is refused whatever `sandboxWrite` answers, at line 87 or line 93,
so this branch names a way forward that cannot let the write through, the flaw the task removes from the not-permitted branch.
The doc-comment line added at line 72 holds for this branch only literally.
The branch predates the diff, so this is LOW.

### [LOW] No Root-Cause trailer on the bug fix

**Location:** `internal/configcli/hubwide.go#hubWriteRefusal`
**Issue:** The answer key is a decision record alone, and its Seen section describes a defect: a refusal suggesting a step that would not permit the write.
The rubric asks such a fix to carry a `Root-Cause:` trailer naming the defect, and bb28e692 carries none.

## Rejected

- code-affected-set's view that no `Root-Cause:` trailer is needed: a refusal naming a way forward that does not work is a defect the Seen section names, so F2 is kept.
- Test row's `wantErr: "from the prime worktree"` being a weak substring: the negative `creel.sandbox_hubs` check pins the behaviour the row's name claims, and `wantErr` guarantees a non-empty refusal, so the row is no weaker than its name.

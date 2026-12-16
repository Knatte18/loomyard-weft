---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/beamcli/orchview.go#beamOrchDown
    summary: A re-run of beam create while the run's Worktree-Create is still making the pair names `lym beam start <slug>` for a pair not yet marked as a beam
    fix: "In beamOrchDown, read the origin record before resolving the worktree: call fabricengine.ReadOriginFor(prime, slug), which treats an absent weft worktree or record as found=false, and return (false, nil) when !found || !origin.Beam; only then call lymcwd.ResolveWorktree(fabricengine.WorktreePath(prime, slug)) and orchcli.OrchLive on the result. PairPresent (pairWorktreePresent, internal/beamcli/deps.go:624) only stats the directory, so today a half-made pair whose anchor is not yet written fails ResolveWorktree and reaches orchNextStep's read-error line naming `lym beam start`. Unverified: that ReadOriginFor's lymcwd.NamedWorktree call succeeds on a pair whose .lym-anchor is not yet written; if it fails there, treat that error as not marked instead. Add no test row unless the fixer finds the fake can build this state without a new seam."
  - id: F2
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/beamcli/deps.go:97
    summary: An unrequested edit dropped the space after the symbol name, so the doc comment opens with `resolveBeamAccountresolves` instead of `resolveBeamAccount`
    fix: "Restore the line at internal/beamcli/deps.go:97 to `// resolveBeamAccount resolves afresh the Claude account the orch of the beam slug runs under.`"
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:34
    summary: The Merge danger blast radius names `adopt`, but the diff also changes the `lym beam create` envelope's way_forward
    fix: "In the `## Merge danger` section of _lym/landing/summary.md, change the `**Blast radius:**` line's value from `adopt` to `cli`, one word covering both changed verbs' envelopes."
---

### [LOW] Beam create names `beam start` for a pair still being made

**Location:** `internal/beamcli/orchview.go#beamOrchDown`

**Issue:** `orchNextStep` (`internal/beamcli/create.go`) calls `OrchDown` once the run is live and `PairPresent` is true.
`PairPresent` only stats the pair's directory, and `beamOrchDown` resolves the worktree before it reads the origin record.
On a pair whose Worktree-Create has made the directory but not its anchor, the resolve fails and the envelope reads "whether its orch is live could not be read …: run `lym beam start <slug>`".
The summary and the beamcli doc say a pair not yet marked as a beam gets no such line, since the run's Beam-Up still starts its orch.

### [LOW] Broken doc comment on `resolveBeamAccount`

**Location:** `internal/beamcli/deps.go:97`

**Issue:** The diff's `deps.go` hunk adds the `OrchDown` seam and also deletes a space in the untouched function's doc comment.
The comment no longer opens with the symbol's name, which the Go comment convention requires, and no goal point asks for the edit.

### [LOW] Blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md:34`

**Issue:** The `**Blast radius:**` line names `adopt` alone.
The diff also changes the way_forward of `lym beam create` (`orchNextStep`, `beamOrchDown`), so a wrong change breaks that verb's envelope too.
The `two-way` door holds: the diff adds an envelope key and wording, and changes no record or board format another binary reads, no config meaning, deletes nothing and pushes nothing outward.

## Rejected

- The help-text sentences both `cli.go` files drop are not unrequested scope: `cmd/lym/clitree_test.go:280` caps each `Long`, and the added sentences needed the room.
- Naming `lym adopt <slug>` and then `lym beam start <slug>` for a root-driven beam is no defect when the adopt starts the orch itself: the beam steps' start over a live orch leaves it running, and an adopt from an orch session needs the start.
- The adopt hint over an own-landing hold is correct: `beamUp` refuses only a hold that is not the beam's own landing, and it skips the dobby but still starts the orch for that one (`internal/orchcli/start.go:549-577`).

Focus coverage: every path where adopt leaves an orch down names `lym beam start <subject>` (the no-orch bring-up of the prime and of each beam, a failed bring-up, an unread landing hold and a held beam), and the hint is absent after a bring-up that started the orch and over a live orch.
`lym beam create` names the adopt and then the start for a root-driven beam, and the start alone for a self-driven beam whose run is live and whose orch is down.
The diff adds no one-step self-driven choice.
The tests assert the hint text and its absence; the one changed existing assertion, the in-flight create row, went from a substring to exact equality.
The commit carries no trailers, and no PATTERN change is declared.

---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/lymcwd/lymcwd.go:236
    summary: On a hub whose prime anchors at a subdirectory, every resolver now refuses the hub's _bolt checkout, which has no records sibling and never will, so the bar's tenting switch and the farm field's gate host vanish and the Bolt refusal of resolveWarpLocation is replaced by advice to write a marker into a nonexistent _bolt-weft.
    fix: "In madeWorktreeAnchorRel (internal/lymcwd/lymcwd.go), return \".\" when name == BoltDirName (the lymcwd constant in internal/lymcwd/anchor.go:22), before the prime check, and say so in its doc comment. Add one check to the subtest \"unrecorded worktree on a subdirectory-anchored hub\" in internal/lymcwd/lymcwd_test.go: run `git init` on filepath.Join(base.HubPath, lymcwd.BoltDirName), commit once there, and require ResolveWorktree on that directory to return AnchorRel \".\" with no error while the prime's marker reads \"backend\". The callers that resolve the checkout are internal/reedcli/barpush.go:79, internal/gatecli/farmthrottle.go:442, and resolveWarpLocation in internal/fabriccli/fabric.go:489."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/fabricengine/codeworktrees.go:32
    summary: A pair whose create was killed after the code checkout and before its records sibling was made now never resolves, and every path that detects or cleans up such a pair resolves it first. CodeWorktrees fails the whole listing, which breaks hub-wide config writes and reconcile walks. PairCompleteAt and battencli's taskWorktreeComplete error where they reported an incomplete pair. Orphan and bench-pair cleanup skip it, and teardown's taskLocation fails.
    fix: "Treat ErrAnchorNotRecorded on a worktree whose records sibling directory (fabricengine.RecordsWorktreePath, or weftname.SiblingPath) does not exist as an incomplete pair, never as a failure, at each site. (1) In CodeWorktrees (internal/fabricengine/codeworktrees.go:32), skip such an entry with a logger.Warn naming it, as it skips a missing directory, and say so in its doc comment. (2) In PairCompleteAt (same file, :60), return (false, \"the pair's other-side worktree is missing\", nil), the reason PairComplete gives at internal/fabricengine/fabric.go:166. (3) In taskWorktreeComplete (internal/battencli/wire.go:301), return present=true, complete=false with its existing incomplete reason. (4) In leftoverPairs (internal/battencli/leftoverpairs.go:58) and the bench-pair loop (internal/pairteardown/leftover.go:113), and in Teardown.taskLocation (internal/pairteardown/teardown.go:857), fall back to lymcwd.NamedWorktree for that case only, so the pair is still listed and removed. Add one row to an existing hubreconcile or fabricengine test that builds a code worktree with no records sibling beside a subdirectory-anchored prime and asserts PairCompleteAt reports it incomplete with no error. Unverified: whether `lym fabric remove <slug>` then completes for such a pair end to end; I did not trace the removal's read phase."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/lymcwd/lymcwd.go:247
    summary: "The ErrAnchorNotRecorded way forward cannot be followed in two cases the branch reaches. When the records sibling directory is absent, it says to write and commit the marker with git -C in that directory, though the pair's creation never finished and needs removal. When the marker file exists but is blank, it calls the marker absent."
    fix: "In madeWorktreeAnchorRel, os.Stat the records sibling directory weftname.SiblingPath(hubPath, name) before building the message. When it is absent, say that the worktree's records sibling is missing, so its creation did not finish, and give `lym fabric remove <name>` as the way forward in place of the marker write. When the marker file exists, say it is empty rather than absent. Keep the current text only for a sibling that exists with no marker file. Unverified: that `lym fabric remove` completes for such a pair (see F2)."
  - id: F4
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/hubgeom/dobbygeom.go:50
    summary: "Defect 2 is only partly fixed, and defect 1 is met by neither of the goal's ways: NamedWorktree still gives \".\" to a worktree that is on disk with no marker on a subdirectory-anchored hub. DobbyGeometry, namedDobbyBeamDir and drivenDescriber use it for worktrees already on disk and place the dobby lock, the beam directory and the describer drafts under that root's .lym."
    fix: "In DobbyGeometry (internal/hubgeom/dobbygeom.go:50), which already stats the worktree's root at :36, take own from lymcwd.ResolveWorktree(root) instead of lymcwd.NamedWorktree. In namedDobbyBeamDir (same file, :151) and drivenDescriber (internal/beamcli/dobbyagents.go:233), take the worktree from lymcwd.ResolveWorktree(fabricengine.WorktreePath(prime, slug)) when that directory exists, and from NamedWorktree otherwise. A worktree in its creation window then refuses these writers too, which meets defect 1's second way: no background process starts against the worktree until its marker is written. Unverified: whether any of these callers runs for a slug whose worktree is on disk but whose records branch is meant to be created later. I read no caller that does."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md:13
    summary: "The change description overclaims. Its line 13 says every lym file a caller would place through the refused location is never written, so the root stays clean, but NamedWorktree's callers still place lym files at the root (F4). Its lines 28-29 name only a short creation window as the new failure, though the _bolt checkout (F1) and a pair whose create was killed (F2) fail for good. Its line 26-27 reason for declining the writers' guard is false for writers fed by NamedWorktree."
    fix: "Once F1, F2 and F4 are fixed, rewrite summary.md lines 13, 19-21 and 26-29 to state what the code then does. Say which resolvers refuse and which callers now resolve on-disk worktrees through them. Say that the Bolt checkout keeps \".\", and that a pair whose create was killed is reported incomplete. Say that defect 1 is met by refusing every location in a worktree until its marker is written, with the creation order unchanged."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/lymcwd/lymcwd.go:236
    summary: "A records sibling whose code worktree is already gone, as between the two worktree removals of internal/fabriccore/removal.go:316 and :325, is now refused with a message naming the nonexistent marker <name>-weft-weft/.lym-anchor, where it resolved to \".\" before."
    fix: "In madeWorktreeAnchorRel, return \".\" when name ends with weftname.Suffix, since ownerOfRecordsSibling hands such a name through unchanged only when no worktree of the trimmed name exists, and such a records sibling has no marker of its own by construction. Say so in the function's doc comment."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/lymcwd/lymcwd.go:16
    summary: "On a hub that still carries the older -HUB suffix, the prime name derived with TrimSuffix(hubSuffix) names no worktree, so the new refusal is silently off. The package doc still says only the display-only RepoName degrades on such a hub."
    fix: "Extend the package doc sentence at internal/lymcwd/lymcwd.go:16 to say that on such a hub the refusal of a worktree with no recorded anchor is off too, since the prime's name is derived from the hub's suffix."
---

Two commits under review (`b94f817e`, `06decc81`).
Against the goal, the change fixes the race the issue describes for every caller that resolves a path: the pusher's `ResolveWorktree` at `internal/loomcli/pusher.go:93` now refuses in the window, and so does `announcedBefore`'s caller chain.
The `Root-Cause:` trailer names the defect the diff removes.
The diff breaks two kinds of worktree that have no marker and never will, and it leaves the `NamedWorktree` writers unguarded.

### [BLOCKING] The hub's Bolt checkout no longer resolves on a subdirectory-anchored hub

**Location:** `internal/lymcwd/lymcwd.go:236`

**Issue:** `_bolt` is a git worktree root directly in the hub (`git -C …/_bolt rev-parse --show-toplevel` answers `_bolt`), and no `_bolt-weft` sibling exists.
`madeWorktreeAnchorRel` finds no marker for `_bolt`, its name is not the prime's, and the prime records a subdirectory anchor, so it returns `ErrAnchorNotRecorded`.
`tentingStateLine` (`internal/reedcli/barpush.go:79`) and `primeGateHost` (`internal/gatecli/farmthrottle.go:442`) resolve the Bolt checkout first and silently lose the tenting switch and the gate host.
`resolveWarpLocation` (`internal/fabriccli/fabric.go:489`) can no longer reach `RequireWarpWorktree`'s Bolt refusal, so a cwd in `_bolt` gets advice to write `_bolt-weft/.lym-anchor`.

### [BLOCKING] A pair whose create was killed now breaks hub-wide walks and its own cleanup

**Location:** `internal/fabricengine/codeworktrees.go:32`

**Issue:** Creation checks out the code worktree before the records worktree (`internal/fabriccore/add.go:351-394`), so a create killed between them leaves a code worktree with no records sibling, permanently.
`CodeWorktrees` returns an error for the whole listing, so `hubreconcile`'s walks (`internal/hubreconcile/walk.go:136,175,211`) and hub-wide config writes (`internal/configcli/hubwide.go:303`) fail across the hub.
`PairCompleteAt` errors before `PairComplete` can report the missing sibling, and `passOverOrFail` (`walk.go:646-652`) turns that into a `WorktreeError`, against the walk's own doc at `walk.go:412`.
`taskWorktreeComplete` (`internal/battencli/wire.go:301`) errors instead of giving its incomplete-pair refusal, against its doc at `wire.go:288`.
Orphan listing (`internal/battencli/leftoverpairs.go:58`) and bench-pair cleanup (`internal/pairteardown/leftover.go:113`) skip the pair, and `Teardown.taskLocation` (`internal/pairteardown/teardown.go:857`) fails every probe built on it.

### [MEDIUM] The refusal's way forward is wrong when the records sibling is absent or the marker is blank

**Location:** `internal/lymcwd/lymcwd.go:247`

**Issue:** `readRecordedAnchor` returns not-found for an absent sibling directory and for a blank file (`internal/lymcwd/anchor.go:178-198`).
The message always says the marker "is absent" and tells the reader to write it and commit with `git -C <sibling>`.
That command cannot run when the sibling directory does not exist, and a half-made pair needs removal, not a marker.

### [MEDIUM] NamedWorktree still places dobby files at the root of an unmarked worktree on disk

**Location:** `internal/hubgeom/dobbygeom.go:50`

**Issue:** The goal's second defect asks that a missing record be an error, not the root, on a subdirectory-anchored hub.
Its first defect asks that the record be written before the worktree is usable, or that background processes not start until it is.
`NamedWorktree` keeps `anchorRelOrRoot`'s `"."`.
The summary grounds that only in worktrees not yet made, but `DobbyGeometry` (`dobbygeom.go:36,50`), `namedDobbyBeamDir` (`dobbygeom.go:151`) and `drivenDescriber` (`internal/beamcli/dobbyagents.go:233`) call it for worktrees already on disk.
They build the dobby lock, the beam directory and the describe drafts under that location's `.lym`.

### [MEDIUM] The change description claims more than the diff does

**Location:** `_lym/landing/summary.md:13`

**Issue:** Line 13 says the root stays clean for every caller, which F4's writers disprove.
Lines 28-29 name only a short creation window as the new failure, leaving out the Bolt checkout and a pair whose create was killed.
Lines 26-27 decline the guard on the writers under `.lym/` on a ground that does not hold for writers fed by `NamedWorktree`.

### [LOW] An orphaned records sibling is refused with a message about a nonexistent marker

**Location:** `internal/lymcwd/lymcwd.go:236`

**Issue:** Removal removes the code worktree (`internal/fabriccore/removal.go:316`) before the records sibling (`:325`).
In between, `ownerOfRecordsSibling` hands `<name>-weft` through unchanged, and the refusal names `<name>-weft-weft/.lym-anchor`, where the resolve gave `"."` before.

### [LOW] The package doc understates what an old-suffix hub loses

**Location:** `internal/lymcwd/lymcwd.go:16`

**Issue:** The prime name comes from `strings.TrimSuffix(filepath.Base(hubPath), hubSuffix)`, which names no worktree on a `-HUB` hub, so the refusal never fires there.
The package doc says only `RepoName` degrades on such a hub.

## Rejected

- Scope lens finding 2 (defect 1 not built): kept inside F4, whose fix meets the goal's second way for defect 1, so it is not a separate gap.
- Scope lens finding 3 (no guard in `announcedBefore` and the other `.lym/` writers): a suggested check, not a required change. For `announcedBefore` the decline holds, since its location comes from `ResolveWorktree` (`internal/loomcli/pusher.go:93`), and the false reason for the other writers is covered by F4 and F5.
- Affected-set lens finding D: the `NamedWorktree` doc's "hub-wide fallback" wording and the PATTERN `NamedWorktree` bullet are lines the diff leaves untouched and does not make wrong. F4's fix changes the callers, not `NamedWorktree`.

```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's changes to the goal points of the board entry.

**Decisions.** The record is a decision record with no plan. It has no `Added after Discussion` entries and no `## Rulings`.
- G1. On a subdirectory-anchored hub, nothing is ever written to `<worktree root>/.lym`.
- G2. Defect 1: the anchor record is written after the worktree is usable. It should be written before, or background processes such as the pusher should not start until it is.
- G3. Defect 2: a missing anchor record silently falls back to the root. On a hub whose recorded anchors are subdirectories, it should be an error.
- G4. Suggested check: a test that makes a pair on a subdirectory-anchored hub and resolves a location in it before and after the anchor is written. The first resolve fails.
- G5. Suggested check: a guard in `announcedBefore` and the other writers under `.lym/` that refuses a path outside the recorded anchor.

**Changes and what each traces to.**
- C1. `ErrAnchorNotRecorded` and `madeWorktreeAnchorRel`, wired into `resolveCore` and `resolveTolerant` (internal/lymcwd/lymcwd.go:46-49, 134, 177, 222-252). Traces to G3, and through it to G1. It covers only the four path resolvers.
- C2. The doc comments of `Resolve`, `ResolveWithin`, `ResolveInside` and `readRecordedAnchor` (lymcwd.go:85, 90, 151, 162; anchor.go:178-180). Forced by C1.
- C3. The `pattern/PATTERN-cwd-resolution.md` bullet on the unrecorded anchor (lines 18-21). Forced by C1.
- C4. The subtest "unrecorded worktree on a subdirectory-anchored hub" and the test file header (lymcwd_test.go:1-6, 300-327). Traces to G4. It uses a `git worktree add` fixture instead of a real pair creation, which still meets the check's point: refuse before the marker exists, resolve after it does.
- Commit `06decc81` only rewraps the comment in C4, so it adds no scope.

**Decisions and the changes that build them.**
- G1 is partly built, by C1.
- G2 is built by none. The summary states the creation order is unchanged.
- G3 is partly built, by C1. `NamedWorktree` keeps the root fallback.
- G4 is built by C4.
- G5 is built by none. The summary declines it.

No change lacks a decision, so there is no unrequested scope.

**Findings**

1. MEDIUM, scope. internal/lymcwd/lymcwd.go:104-119 (`NamedWorktree`, `anchorRelOrRoot` at 207-220).
   Defect 2 is only partly fixed: `NamedWorktree` still falls back to "." without a word for a worktree that exists on disk with no marker, on a subdirectory-anchored hub.
   Evidence: `hubgeom.DobbyGeometry` (internal/hubgeom/dobbygeom.go:50, 57) builds `LockPath` and the beam directory under `own.AnchorPath()`. `namedDobbyBeamDir` (dobbygeom.go:151) and `drivenDescriber` (internal/beamcli/dobbyagents.go:233-247, `DraftDir`) do the same. All three reach `NamedWorktree` for worktrees already on disk, so their lym files can still land at the worktree root, which G1 forbids.
   The summary (_lym/landing/summary.md:19-21) justifies the fallback only for worktrees that do not exist yet. A worktree directory that exists with no marker is the very case the goal names.

2. MEDIUM, scope. internal/fabriccore/add.go:351-394 (creation order); summary.md:22-25.
   Defect 1 is not fixed. The code worktree is still checked out before the records worktree that carries the marker, and nothing holds background processes back.
   The diff relies on the resolvers refusing during that window instead. That does not cover processes that reach the worktree through `NamedWorktree` (finding 1), so for them the window still misplaces files.
   The goal lists this as its own defect and offers two ways to fix it. The diff takes neither, and no ruling or added entry drops it.

3. LOW, scope. internal/loomcli/prepush.go:439-456 (`announcedBefore`); summary.md:26-27.
   The suggested guard, refusing writes outside the recorded anchor in `announcedBefore` and the other writers under `.lym/`, is not added.
   For `announcedBefore` the decline holds: its location comes from `lymcwd.ResolveWorktree` in internal/loomcli/pusher.go:93. The goal also names "other writers under `.lym/`", and the summary's reason (the location can no longer point at the root) is false for writers fed by `NamedWorktree` (finding 1).

Tool calls: none. My inherited context held everything the lens needed.

No throwaway repositories were created.

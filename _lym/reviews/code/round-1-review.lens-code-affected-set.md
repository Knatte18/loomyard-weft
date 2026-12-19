```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the code-affected-set lens: everything outside the diff's lines that its changes force.

**Affected set, per change**

1. **The four path resolvers now refuse with `ErrAnchorNotRecorded`** (`madeWorktreeAnchorRel`, `lymcwd.go:228-252`).
   - Bolt-checkout callers: `reedcli/barpush.go:79`, `gatecli/farmthrottle.go:442`, `fabriccli/fabric.go:483-497`. Not covered (finding A).
   - Callers that detect or clean up a pair whose create was killed partway (also called an incomplete pair below):
     - `fabricengine/codeworktrees.go:32,60` → `hubreconcile/walk.go:136,175,211,427`, `configcli/hubwide.go:303`, `reportcli/timing.go:151`
     - `battencli/wire.go:301`
     - `battencli/leftoverpairs.go:58`
     - `pairteardown/leftover.go:113`
     - `pairteardown/teardown.go:857` (`taskLocation`)
     
     Not covered (finding B).
   - Callers that skip with a warning (`hubgeom/spawnorder.go:82`, `beamcli/hubstop.go:193`, `primeofhub.go:26`, `runners.go:687`): covered. The worktree-made seam fires after the records fork, `fabriccore/add.go:416`.
   - The pusher's own resolve (`loomcli/pusher.go:93`) and `fabric.go:546`, which runs after `Add` returns: covered.
   - Tests in other packages: their fixtures use temp-dir hubs whose derived prime name has no records sibling, so the new branch never fires there. They still test what they say. Covered.
2. **The `ErrAnchorNotRecorded` message and its way forward** (`lymcwd.go:247-251`): not covered (finding C).
3. **Doc comments on the resolvers and `readRecordedAnchor`, and the PATTERN background line** (`pattern/PATTERN-cwd-resolution.md:19-21`):
   - Resolver docs: covered.
   - `NamedWorktree`'s doc and the PATTERN `NamedWorktree` bullet: not covered (finding D).
4. **Change description** (`_lym/landing/summary.md`): the no-stray-file claim is not covered (finding E).
5. **Declared PATTERN changes:** the directive declares none, so nothing to check.
6. **Commit messages:** the `Root-Cause:` trailer on `b94f817e` names the fallback the diff removes. Covered.

**Findings**

- **A — BLOCKING, design, `internal/lymcwd/lymcwd.go:236-251`.** On a subdirectory-anchored hub, the `_bolt` checkout now fails to resolve.
  - `_bolt` is a hub child with no `_bolt-weft` sibling (`lymdirs/dirs.go:30`, and the hub listing shows `_bolt` with no `_bolt-weft`). `prime != "_bolt"`, so every resolve of it returns `ErrAnchorNotRecorded`.
  - `reedcli/barpush.go:79-90` then silently drops the tenting switch from the bar.
  - `gatecli/farmthrottle.go:441-452` drops the prime's gate host from the farm field.
  - In `fabriccli/fabric.go:483-497`, the fallback `ResolveWorktree` now fails too. The specific Bolt refusal (`fabricengine/fabric.go:144-146`) is replaced by advice to write and commit a marker in the nonexistent `_bolt-weft`.
- **B — BLOCKING, design, `internal/lymcwd/lymcwd.go:240-251`.** A pair whose create was killed after the code checkout but before the records fork (`fabriccore/add.go:351-394`) now never resolves, and every path that detects or cleans up such a pair resolves it first.
  - `PairCompleteAt` (`codeworktrees.go:60-63`) returns an error instead of "incomplete". `hubreconcile/walk.go:427-431` with `passOverOrFail` (`walk.go:646-652`) turns that into a `WorktreeError`, so the walk fails instead of passing over the pair as its doc states (`walk.go:412`).
  - `CodeWorktrees` (`codeworktrees.go:32-35`) fails the whole listing. That breaks hub-wide config writes (`configcli/hubwide.go:303`) and reconcile walks (`hubreconcile/walk.go:136,175,211`).
  - `battencli/wire.go:301-303` returns the error, not the "not fully created" refusal. That contradicts its doc at `wire.go:288` ("present is false only when the worktree is absent or does not resolve as one, and the create still runs then").
  - Orphan and bench-pair cleanup (`leftoverpairs.go:58-61`, `pairteardown/leftover.go:113-116`) skip the pair.
  - Teardown's `taskLocation` (`teardown.go:857-859`) fails, and the quiet probes and loop-lock steps (`teardown.go:865,921,932,945`) fail with it.
  - The summary names only the "short creation window", at `summary.md:28-29`.
- **C — MEDIUM, design, `internal/lymcwd/lymcwd.go:247-251`.** The way forward cannot be followed in two cases `readRecordedAnchor` covers (`anchor.go:177-178`):
  - It always says to write the marker into `<name>-weft/.lym-anchor` and commit with `git -C <name>-weft`. When the records sibling directory is absent (a killed create, or the Bolt checkout), that directory does not exist. A half-made pair needs removal instead.
  - The message says the marker "is absent" even when the file exists but is blank.
- **D — LOW, consistency, `internal/lymcwd/lymcwd.go:105` and `pattern/PATTERN-cwd-resolution.md:22-23`.** The diff updates the resolver docs and leaves these two wrong:
  - `NamedWorktree`'s doc still claims "the hub-wide fallback and then "."". `anchorRelOrRoot` (`lymcwd.go:211-220`) has no hub-wide fallback.
  - The PATTERN bullet says `NamedWorktree`'s Location "is at that worktree's own anchor". In fact it still returns the root for an existing unmarked worktree on a subdirectory-anchored hub, and neither text says so.
- **E — MEDIUM, consistency, `_lym/landing/summary.md:13`.** The claim "Every lym file a caller would place through the refused location is never written, so the root stays clean" overreaches.
  - `NamedWorktree` callers still place lym files at the root of an existing unmarked worktree: the dobby lock and beam dir at `hubgeom/dobbygeom.go:50,58-66`, and the describer drafts at `beamcli/dobbyagents.go:233-246`.
  - The ground the summary gives for keeping that fallback, at `summary.md:19-21`, is worktrees not yet made, but these callers name worktrees already on disk.

**Tool calls**

1. Grepped docs and `pattern/` for fallback wording, and test files that write anchor markers. The context had no doc or fixture search.
2. Grepped tests of the affected callers and stale doc phrases. The context had not checked whether these callers have tests.
3. Scanned seven fixture files for marker writes beside resolver calls, to check whether other packages' fixtures still test what they say.
4. Read `fabriccli/roleguard_test.go` 430–460 and 520–550, the one fixture with a subdirectory-anchored worktree.

I created no throwaway repositories.

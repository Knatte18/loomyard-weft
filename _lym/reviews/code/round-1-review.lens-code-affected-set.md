```yaml
lens: code-affected-set
outcome: reported
```

Reviewed the code-affected-set lens: what the diff's changes force outside the lines it touches.

**Per change, the affected set found**

- **`dobbyengine.TaskSettingChain` (Anchors/Names → Places), `LookupAccount` and `LookupPlanAhead` signatures**
  - Callers covered: `hubgeom/engineworktree.go`, `hubgeom/beammodes.go:196`, `battencli/dobbyreads.go:741`, `boardcli/accountlisting.go:75`, `hubgeom/autonomy.go:55`.
  - Tests updated: `config_test.go`, `tasksetting_test.go`, `beammodes_integration_test.go`.
  - Covered.
- **`hubgeom.TaskSettingChain` now reads the board on every call**
  - Callers: `beamcli/dobbydeps.go:509,517`, `beamcli/deps.go:418`, `loomcli/landingdeps.go:717`, `reedcli/placewindowchild.go:216`, `hubgeom/autonomy.go:55`, `hubgeom/beammodes.go:123`, `hubgeom/engineworktree.go:49`.
  - The dobby's per-run seams are not covered (finding 2).
  - The comments describing the old worktree-parent chain are not covered (finding 3).
- **`BeamMode.Account` added, and `settings()`/`settingLabels` grown**
  - `readBeamSettings`, the render and `TestBeamModes*` are covered.
  - The unread literal in `readTaskSettings` is not covered (finding 1).
- **`PickWorktreeAccount` → `ResolveWorktreeAccount`, and the adopt seam `PickAccount` → `ResolveAccount`**
  - `wire.go`, `adoptcli/deps.go`, `foreground.go`, `adopt_test.go` and `accountpick_integration_test.go` are covered.
  - No stale reference to the old name is left outside `claudeengine`'s own `keepEntry` parameter name, which this diff did not rename.
- **`shuttleengine.AccountKeeper.HeldAccount` added:** the one implementation, `claudeengine`, is covered.
- **`checkProjectFields` / `checkProjectRunSettings`**
  - `normalizeTask` paths (`replay.go`, `task.go`) are covered.
  - `boardengine/doc.go` and `boardcli/doc.go` are updated.
  - No stencil or spec states the old project refusal (searched `contracts`, `plugins`, `docs`).
- **`RenderCompact` signature:** both callers in `boardcli/cli.go` are updated. Covered.
- **README account line, glossary, `claude-accounts.md`:** covered.
- **Declared PATTERN change `PATTERN-config-layers`**
  - The `PATTERN.md` entry text equals the declared text word for word.
  - The background's per-task section describes the project chain and drops "No board field carries…".
  - The background's own summary line was edited differently from the declared entry text (finding 4).
- **Commit messages:** no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is needed for this lens.

**Findings**

1. **MEDIUM · design** · `internal/hubgeom/beammodes.go:126-127`
   - When the chain does not build, `readTaskSettings` returns `BeamMode{Autonomy: unread, PullRequest: unread, WindowPlacement: unread}` and leaves the new `Account` as a zero `SettingValue`.
   - So the README's Account cell shows an empty, template-like value instead of "not read".
   - The diff adds `Account` to `BeamMode.settings()` (`boardengine/beammodes.go` diff) but does not update this literal.
   - Evidence: `hubgeom/beammodes.go:122-128`.
2. **MEDIUM · design** · `internal/beamcli/dobbydeps.go:509,517`
   - The dobby's `LandNotice` and `RunWatch.Level` seams call `hubgeom.TaskSettingChain(prime, slug)`, which now reads `board.json` on each call (`hubgeom/tasksetting.go` diff, `TaskSettingChain`).
   - The dobby calls them for each run on every tick: `dobbyengine/landnotice.go:75-83` and `dobbyengine/runwatch.go:160-163`.
   - A tick therefore reads the board up to twice per run, beside `DobbyTasks`' own read.
   - The board entry asks that the change keep "dobby-tick-judges-all-runs' one board read per tick". The diff moved only `planAheadReader` onto `TaskSettingChainFromBoard`.
3. **LOW · consistency** · `internal/loomcli/landingdeps.go:708-709`, `internal/landingshed/deps.go:532`, `internal/beamcli/deps.go:416`, `docs/overview.md:1426`
   - These comments and doc lines still describe the per-task lookup as the worktree-parent chain.
   - The wording varies: "the nearest parent worktree's own value up to the prime", "then the nearest parent worktree's value", "its parents' after", "reads from the run's worktree up".
   - The diff makes the lookup walk the board's project chain with entry values, so these lines are now wrong.
4. **NIT · consistency** · `pattern/PATTERN-config-layers.md:3`
   - The background's summary line was changed to "…a per-task beam setting is read only via `dobbyengine`'s one lookup up the board's project chain".
   - The declared and landed `PATTERN.md` entry reads "Changing config: layers only via `configengine`; … a per-task setting is read only by `dobbyengine`'s one lookup up the board's project chain."
   - The two now differ in their opening and wording. No test compares them (`internal/pattern/check_test.go` checks only links and orphan files).

**Tool calls**

1. Grep for stale chain wording, old names and the project `run_settings` refusal across `internal`, `contracts`, `docs`, `plugins` and the PATTERN files: the context held only the diff's own files.
2. Read `landingshed/deps.go:526-540` and grepped `contracts`/`docs` for chain wording and `internal/pattern` tests: to confirm the stale comment and whether any lint pins the background's summary line.
3. Grep of `docs/overview.md` for per-task and `run_settings` wording: the overview doc was not in the context.
4. Grep of the dobby's callers of the `LandNotice` and `RunWatch.Level` seams: to learn how often per tick they build a chain.
5. Read `dobbyengine/landnotice.go:70-90` and `runwatch.go:150-170`: to confirm the per-run, per-tick calls.

No throwaway repositories were created.

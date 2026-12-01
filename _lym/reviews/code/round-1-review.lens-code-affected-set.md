```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set, which covers what the diff's changes force outside the lines it touches.

**List (per change: the set found, covered or not)**

1. **`HubDefaultSetting.MoveLine()` → `MoveLine(primeFile)`, and `moves` → `Moves`.**
   - Callers: `internal/hubreconcile/beamdefaults.go:134` and `internal/dobbyengine/hubdefaults_test.go:201`. Both updated. Covered.
   - Internal users of `Moves`: `hubdefaults.go:140` and `:97`. Covered.
2. **New `Published`, `Leaves`, `Waits`, `Reported` and `MarkPublished`.**
   - Readers: `DropHubDefaults` (`hubdefaults.go:157`) and `moveBeamDefaultsToPrime` (`beamdefaults.go:109-125`). Covered.
   - Rule documents: `pattern/PATTERN-config-layers.md:156-158`, `internal/hubreconcile/doc.go` and `internal/dobbyengine/doc.go`. Updated. Covered.
3. **`LoadConfig` skips a per-task key whose origin is the default layer.**
   - Its own doc comment, `dobbyengine/doc.go` and `PATTERN-config-layers.md:162` are updated.
   - `Config` holds no per-task fields, so no consumer reads an unchecked value. Covered.
4. **New `fabricengine.(*Fabric).RecordsFileAtUpstream`.**
   - Its one caller is `beamdefaults.go:72`, and the file header is updated.
   - The fabric boundary holds: only `fabricengine` runs git, through `gitrepo`. Covered.
5. **New `RenameWorktreeValues`, run from `reconcileWorktree`, and the `renamedValues` list.**
   - Readers: `RenameRunSettingsValues` (`reinterpret.go:300`), plus the `walk.go` doc comments, `hubreconcile/doc.go:51-52` and `PATTERN-config-layers.md:177`. All updated.
   - **Not covered:** the reinterpretations that flag the same worktree files are left wrong (F1).
6. **Changed text of the `notifyMovedKeys` mail and log** (`walk.go:479-480`).
   - The reader `ensure_integration_test.go:1360` matches the substring "moved config keys to their new names", which still holds.
   - `orchcli/reconcilenotifier_integration_test.go:23` and `reinterpret_integration_test.go:134` only check `noticePrefix`. Covered.
7. **Changed log line when the walk skips** (`walk.go:87`). No test or doc reads it. Covered.
8. **Stamp-staleness docs** (`walkHub` and `reconcileHubWide` doc comments, `hubreconcile/doc.go:37-38`, PATTERN). All updated. Covered.
9. **Commit messages.**
   - No `Pattern-Departure:` trailer anywhere in the range, so there is nothing to judge.
   - No declared PATTERN changes are rendered in the directive, so nothing is owed under "Declared PATTERN changes landed".
   - No stencil is changed.

**Findings**

**F1 — MEDIUM, class `consistency`. Location: `internal/dobbyengine/reinterpret.go:76-77` and `:104-105`, with `retiredFlag` at `:416`.**
- **Summary:** the reinterpretation docs and flag lines still say only the hub file is rewritten, and they still tell the orch to fix a worktree file by hand. The same walk now rewrites that file itself.
- **Evidence (doc comments):**
  - `ReinterpretPullRequestModes` (`reinterpret.go:77`) says: "A renamed value in one is flagged with the way forward, since only the hub file is rewritten."
  - `ReinterpretAutonomyFull` (`reinterpret.go:105`) says the same.
- **Evidence (mailed flag line):** `flagRetiredValues` → `retiredFlag` (`reinterpret.go:416`) mails "… which is retired, so beam.yaml stops loading there; way forward: run `lym config beam --set …` in &lt;worktree&gt;".
- **Why it is wrong:**
  - `reconcileHubWide` applies these reinterpretations at `walk.go:277`, and their flags are mailed at `walk.go:313`.
  - `reconcileWorktree` then runs `RenameWorktreeValues` on the same files in the same walk (`walk.go:406`) and mails "is retired; it now reads …".
  - On a hub not yet marked, and for the next renamed value the entry targets, the orch therefore gets a manual way forward that contradicts the rewrite notice from the same walk.
- **Fix:** drop the worktree-file flag for the renamed sets (`renamedModes` and `renamedAutonomyLevels`), or reword it to say the walk rewrites the file. Update the two doc comments to match.
- **Unaffected:** line 320 (`ReinterpretPerTaskSettings`'s retired values) is outside `renamedValues`, so it stays correct.

**Tool calls**

1. Grep for the readers of the changed messages and symbols, and for the stale "only the hub file" wording: the context lacked repo-wide callers and asserters.
2. `sed` of `ensure_integration_test.go:1340-1370`, a grep for the flag wording, and a list of docs naming "unattended": needed to see whether the mail-substring test still matches and whether other docs carry the old wording.
3. Grep of `dobbyengine/doc.go` for flags, and of the repo for "reconcile notice" readers: the context lacked the package doc's flag text and the stencil and doc readers.
4. Grep of the "reconcile notice" readers in `reinterpret.go` and the `orchcli` and `hubreconcile` tests: needed to see whether they assert the changed mail text.

I created no throwaway repositories.

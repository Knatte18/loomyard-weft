```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, meaning what the diff's changes force outside the lines it touches.

**List, per change**

1. **Go names (`AutonomyHalts`/`AutonomyFull`, `LevelHalts`/`LevelFull`, the bar words, the `…Full` carries and reinterpretations):** covered. No reference to a removed name is left in `.go`, `.md`, `.yaml` or `.html` files. The IDs `beam-autonomy-full` and `profiles-autonomy-full` stay, which is right, since hubs already hold markers under them.
2. **Level values in stored records:** covered in `ReadState`, `triageagent`, `stripStamp`, the bar click and `checkTaskSetting`.
3. **Level values in the hub view:** covered. `serveAutonomy` takes only the current levels, and the page it renders posts them.
4. **Table columns, orch role, reach stencils, PATTERN entries, README, overview:** covered. The column heads read "auto off" and "auto on".
5. **Glossaries:** covered in both files.
6. **New worktree marker (file shape):**
   - Covered: the walk's snapshot and restore; drift's `ConfigReconcile` test, which accepts any path in the config directory; the clone test; and the landing's config notice, which reads only module files.
   - Not covered: one comment (finding 2).
7. **An `@off` cell counts only beside a marker (behaviour):**
   - Covered: `lym config --set` and `--unset`, the lookup, the load check and the walk.
   - Not covered: the editor writers (finding 1).
8. **Status bar state words:** covered in the `bar`, `panebin` and `barstate` tests and in the three tmux recordings, which hold no old word.
9. **Commit messages:** the third commit has an empty body, but its subject says what was redone. My search of `PATTERN.md`, `pattern/`, any `CLAUDE.md` or `CONTRIBUTING.md`, and `docs/overview.md` found no commit message rule it breaks. No finding.

**Findings**

1. **MEDIUM, design, `internal/configcli/configcli.go:161` (`editOne`)**
   - **Summary:** an `@off` cell saved through the editor in a file with no marker is reported as saved, but it is ignored and later deleted. The same applies to `editHubWide` (`internal/configcli/hubwide.go:592`) and to `lym config menu`, which is handed the same editor function.
   - **Evidence:**
     - `admitCellWrite` is called only on the `--set` and `--unset` branches of `dispatch`. The editor branch goes straight to `editOne`.
     - `CheckAutonomyCells` skips such an entry (`autonomycells.go`, the `gone` branch), so the save gets no refusal.
     - `readFile` ignores the entry as well.
     - `planCellFold` drops it at the next walk with the line "goes, since it is of an earlier level off that is gone" (`autonomyfold.go:131`), which is false for a cell just written.
     - `internal/configcli/doc.go:68` describes the guard for `--set` and `--unset` only.
   - **Fix:** run `ReconcileCellNames` before a `beam` editor opens, or refuse a save that adds an `@off` cell to an unmarked file.

2. **NIT, consistency, `internal/configengine/config.go:114`**
   - **Summary:** the comment on `reinterpretedMarkerPrefix` still says it opens "the name of a board marker". The diff also puts that marker beside a worktree's `beam.yaml`, as the next doc comment says (lines 118-120).
   - **Fix:** say "a marker".

**For the handler, not raised as findings**

- **Merged markers:** I did not establish whether a merge of records branches can bring the marker into a worktree whose own cells are not carried yet. If it can, an old `@off` entry there would read as current. My search for that merge code failed on a pattern error, and I had no call left.
- **Board-policy skill:** `.claude/skills/board-policy/SKILL.md:42-43` still explains "auto off" as the `halts` level and "auto on" as `full`. The file is git-excluded and untracked, and the shipped `internal/heddleengine/board-policy.md` has no such line. The text therefore probably comes from the hub's own store, outside this diff.

**Tool calls (6)**

1. `landingdeps.go`, `driftwiring.go`, `pawlwiring.go`, `configengine/config.go` 100-160, `configcli/doc.go`: other users of the worktree's config directory, which the manifest lacked.
2. A grep for descriptions of the levels and markers across the tree: the manifest's greps covered only the old names.
3. References to removed Go names, old words in non-Go files, and the "auto off/on" wording: not searched before.
4. Callers of `perWorktreeConfigRels` and of the reconcile commit subject: one hop beyond call 1.
5. The third commit's diff, the tmux recordings and any commit message rules: I needed the recorded text and the rules.
6. `fabricengine/configchanges.go` and the records merge paths: to see whether a landing carries the marker. The file was read; the Go search for merge paths failed.

I created no throwaway repository.

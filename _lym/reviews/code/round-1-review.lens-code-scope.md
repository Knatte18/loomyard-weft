```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points under the code-scope lens.

**Decisions.** The record's `## Goal` has three goal points and no `Added after Discussion` entries.
- **G1:** a key the default file may not set fails no load, and reconcile's notice names the key and the file to move it to.
- **G2:** a value rename's migration rewrites the worktree-layer `_lym/config/beam.yaml` of every task worktree, or the notice names each file with its command.
- **G3:** the walk drops a moved key from the board only once the prime's upstream holds a `beam.yaml` that sets it, through a fabricengine read at the upstream ref.

**Per change:**
- **C1 → G1.** `LoadConfig` skips a per-task key whose origin is `LayerDefault`, with its doc lines and the two `TestLoadConfig` rows and their `board` field (`internal/dobbyengine/config.go:180-181,231-234`, `config_test.go`).
- **C2 → G1.** `MoveLine(primeFile)` names the prime's file in the refused line, which carries the way forward and now says "fails no load", and in the moved line (`internal/dobbyengine/hubdefaults.go:41-62`). Naming the file in the moved line comes from the same signature change and the same notice.
- **C3 → G2.** It includes:
  - `renamedValues` and `RenameWorktreeValues` (`internal/dobbyengine/reinterpret.go:247-288`);
  - the call in `reconcileWorktree` that adds the file to the worktree commit and its lines to `moved` (`internal/hubreconcile/walk.go:405-416`);
  - the `notifyMovedKeys` wording (`walk.go:473-481`);
  - `TestRenameWorktreeValues` and `TestEnsure_RenamesRetiredBeamValuesInEveryWorktreesOwnFile`.

  Moving `RenameRunSettingsValues` onto `renamedValues` is forced by C3's single list.
- **C4 → G3.** It includes:
  - `RecordsFileAtUpstream` (`internal/fabricengine/committedfile.go:49-67`);
  - `Published`, `MarkPublished` and the `Leaves`/`Waits` changes (`hubdefaults.go:31-100`);
  - the restructured `moveBeamDefaultsToPrime`, which reads the upstream, keeps waiting keys, sets deferred and leaves the stamp stale (`internal/hubreconcile/beamdefaults.go:72-125`);
  - the new `TestMoveHubDefaultsToPrime` rows, the unparseable-upstream row and `TestEnsure_KeepsAMovedBeamSettingInTheBoardUntilThePrimesUpstreamHoldsIt`.
- **C5, forced by C4.** `Reported` and `moveLines` stop re-mailing a waiting setting the prime already sets (`hubdefaults.go:79-83`, `beamdefaults.go:128-138`). C4 leaves the stamp stale, so every verb re-runs the walk.
- **C6, forced by C1, C3 and C4.** These are rule-document and doc edits:
  - the `Per-task beam settings` and `Config reinterpretation` rules (`pattern/PATTERN-config-layers.md:156-162,177`);
  - `internal/hubreconcile/doc.go`;
  - `internal/dobbyengine/doc.go`;
  - the file headers and doc comments in `walk.go` and `reinterpret.go`.
- **C7, forced.** Commit 6ea75f966 changes comment line breaks and repairs two tests the range itself added.

**Per decision:**
- **G1:** C1 and C2.
- **G2:** C3. Each machine's walk covers its own worktrees, and the prime is one of them (`walk.go:155`). A mid-merge worktree is skipped with the stamp left stale and retried. A failed rewrite fails the walk with a `WorktreeError` naming the file (`walk.go:406-409`).
- **G3:** C4, with C5 following from it.

**Findings:** none.

One point checked and ruled no finding. G3's Idea says to drop "only the keys the prime already sets" in the moving walk. The diff also holds a key the prime sets until the upstream sets it (`hubdefaults.go:97`). That is stricter than the Idea, but the entry's lead sentence asks to "drop a key only once the prime's upstream holds it", and the change description states it as a design decision. It stays within the license.

No tool calls made; no throwaway repositories created.

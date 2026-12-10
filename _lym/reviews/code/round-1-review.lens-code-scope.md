```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the decision behind it, and each decision to the changes that build it.

**Decisions**
- **G1, Goal:** Bolt is P0. The prime's weft config moves into Bolt's `_lym/config/`, and the chain ends there.
- **G2, Goal:** the config chain that resolves a worktree up through its parents stays as it is.
- **A1, Added after Discussion (parent, 2026-12-10):**
  - Every module is covered, and the prime has no tracked worktree layer. Its stack is template, Bolt file, machine, local.
  - `lym config &lt;module&gt;` in the prime writes the Bolt file.
  - The per-task chain's P0 place reads the Bolt files.
  - `DefaultDenied` and `moveBeamDefaultsToPrime` go.
  - The walk folds each prime file into the Bolt file with the prime winning, commits Bolt, then removes the prime's file and commits the prime.
  - Q2: worktree-wide keys the prime set become every worktree's default, with no prime-only layer.

**Changes and the decision each traces to**
1. `configengine`: `Dirs.Prime` and `LayerFile` give the prime no worktree layer (`layers.go`). Traces to A1, the stack.
2. `fabricengine.ConfigDirs` marks the prime through `isMainWorktree` (`junctionnames.go`). Traces to A1, the stack.
3. `configcli`: in the prime, no `--layer` selects the Bolt file, `--layer worktree` is refused, and the `DefaultDenied` refusals are removed (`hubwide.go`, `configcli.go`, `doc.go`). Traces to A1, the config write and the removal of `DefaultDenied`.
4. `configreg` drops `DefaultDenied`, and `configsync` drops the seed's strip (`withoutDefaultDenied`). Traces to A1, the removal of `DefaultDenied`.
5. `dobbyengine`: `TaskSettingPlace.Board`, `ownDirs`, and `OwnTaskAccount`/`OwnAccountFile` taking `Dirs`; `hubdefaults.go` and its test deleted (`tasksetting.go`, `accountrename.go`). Traces to A1, P0 reads Bolt, and to the removal of the move.
6. `hubgeom`: `primePlace` carries `Board`, plus `OwnSettingDirs`, `namedAccountLetters` and `readMaxRuns`. Traces to A1, P0 reads Bolt. The readers of one place's own files are forced to follow.
7. `claudecli/placeaccount.go` and `loomcli/pawlwiring.go`: call sites forced by the signature change in change 5.
8. `hubreconcile`: `beamdefaults.go` deleted, and `primefold.go` with `planPrimeFold` and the `reconcileHubWide` changes added. Traces to A1, the fold and the removal of `moveBeamDefaultsToPrime`. The commit order matches A1: Bolt commits first, then the prime commits the removal. The removal on disk comes before the Bolt commit, which A1 does not forbid.
9. `fabricengine.RecordsUncommittedFiles` (`diff.go`): forced by change 8, the fold's held and commit-only detection.
10. `renamePrimeBeamValues`: forced by change 8, since the Bolt file takes no marker-gated rename after the fold. It keeps the rename behaviour that the deleted per-worktree step used to give the prime's beam values.
11. `dobbyengine/template.yaml` comments, `docs/overview.md`, `pattern/PATTERN-config-layers.md`, and the doc comments in `configengine`, `configcli`, `dobbyengine` and `hubreconcile`: docs and rule documents forced by changes 1 to 8.
12. Test edits in `battencli`, `beamcli`, `claudecli`, `configcli`, `configengine`, `configsync`, `dobbyengine`, `fabriccli`, `hubgeom`, `hubreconcile`, `loomcli`, `reedcli`, `slackcli` and `webstercli`: forced. Seeds move to the Bolt checkout, and the expected way-forward strings change.

**Decisions and the changes that build them**
- G1: changes 1, 2, 3, 5, 6 and 8.
- G2: no change touches the parent walk. Change 5 changes only P0's place, so G2 is kept, which is what it asks.
- A1: changes 1 to 10, with 11 and 12 forced.
- A1 Q2: change 1, because the prime-only layer was removed and none was added. The pattern doc in change 11 states it.

**Findings:** none under this lens.
- Every change traces to G1 or A1, or is forced by a change that does.
- Every decision is built by at least one change.
- No commit in the range carries a `Pattern-Departure:` trailer, and none needs one.

One thing outside my lens: `hardencli.commitSandboxConfig` (`internal/hardencli/cli.go:293`) still writes the prime's worktree loom layer through `ConfigDirs(prime)`. It may now fail with "does not apply here". That is a correctness and affected-set question for the other lenses, not a scope one.

Tool calls: none. No throwaway repositories created.

```yaml
lens: code-correctness
outcome: reported
```

**Code-correctness lens: what I ran**

- `sourceformat.Format`:
  - Go files `a.go` (misformatted) and `sub/b.go` (formatted): only `a.go` is rewritten and listed in `Rewritten`. Correct.
  - `a.go` that does not parse: left alone, with a note. Correct.
  - Deleted file `gone.go`, or a symlink: `readRegular` passes over it. Correct.
  - A tool that exits non-zero after rewriting some files: the rewrites stand and are listed in `Rewritten`, as the doc says. Correct.
  - A file whose name starts with `-`, such as `-x.py`: it is spliced after the args with no `--` separator, so the tool reads it as an option. Low edge case, not raised.
- `runTool`:
  - Program empty and reason empty (manifest declares no formatter): returns "". Correct.
  - Reason set: a note naming the skip. Correct.
  - `verifyrun.Run` error or a non-zero exit: a note. Correct.
  - On Linux, `QuoteArg(GOOS)` and `Line(shell.Posix())` both produce sh quoting. Correct.
- `ruffTool`:
  - `.venv/bin/ruff` absent: note. Correct.
  - A Windows venv (`.venv/Scripts/ruff.exe`): reported absent while ruff is installed. Wrong (finding 3).
- `dotnetWhitespaceTool`:
  - `dotnet` not on PATH: note. Correct.
  - Found: `dotnet format whitespace --folder --include &lt;files&gt;`. Correct.
- `nodePackageTool`:
  - No `package.json`: silent. Correct.
  - Manifest that does not parse: note. Correct.
  - `prettier` declared but its binary missing from `node_modules`: note. Correct.
  - Both `prettier` and biome declared: prettier wins. Correct.
- `formatInProcess`:
  - File already formatted: not written. Correct.
  - Write fails: note. Correct.
- `Step.Run`:
  - Dirty tree: formats nothing. Correct.
  - `ChangedFilesSince` fails (bad base): returns an error and touches no file. Correct.
  - `Confine` fails: a note, nothing formatted. Correct.
  - Nothing rewritten: no commit. Correct.
  - Rewrite then a successful commit: record written with from = HEAD tree before, to = commit tree. Correct.
  - Rewrite then `headTree` or `StageAndCommit` fails: the rewritten files stay uncommitted. Wrong (finding 1).
  - Rewrite but `committed=false` (staged blob equals HEAD under eol normalisation): returns with the files rewritten and uncommitted. Wrong (finding 1).
  - `CommitTree` fails after the commit: no record, error returned. The tree is clean, so the only cost is a re-run. Acceptable.
- `RecordFormatted`: 51 pairs keep the last 50. Correct.
- `TreesFormattedInto`:
  - Chain t1→t2→t3: returns [t2, t1]. Correct.
  - Cycle A→B, B→A, queried at B: returns [A] and terminates. Correct.
  - Absent record: nil. Correct.
- `formattedCarries` / `openGreen`:
  - Pass on tree A plus pair A→B: the entry is copied to B with `RanOnTree=false`, so Finalize's exact-tree lookup skips it. Correct.
  - The carried copies live only in `g.record` in memory. `recordPass` and `recordInertCarried` write through `updateGreen`, which re-reads the file, so carried entries never persist. Correct.
  - `newestWholeAncestor` may now see a carried entry with Commit=HEAD. It is reached only when `covered` found nothing on this tree, which a carried entry on this tree prevents, or when the call is exact-tree, where `CarriesOverInert` is false. No wrong carry.
  - Gate directory: the step writes `gateslot.WaitDir(location.AnchorPath())` and gatecli reads the same path (`internal/gatecli/run.go:137`). Correct.
- `WithFormatStep`:
  - `mergeBase` error: the arrival fails. The wrapped `NewVerifyGate` already fails on the same read (`verifygate.go`, "read the merge base"), so this adds no new failure. Correct.
  - Empty base: no formatting. Correct.
  - `format` error: logged, then `gate()` runs on whatever tree the step left. Wrong when that tree is dirty (finding 1).
- `planFormat` / `fmtCmd`:
  - `.cs` file: `InProcess` returns nil, so the call is refused with the new message. Correct.
  - `.go` file: still formatted. Correct.
- `formatStepOf`: `context.Background()`, each tool bounded by `toolTimeout`. Correct.

**Findings**

1. **MEDIUM, design.** Location: `internal/sourceformat/step.go:738-748` (diff lines), with `internal/loomshed/formatgate.go:30-35`.
   A failure after `Format` rewrote files leaves the worktree dirty, and the gate then fails on it. This happens when `headTree` fails, when `StageAndCommit` errors (a git add or commit failure), or when `StageAndCommit` returns `committed=false` although the bytes changed. The rewritten files are neither committed nor restored.
   `WithFormatStep` only logs the error and calls `gate()`. `NewVerifyGate`'s `DirtyPaths` check (`internal/loomshed/verifygate.go`, the `len(dirty) &gt; 0` branch) then fails the arrival and hands the writer the formatter's paths as findings. That breaks "Formatting never fails the gate", and it puts formatted files under an agent.
   Fix: restore each rewritten file from its `before` bytes on any failure after `Format`, or keep the bytes so the caller can restore them.
   Evidence: `step.go` returns at `err != nil` and `!committed` with `outcome.Rewritten` still on disk; `formatgate.go` comment "the arrival goes on to gate, whose clean-tree check fails a tree the step left dirty".
2. **LOW, design.** Location: `internal/sourceformat/step.go:746-748`.
   The `!committed` branch returns a report with `Commit` and `Rewritten` empty and logs nothing, though files were rewritten. The case is invisible in the log. It is the same path as finding 1 and is fixed with it.
3. **LOW, design.** Location: `internal/sourceformat/format.go:255-265` (`ruffProgram`).
   A Windows venv puts ruff at `.venv/Scripts/ruff.exe`. `ruffTool` checks only `.venv/bin/ruff`, so on Windows Python formatting is always skipped with the note ".venv/bin/ruff is absent" even when ruff is installed.
   Evidence: `ruffProgram = filepath.Join(".venv", "bin", "ruff")`.

No throwaway repositories created.

Tool calls:
1. grep of `openGreen(` callers and gateDir assignments in `internal/gatecli`: the manifest lacked the caller that fixes which directory gatecli reads the green record from, needed to confirm it matches the format step's `GateDir`.

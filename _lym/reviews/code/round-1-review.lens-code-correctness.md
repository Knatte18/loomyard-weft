```yaml
lens: code-correctness
outcome: reported
```

**List — each function/branch, case run, correct or not**

- `unusedimports.Step.Run` — dirty tree (untracked `notes.txt`): returns nil, nil, nothing changed. Correct.
- `Step.Run` — no changed file with a remover (Go only): `groups` empty → nil. Correct.
- `Step.Run` — `Build` nil: one note naming `gate.build`, nothing removed. Correct.
- `Step.Run` — `Confine` errors: note, nothing run. Correct.
- `Step.Run` — tool exits 1 and rewrites nothing: `removed` empty → no build, `putBack(repo, [])` restores any tracked file the tool touched, note for the exit. Correct.
- `Step.Run` — build passes but leaves an untracked, non-ignored build output (e.g. `out.log`): `putBack(repo, removed)` skips untracked (held=false), `CommitRewrite` commits only removed files; worktree is left dirty → the subsequent format step and next verify gate see a dirty tree. **Not correct** (finding 1).
- `Step.Run` — build fails and leaves the same untracked output: `putBack(nil)` restores tracked files but leaves the untracked one; returns a note; tree dirty though package doc claims "leaves it as it found it". **Not correct** (finding 1).
- `Step.Run` — build passes but `putBack(repo, removed)` fails (one write error): returns err with the removal uncommitted and other files partially restored; worktree dirty, no attempt to put the removal back. **Not correct** (finding 2).
- `Step.Run` — ctx cancelled during build: `s.build` errors → note + `putBack(nil)` + joined ctx.Err returned. Correct.
- `Step.Run` — ctx cancelled during tool run: `rewritten` runs, ctx.Err branch → `putBack(nil)`, error returned. Correct.
- `Step.Run` — `CommitRewrite` returns unlanded=true (git saw no change): `putBack(nil)`. Correct.
- `Step.Run` — `CommitRewrite` fails after a landed commit (unlanded=false): error returned, tree not overwritten. Correct (same as before).
- `Step.Run` — a removal that never builds (import needed only by a conditional symbol, no leave_paths entry): every later code-writing row's end removes, runs a full build, fails, puts back; deduped note posted once. Correct but repeats a full build each row (finding 3).
- `Step.languageGroups` — deleted file: `Lstat` fails → skipped; symlink → skipped; testdata/leave → skipped. Correct.
- `Step.rewritten` — `DirtyPaths` gives root-relative porcelain paths, same form as `ChangedFilesSince` → intersection right. Correct.
- `Step.putBack` — modified tracked file: rewritten from filtered HEAD content, unstaged; deleted tracked file: recreated; untracked: logged and left. Recreated file gets mode 0644 (drops an executable bit; unlikely edge for .cs). Correct apart from finding 1.
- `dotnetStyleRemovals` — two files in one project → one run with project word and `--include f1 f2`; file with no csproj → skip note; no dotnet on PATH → one skip. Program lookup mirrors existing `dotnetWhitespaceTool` (`internal/sourceformat/format.go:240`). Correct.
- `UnusedImportsConfig.Leaves` — `src/Legacy/` vs `src/LegacyNot/A.cs` false; `tools/*` vs `tools/deep/A.cs` false; nil list false. Correct.
- `sourceformat.CommitRewrite` — headTree error → ("", true, err); commit error with HEAD unmoved → unlanded true; landed commit with error → unlanded false; `!committed` → ("", true, nil); CommitTree error → (commit, false, err). `sourceformat.Step.Run` maps each as before. Correct.
- `sourceformat.Tool.Run` — empty Env → inherits env; non-empty → adds BuildServerOffEnv; quote failure → (-1, err) → `runProgram` gives "did not run to an end" note. Zero `Timeout` would expire at once but every caller sets one. Correct.
- `sourceformat.runProgram` — exit 0 → ""; exit 2 → "<lang>: <prog> exited 2". Correct.
- `loomcli.switchedByGateConfig` — absent config; defaults; format false; remove true + format false; removal error still formats; refused load. Order removal→format. Correct.
- `loomcli.formatStepOf` — `removeImports` sets `Build` only when `cfg.Build.Command` set; `BuildWorktree` applies `WithDefaultDir`. Correct.
- `loomshed.formatAfter.Call` — inner returns error → no format, error passed through. Correct.
- `formatAfter.Call` — `WithFormatStepOnDone` + Done → formats; + Stuck or Stuck+BudgetExempt → no format. Correct.
- `formatAfter.Call` — `WithFormatStepOnFix` + finished fix (`burlerfix.go` `fixedExit` Stuck+BudgetExempt) → formats; failed fix gate (counted Stuck) → no format; unjudged-round hand-on (also exempt) formats a tree whose fix already passed — harmless. Correct.
- `formatAfter.run` — merge-base error → logged, nothing; empty base → nothing; format error → logged, notes still posted. Correct.
- `formatAfter.tell` — same line twice → posted once; failed post leaves `told` unset so it retries. Correct.
- `shedrecipe.implementerEntry` — `guardPassWhenDone` error now returned before the format wrap; format outermost. Correct.
- `newBurlerFixProducer`/`multiLLMEntry`/`darnWriteEntry` — wrap only with a `verify` gate (Darn-Write always); HardenFix reaches `formatWhenFixed` through `hardenGateSpec` including `verify`. Correct.
- `resolvePlainGateClosure` case `gateVerify` — now returns the bare verify gate; no tree rewrite in the gate. Correct.
- `gatecli.worktreeBuild.run` — slot error → returns with slotErr, dir/timeout filled; run → `started` from `cmd.Process`, timeout with same TimedOut facts. Correct.
- `checkoutRedFirstCall.buildInWorktree` — order now slotErr, ctx, memory cap, not started, timeout, exit; old code returned on slot error before any other check, so same behaviour; only log text changed. Correct.
- `gatecli.BuildWorktree` — ctx cancelled while waiting for a slot → "cancelled"; memory-cap start failure falls under `!started` with `%w`; exit 1 → "gate.build exited 1". Correct.
- `dotnetimpact.NearestProject` — moved unchanged. Correct.

**Findings**

1. **MEDIUM — design — `internal/unusedimports/step.go#Step.Run` / `#Step.putBack`**
   Summary: An untracked, non-ignored path created by the import remover's restore or the hub build is never removed, on both the commit and the put-back path, so the worktree is left dirty: the following format step silently skips and the next row's verify gate refuses the tree; this contradicts the package doc's "leaves it as it found it when it commits nothing".
   Evidence: `internal/unusedimports/step.go` `putBack` — `held=false` paths are only logged ("left a path the import removers or the build made"); `verifytree.DirtyPaths` (`internal/verifytree/verify.go:357`) includes untracked paths; `sourceformat.Step.Run` skips a dirty tree (`internal/sourceformat/step.go:63`).
   Fix: remove untracked paths the step created (those absent from the status taken at the step's start), or record this as a stated bound and correct the package doc.

2. **LOW — design — `internal/unusedimports/step.go#Step.Run` (success path)**
   Summary: When `s.putBack(repo, removed)` fails, `Run` returns immediately, leaving the removal uncommitted in the worktree alongside any tracked file that was not restored — a partial edit that dirties the tree for later rows.
   Evidence: `internal/unusedimports/step.go` `Run`: `if err := s.putBack(repo, removed); err != nil { return notes, err }` with no fallback `putBack(repo, nil)` or commit.
   Fix: on that failure, still attempt to put the removed files back (or commit them) so the step does not end with a partial edit.

3. **LOW — design — `internal/unusedimports/step.go#Step.Run`**
   Summary: A removal whose build fails is put back and retried at the next arrival, so every later code-writing row of the run pays a full `gate.build` for a removal already known to fail, while the deduped note hides the repetition.
   Evidence: `internal/unusedimports/step.go` `Run` keeps no record of a failed removal; `internal/loomshed/formatstep.go` `formatAfter.run` calls the step at every Done/hand-on.
   Fix: remember the (tree, files) of a removal that failed to build, e.g. alongside the formatted-trees record, and skip the same removal on the same tree.

Tool calls:
1. Read `internal/sourceformat/format.go:237-275` and gatecli `exitCodeOf` — to compare `dotnetStyleRemovals`' program lookup with the existing formatter's and confirm the exit mapping `BuildWorktree` relies on; neither was in the manifest.

No throwaway repository created.

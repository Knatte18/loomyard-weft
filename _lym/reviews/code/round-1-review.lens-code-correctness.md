```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. For each function and branch the diff adds or changes, I ran one concrete case step by step.

**Per function or branch: the case I ran, and whether the result is correct**

- `ChooseRun`, not found, with or without restart: gives `RunStartFresh`. Correct.
- `ChooseRun`, found but not joinable, tree changed or not: gives `RunSupersede`. Correct.
- `ChooseRun`, joinable, tree unchanged, restart set: gives `RunJoin`. Correct.
- `ChooseRun`, joinable, tree changed, restart set: gives `RunSupersede`. Correct.
- `ChooseRun`, joinable, tree changed, no restart: gives `RunJoinChangedTree`. Correct.
- `joinable`, current tree empty (unreadable): false, and `startOrJoin` supersedes. Correct.
- `joinable`, `tree.json` missing because `rewriteTreeIdentity`'s write failed and it removed the file (`internal/gatecli/detachfixer.go:331-343`): `recorded` is zero, so the run is joinable and `treeChanged()` is true even though nothing changed. Wrong; see F3.
- `joinable`, an ended, unabandoned, undelivered run over a changed tree: true, and it is replayed. The mechanics work, but the exit code is wrong; see F1.
- `treeChanged()`, fixing and not ended: false. Correct.
- `treeChanged()`, fixing and ended: compares the trees. Correct, since the runner rewrites `tree.json` once the fixer leaves.
- `treeChanged()`, `Dirty` nil against an empty slice: `slices.Equal` reports them equal. Correct.
- `startOrJoin`, join branch: renews the lease and sets `f.treeChanged` from the choice. A fresh run leaves it false. Correct.
- `startOrJoin`, supersede on `--restart`: runs `endStrayLine`, expires the lease and starts a fresh run over `identity`. Correct.
- `testRequest.words()`: does not include `restart` (`internal/gatecli/detachfront.go:354-405`), so the key is unchanged. Correct.
- `runCardVerify` and `cardVerifyCmd`: thread `restart` into `call.restart`. Correct.
- `DecideReplay`, `TreeChanged` with `CopyFailed`: the tree line prints and the run is not marked delivered. The line's way-forward is then false; see F2.
- `replay`, tree changed and the delivered mark written: the next call finds the run delivered, supersedes it and starts fresh. Correct.
- `replay`, tree changed and writing the delivered mark fails: same false way-forward as F2.
- `DecideGoing` and `answerRunGoing`, tree changed: the message is appended before the rerun text, `tree_changed` is true, and the farm and slot kinds keep their text. Correct.
- `lockKey` going answer: passes `false` for the tree change, since the front never read it. Nothing it says is false, though it carries no tree signal.
- Repeating `--restart` on a later poll after a further edit: the run it started is superseded again; see F4.

**Findings**

- **F1 — MEDIUM, design, `internal/gatecli/detachfront.go:534-552` (`replay`) and `internal/gatecore/detach.go` (`DecideReplay`).**
  Replaying an ended run over a changed tree returns that run's own exit code, so an exit 0 reads as a pass of the current tree.
  The only correction is a stderr line.
  Before the diff, an ended, undelivered run over a changed tree was superseded, so the verdict always came from the current tree.
  A caller that tries a fix after a red result, or edits after a green one, and then polls now gets the stale code (exit 0 included).
  Evidence: `DecideReplay` sets `Exit: facts.Code` whatever `TreeChanged` is (`internal/gatecore/detach.go`, `ReplayVerdict` built in `DecideReplay`). `joinable` now admits ended runs over any tree (`internal/gatecli/detachfront.go:424-434`). The test row `EndedRunUnderChangedDirtyPaths` pins that join.

- **F2 — LOW, design, `internal/gatecli/detachfront.go:534-558` (`replay`, `replayedTreeChangedLine`).**
  When copying the output fails, the run stays undelivered, but the tree line still says "run the same command again to run over the current tree".
  The next call joins the same run and replays the old result again.
  A failed write of the delivered mark (`:541-543`) leads to the same false way-forward.
  Evidence: `DecideReplay` sets `TreeChangedLine` independently of `MarkDelivered`, and `readJoinState` treats a run with no delivered file as joinable.

- **F3 — LOW, design, `internal/gatecli/detachfront.go:435-441` (`joinState.treeChanged`).**
  When rewriting `tree.json` failed after a fixer, the runner removes the file.
  A poll then reports `tree_changed: true` and prints the replay line saying the tree changed, whether or not it did.
  Before the diff, that run was superseded.
  Evidence: `internal/gatecli/detachfixer.go:331-343` removes `treeFile` on a failed write. `readJoinState` (`detachfront.go:747-749`) leaves `recorded` zero, and `treeChanged` compares a non-empty `current.Tree` against an empty one.

- **F4 — MEDIUM, design, `internal/gatecore/detach.go` (`ChooseRun`) and `DecideGoing`'s rerun text.**
  The going answer of a run started with `--restart` says "run the same command again", and that command carries `--restart`.
  If the caller edits again and then polls with it, `TreeChanged &amp;&amp; Restart` supersedes the run its own earlier call started, which is the run loss the issue reports.
  The answer for that fresh run has `f.treeChanged` false, so it never warns about this.
  Evidence: the `ChooseRun` case `!facts.Joinable, facts.TreeChanged &amp;&amp; facts.Restart` returns `RunSupersede`. `DecideGoing` always appends "run the same command again" (`internal/gatecore/detach.go`, end of `DecideGoing`).

I created no throwaway repositories.

Tool calls:
- Read `internal/gatecli/detachfront.go:350-405`, the body of `testRequest.words()`, to confirm `restart` is not hashed into the key; the manifest had only its line number.

```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function or branch the diff adds or changes on one concrete input.

**Per function or branch: the case run, and whether it is correct**

- `secretpath.New(nil)` and `New([]string{"[unclosed"})`: the empty list gives a zero-added Matcher, and the malformed pattern is refused by the `path.Match(p, "")` probe. Correct.
- `Matcher.Match`, with `config/.env`, `.env.example`, `id_rsa.pub`, `Credentials.json` and `.ENV`. Base-name and slash patterns resolve correctly. Upper-case variants pass unrefused (F4).
- `Matcher.Hits` / `Describe` with an empty input give nil and `""`. A path listed on both sides could repeat, which is harmless. Correct.
- `Config.SecretPathMatcher` with `""`: `Fields` gives an empty list and only the shipped patterns apply. A malformed pattern returns ErrInvalid naming the key. Correct.
- `LoadSecretPathMatcher` with a config load failure: it propagates the error, and webstercli maps it through `configLoadError`. Correct.
- `gitrepo.NewPathsIn` with empty input returns nil. On an unborn repository, `diff --cached --diff-filter=A` lists the staged `.env` with rc 0, so the first commit works. A pathspec that matches nothing returns no path with rc 0. A git error is returned, so it fails closed. Correct.
- `gitrepo.AddedFilesBetween` with base==head gives nothing, and a reversed range gives nothing. A rename is a Delete plus an Insert, so it counts as added. An invalid SHA gives ErrInvalidSHA. Correct in itself; for its use on merges see F2.
- `Fabric.refuseSecretPaths`, warp only, empty, and `NewPathsIn` failing: it returns before any lock, so it stages nothing. With a snapshot-tags-only weft, `NewPathsIn(nil)` gives nil. Correct. The way forward fails for a staged-added secret (F3).
- `Fabric.Commit` when the matcher errors: it returns before the lock and before the push. Correct.
- `failOnSecretPaths`, with no hits, with hits, and with `AddedPaths` failing. The hit path fails the batch through `failBatch` with `WayForward` set, and the error propagates. Correct, except that the way-forward step and the doc claim are wrong (F5).
- Where `RecordBatch` places the secret check, with a report that carries a correctness finding: the batch fails through `failOnCorrectness` before the secret check ever runs (F1).
- webstercli's `secretPaths` hook: nil in standalone, so the zero Matcher applies; a load error refuses before the mutate lock. Correct.

**Findings**

F1. MEDIUM, design. Location: `internal/websterengine/recordbatch.go`, the `failOnSecretPaths` call site (diff piece 007, around line 516).
Summary: a batch whose audit carries a correctness finding returns through `failOnCorrectness` earlier (recordbatch.go about lines 432–445) and never reaches the secret check. `failOnCorrectness` sets no `WayForward`, so `BatchFailedError` renders the default `lym webster recover-batch NN` (batchfail.go:45–49). Recovery then builds on history that still holds the secret file. Recovery batches are consumed by recover-batch and never by record-batch (recordbatch.go: "Recovery batches are consumed by recover-batch"), so nothing checks those commits again. The guard is bypassed whenever an unrelated correctness finding comes first.
Evidence: recordbatch.go, the `if len(correctness) > 0 { ... return failOnCorrectness(...) }` block before the secret check; batchfail.go:45–49.

F2. MEDIUM, design. Location: `internal/websterengine/recordbatch.go` `failOnSecretPaths` and `internal/gitrepo/gitrepo.go` `AddedFilesBetween`.
Summary: `AddedPaths(StartSHA, report.HeadSHA)` diffs trees, so the batch's range counts every path a clean parent merge-in brings with it. Webster accepts such a merge through `ParentBranch` and `reconcileReportHead`, which tolerates "a parent merge-in". A file the parent added that matches a pattern therefore fails the batch, for example a `credentials.go` (pattern `credentials*`) or a hub-added pattern. The way forward resets to batch-start, which drops the merge, and the next merge-in brings the file back. The batch loops on a file it did not add.
Evidence: recordbatch.go, the `reconcileReportHead(..., deps.ParentBranch, ...)` comment "tolerating a parent merge-in"; gitrepo.go `AddedFilesBetween` uses `object.DiffTree(baseTree, headTree)`.

F3. LOW, design. Location: `internal/fabricengine/commit.go` `refuseSecretPaths`, its way-forward text.
Summary: `NewPathsIn` refuses a path already staged as added. The way forward ("delete each named file or move it out of the repository, then commit again") leaves the index entry in place: `diff --cached --diff-filter=A` still lists the path, so the same refusal repeats. Clearing it takes an unstage step that the message never names.
Evidence: gitrepo.go `NewPathsIn`, the staged query; commit.go, the `refuseSecretPaths` error string.

F4. LOW, design. Location: `internal/secretpath/secretpath.go` `Match`.
Summary: matching is case-sensitive, so `.ENV`, `ID_RSA`, `Credentials.json` and `SECRETS.YML` pass the guard. On the case-insensitive filesystems lym runs on (Windows, macOS), these are the same secret files under another spelling.
Evidence: secretpath.go, `path.Match(p, target)` with no case folding.

F5. LOW, consistency. Location: `internal/websterengine/recordbatch.go` `failOnSecretPaths`, its doc comment and way-forward step 2.
Summary: the doc says the reset to batch-start "leaves each file on disk untracked", and step 2 tells the agent to "delete <paths> from the worktree". But `lym webster reset` runs `git reset --keep` (webstercli/reset.go:229), and that deletes an unmodified file that a dropped commit added. So the claim is false and step 2 names files that no longer exist. The handler confirmed this in a throwaway repository: after `reset --keep`, `.env` was gone from disk.
Evidence: webstercli/reset.go:229 `repo.ResetKeep(plan.SHA)`; the handler's `.scratch/resetkeep` probe.

**Tool calls**

1. A git probe in `.scratch/gitcheck-code-correctness`, to check how `NewPathsIn`'s commands behave on an unborn repository and with an unmatched pathspec; the context held no run of them. I created and then removed it with `rm -r`.
2. `commitWeftLocked` in `internal/fabricengine/recordsgit.go`, to see what the weft side stages against what is checked; the manifest lacked that callee.
3. The `StartSHA` capture in `beginbatch.go`, the way forward of `failOnCorrectness`, and `BatchFailedError.Error`, to settle the empty-StartSHA case and how the correctness path renders; the manifest lacked those bodies.

Throwaway repository created and removed: `.scratch/gitcheck-code-correctness`.

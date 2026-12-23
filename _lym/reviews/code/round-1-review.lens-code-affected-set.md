```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. I looked for what the diff's changes force outside the lines it touches.

**Affected set per change**

1. **`AddedFilesInCommits` replaced by `AddedPaths`: covered.** This includes the pin in `cmd/lym/gitrepoboundary_test.go`, `TestLocalWrites`, the fixtures and the `revwalk.go` header. No reference to the old name is left outside `docs/research`.
2. **`secretpath.Describe` and `LoadSecretPathMatcher` removed: covered.** Callers, tests, package docs and PATTERN-leaf-packages all follow.
3. **Weaver check, `SecretPaths` seam and `secret_file` attempt outcome removed: covered.** I checked record, resume, run, state, `verify.go`, `doc.go`, loom wiring, shedrecipe entry and conformance tests, shedfake, battencli rig, and `implementer-spec.md`. No live reference remains.
4. **New class `PushFailureSecretFile`:**
   - Covered: `FailedPushWayForward`, `IsOwedClass`, `RescuesPast`, `TargetRefused` and `RefusedPushStands`. The refusal stops the pusher, and the way forward's `lym fabric push` clears it.
   - Not covered: the `lym fabric push` help (finding 3).
5. **`PushRescue` can now refuse and pause:**
   - Covered: `prepush.go`, `loomcli/doc.go`, PATTERN-pair-remote.
   - Not covered: the `lym loom pusher` help (finding 4).
6. **`archiveOwnerTip` can now refuse:**
   - Its callers are the hand-over, the dobby's `ArchiveOwner`, `lym beam start`, `RemoveOrphanPair` and `RemoveBenchPairs`.
   - Not covered: findings 1 and 2.
7. **A hand-over's `Held` now means publishable: covered in the rule.** The archive that follows is not (finding 1).
8. **Failed check (`SecretsErr`, class `other`):** the way forward is not covered (finding 5).
9. **`fabric.secret_paths` meaning:** `template.yaml` and the config doc are covered. The commit help is still true.
10. **PATTERN documents:** fabric-boundary and leaf-packages are covered. Pair-remote overstates the pause (finding 6). No PATTERN changes were declared.
11. **Commit trailers:** each `Loosened-Check` names a removed seam or method, and the replacement tests it names exist. No finding.
12. **Stencils:** none changed. `edit-directive.md:22` still permits a plain `git push`, which the change description lists as left open. I leave that to the scope lens.

**Findings**

1. **MEDIUM, design: `internal/fabricengine/ownerarchive.go:133`.** A secret in the code tip blocks a hand-over completely.
   - `handOverOwedTip` skips the unpublishable tip. `HandOverRule` then always archives the same code tip, which `refuseSecretFiles` refuses.
   - The flow ends there, with no records archive, notice or hand-over mark. The change description says only that a hand-over "leaves out" the tip.
   - `archiveOwnerPair` also returns before it archives the records side.
   - In the dobby's own `ArchiveOwner` step the refusal only reaches its log, and it retries at each probe tick. No mail reaches the run's parent.
   - Evidence: `internal/fabriccore/handover.go:109-121` (rule) and `:104-108` (doc), `internal/fabricengine/ownerarchive.go:74-81`, `internal/dobbyengine/handover.go:121-126` and `handOverFailed`.

2. **MEDIUM, design: `internal/fabricengine/ownerarchive.go:134`.** The refusal gives the wrong way forward for an uncommitted secret.
   - With `CommitUncommitted`, `tip` is a temporary commit that also holds untracked files. An untracked, non-ignored `.env` is therefore refused under a commit that is on no branch.
   - The text says to "rewrite the commits origin lacks", which cannot clear it. The file has to be moved, deleted or ignored.
   - This affects hand-overs and the removal of orphan and bench pairs.
   - Evidence: `ownerarchive.go:112-116` and `:151-168`, `internal/fabriccore/secretpush.go` (`SecretFileWayForward`), `internal/pairteardown/leftover.go:81-83` and `:139-141`.

3. **LOW, consistency: `internal/fabriccli/weft_verbs.go:230`.** The `lym fabric push` help does not mention the new refusal of the code side.
   - It describes only a side "the remote rejects". The `commit` help documents its own secret refusal at `:204-206`.
   - This verb is also the retry step the new way forward names (`internal/fabriccore/failedpush.go:104-105`).

4. **LOW, consistency: `internal/loomcli/pusher.go:54-56`.** The `lym loom pusher` help is now false.
   - It says the check pushes the tips to rescue branches and "pauses nothing", and that a failing rescue "alarms the orch once per divergence".
   - A rescue refused over a secret file now pauses the run and skips that alarm.
   - Evidence: `internal/loomcli/prepush.go:354-356`. The diff updated `loomcli/doc.go:381-382` but not this text.

5. **LOW, design: `internal/fabriccore/secretpush.go:61-65`.** A check that cannot run is recorded as class `other`, whose way forward is only "run … to retry the push".
   - With a malformed `fabric.secret_paths`, that retry fails every time. The error names the key, but the way forward does not say to fix it.
   - Evidence: `internal/fabriccore/failedpush.go:118-123`, `internal/fabricengine/config.go:117-121`.

6. **LOW, consistency: `pattern/PATTERN-pair-remote.md:65`.** "The refusal of that push … pauses the run" is stated without limit, but only the pair's pusher pauses.
   - `lym fabric push`, PR-Review's `PushTask`, the pull request record's push and the dobby's catch-up push call the push without `pauseOnSecretFile`.
   - Evidence: `internal/loomcli/pusher.go:340-346` against `internal/loomcli/landingdeps.go:538-548` and `:586-601`, and `internal/battencli/catchup.go:504`. The change description itself says a hand-run `lym fabric push` does not pause.

**Tool calls (6 of 6)**

1. Grep for every secret and `AddedPaths` reference. The earlier output was cut to a preview.
2. Grep for refused-push, rescue and archive wording in docs, stencils, PATTERN and package docs. This was not searched before.
3. Read `snapshotpushowed.go`, uses of the other failure classes and `failedpush_test.go`, to see who branches on a class.
4. Read `PATTERN-pair-remote.md` in full and grepped the fabric and loom help. Only its diff hunk was in context.
5. Read the help of `lym loom pusher` and `lym fabric push`, the origin-move code in `destroy.go`, and the package docs of pairteardown, dobbyengine, runpusher and loomcli. None was in context.
6. Grep of `docs/overview.md`, the specs and the plugins for push descriptions. This was not searched before.

I created no throwaway repository.

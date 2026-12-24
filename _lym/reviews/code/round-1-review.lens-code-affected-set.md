```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, checking what the diff's message and rule changes force outside the lines it touches.

## Sets found, per change

1. **`RawPushOwner` (new constant)**
   - Uses: `failedpush.go`, `seedpush.go`, `teardownjob.go`, `cleanupremotewarp.go`, `destroy.go`, `remoteleftover.go`, `readoptstop.go`. All covered.
   - Its claim about who is refused matches `shellguard/push.go`, `orchcli/start.go:220` and `callerMayPush`, apart from a session started by `lym shuttle run` from the operator's shell or an orch, which may push.
   - The orch's own role text that governs the step: **not covered** (finding 1).
2. **`PushStep` text for a prime's code branch**
   - Callers: `FailedPushWayForward` (auth, secret file, teardown lock, default), `CodeDivergedWayForward`, `BranchStopWayForward`, `parentseams.go`, and `beamcli/dobbypushsummary.go`, which uses the bolt case only and is unchanged. All covered.
   - Readers: `parentFailedPushWayForward`, then `parentPushBlocks`; the pusher's refusals in `parent.go`; `pushclassified.go`. The clause passes through as plain text.
   - `reentryAfter` in `landingshed/stuck.go:194` searches way-forward text, but only for the `lym fabric remove` command, so it is unaffected.
   - Tests: `failedpush_test.go` is updated. `parent_decide_test.go:13` and `dobbyengine/pushsummary_test.go:185` feed their own step text in as input, so they do not assert the old production text.
3. **`CodeDivergedWayForward` now built through `PushStep`**
   - The non-prime text is unchanged, since the default case gives `dirs.of(RepoPath)`. Covered.
4. **`RewoundWayForward` reworded**
   - Callers `FailedPushWayForward` and `BranchStopWayForward`, and the test, are covered. No other assertion of the old order was found.
5. **Seed push, archive tag push, leftover archive steps**
   - Their tests are updated. `broadsync_test.go:631` asserts that "push origin" is absent and still holds.
   - `SANDBOX-FABRIC-SUITE.md:944` and `:973` name the commands, not the full text, and stay true.
6. **`ErrRemoteLeftover.Error`, `checkUnlandedRemoteTip`, `PlainArchiveTag.WayForward`**
   - Readers: `fabriccli/fabric.go:528`, `battencli/wire.go:369`, `fabriccli/cleanup.go:64`, `unlandedReason`. All pass the text through or replace it.
   - `remotewarp_test.go:152` uses a made-up refusal as input. The docs (`fabriccli/doc.go:123`, the cleanup help) describe the output in general terms and stay true.
7. **`runpusher` imports `fabriccore`**
   - It already imports `fabricengine` and `fabriclayout`. The leaf rule limits what `fabriccore` imports, not who imports it. Covered.
8. **New bullet in `PATTERN-refusal-way-forward.md`**
   - `contracts/specs/refusal-spec.md`: **not covered** (finding 2).
   - The modules that produce or render the text: **not covered** (finding 3).
   - No declared PATTERN changes were given, so none are missing.
9. **Commit message**
   - `Root-Cause:` is present and names the defect the diff addresses. There is no departure trailer, and none is needed for my set.

## Findings

1. **MEDIUM, `design`, `contracts/orchrole/orch-role.md:355`**
   - **Summary:** The new clause gives the orch a step its own role text forbids. For a prime's code branch the message now reads "`git push` in <prime> (the orch's or the operator's step … asks the orch to run it)". The orch's working rules say "Never edit, commit or push code or docs in the prime worktree". A guarded session that follows the text hands the push to an orch told not to do it.
   - **Evidence:** `internal/fabriccore/failedpush.go:74`, `internal/fabriclayout/pushtypes.go:60`, `contracts/orchrole/orch-role.md:355`.
   - **Fix:** Add an exception to the orch rule for a push that a lym way forward names, or make the prime's code push the operator's step alone.

2. **LOW, `consistency`, `contracts/specs/refusal-spec.md:15`**
   - **Summary:** The spec still says "A way forward never names a command the agents' settings deny (`PATTERN-refusal-way-forward` holds the list)". The new bullet in that same pattern file allows a denied `git push` with an owner clause. The spec defines the owner wording for a role-guarded `lym fabric` verb, but not for this case.
   - **Evidence:** `contracts/specs/refusal-spec.md:15-22`, `pattern/PATTERN-refusal-way-forward.md:44-46`.
   - **Fix:** Name the exception in the spec, or point from that sentence to the pattern's bullet.

3. **LOW, `consistency`, `pattern/PATTERN-refusal-way-forward.md:44`**
   - **Summary:** The bullet covers "a fabric or batten way forward", but the same diff puts the text into `runpusher`'s refusals. The bound loom side also shows it, through `loomcli`'s `parentFailedPushWayForward` and Finalize's halt. The rule leaves both unmentioned, although the file's "No denied recovery" section says a denied step gets a lym verb.
   - **Evidence:** `internal/runpusher/parentseams.go:213`, `internal/loomcli/landingparentpush.go:94`, `internal/landingshed/finalize_pr.go:187`.
   - **Fix:** Name `runpusher` in the bullet, and say that a module passing on a fabric way forward keeps the clause.

## Tool calls

1. `orch-role.md` working rules and a grep of the orch role files: my context held only the one matched line, not its section.
2. `reentryAfter` and a grep for code that matches on or truncates way-forward text: not in the manifest.
3. A grep of `docs/overview.md`, the package docs and pattern files for descriptions of the changed messages: these had not been searched for those words.
4. A grep of tests for the remaining changed phrases, and `runpusher`'s import list: neither was in my context.

I created no throwaway repository.

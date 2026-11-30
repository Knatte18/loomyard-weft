```yaml
lens: way-forward
outcome: reported
```

Lens: way-forward. I checked every refusal, stop and recovery step the cards add, and whether the next step each names can succeed from the state it leaves.

1. **BLOCKING** (Card 12, fallback): The fallback's next step can't finish. Card 12 lists `internal/testkit/llmrec/testdata/conflict-resolved.json`, `internal/mergeresolve/conflictresolved_linux_test.go` and `plan:internal/mergeresolve#TestConflictResolved_Replays` under `**Create:**`. Its Intent says "If the operator declines or the recording fails… the card commits nothing". A card that commits nothing leaves its Create targets missing, so Webster's create-not-done check refuses it and the plan can't complete, even though the overview's "the task lands cards 1 to 11" assumes it can. Evidence: the card 12 Create list and fallback paragraph, and the overview's "Decision: the recording fallback". The way forward needs a mechanism the plan names, such as a parent-recorded `Added after Discussion` drop of card 12 through `lym loom decision add`, or `lym loom remove-card`.

2. **MEDIUM** (Card 12 vs. D2/D4/D5 criteria, under the fallback): Every tier1 replay criterion lives only in card 12's rows. That covers the Stop stamp and payload with no creel mail verb or waiter, the world's `lym` over the host `PATH`, an effect between calls, an unanswered call, and out-of-answers. Card 9 states "The replay world's clock, effects and spawn are pinned by card 12's tier1 replay rows". If the fallback fires, the replay world, its `replayClock` and its bounded `sh` spawn land with no test, and nothing names this as a recorded gap. Evidence: card 9's Intent, last paragraph, and card 12's Rows.

3. **MEDIUM** (Card 12, `FailsACallTheRecordingCannotAnswer`): The row asserts that `Resolve` returns stuck. Whether that holds depends on where reed fails. A refused call during `Start` makes `Runner.Run` return an error, and `Resolver.Resolve` then returns `Result{}` plus `mergeresolve: conflict session run (attempt 1): …`. That is an error, not a stuck result, and no abort runs, so the merge stays in progress for the next step to clean up. The row's expected outcome depends on which call is cut, and the card doesn't say which. Evidence: `internal/mergeresolve/mergeresolve.go:101-106`. The same applies to `EndsWhenOutOfAnswers` if the cut falls before startup completes.

4. **MEDIUM** (Card 4, `captureHookCommand`): `until (set -C; : > <dir>/$n.claim) 2>/dev/null; do n=$((n+1)); done` retries on every failure, not only on an existing file. If `mkdir -p` failed, or the directory can't be written, the loop never ends. The hook then spins until Claude Code's hook timeout kills it, and the capture is lost silently. The only next step left is card 11's "a take without one is recorded again", which fails the same way on every take. Evidence: card 4's capture-step bullets. A bounded retry, or exiting when the directory is missing, gives a progressing end.

5. **LOW** (Card 9, `WorldOptions`): Card 12 says "The cut rows tell the world to expect unanswered calls, so its cleanup check reads `Unanswered` alone". Card 9's `WorldOptions` field list (anchor, roots, dirs, worktree, configs, `lym`, `Committer`, bindings, `OnCall`) declares no such option. Only `NewNoRecordingWorld` leaves `Unanswered` to its test. So the cut rows have no named way to stop the replay world's cleanup from failing them. Evidence: card 9's "Every world" bullet and card 12's last line.

6. **LOW** (Card 8, `Check` refusals): Each refusal names the path or change, but none names a next step. D-record Constraints give one: "such a recording is recorded again, never edited", and a recurring secret "comes from the fixture or a missing binding, which is fixed before recording again". Card 8 doesn't carry that way forward into the refusal text or `doc.go`. Evidence: card 8's Refusing list ends with "Each refusal names the path, the change, or… the kind and index", and nothing more.

7. **LOW** (Card 11, save gate): The recording is saved "only once that replay passed". If the replay fails because it reads a config-directory file the recorder left out (D3), the only fix is a change to the kit's closed list. Card 11's failure message points to no such step, so the operator is left re-recording a take that fails the same way. Evidence: card 8 ("a closed list of other paths, which starts empty") and card 11's `-llmrec.write` sentence.

8. **LOW** (Card 11, compare mode under the fallback): Without `-llmrec.write`, `TestConflictResolved_RecordsALiveSession` "compares a live session with the stored recording". With no stored recording, that path fails at `Embedded` with no next step named. Evidence: card 11's last test paragraph.

9. **LOW** (Card 9, hook spawn failure): The card keeps a failed or timed-out command's output "for the failure", but doesn't say whether the world fails the test, aborts the replay or carries on. So the step after a failed replayed hook is undefined. Evidence: card 9's replay-world spawn bullet.

Tool calls:
- I read `internal/mergeresolve/mergeresolve.go` around `Shuttle.Run` to check how `Resolve` handles a `Run` error. My context held only a summary of that function.

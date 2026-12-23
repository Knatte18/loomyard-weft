```yaml
lens: walkthrough
outcome: reported
```

Task: walkthrough lens. One concrete case per decision, run end to end.

**List**

| Decision | Case | Purpose |
|---|---|---|
| D1 | Orch makes A1 and releases it, then writes `done` by hand. The hand write is refused, and only the settling writes `done`. | Met |
| D2 | Orch opens the editor, uses `--set`, or writes the machine layer: refused. The runner reads the command under both locks. | Met |
| D3 | A1 waits on a beam. The beam lands and the pusher writes `done` after the parent push, so the start comes with the code in the prime. A dependency on the member is refused. A prune strips the slug and the wait stays met. | Met |
| D3 | The dobby dies between writing `running` and spawning the runner. The run stays unclaimed for a minute, then settles as failed. | Met |
| D4 | Normal run, pause during the lock wait, and a front task filed during the wait. | Met |
| D4 | The runner is granted the lock after a batch leader died between moving the parent and writing the ledger. | **Not met, W1** |
| D4 | `operator_release` is turned on while the runner waits. | **Not met, W2** |
| D4 | `lym fabric pull` in the prime while the script runs. HEAD moves and the run fails, so the outcome is right, but the rationale's claim is false. | Outcome met, **claim wrong, W3** |
| D5 | `replaces_lym` deploy: rename, success on record, dobby re-exec, new image compares and settles `done`. On a busy hub it settles after 30 minutes. | Met |
| D5 | Runner killed: the shell dies with it, and `KillTree` ends the group on the next tick. | Met |
| D6 | Operator releases from the hub view. Its children run without the strand name, so the release is stamped as the operator's. A later orch edit makes the entry a draft. "Not started" keeps the stamp. | Met |
| D7 | Held T reaches `Finalize` and waits before the queue. X lands, A1 runs and is done, T joins and lands. A hold written while T queues is caught by the read under the lock. | Met |
| D8 | Failed `operator_release` script: the orch line names only the operator's release, and the knock-off carries no output. | Met |
| D9 | The `Land` row prunes X while A1 runs. The slug is stripped, and the done row stays 7 days with its dependents ready. | Met |
| D10 | Stop during the script on Linux: mark, SIGTERM to the runner and the script's group, dobby settles "stopped by". On Windows the job is terminated. A stop during the lock wait gives the same end. | Met |
| D11 | `landing.deploy` runs in the `Land` row under the land lock, so it excludes the runner. | Met |
| D12 | Glossary lines. | Met |

**Findings**

**W1. MEDIUM, design. `decision-record.md:122` (D4, step 2)**
- **Summary:** The runner takes the prime's parent lock but never settles a landing-queue move mark that a dead batch leader left. Its next steps then pull and push a parent whose landings are not in the ledger.
- **Case:** A leader writes the mark, moves the parent and dies before writing the ledger. `parentlock` grants the dead owner's lock to the next in the queue, which is the runner. Step 3 pulls, and step 4 asks the pusher to push a HEAD that holds the unrecorded landing commits. The script then runs on that commit for up to `timeout_min` while those landings are still owed.
- **Existing rule:** The next lock taker writes the landings a dead leader still owes. `lym fabric` verbs do so right after the acquire, and a failure there releases the lock.
- **Evidence:** `pattern/PATTERN-landing.md`, "Ledger" bullet; `internal/fabriccli/doc.go`, "Parent locks"; `internal/fabriccli/anchordeps.go`, `acquireBranchLock` and `queueBackstop`; `internal/landingshed/finalize_batch.go:926-962`.
- **Not checked:** what the pusher does with a HEAD whose landing is not in the ledger. `queueBackstop` has an `UpstreamLacks` seam, so whether upstream already holds the commit matters to it. A push before the backstop may therefore change what gets recorded.
- **Fix:** In D4 step 2, say that once the runner has the parent lock it first writes the landings a standing move mark owes, as `acquireBranchLock` does. A failure there ends the run as failed with that step named.

**W2. LOW, design. `decision-record.md:128` (D4, step 5)**
- **Summary:** Step 5 reads the script's settings again but gives no outcome for an `operator_release` turned on during the wait, so the script runs without the operator's stamp.
- **Case:** An orch releases A1 while the setting is off, and the dobby starts it. The runner waits for the locks with no limit. The operator turns `operator_release` on. Step 5 reads the new setting and step 7 runs the script. D6 says the stamp is checked when the dobby starts the action, "so a setting turned on later also counts", but this one does not.
- **Evidence:** `decision-record.md:122`, `:128`, `:213`.
- **Fix:** In step 5, end as "not started" when the script has `operator_release` and the entry's stamp does not name it. The dobby's next start check then makes it a draft.

**W3. LOW, consistency. `decision-record.md:149` (D4, Rationale)**
- **Summary:** The rationale says every hub pull waits for the parent lock and names only a hand commit and a forced release as gaps. A plain `lym fabric pull` in the prime takes no parent lock and can move HEAD during the script.
- **Effect:** The second read of HEAD catches it and the action ends as failed, so no wrong success results. Only the list of causes is incomplete.
- **Evidence:** `internal/fabriccli/weft_verbs.go:377-380`: `--hub` goes through `runHubPull`, which locks each pair, while the plain verb calls `fab.Pull` directly. `internal/fabriccli/doc.go`, "Hub pull".
- **Fix:** Add a plain `lym fabric pull` in the prime to the sentence that names what takes no lock.

**Tool calls** (5, no throwaway repository made)
1. Strand-name handling in `internal/hubview` and `internal/viewcli`: D6's release from the hub view needed it, and the context held no hub view code.
2. `update-plugins.sh` and `tools/deploy/signeddeploy.go`: the script the D5 case runs; the context held only `main.go`.
3. Users of `parentlock` and the head of `Fabric.Pull`: to see whether step 3's pull takes the lock the runner already holds.
4. `dobbydeps.go` around its parent lock use, and the callers of `Pull`: to test the claim that hub pulls wait for the parent lock. The same message also read `hubview/actions.go`'s environment list, `Finalize.Call` and a search for `ConfigureGroupTerminate`, for the D6 and D7 cases.
5. `fabriccli/doc.go`, `acquireBranchLock` and `queueBackstop`: call 4 showed a duty of every parent lock taker that the context lacked.

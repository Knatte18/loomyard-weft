```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff `27a6a53c..HEAD`, read-only.

**Functions and branches run**

| Function or branch | Case | Result |
|---|---|---|
| `ClaimRunStart` | draft task | nothing written, `false, nil`: correct |
| `ClaimRunStart` | absent, done, or already carrying the status | `admits` not reached, `true, nil`: correct |
| `ClaimRunStart` | nil status | written, `true`: correct |
| `ClaimRunStart` | draft beam project | written, `true`; deliberate, matches the start guard, which skips the draft check for a beam |
| `ClaimRunStart` | lock, load or save error | `false, err`: correct |
| `writeRunStatus` / `SetRunStatus` | draft over a run status (`sketchFinish`) | passes as lym's own write: correct |
| `Board.SetStatus` | draft from cancel or teardown | copy flagged, receiver untouched: correct |
| `checkRunDrafts` | `""` on a run-held task | the draft rule runs first, so it is refused: correct |
| `checkRunDrafts` | batch that clears, then drafts | judged on the net change, refused: correct |
| `checkRunDrafts` | null in one call, then draft in the next | both answer ok while the run goes on: **wrong** (finding 2) |
| `RunDraftError.Error` | `starting · Worktree-Create`, no pair yet | names a pause that refuses: **wrong** (finding 1) |
| `RunDraftError.Error` | dangling run status with no records | cancel accepts it, since a run status counts as something left: correct |
| `hubOwnerSeams.ClaimStart` | no Bolt, or `OpenHub` fails | nil seam claims nothing; the error is returned: correct |
| `worktreeCreateClaim` | only case | `starting · Worktree-Create`, same as before: correct |
| `claimFreshStart` | nil seam, error, not claimed | nil, plain error, `preDriveRefusal`: correct |
| `seedAbsentStatus` | found status; pre-drive refusal; marker clear fails | no claim in any of them: correct |
| `seedFreshStatus` | claim lands, then the status write fails | board holds a run status with no status file: **wrong** (finding 3) |
| `seedFreshStatus` | commit seam fails | `seedCommitFailure`, status durable: correct |
| `battenPreStepUnmarked` | draft; claim error | busy; unseeded: correct |
| `battenPreRun` | draft | plain error, which the dobby reads as a refused start; the release changes the fingerprint and resets the backoff: correct |
| Lock order | claim takes the board write lock inside batten's status lock | I found no path taking them in reverse; the board pull fetches without the board lock: correct |

**Findings**

1. **MEDIUM, design**, `internal/boardengine/runlock.go:166` (`RunDraftError.Error`).
   - Summary: the refusal's first way forward fails in the window this task is about. From the claim until Worktree-Create has made the pair, `lym tender pause <slug> --hold` refuses with "has no pair in this hub".
   - The same holds for a run halted at Worktree-Create with no pair. Only the cancel then works, and it ends the run rather than holding it.
   - Evidence: `internal/tendercli/cli.go:285-295` refuses a slug not among the pairs, and `internal/tendercli/deps.go:40-80` builds that list from existing worktrees. `internal/battencli/seedstatus.go:67` claims before any pair exists.

2. **MEDIUM, design**, `internal/boardengine/runlock.go:179` (`checkRunDrafts`).
   - Summary: the check looks only at the status loaded for this one write. On a running entry, `set-status` null passes; `set-status` draft then loads a nil status and answers ok. The run goes on and its next transition writes over the draft. The goal says that in no case does the call answer ok while the run goes on.
   - A caller refused a draft can reach this by releasing the entry first, or by setting any other word such as `active`.
   - Evidence: `runlock.go:182` records only entries whose loaded status is a run status. `internal/boardengine/runlock_test.go:125` pins that null passes. `internal/boardengine/projectrelease.go:38-40` passes null straight through for a task. `internal/boardengine/board.go:570-576` overwrites the draft.

3. **MEDIUM, design**, `internal/battencli/seedstatus.go:23` and `:67`.
   - Summary: the claim lands on the board inside the mutate closure, before the status file is written. If that write fails, or the process dies between the two, the entry keeps `starting · Worktree-Create` with no run behind it.
   - The dobby then never retries, because it starts only entries with an empty status. A draft is refused and the pause finds no pair. Only a hand `lym batten run` or a cancel recovers it, and the returned write error names neither.
   - Before the diff the status file was written first, so this state could not arise from a failed seed. The comment at `seedstatus.go:66` names the hazard but does not cover the write that follows.
   - Evidence: `internal/state/state.go:169-174` runs mutate, then writes. `internal/dobbyengine/starts.go`, `released`, requires `IsEmptyStatus`. `internal/dobbyengine/starts.go`, `firstPassExited`, records a pass that left no status file as a refused start.

**Tool calls**

1. Grep for busy exits, `PreRun` callers and the reads made under the board lock: needed to check how a draft refusal exits and the lock order; not in context.
2. Read `state.UpdateJSON`, `PullThenCommitWritten` and `AcquireWriteLock`: needed for the order of claim and write, and for what the claim can wait on; not in context.

No throwaway repository was created.

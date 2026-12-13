```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I ran each function and branch the diff adds or changes on concrete inputs.

**Cases run**

- `afterOwnerPush(2, ahead=true, claim=false)` returns an error whose text is unchanged and which wraps `ErrPushDeferred` (`ownerplan.go:255`). With `claim=true` it gives startPusher and no error. With `!ahead`, or attempt 1, it returns no error. Correct.
- Error chain from the catch-up registration to the exit code, correct:
  - `afterOwnerPush` → `pushOwnerCommit` returns the error unchanged (`ownerset.go:283-291`).
  - → `commitBoardWriteAndPush` (`registrysetter.go:187`) → `RegisterMachine` returns it unwrapped (`:155-156`).
  - → `registerThisMachine` returns it raw (`catchup.go:326`). Only an unreachable origin gets re-wrapped there, with `%w`.
  - → `CatchUp` returns the `Register` error raw (`dobbyengine/catchup.go:95-96`).
  - → `catchUpFailure` takes its default branch and keeps `err` as `Unwrap` (`battencli/catchup.go:190`).
  - → `catchUpRun` → `arm.go:807` returns it raw → `cli.go:614` / `drive.go:97` call `passExitCode`.
  - There, `errors.As(catchUpRefusal)` plus `errors.Is(ErrPushDeferred)` gives 83 (`drive.go:147`). The origin-wait case is checked first, and an unreachable origin never also carries `ErrPushDeferred`.
- A catch-up whose `errors.Join` holds one deferred board push among other failures (PushOwed or HandOver) exits 83: `errors.Is` sees through `Join`. Acceptable: the retry runs once and then becomes a refused start.
- `passExitCode`'s `RegistrationError` branch keeps `err`, so a registration refusal never matches `ErrPushDeferred` and stays 81. Correct.
- `firstPassExited` on exit 83 with no status file:
  - `SyncBoard` nil: the case is false and the exit falls to `refusedStart`. Correct, and the new table row covers it.
  - `ReadState` fails: false, a refused start with the pass's text. Correct.
  - Same fingerprint with `BoardSynced` already set: false, a refused start. `recordRefusal` keeps `BoardSynced` and adds the backoff. Correct.
  - `SyncBoard` returns an error: false, a refused start. Correct.
  - `SyncBoard` succeeds but `updateStart` fails: the spawned sync is harmless, and the exit becomes a refused start whose own write likely fails as well. Acceptable.
  - Success: the record holds the fingerprint, `BoardSynced=true` and a zero `NextTry`. No catch-up is owed, because `passExited` is not called unless the pass claimed the task. The next tick's `startReady` passes the `NextTry` check (`starts.go:211`) and spawns again. Correct.
- `firstPassExited` on exit 83 with a status file: it clears the record, then `passExited` treats 83 as no failing pass and owes the catch-up. Same as 81 before. Correct.
- `passExited` on 83 for a continue pass: no failure counted, catch-up owed, same as 81. Correct. The dobby's own catch-up may hit the same held lock and post its one "catch-up from origin failed" notice per episode. That path already existed for 81, so this is not a regression.
- `updateStart`'s deletion guard now includes `!st.BoardSynced`, so a record that holds only the flag is kept. Claim, exit 0 and a fingerprint change each reset the record to `StartState{}`, flag included. Correct.
- What the retry does in between: the retry's catch-up pulls, finds the registration unchanged, commits nothing and still pushes in `pushOwnerCommit`. If the spawned sync already pushed, `HasUnpushed` is false and the pass goes through. If the original holder still holds the lock through both attempts, the exit is 83 again: a refused start with a notice. That is what the goal asks for.
- `Interval` is not reset on success. Earlier refusals of the same fingerprint keep their interval, so the next backoff doubles from it. Harmless.
- Stale flag: a refusal, covered exit, driver-live exit or origin wait between two deferred exits of the same fingerprint leaves `BoardSynced` set. See finding 1.

**Findings**

1. **LOW, design**, `internal/dobbyengine/starts.go:807` (`syncBoardForStart`). `BoardSynced` survives every outcome of the retry except a claim, exit 0 or an entry change. Example: the retry exits `PassExitDriverLive`, `PassExitCovered`, `PassExitOriginWait` (with the catch-up answering it) or another refusal, and a later start of the same unchanged entry then hits a deferred push. That later exit is refused at once with a notice, though the board sync has not been tried for it.
   - Evidence: `recordRefusal` keeps the record when the fingerprint is unchanged (`starts.go:~850`). The `DriverLive` branch (`starts.go:741-749`) and the covered and origin-wait branches never touch the flag.
   - Fix: clear `BoardSynced` on any first-pass exit other than 83 (for example in `firstPassExited` before the switch), so the flag marks only the retry that came right after the sync.
2. No other wrong result, swallowed error or inconsistent state found in the changed code.

**Tool calls**

1. `battencli/catchup.go:326-332` and the callers of `passExitCode` and `catchUpRun`: needed to finish the error chain from `registerThisMachine` to `passExitCode`, which my context lacked.
2. `arm.go:798-815`, `cli.go:600-620` and `drive.go:84-99`: needed to confirm that the call sites between `catchUpRun` and `passExitCode` add no wrap that hides the error.

I created no throwaway repositories.

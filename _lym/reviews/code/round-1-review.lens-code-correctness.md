```yaml
lens: code-correctness
outcome: reported
```

**Lens: code-correctness — each function/branch, case run, verdict**

- `ReserveAccount` (auto worktree, accounts 1@95% / 2@50%): B [2] admitted, reservation + pick written in one ledger update — correct. All accounts blocked: blocked sort last, chosen's `refusal` = "a usage limit blocks it", no reservation — correct. No logged-in candidate: `noLoginRefusal` — correct. Name/hub empty: `errNoWorktreeTold` — correct.
- `ReserveAccount` letter setting: one candidate; block/over-target → refusal without backoff (start waits) — correct.
- `ReserveAccount` with all windows `lacking`: `Forecast` "" — see finding 4.
- `withoutPending` with nil `Reservations`: returns empty map; untaken entries of this worktree only dropped — correct.
- `takeReservation` nil map: none found, ledger rewritten unchanged — correct. Lapsed reservation (11 min): skipped — correct. Open untaken: marked taken, `At` renewed, kind/model set — correct.
- `releaseReservation` unknown id: no-op delete — correct.
- `resolveLaunchAccount` resume with record "2" registered: runs on 2, no row write, empty launch id — correct. Record "default"/"3": falls to fresh path without reservation — correct. Fresh, reservation on 2, auto, 2 usable: launch id = reservation id — correct. Reserved 2 now blocked: `reservedRow` false, fresh pick 1, reservation released — correct. Letter setting with reservation on same number: id kept — correct. `settleRow` error after take: released via `errors.Join` — correct. `accountLaunch` error after take: reservation stays taken — see finding 2.
- `recordedAccountLaunch` no file: found=false, falls through — correct. Record on registered number with no login: `accountLaunch` error refuses the resume (matches D9 "stay on recorded") — correct.
- `resumeConfigDir` runDir "": old path — correct. Record "default", board set, worktree told: resolves afresh (no reservation), writes `account.json` before `CarryTranscript` copies; `CheckResume` then finds record — correct. Board "": known[0], no write — unchanged behaviour.
- `CheckAccount` auto with only blocked-but-logged-in accounts: passes — correct. Letter on unregistered/no-login: refused — correct. Unnamed worktree: nil — correct.
- `toldCandidates` pinned usable row: pin passed; unpinned row: "" — correct.
- `SwitchAccount` nil `Account` seam: reads as auto — correct. Letter setting: false — correct. Setting error: swallowed to false (documented) — correct per doc. No row: switches, `file.Rows` initialised — correct. Lone candidate excluded: `pickAccount` fails → false — correct. `updateAccountFile` failure after `writeLaunchedAccount`: split state — see finding 1.
- `decideRow`/`resolveSetting` rowFresh for `set auto`: pin "" → row unpinned; rowAtLaunch pinned row keeps pin — correct.
- `Prepare` resume: `mayTakeReservation` false, status line uses session id — correct. Fresh with taken reservation: `--launch` = reservation id — correct. Later Prepare failure — see finding 2.
- `OpenLaunch`: takes no reservation, uses session id — correct.
- `relaunchSpec` continue: `ResumeRunDir` = run dir; fresh: cleared — correct.
- `relaunchForReprompt` / `resumeInterrupted`: set `ResumeRunDir` before `checkResume`, so carry precedes Prepare — correct.
- `admitStart` nil seam: admits — correct. Seam error: `refusedStart` with backoff — correct. Repeated identical refusal: no write, no log — correct. Refusal with changed forecast: record rewritten, no log — correct. Admitted with stale wait: cleared — correct. Wait left when the task stops reaching admission — see finding 3.
- `updateStart` delete condition with only `AccountWait`: kept — correct.
- `BuildView` with current wait: not ready, takes no slot — correct when fresh; stale — finding 3.
- `AdmitTaskStart` no keeper: admitted — correct. Keeper error: wrapped error → backoff — correct. Refusal: renders `A [1]` — correct.
- `dobbyTaskWait`: "account room on A [1], forecast …"; empty forecast renders account only — correct.

**Findings**

1. LOW — design — `internal/shuttleengine/claudeengine/accountswitch.go#SwitchAccount` (the `writeLaunchedAccount` then `updateAccountFile` sequence; diff 008 lines 312-370) — `SwitchAccount` rewrites the run directory's `account.json` to the new account before updating the row; if the account-file update fails it returns an error with the run record already moved, while the session is not relaunched and still runs on the limited account. The next usage limit then reads the wrong launched account (records the block against, and excludes, the new account instead of the limited one). Write the run record last or restore it when the row write fails.

2. LOW — design — `internal/shuttleengine/claudeengine/accountenv.go#resolveLaunchAccount` (after `takeReservation`) and `claudeengine.go#Prepare` (steps after `resolveLaunchAccount`) (diff 007 lines 65-91, diff 008 lines 609-627) — Once a reservation is marked taken, an `accountLaunch` error or any later `Prepare` failure leaves it taken and unreleased; a retried fresh launch skips taken reservations and picks afresh, while the phantom reservation keeps counting against the reserved account's forecast until it lapses ten minutes later. Only the `settleRow` error path releases it.

3. LOW — design — `internal/dobbyengine/starts.go#admitStart` and `internal/dobbyengine/view.go#BuildView` (~line 192) (diff 005 lines 387-423, 617-626) — `AccountWait` is cleared only when a later admission succeeds. A task refused once and then held earlier in the loop (`running >= cfg.MaxRuns` break, a dependency, a backoff from a seam error) keeps the stale wait, so the view shows "waits on account room" and skips its `AtMaxRuns`/`AtPlanAheadMax` accounting, misreporting the hold in the overview; after a seam error the record also carries the old wait beside the new `Refusal`.

4. NIT — design — `internal/dobbyengine/starts.go#admitStart` log line (diff 005 line 420) — When every window lacks a reading `forecastText` returns "", so the hold line reads `... on A [1] ()`.

Tool calls:
1. grep of `forecastsOf`, `hasHeadroom`, `accountSetting`, `refusedStart`/`recordRefusal` — context lacked their bodies, needed to run the refusal/nil-seam/headroom/refusal-record cases.

No throwaway repositories created.

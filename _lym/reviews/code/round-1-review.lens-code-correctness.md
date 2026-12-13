```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff adds or changes with a concrete case and checked the result.

**Cases run**

| Function / branch | Case run | Result |
|---|---|---|
| `GuardedLink.standingAt` (accountlinks.go:40) | Path absent; plain file; directory; link to `/tmp/planted`; link to the exact `Target`; a Lstat error | Each answers right. The exact match agrees with the `filepath.Join` target that `linkSharedEntries` writes (accountregistry.go:234-255). |
| `checkGuardedLinks` (accountlinks.go:71) | nil links; one wrong link with an empty `Remake`; two links with the same `Remake` | All correct: nil answers nil, the remake commands are deduplicated, and an empty one falls back to "make each link again". |
| `pathsBehindLinks` (accountlinks.go:98) | `GuardedPaths` from `accountGuardedPaths(cfgDir)` against links joined from the same `cfgDir` | Correct: the strings are the same, so each link is replaced by its target. `.credentials.json` is kept. |
| `repairGuardedLink` (accountlinks.go:153) | Retargeted link; planted directory; missing entry; shared target removed after the link was removed | The first three are correct. In the last, the link is left absent and the error's way forward says "remove what stands at" although nothing stands there (LOW, below). |
| `repairGuardedLinks` (accountlinks.go:114) | `Tented=false`; nil notifier; `standingAt` error | Correct, except that the error line can render "run ``" when `Remake` is empty (folded into the LOW below). |
| `repairRecordedLinks` (accountlinks.go:140) | Missing record; unreadable record | Correct. |
| `stopRecorded` (stop.go:223) | No broker, record already terminal; strand removal fails | Repair runs in both, and in the second it runs while the session may still be live. Harmless, since a restore is idempotent. |
| `stopRecorded`, brokered branch | Broker present | Returns before the repair. The broker daemon's own `StopStrand` repairs, but that runner has no notifier (finding 3). |
| `finalize` (wait.go:1989-2099) | Done; Died; gate evaluation error; fork-audit error; Done with `KeepPane` | Done and Died are correct. The two error returns skip the repair (finding 4). With `KeepPane` the repair runs while the tented session is still alive (finding 5). |
| `relaunchUnderAccount` / `relaunchForReprompt` record updates | Tented session restarted untented; tented session switched to another account | Wrong: both overwrite `Tented` and `GuardedLinks` before any repair runs (findings 1 and 2). |
| `checkSessionStart` (tenter.go:527) | Links nil (a record written before this change); a link the account lacks | Correct. A nil list checks nothing and the old path probe still applies; a lacking link refuses the start. |
| `TentingChanged` / `tenterAcceptsRestart` | An untented session restarted into tenter | Correct: the links are checked before anything is stopped. |
| `accountGuardedLinks` (accountregistry.go:267) | Empty `ConfigDir`; the default dir; an entry `~/.claude` lacks; an entry the account holds as a file; an operator's own link elsewhere; `os.Stat` failing with EACCES | The first four are correct. The operator link is named, so every tented start is refused, as it was before this diff. The EACCES case now fails even an untented `Prepare` (LOW). |
| `Prepare` / `OpenLaunch` wiring | An untented launch | `GuardedLinks` is recorded with `Tented=false`, and no repair runs, as intended. |

**Findings**

1. **BLOCKING · design.** `internal/shuttleengine/accountrelaunch.go:321-323`. A restart off tenter (`relaunchTenting` after the switch goes off) writes `rs.Tented = launched.Tented` (false) before anything repairs the links the tented session changed.
   - `updateRelaunchRecord` copies the change into `run.state` (stop.go:104-120).
   - At the run's end, `repairGuardedLinks` returns at once on `!rs.Tented` (accountlinks.go:115).
   - So a link replaced during the tented phase is never put back or reported, and host sessions on the account load what was planted.
   - This breaks the Goal's "After each tented session ends, lym checks them again".
   - Fix: before overwriting the record in a relaunch, run the repair on the old state whenever the old state was tented.

2. **BLOCKING · design.** Same place: accountrelaunch.go:323 and relaunch.go:88. On an account switch the record's `GuardedLinks` are replaced by the new account's links.
   - The new launch's `checkSessionStart` checks only the new account's links.
   - The final repair then sees only the new account's links.
   - Links the tented session changed in the old account's directory are never checked, repaired or reported.

3. **MEDIUM · design.** stop.go:223-231 together with the stop callers. The creel mail to the orch is sent only through `r.notifier`.
   - Only the loomcli, battencli, burlercli and webstercli runners call `SetNotifier`.
   - The stop paths go through runners that never set one: the reedcli and orchcli brokered ops, the strand broker's `end` (handlereffects.go:60), dobby, beamcli and pairteardown.
   - On those paths a repair is only logged; no mail names the session, link and what stood there.
   - A grep for `SetNotifier` finds no call in strandbroker, reedcli, orchcli or dobbyengine.

4. **MEDIUM · design.** wait.go:2004-2006 and 2071-2078. `finalize` returns early when gate evaluation fails or the fork audit fails. Both returns come before `run.runner.repairGuardedLinks` (wait.go:2097), so a tented run that ends on one of them leaves a changed link unrepaired and unreported.

5. **MEDIUM · design.** wait.go:2084-2097. When the strand is not removed, the repair still runs while the tented session may be alive:
   - `KeepPane`;
   - a non-Done outcome whose pane is kept;
   - a failed `RemoveStrand`.

   In those cases the session can replace the link again after the repair, and nothing checks the links when that session ends later. That is not the Goal's check after the session ends.

6. **LOW · design.** accountregistry.go:283-290. `accountGuardedLinks` runs in every `Prepare` and `OpenLaunch`, tented or not. A `Stat` or `IsLink` failure other than not-exist, such as EACCES on `~/.claude/CLAUDE.md`, now fails untented launches that worked before.

7. **LOW · consistency.** accountlinks.go:126 and 170-172. If the target `Stat` fails after the removal, nothing stands at the link, yet the line's way forward says to "remove what stands at" it. With an empty `Remake`, the same line renders "run ``".

No throwaway repositories were created.

Tool calls:
1. `updateRelaunchRecord`, notifier wiring in strandbroker, reedcli, orchcli and dobby, and the `launchedAccount.Account` format with `parseAccountNumber`: the manifest lacked whether the relaunch writes `run.state`, whether the stop-verb runners set a notifier, and what the account field holds.
2. The return statements of `Wait`: the manifest lacked which of Wait's exits bypass `finalize`.

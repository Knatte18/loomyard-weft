```yaml
lens: code-correctness
outcome: reported
```

Task: correctness lens over the functions and branches the diff adds or changes.

**Functions and branches checked: the input I used for each, and whether the result is correct**

- `farmThrottle.on`: until is zero, so `Before` is false and the throttle reads off; until equals now reads off. Correct.
- `pairedFarmMachine.host`: "my-box-2222" gives "my-box"; a name with no dash comes back whole. Correct.
- `listPairedFarmMachines`: a missing root returns nil, nil; a plain file entry or a directory without machine.json is skipped. Correct.
- `pickFarmMachine`: no machines is refused; empty name with one machine picks it; empty name with two machines and the hub listed under one picks the hub's; empty name with the hub listed under two machines is refused (see F2); "neve.local" matches by host; a host two machines share is refused. Correct as written; the F2 case gives the wrong outcome.
- `hubFarmMachines`: an unreadable record is skipped. Correct.
- `readFarmThrottle`: no file reads as the zero throttle with no error (`state.ReadJSON` returns zero, false, nil). Correct.
- `throttleOf`: the first machine's record is corrupt and the second machine is throttled. It returns the error before reading the second, so the call reads as no throttle (F3).
- `execution.farmThrottle`: on a read error it logs and returns no throttle. Matches its doc, but see F3.
- `holdThrottleSlot`: a free lock is acquired; a held lock with a cancelled ctx returns ctx.Err(); a held lock after the throttle ended returns nil, nil; a failed lock call returns a wrapped error. Correct.
- `requestFarmLease`: off goes straight to the leaser; when the slot is taken and `Request` fails, the slot is released; on a grant both are released once through `OnceValue`; a cancel during the lock wait returns the ctx error and holds nothing. Correct.
  - Throttle turned on during a wait that started under none: the call never sees it (F1).
  - Throttle ended during the lock wait: the run goes on with no slot but still at `-p=2` (F1b).
- `throttledLease.Release` inside `followUpLease`: the embedded Release releases lease and slot. `runFarm` has `defer release()`, so the fallback paths release too. Correct.
- `farmTierRun` with throttled true:
  - tier entry 6 gives 2;
  - threads 0 gives 2, where an unthrottled run keeps this machine's settings.
  Correct for the throttle.
- `weighMachines` Slots override: with Slots 1, a run asking for 0 or more than 1 slot takes every slot. Correct.
- `placeRun`: with the throttle on and a local grant, ThrottledUntil is set and the summary says "host local farm-throttled". Matches the doc.
- `runFarm` local rerun: ThrottledUntil is copied from `e.placement`, which is non-nil there. Correct.
- `notePlacement`: when there is no choice, `throttled_until` goes untraced (F5).
- `throttleNote` and `TierSummaryLine`: nil placement and nil ThrottledUntil each give "". Correct.
- `throttleEnd`: until on the same day gives "15:04"; on the next day "Mon 15:04". Correct.
- `farmBarText`: down with no gate host gives "farm down". Correct.
- `FarmBarLine`: no pairing gives ""; an unreadable listener reads as down; a throttle read error logs and shows none. Correct for display.
- `primeGateHost`: a bolt that does not resolve gives "", logged. Correct.
- `farmThrottleSetCmd` and `applyFarmThrottle`: `--for 0` and `--for -1h` are refused with a way forward; `off` leaves duration at 0. Correct.
- `runFarmThrottleSet`:
  - click with an error: shows "lym: &lt;err&gt;", returns output.Err;
  - click with hubPath "": no bar refresh.
  - Correct, except the F6 cwd case.
- `runFarmThrottleStatus` and `farmThrottles`: one corrupt throttle.json fails the whole listing with "re-run the same command" (F3).
- `barStatePushes`: only farm changed gives one argv with no leading ";"; both changed join with ";"; pushed nil sets both. Correct.
- `PushBarState`: a failed global push keeps the old Sync and Farm. Correct.
- `farmFieldFormat`: neither conditional branch holds a comma, since `unlitButtonStyle` is "bg=colour236 fg=white". Correct.
- `composeFarmClickCommand`: with a missing button dir, cd fails and the verb still runs in tmux's cwd (F6).

**Findings**

- **F1 — MEDIUM, design.** `internal/gatecli/farmroute.go:248` (`placeRun`), `internal/gatecli/farmchoice.go:345`.
  The throttle is read once, before `placeTier`. A farm wait that started before `lym gate farm throttle on` goes to the throttled machine with no slot lock and at the full parallel. That breaks "every tier sent to it": only a run already on the farm should keep its settings.
  Evidence: `farmroute.go:248-249` and `farmchoice.go:131` and `345` pass the snapshot; `requestFarmLease` returns `leaser.Request` at once when `!throttle.on()` (`farmthrottle.go:264-265`).
- **F1b — LOW, design.** `internal/gatecli/farmroute.go:261`.
  When the throttle ends during the lock wait, `holdThrottleSlot` returns nil, nil and the run is requested without the slot. `runFarm` still gets `throttle.on()` true, so it runs at `-p=2` and its record says it was throttled after the throttle has ended.
  Evidence: `farmthrottle.go:276-277`; `farmroute.go:261`.
- **F2 — MEDIUM, design.** `internal/gatecli/farmthrottle.go:185` (`throttleOf`) and `:116-120` (`pickFarmMachine`).
  Pairing never drops a hub from an old farm machine's record; `writeFarmMachineSetup` deletes only hub paths that no longer exist (`farmmachine.go:100-104`). After a hub re-pairs from A to B:
  - a throttle on A throttles runs that go to B, through A's slot lock;
  - `FarmBarLine` shows A's throttle;
  - an empty-name `on`/`off`, which is what a bar click sends, sees two hub machines and is refused whenever more than one farm machine is paired. The click cannot toggle.
  Evidence: `farmthrottle.go:141-156`, `:185-196`, `:114-121`; `farmmachine.go:97-112`.
- **F3 — LOW, design.** `internal/gatecli/farmthrottle.go:465-469, 480-483, 185-190`.
  - One unreadable `throttle.json` fails the whole `status` listing with "way forward: re-run the same command", which cannot succeed; `off` would rewrite the file.
  - The same error stops `throttleOf` before it checks the other machines, so placement and the bar read no throttle.
  - Meanwhile `requestFarmLease`'s `holds` treats an unreadable record as on (`farmthrottle.go:267-271`). The three readers disagree about the same file.
- **F5 — NIT, design.** `internal/gatecli/farmroute.go:294-296`.
  The `throttled_until` trace field is appended only inside `if choice := placement.Choice; choice != nil`. A throttled placement that weighed nothing, such as one with a cause from `awaitExpectedFarm`, carries ThrottledUntil in its record but not in the trace.
- **F6 — LOW, design.** `internal/reedengine/panebin.go:516` (`composeFarmClickCommand`).
  The posix line is `cd #{@lym_button_dir} &gt;/dev/null 2&gt;&amp;1; lym gate farm throttle …`, joined with `;`. When the cd fails, the verb runs in the tmux server's cwd, so `runFarmThrottleSet` resolves an unrelated hub or none. With several farm machines paired, the click is refused or throttles another hub's machine.
  The autonomy click guards this with `sh.OrElse(..., sh.ExitSuccess())` (`panebin.go:299`).

Tool calls:
1. `state.ReadJSON` and the `Release`/fallback sites in farmattempt.go: needed the missing-file behaviour and whether attempt fallbacks release the lease.
2. The head of `runFarm`, `unlitButtonStyle`, the `barSources` constructions and the pair call site: needed the `defer release()`, the style's commas, nil-farm-source risks and the form of the hub path that pairing records.
3. The bar push loop and its callers: needed where the watchdog's hub path comes from.
4. The watchdog's hub variable: needed to confirm the path form matches the one pairing records. Not conclusive; I took it to match, since the sync field uses the same path.

No throwaway repositories created.

```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. For each function and branch the diff adds or changes, I ran one concrete case step by step.

**Cases run:**
- `runBarPush`: first wake has `pushed` nil, so every field is set. Correct.
- `runBarPush`, a session ended and recreated under the same name between two bar wakes, and a server restarted with the same names while the daemon lives: the cache says the fields are set and the new session has none of them. **Wrong.** See finding 1.
- `runBarPush`, a newly entered session while the wait is backed off: nothing wakes the push, so the session's toggles stay missing for up to 30 s. **Wrong.** See finding 3.
- `runBarPush`, a signal arrives 0.5 s after the last run: the timer resets to the rest of the floor. Correct.
- `runBarPush`, a signal arrives during a run: the event waits on the unbuffered channel and is handled after the run. Correct.
- `runBarPush`, the watch open fails: `events` is nil, so the case never fires. Correct.
- `runBarPush`, the watch closes: `events` is set to nil and one Warn is logged. Correct.
- `runBarPush`, a push fails: `changed` compares against the computed state, so the wait backs off. The next wake sets the field again, because `held` kept the old value. Correct.
- `runBarPush`, ctx cancelled: returns. The deferred `stopBar` and `barDone.Wait` in `runWatchdogLoop` join it. Correct.
- `barStatePushes`, nil `pushed`: every field is set. Unchanged state: nothing. A left session: no call. A new session: both lines. Correct.
- `PushBarState`, the sync set fails with a nil `pushed`: `held.Sync` is "", so the next push sets it again whenever the next value is non-empty. Correct.
- `PushBarState`, one session's set fails: that session is absent from `held`, so it is set again next wake. Correct.
- `PushBarState`, the first `set-option` of a session's `;` pair fails: the whole call counts as failed and both lines are retried. Correct.
- `composeBarState` and `sameBarState`: compare struct maps. Correct.
- `barRoster` enter, leave and snapshot under the mutex. Correct.
- `enterSession`, `Buttons()` fails: orchDir is "" and the session never gets it back, since nothing reads it again for the session's life. Before, every attach re-pinned it. Minor, see finding 4.
- `enterSession`, place is prime or beam and the session has no button entries: orchDir is set and the toggles are drawn, but their click lines read the empty options. **Wrong.** See finding 2.
- `autonomyStateLine`, empty dir: "". Unresolvable dir: "". Unread level: "". Correct.
- `slackcli.BarLine`: `wire(nil)` cannot fail. A failing worktree wiring gives the away word alone. Correct.
- `fabriccli.SyncStatusLine`, unreadable hub: `sync: ?`. No Bolt: "". Correct.
- `stepAutonomy`, unresolvable dir: hubPath "" and no refresh. A later failure returns hubPath and the refresh fires, which is harmless. Correct.
- `reportToggle`, wiring failed: `geom.HubPath` is "", so no refresh is asked and the cadence covers it. Correct.
- `RequestBarRefresh`, scratch dir missing: logged at Debug. Existing empty file: the O_TRUNC write raises IN_MODIFY, the same way `touchDiscoverSignal` relies on. Correct.
- `bar.go` sync field and toggle formats: `#{?#{@opt},#{@opt} ,}` splits before it expands, so a comma in the value is harmless. The `m:` matches expand the option per session. Correct.

**Findings:**

1. **BLOCKING · design · `internal/reedcli/barpush.go:660-688` with `internal/reedengine/barstate.go:1334-1356`.** The push cache keeps a session's state by name across that session's death.
   - Case A: a session is killed and booted again under the same name between two bar wakes (5 to 30 s apart). The roster's leave and enter, or no change at all when discovery misses it, leave `pushed.Sessions[name]` in place. `barStatePushes` then sets nothing, because the state is unchanged.
   - Case B: the tmux server dies and reboots while the watchdog lives. Listings that fail or come back empty count as idle and `continue` without departures (`watchdog.go` idle branch, 3 idle cycles of up to 60 s). So the same names come back as known, and the global `@lym_sync_status` is assumed set too.
   - In both cases the new session has no `@lym_slack_state` or `@lym_autonomy_state`. A prime or beam session then draws no slack or autonomy toggle and an unlit away toggle until a field's text changes, which may never happen.
   - Evidence: `barstate.go:1337-1342` keeps every pushed session still present in next, and `watchdog.go` idle path (`if idle { ... continue }`).

2. **MEDIUM · design · `internal/reedcli/watchdog.go:891-896`.** The orch toggles are now drawn in a prime or beam session with no button row, but their click lines read options left empty.
   - `pinButtonRowLocked` sets `@lym_orch_dir` and `@lym_button_dir` only when `spec.Entries` is non-empty (`buttonrow.go:180-186`, `composeButtonRowLocked:97-102`). It also leaves them empty on a failed button context or shell resolve.
   - The autonomy click then runs `cd &gt;/dev/null 2&gt;&amp;1 || exit 0` with an empty word. POSIX `cd` with no argument goes to `$HOME` and succeeds, so `beam autonomy-step` runs in `$HOME` and fails as "no lym worktree". Under pwsh the line exits silently.
   - The Slack toggle click does `cd #{@lym_button_dir}` the same way, so the click is refused.
   - Before this change both toggles were hidden in that case, because the `#()` jobs got an empty `--dir`. Now a drawn toggle cannot be clicked.
   - Evidence: `panebin.go:247,299`, `shell/posix.go:113`.

3. **MEDIUM · design · `internal/reedcli/watchdog.go:962` (`roster.enter`) with `barpush.go:663-688`.** A newly entered session joins the roster but does not wake the push.
   - Its first fields wait out the current backed-off cadence, up to `barPushCeiling` (30 s), after a discovery cycle that can itself take up to 60 s.
   - Meanwhile a fresh prime or beam session draws no slack or autonomy toggle, and away is drawn unlit even when presence is slack.
   - The old `#()` jobs drew within a redraw.
   - Evidence: `barpush.go:666-680`, which wakes only on ctx, the signal or the timer.

4. **LOW · design · `internal/reedcli/watchdog.go:891-894`.** A transient `geom.Buttons()` failure leaves the session without orch toggles for as long as the daemon watches it.
   - Example failure: the board or origin record being unreadable at that moment.
   - The place is read only at entry. Before, each attach re-pinned `@lym_orch_dir`.
   - The failure is logged at Debug only.
   - Evidence: `hubgeom/buttons.go:27-30` (`pairIsBeam` error), `enterSession` reads it once.

I created no throwaway repositories.

Tool calls:
1. Read `panebin.go` 225-300, `shell` `ChangeDirToWord`/`OrElse`, and `buttonrow.go` 80-110. My context lacked the click lines' directory handling and when the orch and button directory options are left empty.

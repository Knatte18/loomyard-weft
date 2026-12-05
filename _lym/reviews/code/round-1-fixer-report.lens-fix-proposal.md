```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1, F2 and F3 proposals the fixer carried out as proposed.

**Findings**

1. LOW — `internal/orchengine/restart.go`, the `if next.Strand == st.Strand` branch in `strandNotLive` (F2).
   - Summary: the strand comparison catches a removed strand but not a replaced one, so a dropped relaunch of a replaced strand is still logged as a relaunch.
   - Evidence: `restartForWatcher` (`internal/orchcli/watch.go`, the branch `!listed || persisted.Strand != asked.Strand`) returns `persisted, nil` for both cases.
   - Removed case: the persisted strand still equals the asked one, so `next.Strand == st.Strand` and the new "dropped" log fires.
   - Replaced case: another caller, such as `lym beam start` or another relaunch, saved a new strand under `start.lock`, so `persisted.Strand != asked.Strand`. `next.Strand != st.Strand`, and the watcher logs "ended in its pane and is relaunched from its last handoff", with the other caller's strand as the new one. Nothing was launched by this watcher, so the review's premise ("replaced or removed") is only half resolved.
   - The reviewer's claim that "a real relaunch saves a new strand through `ResetForFreshLaunch`, so the strand comparison tells the two apart" does not hold for the replaced case: a replacement by another caller also changes the strand.
   - Impact: a log line only; the next tick follows the persisted strand either way, so the outcome is right. No restart-test row drives the dropped case, so nothing pins this either way.

2. F1 and F3: no findings.
   - F1: the new row's `stops` assertion reads `st.Strand` from the state before `Tick`, as proposed. Its red-check fails without `ownerTick`. The row sets no `End`, and `ownerTick` skips a nil `End`, so the proposal holds.
   - F3: the prime row's empty want list is still covered by the separate no-"lym beam stop" check, and the beam row fails with the slug unfilled, as the red-check showed.

No throwaway repositories created.

**Tool calls**
1. Read `restartForWatcher` in `internal/orchcli/watch.go` and `ResetForFreshLaunch` in `internal/orchengine/state.go`: my context held neither the drop branch's persisted-strand condition nor how a relaunch changes the strand.

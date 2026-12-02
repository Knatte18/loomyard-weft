```yaml
lens: fix-code-correctness
outcome: reported
```

Task: lens fix-code-correctness over the fixer's changes (`runstall.go`, `severe.go`, `runnotice.go`, `loop.go`, `beamcli/dobbydeps.go` and the tests).

no findings

What I traced:
- **`readRunningStalls`, idle branch:** when the child, pause, driver, agents or agent-end read fails, `unreadQuiet[slug]` is set. `keep(stallKindIdle)` then re-adds the recorded stall and marks idle unread, and `severeRun` skips the chase. A recovered read finds the same key (`idleSince.Unix()`), so it is carried over and not chased twice.
- **Gate failure paths:** a failed task-worktree read, and a failed holders read (`holdsRead` false), both go through `keep(stallKindGate)`, so a kept stall with an empty detail is never chased.
- **Unread-kind skip in `severeRun`:** it also delays a Full-autonomy post by one tick on a failed read. A kept stall, chased or not, is never wrongly dropped. This is acceptable and not a defect.
- **`unreadQuiet` map:** it is initialised in `runNotices`. Its only writers are `runNotice` and `noticeCondition`, which `runNotices` alone calls, so no nil-map write is reachable. `restartDobby` builds a daemon with a nil map, but reads of a nil map are safe.
- **Signature changes:** `readRunningStalls`, `overrunBound`, `timingMedians` and the `TimingMedians` seam gained a `ctx`. The callers are `severeRun`, `beamcli/severeDeps` and the `runstall_test.go` fake. No other caller of `timingMedians` or `TimingMedians` exists.
- **Added tests against the red-check:** the gate, verify and overrun sleep rows, the overrun pause row, the sight rows, the other-worktree row, the idle and gate failed-read rows, and the Full-autonomy Slack row each failed with their break in place. The battencli recipe, session-zero and absent-worktree rows also failed with their breaks in place.

Not a finding: `runNotices` leaves `unreadQuiet` empty on a tick where its own state read fails. Severe reads the same state record on that tick and also returns early, so the gap does not cause a bad chase.

Throwaway repositories created: none.

Tool calls made: none. My context already held every file I needed in its changed form.

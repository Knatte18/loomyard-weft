```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds or fixes, find the test that would fail if it broke, and flag narrow tests.

**Per critical behaviour, the test that pins it**

- **A halt is recorded once, across later ticks and a dobby restart, with its settle stamp.** Pinned by `TestRecordEvents_DobbyActs/AnOperatorHaltIsReadOnceAndPosted` (`internal/dobbyengine/events_test.go:48-58`). It checks the exact halt `What`, and the sorted kinds catch a second halt.
- **The dobby records a run start, a severe post, an intake start and conclusion, and a triage line, each with an empty actor.** Pinned by `TestRecordEvents_DobbyActs`, the rows at `events_test.go:37-74`, plus the actor check at `:193`.
- **The dobby wiring fills the dobby's name as actor.** No test. This is not critical: a wrong actor loses no data and corrupts no run state, so it is no finding.
- **A Slack relay post names its board entry from its opening words.** `TestOpeningSlug` (`internal/creelengine/slackpost_test.go:20-27`) is meant to pin this, but it misses the real line format. See F1.
- **Each appended settle record reaches `Deps.RecordSettlement` once, after the append.** Pinned by the assertion added to `TestGoDriver_BoundedRowsSettleOnceThenHandBack` (`internal/sheddriver/lymsettle_test.go:135-142`). The hand-over path through `recordSettle` (`drive.go:616`) shares the same helper, so it needs no row of its own.
- **A built lym's board upsert with a why, a config set with `--why` and a `decision add` each record one event with actor, why and entry, and a run's row status write records none.** Pinned by `TestHubEvents_WritingVerbsRecordOneEventEach` (`internal/loomcli/hubevents_integration_test.go:376-476`). This is the acceptance criterion's tier1 test.
- **The pidfd EINVAL fix: a peer that was already reaped is refused as exited.** Pinned by the existing `TestDaemon_PeerGone/ARequestFromAPeerThatExitedAndWasReapedIsRefused` (`internal/creelengine/peer_linux_test.go:94-130`). On a kernel that answers EINVAL, that row fails without the fix.
- **A rolled-back or aborted config write records nothing, and each changed key gets one event.** No direct test. `configengine.ChangedKeys` is pinned by `TestChangedKeys`, but `ConfigChangeDrafts` and the configcli rollback paths are not. This is not critical (a wrong extra event loses no data), so it is no finding.
- **hubreconcile records its rewrites per key, with `hubreconcile` as actor.** Covered only loosely, by the seeded-events check in `TestHubEvents_WritingVerbsRecordOneEventEach` (`hubevents_integration_test.go:397-404`), which passes on zero events. This is not critical, so it is no finding.
- **The settle events of circling, decision replace, resume, goto, the tender hold and its lift, and batten cancel.** No test. These are not critical, so they are no finding.
- **A why is stored as one line.** No test. This is not critical, so it is no finding.

**Findings**

F1
- severity: MEDIUM
- class: design
- location: `internal/creelengine/slackpost_test.go:22-24`
- summary: `TestOpeningSlug`'s rows give a bare slug followed by a space, as in `[operator] held fix-login waits for you`. The lines lym and the orch send put a colon after the slug: `[operator] held <slug>:`, `split ready <slug>:`, `merge ready <slug>:`, and `severe halt <slug>:` when no key follows.
  - `openingSlug` returns `fix-login:` for those lines. The table therefore passes while the event names a wrong entry.
  - The event record's entry field has no test that catches this break.
  - The fix is to add rows in the real colon form, with the bare slug as the expected value.
- evidence: `contracts/orchrole/role-autonomy.md:68,183,209,220`; `internal/creelengine/slackpost.go:61-63`, which returns `rest[len(phrase)]` unstripped from `strings.Fields`.

No narrow tests the diff adds could be merged into a broad one. The new tests are tables, and the integration test is the one the acceptance criterion asks for.

Throwaway repositories created: none.

Tool calls:
1. A grep for event tests, the peer reap test, `ConfigChangeDrafts` and `openingSlug` tests: my context had no test files beyond the diff.
2. A read of `peer_linux_test.go:85-140` and the event test names: I needed to confirm the reaped-peer row pins the EINVAL fix.

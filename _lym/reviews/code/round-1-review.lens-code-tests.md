```yaml
lens: code-tests
outcome: reported
```

Restating the task: the code-tests lens, which maps each behaviour the diff adds to the test row that would fail if that behaviour broke.

**Per behaviour, the test that pins it**

- `watchDeadline` is called from the `Wait` loop and fires once the deadline is `Lead` away: pinned by `TestWait_DeadlineNotice`, row "both warnings go out once, at the first tick the deadline is the lead away" (`wantAt: 4m`, `wantLeft: 1m`).
- A lead longer than the time left warns at the first tick: pinned by row "a lead longer than the time left warns at the first tick".
- A zero lead turns the warning off: pinned by row "a zero lead warns neither".
- A runner with no notifier skips the notice but still types the line: pinned by row "a runner with no notifier still types the line".
- The parent gets one notice, not one per tick (`watch.noticed`): pinned by `len(notices) != tt.wantNotices`.
- The parent notice's wording: it opens `Shuttle notice:`, is one line, and holds the strand name, the limit, the time left and `raise &lt;key&gt;`. Pinned by the `strings.Contains` checks in `deadline_test.go`.
- The typed line goes out once and names the time left: pinned by the `typed`/`wantTyped` count and the prefix check.
- `watch.typed` stops further typing once a line landed: pinned, because without it the 30s retry would type again and push `typed` past 1.
- The warning changes no outcome: pinned by `result.Outcome != OutcomeTimeout`.
- A line the session did not take is retried (`sendWithin` error, then `return` without setting `typed`): **none**. `fakeReed`'s last `CaptureQueue` entry sticks (`fakes_test.go:308-313`), so every row's first send lands.
- The 30s spacing between attempts (`deadlineLineRetry`, the `lastTry` check): **none**. No row has a failed attempt, so dropping the spacing check passes every row.
- A pause defers both warnings (`run.covered` early return): **none**. No row sets a pause record.
- No attempt once the deadline has passed (`left &lt;= 0`): **none**, and not reachable as a distinct observation, since the loop ends at the deadline.
- An empty `LimitKey` leaves out the raise sentence (`deadlineParentNotice`): **none**. Every row passes a non-empty `limitKey`.
- Strand-name fallback to the GUID (`cmp.Or`): **none**.
- A notifier error is logged only and does not end the run: **none**.
- The `deadlineWatch{}` reset on each `Wait`: **none**. No attach or second-`Wait` row exists.
- `seatSpec` gives the chair the table's `DeadlineNotice` and an advisor the zero value: pinned by `TestSeatPrompts_ValuesPromptsAndSpecs` (`prompt_test.go` diff L87-89).
- `DarnTable` sets `Lead` from `WriterTimeoutNoticeMin` and `LimitKey` to `darn.writer_timeout_min`: pinned by `TestDarnSpec` (`spec_test.go` diff L176-178).
- The template default is 15: pinned by `templateConfig` (`WriterTimeoutNoticeMin: 15`), which every template-seeded `TestLoadConfig` row compares against.
- 0 loads and turns the warning off: pinned by `TestLoadConfig` row "a zero writer_timeout_notice_min loads the warning off".
- A lead past the timeout loads: pinned by `TestLoadConfig` row "a writer_timeout_notice_min past writer_timeout_min loads".
- A negative lead is refused, naming the key in full: pinned by `TestLoadConfig` row "a negative writer_timeout_notice_min is refused".
- The key is classified `CategoryNone`, which leaves it open to the local layer: pinned by `TestModules_EveryTemplateKeyClassified` (`configreg_test.go` diff L10).

**Findings**

1. MEDIUM, design. Location: `internal/shuttleengine/deadline_test.go`, `TestWait_DeadlineNotice`.
   No row covers a deadline line the session does not take: no retry on a later tick and no 30s spacing (`deadlineLineRetry`, `deadline.go` diff L94-101).
   Every row's first send lands, because the last `CaptureQueue` entry sticks (`fakes_test.go:308-313`).
   Removing the `lastTry` spacing, or setting `typed` on a failed send, passes every row.
   Fix: add a row whose first capture never shows the line, for example a capture or status queue that leaves the session busy or the send unlanded. Assert that the line is typed again only after 30s and lands on a later tick.

2. MEDIUM, design. Location: `internal/shuttleengine/deadline_test.go`, `TestWait_DeadlineNotice`.
   No row covers the pause deferral (`run.covered` early return, `deadline.go` diff L70). The change description and commit message both claim it: "A pause defers both".
   Fix: add a row with a pause record covering the strand through the lead window. Assert that no notice or line goes out while it is covered and that both go out with the moved time left once it lifts.

3. LOW, design. Location: `internal/shuttleengine/deadline.go`, `deadlineParentNotice`.
   The empty-`LimitKey` branch, documented as "Empty names no key", has no row; every row passes `step.timeout_min`.
   Fix: add a `TestWait_DeadlineNotice` row with an empty `LimitKey` that asserts the notice holds no `raise` sentence.

4. LOW, design. Location: `internal/shuttleengine/wait.go:314-315`.
   The per-`Wait` reset `run.deadlineNotice = deadlineWatch{}` has no test. Nothing would fail if an attach kept or skipped the warning against its fresh deadline.
   Fix: add an attach row, or note that the reset is covered by construction.

5. NIT, design. Location: `internal/shuttleengine/deadline.go` diff L89-91.
   No row covers a notifier error. A notifier that fails would show whether the line is still typed and whether the outcome is unchanged.
   Fix: add a row whose notifier returns an error, asserting that the line is still typed and the outcome stays `OutcomeTimeout`.

**Tool calls**
- Grepped `CaptureQueue` in `fakes_test.go` and `jumpStepClock` in `waiting_test.go`. I needed the fake's queue semantics, whether the last entry sticks, to decide whether any row exercises a failed send; my context did not hold those test fakes.

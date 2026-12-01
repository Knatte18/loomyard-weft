```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out as proposed (F2, F4, F7, F8, F11, F12, F13, F1/F5 in part).

Findings:

1. LOW — F8, `usageLimitWaitOpenEnd` in `internal/shuttleengine/usagelimitwait.go`.
   - Case: the proposal makes every unended wait count to the window's end. `HoldAtUsageLimit` also leaves a wait unended after a successful send when the end-of-wait write fails (F7). The next call re-sends, since the wait is unended and past its end. During that span the wait counts to the window's end.
   - A caller that extends its deadline by `UsageLimitWaitWithin` therefore also counts the time after the reset. That is the intended reading of "still running", so the premise holds.
   - Still, a run that finished its wait but whose record never got the end shows an ever-growing wait. The tackler, arbiter, dobby and gatefixer deadlines then never expire for that strand until the record is fixed.
   - This follows from F7 and F8 together; neither fix bounds it. The Warn log is the only signal.

2. LOW — F7, `HoldAtUsageLimit`.
   - Case: when `updateUsageLimitWaits` fails after the send, the function returns `true, nil` and the next call sends the resume line again.
   - The review marked "a repeated re-send is acceptable" as unverified. The fixer accepted it and documented it.
   - A second resume line goes into a session that already took up the turn. That session is typically mid-turn, so `Send` may fail busy and loop.
   - A turn start never ends this wait, because `HoldAtUsageLimit` does not read one. Combined with F8, the wait counts indefinitely.

3. LOW — F2, `FixPlanAwait` and `FixVerifyAwait`.
   - The fix adds `Starter: deps.Starter`. `gatefixer.Await` then holds a usage-limited fixer through `HoldAtUsageLimit`.
   - The fix-plan and fix-verify flows poll `Await` with `wait` values chosen by their callers. The caller's own timeout is `RecoveryTimeoutMin`, extended by the recorded wait.
   - The wait is recorded only through the hold, so the extension works. I saw no test that a webster `Await` reaches the hold.
   - The fixer added no websterengine test, which is acceptable for a scope finding. The wiring is unpinned, and a future dropped `Starter` field fails nothing.

4. LOW — F13, `_lym/landing/summary.md`.
   - The `**Blast radius:**` value was set to `agents`, and `lym loom validate-description` accepted it.
   - The summary's own "Design decisions" text still describes the change as shuttle-level. That is not wrong, only broader than the label.

5. LOW — F1, the test fixture.
   - `limitedPastTimeout` aligns the spawn and the clock to `time.Now()` because the real runner stamps waits with the wall clock. The rows use a margin of tens of minutes, so they are deterministic enough.
   - They are still wall-clock dependent, which the testing skill discourages. The reviewer's proposal to use the real runner makes this unavoidable unless the runner's clock becomes injectable from outside the package.
   - The fixer dropped the `TimeoutPastTheUsageLimitWaitIsDeadOnIt` row, since a landed send is not drivable over the shuttlefake reed. The ended-wait timeout arithmetic is no longer pinned in gatefixer.
   - The fixer's `Loosened-Check` trailer records the row's removal. The row's assertion that a timeout past an ended wait is dead has no gatefixer replacement.

No BLOCKING or MEDIUM findings.

Tool calls made: none. My context already held the diff, the test results and the review.

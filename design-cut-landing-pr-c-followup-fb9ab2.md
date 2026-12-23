# tmuxrec: remove the session-ends recording that no test outside the package plays

`cut-landing-pr-c-followup-fb9ab2` · Task · enhancement, testkit · starting · Worktree-Create

Depends on: [`away-for-auto-and-slack`](design-away-for-auto-and-slack.md)

Land after `cut-landing-pr-config`: until that run lands, `internal/landingshed/prreview_session_test.go` on the main branch still plays the `session-ends` recording.

The cut of the pull-request tests in `internal/landingshed` removed the last test outside `internal/testkit/tmuxrec` that plays the `session-ends` recording.
What is left is the `session-ends` scenario in `internal/testkit/tmuxrec/scenarios_test.go`, its recording `internal/testkit/tmuxrec/testdata/session-ends.json`, and the package's own tests that range over the scenarios.

The work: check that still no test outside the package plays the recording, then remove the scenario, the recording and any helper only that scenario uses, such as the `endProcess` and `wait` fields of `world` and `paneEndPolls`.
Keep them instead if a test is planned that needs a pane whose process ends by itself.

The run left it because its decision record limits the part to `internal/landingshed`.

The arbiter of run cut-landing-pr-config left this work outside the run when it ruled finding session-ends-recording-without-a-user of round 1 at Code-Bouncer: Accept the gap: the session-ends scenario and its recording stay in this run, since their removal lies outside the package the decision record gives this part.

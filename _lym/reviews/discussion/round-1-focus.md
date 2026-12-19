---
round: 1
focus:
  - "Deferred facts (D2, D5, D6, D7, Notes): which facts the design rests on are left for Plan or an implementer to find out? Check D6's `TestSmokeCrashRecovery` 'when it needs no LLM', D2's 'candidates the inventory found' with 'Plan maps the full set', and whether the method for enumerating every rule is enough to deliver the Goal's 'No rule is left untested'."
  - "D6 and D3, the tier1 window flow: do all the verbs it names (window, placement, retile, enter-session, end-pair-processes, OOM-notice mailbox) run end to end over a hub with no tmux server, and is what the replaced integration files prove still covered at a tier that can prove it? Check this against D4's hub start and the tier constraint."
  - "D7 deletion grounds against the test-economy rule and the code: for each test named as covered by a lower package or by a kept subtest, does that cover exist and assert the same behaviour? Is the critical list complete, and does 'a past fault that is critical' match the rule's 'broke before or guards something critical'?"
  - "D2 and the acceptance criterion on unchanged tmux call sequences: does the named `internal/testkit/tmuxrec` replay reach every verb whose decision is extracted? If not, what else shows the sequences are unchanged once the tests pinning them are deleted or folded (D5)?"
  - "D4 and D5 server sharing and `t.Parallel`: do the stated exceptions cover every subtest that changes or reads server-wide or process-wide state (server options, bindings, hooks, config, logs, environment)? Are the tmux behaviours this rests on pinned?"
  - "D8 figures: are before and after comparable (the `latest` values read on 2026-12-19 against one uncached run at the head, test lines at the merge base, host and farm)? Does the stated `tier_runs` match prove each command reached the measured package and tier, render included?"
  - "Scope against the other sections: do the guards, docs and comments that must stay true agree between Scope In, Constraints and Acceptance criteria (for example the `internal/webstercli/cli_tmux_test.go` comment and Scope's 'only' two packages), and do the reed `doc.go` files' cited tests all survive or get updated?"
---
Seed focus from a read of the decision record and support log only. No claim about the code was verified, and no entry states a verdict.

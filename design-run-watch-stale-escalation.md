# Run-watch forwards an escalation the arbiter already settled

`run-watch-stale-escalation` · Task · bug, dobby, arbiter · draft

Depends on: [`stall-watch-open-concerns`](design-stall-watch-open-concerns.md), [`board-triage-start-verb`](design-board-triage-start-verb.md), [`run-relay-split`](design-run-relay-split.md), [`autonomy-board-module`](design-autonomy-board-module.md), [`raddle-approval-twice-to-orch`](design-raddle-approval-twice-to-orch.md), [`account-cap-after-quota-reset`](design-account-cap-after-quota-reset.md), [`stencil-shared-code-rules`](design-stencil-shared-code-rules.md), [`dobby-pass-wave-followup-5af1cb`](design-dobby-pass-wave-followup-5af1cb.md), [`dobby-death-unnoticed`](design-dobby-death-unnoticed.md), [`landing-cpu-baseline-noise-stops`](design-landing-cpu-baseline-noise-stops.md), [`triage-line-undelivered`](design-triage-line-undelivered.md), [`beam-stop-strands-runs`](design-beam-stop-strands-runs.md), [`dobby-runs-in-process`](design-dobby-runs-in-process.md)

On 2026-12-18 the code review of `finalize-gate-reruns-same-head` escalated with cause `decision` at 11:23:02.
The run's arbiter accepted the round at 11:23:05 and the run went on to Describe.
The orch still got a `[run watch]` line, mail #9234, saying the run was halted and awaiting the parent at Code-Bouncer, and no line saying the arbiter had settled it.
The orch acted on that line and recorded a ruling on F3 that contradicted the arbiter's accept, then had to withdraw it.

Idea: before the autonomy module forwards a run-watch line naming an escalation, it reads the round's `round-<n>-circling-decision.md`.
When that file says `settled: true`, it forwards the arbiter's one settled line instead, or nothing.

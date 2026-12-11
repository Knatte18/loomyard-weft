## Goal

```markdown
Only the intake close, the intake import's close, Finalize's landing and lym selfreport create refuse inside a tent. Four writers attempt GitHub writes inside a tent with no tent check: PR-Review (internal/landingshed/prreview.go pushTask, findOrOpenPullRequest, Edit, SetDraft, closeIfOpen), lym beam pr, ready and pr close (internal/beamcli/pr.go), and pair teardown's pull-request close (internal/pairteardown/pullrequest.go). Their push fails at the github route, with a way forward that does not apply, and their REST calls bypass the github-api route. Each should refuse before its first GitHub write and name the host-shell step, as Finalize's halting refusal does. Task tent-github-writes left this out because its board entry delivers only the four refusals.

The arbiter of run tent-github-writes left this work outside the run when it ruled finding F2 of round 1 at Code-Bouncer: Option (a), narrow the claims. The fixer rewords docs/tenter-network.md: the "writes none" bullet, the "routes allow no GitHub write" line and "What tenting disables". After the change they claim only the four refusals, and they say that PR-Review's task push and pull-request writes, lym beam pr, lym beam ready, lym beam pr close and pair teardown's pull-request close are not refused inside a tent: the github route refuses their push, and their REST calls do not go through the github-api route. It also drops the blanket clause "a tent makes no GitHub write" from the doc comments that carry it (landingshed deps.go Tented, handback.go's tented HaltKind, boardcli doc.go, intake.go and intakestart.go). No new guard is built in this task.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

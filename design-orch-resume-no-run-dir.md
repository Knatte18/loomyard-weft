# Orch resume can lose its run directory

`orch-resume-no-run-dir` · Task · bug, orch · starting · Worktree-Create

Depends on: [`account-pick-admission`](design-account-pick-admission.md)

## Seen (2026-12-03)

`account-pick-admission`'s fixer, fixing finding F1 (a session resumed under auto names no run directory, and `Runner.start`'s orphan sweep can remove the recorded run directory before Prepare runs),
found the same resume-without-run-dir defect in `internal/orchcli/start.go` `resumeOrch`, outside that review's findings.

## Idea

Give the orch's resume the same fix F1 gets: resume names the run directory it reattaches to, and the orphan sweep keeps it.

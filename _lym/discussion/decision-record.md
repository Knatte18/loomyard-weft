## Goal

```markdown
## Seen (2026-12-02)

`septim-farm-trial`'s report (`docs/research/gate/septim-farm-trial-2026-12-02.md`, section "tmux-tier tests on the farm") shows tier2 failing in bulk on Septim's farm:
341 failed of 39 282 in one run (1 241.7 s), 253 of 39 041 in another, all real-tmux tests.
The messages are `no server running on <socket>`, `error connecting to <socket>` and `server exited unexpectedly`, for sockets under the runner's `TMPDIR` on the RAM root.
One `reedengine.test` sat idle for over 16 minutes.
The kernel log held `potentially unexpected fatal signal 6` and `11` for `sh` and `lymfarm` near the run's start,
which points at the runner's namespaces or syscall filter killing the tests' tmux servers.
The same tests pass on Neve.

## Operator decision (2026-12-02)

Diagnose it now, while Septim's farm is up, straight over SSH, and fix it in this run.

## Work

- Septim's WSL2 is reached as root with `ssh -p 2222 root@septim.lan`; the farm server `lymfarm` runs there and connects to Neve's listener.
- Reproduce one failing real-tmux test inside WSL2 the way the farm runner runs it: as `lymfarm-run`, in its namespaces, under its syscall filter, with its `HOME` and `TMPDIR`.
  Then without each of those in turn, to find which one kills the tmux server.
  Read the signal, `dmesg`, the filter's audit lines and `strace` of the tmux server.
- Fix the cause in lym (the farm runner, its filter, or the tmux setup the tests get) and add a test that pins it where a test can.
- Prove the fix with real-tmux tests on Septim.
- Never touch the farm's own tmux session `lymfarm` (socket `/tmp/tmux-0/default`), and never stop `lymfarm` without asking the parent.
- Run any sampler or long watch loop with `run_in_background`, bounded to what it watches; never block the session on one.

## Cap

- Diagnosis over SSH: as many short commands as the cause needs, with at most 20 runs of a single real-tmux test (one `-run` filter each) on Septim.
- Proof of the fix: at most 2 runs of one tmux-tier package on Septim, and 1 `lym gate test --tier 2` call naming that package and a filter.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-02): Diagnose and report only; change no lym code

Decision: This run tests things out on Septim over SSH and writes a report to docs/research/; it changes no code in LoomYard. The body's 'Fix the cause in lym', 'add a test that pins it' and 'Prove the fix' steps are dropped. The report names the cause found, the evidence, and the fix it proposes. The 20 single-test runs on Septim stay the cap; the 2 package runs and the gate call for proving a fix are dropped.

Rationale: The operator ruled it (2026-12-02): the task is an exploration that writes a report, as a darn docs run; a fix is a later task.

### Added after Discussion (parent, 2026-12-02): No bug fixed: this run diagnoses and reports only

Decision: The run adds the diagnosis report docs/research/gate/septim-farm-tmux-tier-2026-12-02.md and changes no code, so it fixes no bug and adds no test. The fix (the farm runner's base environment gets SHELL and LANG=C.UTF-8) and its test belong to a later task.

Rationale: The operator ruled the run diagnose-and-report only (2026-12-02), recorded as 'Diagnose and report only; change no lym code'.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - headline-overclaims-run-table (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

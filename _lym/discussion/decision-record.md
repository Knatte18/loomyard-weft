## Goal

```markdown
## Problem

`internal/fabricengine` spends most of its gate time in three non-parallel tenter tests:
HostMerge (about 50 s), HostGitRequest (about 27 s) and HostGit (about 5 s), measured on Neve on 2026-12-17.
Every git call in a host step runs under its own tenter start,
so a host step with many git calls pays the confinement start once per call.
Pruning the tests cannot pass that floor; the serial chain alone holds the package near 60 s.

## Change

Make one host step reuse one tenter confinement for all its git calls,
instead of starting tenter once per call.
The confinement's policy and what it allows stay as they are.

## Acceptance

- One host step starts tenter once, whatever its number of git calls.
- `internal/fabricengine` runs within 30 s on Neve, measured with one foreground
  `lym gate test --host local --tier 2 ./internal/fabricengine` before and one after; no repeats.
- Existing host-merge and host-git tests keep passing; extend them rather than adding narrow new ones.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-17): One runner per host step, with leftovers ended after each git

Decision: Run every confined git of a host step through one long-lived sh runner under tenter with the same host git policy. After each git the runner sends SIGKILL to -1 when it is PID 2 in tenter's own PID namespace, so no process a git leaves behind outlives that git, as today. Without the namespaces layer behaviour is unchanged. A test shows a leftover process started by one confined git is gone before the next git runs. The two foreground fabricengine measurement calls, before and after, are allowed.

Rationale: The entry keeps the confinement's policy and what it allows as they are; ending leftovers after each git keeps today's per-git lifetime, which is the narrower reading, while still starting tenter once per step.

### Added after Discussion (parent, 2026-12-17): One more after measurement

Decision: Allow one more foreground call of lym gate test --host local --tier 2 ./internal/fabricengine on bad4b2fc0 or later as the after figure; the failing after run does not count. No further repeats.

Rationale: The approved after run failed on two bugs since fixed, so it gives no after figure from a passing run.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class design, severity BLOCKING, open in rounds 2)
  - F2 (class decision, severity MEDIUM, open in rounds 2)
  - fabricengine-30s-after-figure-unmeasured (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-bf6f62 -->
- Ruled by arbiter on 2026-12-17, on finding F1, at round 1 at Code-Bouncer of run host-step-one-confinement: Fix it inside the one start, with neither of the finding's two options: in internal/gitexec/runner.go, Runner makes a fresh random secret for each shell start and writes it as the first line on the shell's stdin, before the ready line; the shell reads it into an unexported variable, never in argv, the environment or a file; every request line and every answer line carries it; the shell exits non-zero on a request line without it, before running any script, and the host treats an answer without it as a broken runner; extend the existing runner or host git test so that a git's child writing a forged answer to the shell's /proc fd 1, and one writing a forged request to its fd 0, each make the step fail; state in Runner's doc comment that the secret relies on the kernel refusing a git's child the shell's memory, as Yama's ptrace_scope of 1 or more does, and on tenter's PID namespace for the kill, and accept the gap on a host without either.
<!-- /lym:ruling arbiter-r1-bf6f62 -->

<!-- lym:ruling arbiter-r1-45e357 -->
- Ruled by arbiter on 2026-12-17, on finding F3, at round 1 at Code-Bouncer of run host-step-one-confinement: Accept the gap: the 30 s line stays without a passing after figure, no further measurement run is made, and the change description keeps its figures, labelled as coming from a failing run of earlier code.
<!-- /lym:ruling arbiter-r1-45e357 -->

<!-- lym:ruling parent-6d8e82 -->
- Ruled by parent on 2026-12-17, on finding F1: Take (b): run the stage adds (StageIntoIndex, StageUpdateIntoIndex, in stageThroughCopy and the records stage) through their own wrapped tenter start, so the end of that start marks the add's end; a stage step may start tenter twice, every other step once.
<!-- /lym:ruling parent-6d8e82 -->

<!-- lym:ruling parent-5b246e -->
- Ruled by parent on 2026-12-17, on finding F2: Take the first path: map a refused runner start under the freeze verb to tenting.HostGitRefusal in openHostGitAt and asRefusal, keyed on tenter's actual refusal text; no extra tenter start.
<!-- /lym:ruling parent-5b246e -->

<!-- lym:ruling parent-f751db -->
- Ruled by parent on 2026-12-17, on finding F3: Allow one foreground lym gate test --host local --tier 2 ./internal/fabricengine on the final head as the after figure, run once the review rounds are done; no other repeats.
<!-- /lym:ruling parent-f751db -->

<!-- lym:ruling arbiter-r2-80addc -->
- Ruled by arbiter on 2026-12-17, on finding F2, at round 2 at Code-Bouncer of run host-step-one-confinement: The parent's later ruling parent-f751db governs over arbiter-r1-45e357. After the review segment, the run's parent makes one foreground lym gate test --host local --tier 2 ./internal/fabricengine on the final head, and its figures replace the After column and the text in _lym/landing/summary.md that calls them a failing run of earlier code. Until that run is made, the summary keeps its present figures and labels.
<!-- /lym:ruling arbiter-r2-80addc -->

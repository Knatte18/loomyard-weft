## Goal

```markdown
Darn bundle of small bugs taken in from GitHub (operator, 2026-12-03: mix everything together for fewer runs).
Each part below is one issue; fix them one after the other.


## From issue #379

Imported from [issue #379](https://github.com/Knatte18/loomyard/issues/379).

## What happened

`lym gate test -C <dir>` refused to run when `<dir>` was a plain git worktree with no `_lym`.
A subagent working in such a worktree ran no tests, and the attempt had to be repeated.

## Why it is abnormal

Lym sessions are refused a raw `go test` run and are told to go through `lym gate test`.
In a plain git worktree that leaves no sanctioned way to run tests.

## What to do

Let `lym gate test` run in a plain git worktree of a repository lym knows.
If that is out of scope, make the refusal name the way to run the tests there.

Provenance: task `one-shot-comparison`, notes `Darn-Write.md`.


## From issue #380

Imported from [issue #380](https://github.com/Knatte18/loomyard/issues/380).

## What happened

`lym report landed` took minutes per call.
The agent gave up on the verb and read the run records straight from the archive tags with `git show`.

## Why it is abnormal

A read-only report that takes minutes pushes agents to bypass it and read lym's records by hand.

## What to do

Profile `lym report landed` and cut its time per call, for example by reading the archive tags in one batch or caching what landed runs cannot change.
The cause was not measured in the run.

Provenance: task `one-shot-comparison`, notes `Darn-Write.md`.


## From issue #382

Imported from [issue #382](https://github.com/Knatte18/loomyard/issues/382).

Import note: the issue names files under `.lym/`, which is deleted with its worktree, so only what the issue quotes of them reached the board: `.lym/drift/current/`.

Drift-Verify halted twice, blocked with anomaly `escalation-to-human`, because the judge-session guard flagged two records as changes the judge may not make:
`_lym/kept/asks/ask-1.report.yaml` and `_lym/kept/asks/asks.json`, both reported as added.

The halt text says each file was modified inside the judge session's window, "so by the judge session or a process working beside it".
The first halt: files modified 12:41:07Z, window 12:40:18Z to 12:41:13Z.
The second halt, after a re-step: files modified 12:42:41Z, window 12:40:18Z to 12:42:46Z.
The window start is identical in both, so the second step reused the first judge window.
Both halts name the same capture directory under `.lym/drift/current/`, and the run history shows `Drift-Verify / stuck` at 12:41:13Z.

Why this is abnormal:

- The added paths are lym's own `_lym/kept/asks` records, the ask store, not task files.
  A guard that attributes any record written during the window to the judge produces a halt whenever an ask is filed beside the judge.
  Nothing in the note shows the judge wrote them.
- The way forward asks the operator to delete the added paths and resume, which is manual work for a lym-internal write.
- The re-step hit the same halt at the same row, so a retry does not clear it.

What to do:

- Establish which process wrote `_lym/kept/asks/ask-1.report.yaml` and `asks.json` during the window.
- If lym's own ask machinery (a parent or sibling session filing an ask) wrote them, exclude `_lym/kept/asks` from the judge-change check, or attribute writes by writer instead of by time window.
- If the judge session wrote them, stop it from doing so.
- Make a re-step open a new judge window, so a stale window start does not span two attempts.

Provenance: task `frosk-open-rows-and-pumps-off`; notes `loom-halt.md`, `loom-halt-2.md`.


## From issue #378

Imported from [issue #378](https://github.com/Knatte18/loomyard/issues/378).

Import note: the issue names files under `.lym/`, which is deleted with its worktree, so only what the issue quotes of them reached the board: `.lym/config/beam.local.yaml`.

## Seen

A task's code worktree appeared while its run was at `starting · Worktree-Create`.
`lym config beam --layer local --set autonomy=false` and `lym config drift --layer local --set judge_interactive=false`, run in that worktree, both reported "edited local override".
About an hour later `.lym/config/beam.local.yaml` was gone and `judge_interactive` resolved to its default.
A `judge_ask_parent` local override, set later in the run, survived.
The run therefore kept autonomy on, so Drift-Verify's judge asked the parent and hit the guard in Knatte18/loomyard#373 twice.

## Workaround

Set a running task's local overrides only after its run has left Worktree-Create, and check them with `lym config --resolved <module>`.

## Expected

Worktree creation never removes a local override written in the worktree after it appears.
Failing that, `lym config --layer local` refuses while the worktree is still being created and says when to retry.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class scope, severity BLOCKING, open in rounds 2)
  - F5 (class decision, severity MEDIUM, open in rounds 2)
  - drift-resume-window-restart-unreachable (class design, severity MEDIUM, open in rounds 1, 2)
  - report-landed-speedup-unmeasured (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

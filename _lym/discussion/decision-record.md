## Goal

```markdown
A pair add still costs 37 git processes against a bar of 24. About 18 of them belong to the two pushes: the push, its transport children, the tracking-ref write with its reflog entry, and two upstream config writes each. Getting lower would mean making the tracking-ref and upstream-config writes of a first push in process, under git's remote-refs lock protocol. That needs PATTERN-gitrepo-client-boundary to allow such writes. A run with a closed scope cannot record that pattern change, so this ruling leaves the work outside the run.

The arbiter of run fixture-pair-add-cheap left this work outside the run when it ruled finding F2 of round 1 at Code-Bouncer: Accept one pair add at 37 git processes (from 49) as a gap against the at-most-half bar of 24; the bar assumed the push fold and probe drop that F3 and F4 show cannot be built.

## Scope



The run widens PATTERN-gitrepo-client-boundary to allow the first push's tracking-ref and upstream-config writes in process, under git's ref lock protocol, and records that pattern change in its decision record.

It measures a pair add's git processes before and after, and lands only if the writes keep git's own lock and reflog behaviour.
```

## Scope

## Decisions

### Added after Discussion (answerer, 2026-12-19): Git-dir ref and upstream-config writes may run in process under git's lock files

Decision: PATTERN-gitrepo-client-boundary is widened: a git-dir write in internal/gitrepo may run in process only where git would write the same bytes, under the lock file git takes for that file (<file>.lock, created exclusively and renamed over the file), with the reflog entry git would write, and through git wherever git could write otherwise. This covers a push's remote-tracking ref and a branch's new upstream section, beside the existing worktree registration. PATTERN.md's one-line entry and the pattern's background are updated in commit ed60ca784. For the measurement: take the before figure as the 37 git processes of one pair add the board entry states for base 09fd48822, so call (a) is not run and no checkout is provided. Run only call (b) on your worktree HEAD, once, in the foreground, as you gave it (lym gate test --tier 1 --host local --no-carry ./internal/fabricengine with its -run filter, -parallel 1 and the census flags), count the code-side git processes of the first Add, and say in your report that the before figure is reused from the earlier run and was not measured again.

Rationale: The board entry's Scope orders this pattern change and its recording in the decision record, and the decision record's Decisions section is still empty. The entry also states the before figure of 37, so the before and after measurement it asks for needs no checkout outside the run's worktree. It rests on: Scope: "The run widens PATTERN-gitrepo-client-boundary to allow the first push's tracking-ref and upstream-config writes in process, under git's ref lock protocol, and records that pattern change in its decision record." and "It measures a pair add's git processes before and after, and lands only if the writes keep git's own lock and reflog behaviour." Goal: "A pair add still costs 37 git processes against a bar of 24."

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class design, severity BLOCKING, open in rounds 2)
  - F2 (class decision, severity LOW, open in rounds 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r2-4c1482 -->
- Ruled by arbiter on 2026-12-19, on finding F2, at round 2 at Code-Bouncer of run fixture-pair-add-followup-603b7a: Accept the 31 git processes of the pushing pair add, against the reused 37 of the same add, as the measurement the record entry orders; the summary's figures stay as they are, the 19 of the non-pushing first Add included.
<!-- /lym:ruling arbiter-r2-4c1482 -->

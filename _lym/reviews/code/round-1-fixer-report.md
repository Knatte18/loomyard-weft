---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: The proposed sentence for the Run doc comment ran past the comment line-length limit, and the lint refused a break inside it, so it is two sentences there with the same meaning. runpusher/doc.go and PATTERN-pair-remote.md take the proposed text.
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

# Round 1 fixer-report

F7 is `decision`-class and stays with the parent, so this report leaves it out.

## Changes

- **F1**, `_lym/landing/summary.md`: the merge danger now reads `**Door:** one-way` and `**Blast radius:** dobby`.
  The board-sync bullet now says `beamcli` fills the step text into `PushSummaryDeps.BoardSync`, so `dobbyengine` imports no fabric package.
  `lym loom validate-description` passes.
  `_lym` is not committed by this round.
- **F2**, commit `57a080f48`: `PushSummaryDeps.BoardSync` holds the board's step, and `owedLine` names it only when it is set.
  `hubPushSummary` fills it from `fabriccore.PushStep`.
  The `fabriccore` and `fabriclayout` imports are gone from `pushsummary.go`, and so are their two lines in the seam allowlist, which restores the allowlist as it was at the review base.
  The summary harness sets the literal `` `lym board sync` from the prime worktree ``, so the existing assertion stands unchanged.
- **F3**, commit `edcdb3c38`: while `drivenDescribed` does not read, `countLandings` returns before it counts any fresh landing, so a later tick counts them.
  `countLandings`'s doc states this.
  The driven-beam subtest of `TestDescribeStep` now fails `DrivenBeams` on the landing tick, checks that no agent starts, then reads again and checks that `r1` is described.
  Red-checked: with the `ok` result discarded again, the subtest failed at `describe_test.go:633` with `agents started = 0; want 1`. The restore left `git diff` empty.
- **F4**, commit `20ea6c515`: `Run`'s doc, `runpusher/doc.go` and `PATTERN-pair-remote.md` now state that two reads in a row must find the binary replaced.
  Fixed differently in `run.go` only, for the reason in the frontmatter.
- **F5, F6**, commit `0fe938923`: the package doc names the Findings and Record seams of each beam, and names the board sync as the board line's way forward.

The tier0 gate over `internal/dobbyengine`, `internal/runpusher` and `internal/beamcli` passed: 1683 passed, 0 failed, 41 skipped.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-code-consistency, LOW: the change description still said the pusher returns once the binary has changed, which ignores the two-read rule. Fixed: `_lym/landing/summary.md` now says two reads in a row must find the binary changed. This is in `_lym`, so there is no commit.
- fix-code-consistency, LOW: the package doc's description-rewrite section did not say that unreadable driven beams hold the landing count. Fixed in commit `325f80241`.

## Disputed

None.

## Deferred

None.

## Rulings

None.

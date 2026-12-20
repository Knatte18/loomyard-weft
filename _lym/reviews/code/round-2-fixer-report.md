---
dispositions:
  - id: F1
    disposition: fixed
---

# Round 2 fixer report

## What changed

Commit `f6d3f71fb` restores the three checks and carries the two corrected `Loosened-Check:` trailers.

- `lymnet/farmserve/runner_integration_linux_test.go`: the `TestRunnerMode` subtest `TheInitReapsAnOrphanOfTheCommand` is back as removed.
- `lymnet/farmserve/findtoolchain_test.go`: new subtest `NoGoVersionAndNoGoOnPATH` after the table loop.
  `TestFindToolchain` is no longer parallel, since the subtest sets `PATH`.
- `lymnet/farmserve/serve_test.go`: new `TestRun` subtest `AStartIsRefusedWhileTheServerDrainsOrHasEnded`, covering a draining and an ended server.

F1's unverified point (each restored check fails once its code is broken) is now verified.
The three breaks were applied together and the three subtests run with `lym gate test --upto 1`; each ran and failed:

- `TheInitReapsAnOrphanOfTheCommand`: with `reapUntil` waiting on `pid` only, the output was `orphan=left`.
- `NoGoVersionAndNoGoOnPATH`: with the `LookPath` refusal skipped, a language was returned and the refusal was empty.
- `AStartIsRefusedWhileTheServerDrainsOrHasEnded`: with `join` returning nil for the refusal, both states failed.

The breaks were then restored, leaving `git status` and `git diff` empty.

Before the commit, `lym gate test --upto 1 ./lymnet/farmserve`, `lym gate test --guards ./lymnet/farmserve` and `lym loom lint-comments` passed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings, and no set left unchecked.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None reached this round. The arbiter ruling quoted in F1's `fix` was applied as the finding's proposal.

---
round: 2
ledger:
  - key: package-costs-measurement-missing
    rounds: [1]
    status: resolved
  - key: test-isolation-background-still-says-force-push
    rounds: [1]
    status: resolved
  - key: stageandcommit-doc-names-repo-precommit-hook
    rounds: [1]
    status: resolved
  - key: one-run-fetch-ignores-fetch-all
    rounds: [1]
    status: resolved
  - key: gc-off-pairs-repeated-literal-in-initquietbare
    rounds: [1]
    status: resolved
  - key: pusher-cleanup-in-binary-test-untraced
    rounds: [1]
    status: resolved
  - key: blast-radius-omits-fabric
    rounds: [1]
    status: resolved
---

Round 1 raised seven findings.
Round 2 found all seven resolved and raised nothing new.

- The change description now carries the package_costs before-and-after figures.
- `pattern/PATTERN-test-isolation.md` and the `StageAndCommit` doc comment now agree with the code.
- `fetchesInOneRun` now honours `fetch.all`, and the docs and test cover it.
- `initQuietBare` now ranges over `autoGCOffSettings`.
- The change description now says no change in the diff explains the added pusher cleanup.
- The review accepted the fixer's reasoning that the `git` blast radius already covers fabric.

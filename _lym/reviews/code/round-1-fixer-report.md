---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed single line passes the 120-character limit, so the doc comment says the same in two shorter sentences."
  - id: F4
    disposition: fixed-differently
    reason: "The proposed line is false for a first API-error turn end: at apiErrorRetryBackoff the run only reads the usage limit (internal/shuttleengine/apierrorretry.go, boundAPIErrorStall), and it acts on a stall with no limit only after apiErrorStallBound. It also passes the 120-character limit."
---

# Round 1 fixer report

## Changes

- F1: an empty commit, `fee561189`, carries the proposed `Root-Cause:` trailer.
- F2 and F4, `bd7e3c42b`, in `internal/shuttleengine/apierrorretry.go`:
  - F2: the `stallResentAt` comment names the account switch as also ending the stall.
  - F4: the `apiErrorRetryBackoff` doc says the constant is how long an API-error turn end stands before a run with no `APIErrorRetries` first reads its usage limit, and how long it waits on a re-sent turn's new failure.
    The proposed text, "stands before a run with no APIErrorRetries acts on it", was not used.
- F3, `f157ae3f2`, in `internal/shuttleengine/accountrelaunch.go`: the `switchAccountAtLimit` doc covers a held turn and a turn stalled after an API error.

The changes are comments and one commit message; no test was added or changed, so no red check applies.
Each code commit followed a passing `lym gate test --guards ./internal/shuttleengine` and comment lint.
The empty F1 commit leaves the tree as the last gate run tested it, and no gate run followed it.

## Self-check

- `fix-code-correctness`: no findings.
- `fix-code-consistency`: no findings.
- `fix-proposal`: no findings.

## Disputed

## Deferred

## Rulings

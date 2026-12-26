---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed clause \"text by someone else that a lym verb hands on\" also covers a task body, decision records and the parent orch's mail, so the fragment says \"a stranger's text that a lym verb hands on, such as an issue or a comment\". The rest is as proposed."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The finding says to refuse as before at zero. A review filed by branch name has number zero and never runs PR-Review, so the old way forward could not be carried out there; the refusal now also tells a branch review to go to the operator. The rest is as proposed."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

# Fixer report, code review round 1

## What changed

- F1: the intake prompt points at the `## Text from outside` section and restates nothing.
- F2, F6: the outside-text fragment lists pull requests and CI logs, marks a stranger's text that a `lym` verb hands on,
  says how trusted GitHub text and the operator's word count, and goes into the brief of a fresh subagent.
- F3: the publish guard follows a backslash line continuation, between words and in the scan for a comment word.
  The read-only `lym config` pattern shares the argument pattern, so it follows the continuation too.
- F4: the PR-Review prompt and `pr-comments --help` say that the session's own and `lym`'s comments stand in `trusted`
  and that quoted words are data.
- F5: `pr-comments` reads the task's `review_pull_request` when the run has no record, prints `number`,
  and leaves `url` out in that case.
  The steer, the help and `internal/loomcli/doc.go` say so.
  Read for the unverified fact: a review task's pull request is read from the origin's repository (`OriginHeads` in `internal/reviewtask/head.go`).
- F7: `docs/security.md` names what stays open: `lym shuttle run` prompts, sessions without the guard and quoted words.
- F8: a pending review is left out.
  That GitHub lists the caller's pending review was not run against GitHub; the skip holds either way.
- F9: a line comment carries `in_reply_to`, and `original_line` when its line is gone.
- F10: the spec, the `lym config` refusal, the code comments, the `vet-issue` step text and `docs/overview.md` name the pull request effect.
- F11: the three comments on the publish guard name the refused comment reads.

## Red checks

- F3: with the continuation pattern broken, the four denied continued-line rows of `TestRows_PatternsDenyAndAllow` (tier 1) failed.
  The allowed `--json title` row passes either way, as an allow row does.
  The rows cover both shell `-c` scopes, which the finding named as unverified.
- F8: without the pending skip, `TestClient_Calls/SortedCommentsTrustOnlyTheTokenAndTheTrustedLogins` (tier 0) failed on the draft under `Trusted`.
- F9: without the `InReplyTo` fill, the same test failed on `InReplyTo`.
  No test covers `original_line`.

## Self-check

- fix-proposal, BLOCKING, the `lym`-verb clause was too wide: fixed (commit for F2).
- fix-proposal, MEDIUM, a branch review is told to wait for PR-Review: fixed with the reworded refusal; finding the branch's open pull request was not added.
- fix-code-correctness, MEDIUM, the same refusal: merged with the line above, fixed.
- fix-code-consistency, LOW, the `vet-issue` step text and its `docs/overview.md` row: fixed.
- fix-code-consistency, LOW, the intake sentence in `docs/overview.md`: fixed.
- fix-code-consistency, LOW, the `Short` help of `pr-comments`: fixed.

All three forks reported.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.

## Goal

```markdown
The operator refused this risk on 2026-12-26: it is to be closed, not accepted.

## Seen

The secret check before a push reads file names, never content (`internal/fabriccore/secretpush.go`).
A token or a private key in a file of any other name is pushed, a run's records included, and a records repository may be public.
A raw `git push` passes no secret check at all, and two sessions are exempt from the guard that refuses it:
the orch's, and that of a `lym shuttle run` that an orch or the operator starts.

## Idea

- Read the content of the lines each unpushed commit adds, in the same check, and refuse a push that holds a known form of secret,
  such as a private key block or a GitHub, Slack or Anthropic token.
  Keep to forms that are certain, since a false refusal stops a run.
- The refusal names the commit, the file, the line and the form, and never prints the secret.
- A fixture that only looks like a secret has a way through that the repository records.
- Give the orch and the exempt sessions a way to push that passes the check, or run the check on their raw push too.

The operator does not like git commit hooks, so use none.

`docs/security.md` lists this risk under Open risks: rewrite its item to what is left once this lands.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - broadsync-hand-push-assertion-cannot-fail (class consistency, severity MEDIUM, open in rounds 1)
  - handover-prime-refusal-skips-pair-push (class design, severity MEDIUM, open in rounds 1)
  - outside-hub-refusal-names-ineffective-fixture-key (class design, severity MEDIUM, open in rounds 1)
  - records-board-refusal-way-forward-not-actionable (class design, severity MEDIUM, open in rounds 1)
  - refused-records-tag-blocks-remote-teardown (class design, severity MEDIUM, open in rounds 1)
  - token-patterns-miss-current-github-slack-formats (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

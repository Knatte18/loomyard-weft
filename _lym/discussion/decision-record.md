## Goal

```markdown
The operator refused this risk on 2026-12-26: it is to be closed, not accepted.

## Seen

In a WSL distribution with no Tailscale of its own, every connection through the Windows port proxy comes from the host's address,
so lym cannot tell who connects.
An unknown caller gets no link, but one that completes a proof leaves one key file per name it gives, past the peer cap.
Nothing bounds the number of files (The WSL bound in `pattern/PATTERN-peer-join.md`).

## Idea

- Keep no key file for a caller the peer record does not hold, or bound their number and drop the oldest unlearned one first.
  A known peer's key file is never dropped.
- A test makes more unknown callers than the bound and sees that a known peer still links.

What the answering greeting tells an unknown caller is part of the same item in `docs/security.md`:
say in the change description whether it can be cut without breaking a join.

`docs/security.md` lists this risk under Open risks: rewrite its item to what is left once this lands, and the rule in the pattern file with it.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - copypeerkey-lock-order-deadlock (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

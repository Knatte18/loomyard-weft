## Goal

```markdown
## Seen

A tented session that renews its token in memory but cannot save it may already have rotated the refresh token stored in `.credentials.json`.
Then only an operator `/login` recovers the account.
The tented-token-expiry-restart run renews only after an authentication failure (decision by parent, 2026-12-11).

That run renews an expired login by running Claude Code from the process that waits on the run.
When that process runs inside a tent, as a loom-driven producer run does, the renewal cannot store a token,
so such a run gets only the detection and the one notice naming `lym claude login` (ruling by parent, 2026-12-11).

## Operator decision (2026-12-11)

Renew ahead of expiry, and show the operator how long each account has before it needs a new login,
so the operator logs in before it runs out.

## The change

- When a tented session's access token is within about 15 minutes of `claudeAiOauth.expiresAt` and the session is idle,
  lym renews it outside the tent through Claude Code and resumes the session, as the tenting-switch restart does.
- A process outside every tent, such as the hub dobby, runs the renewal for a run whose waiting process is tented,
  both for the ahead-of-expiry renewal and for the renewal after an authentication failure.
- Each registered account's `.credentials.json` holds `claudeAiOauth.refreshTokenExpiresAt`, the moment the account needs a new `/login`.
  Show the time left until then, per account letter:
  - in `lym claude account` output;
  - in the Bolt README's Settings section, beside the account settings;
  - as one notice to the orch, which tells the operator, when an account has less than two days left,
    naming `lym claude login` for that account.
- A credentials file that does not read or lacks the field shows as unknown, never as expired.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F11 (class decision, severity LOW, open in rounds 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-53dc8a -->
- Ruled by arbiter on 2026-12-11, on finding F2, at round 1 at Code-Bouncer of run tented-token-renew-ahead: Keep loginRenewAhead at the 15 minutes the board entry names, and accept that Claude Code's refresh margin for \`claude auth status\` is unverified; the summary keeps it under To check by hand, and the fixer changes no code for it.
  Follow-up work outside the run, filed as the board note tented-token-ren-followup-53dc8a (Verify claude auth status renews a token 15 minutes before expiry).
<!-- /lym:ruling arbiter-r1-53dc8a -->

<!-- lym:ruling parent-18ad1e -->
- Ruled by parent on 2026-12-11, on finding F2: Accept as built with the 15-minute lead. Whether claude auth status refreshes a token still valid inside 15 minutes cannot be checked from the branch; a follow-up note verifies it on a real account and tunes loginRenewAhead to the margin Claude Code honours. Until then the cost is a cheap spawn every 30-60 s near expiry, and the existing failed-login restart still covers the rotation case.
<!-- /lym:ruling parent-18ad1e -->

<!-- lym:ruling arbiter-r2-4f3276 -->
- Ruled by arbiter on 2026-12-11, on finding F11, at round 2 at Code-Bouncer of run tented-token-renew-ahead: Accept as built with loginRenewAhead at the 15 minutes the board entry names; the unverified refresh margin of \`claude auth status\` stays under To check by hand and under the existing follow-up note tented-token-ren-followup-53dc8a, and the fixer changes no code for it.
<!-- /lym:ruling arbiter-r2-4f3276 -->

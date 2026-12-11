## Goal

```markdown
A Claude session outlives its access token.
lym never renews a token, since only Claude Code renews it (`internal/shuttleengine/claudeengine/selfreading.go`),
and since e6a21ef9b a launch is refused when its tent can write the account's `.credentials.json`.
A tented session therefore cannot store a renewed token, and nothing in lym handles the expiry.

## Idea

Detect a tented session whose token expired or whose renewal failed,
renew the login outside the tent, and restart the session with its conversation resumed,
the way the tenting switch restart does (`internal/shuttleengine/tentingrestart.go`).
A session that is not tented keeps renewing its own token as today.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-11): Renewal runs Claude Code outside the tent; lym never makes the token grant

Decision: Option A: lym renews by running Claude Code itself outside the tent on the account's config dir, a short non-agent command, and Claude Code stays the only renewer. Option B, lym making the OAuth refresh-token grant and writing .credentials.json, is rejected. Renewal is reactive only: on a tented session's StopFailure whose error is an authentication failure, renew outside the tent and resume the session. No ahead-of-time renewal near expiresAt in this run. When renewal fails, the session is not restarted and the orch gets one notice naming lym claude login <account>. Untented sessions are left alone. If the chosen command cannot be shown to renew, the run still lands the detection and the notice, and says so in its change description.

Rationale: The entry's body states that lym never renews a token, since only Claude Code renews it; B would overturn that and pin more Claude Code internals. Ahead-of-time renewal widens the run past the entry, which names detecting an expired token or a failed renewal; it can follow as a note of its own.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - tented-waiter-has-no-renewal-route (class consistency, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-260d78 -->
- Ruled by arbiter on 2026-12-11, on finding F2, at round 1 at Code-Bouncer of run tented-token-expiry-restart: Accept the gap (option a). A run whose waiting process is inside a tent, such as a loom-driven producer run, gets the detection and the one notice and is never renewed. This is the record's not-renewed path. The fixer adds a Design decisions bullet to the change description that says so.
  Follow-up work outside the run, filed as the board note tented-token-exp-followup-260d78 (Renew a failed login for runs waited on from inside a tent).
<!-- /lym:ruling arbiter-r1-260d78 -->

<!-- lym:ruling parent-d05b1e -->
- Ruled by parent on 2026-12-11, on finding F2: accept the gap: a run waited on from inside a tent gets the detection and the one notice, never a renewal; add the Design decisions bullet to the landing summary
  Follow-up work outside the run, filed as the board note tented-renew-host-route: Renew a tented waiter run login from outside every tent.
<!-- /lym:ruling parent-d05b1e -->

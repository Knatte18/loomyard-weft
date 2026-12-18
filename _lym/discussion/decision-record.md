## Goal

```markdown
## Aim

A farm machine and the machines linked to it run overnight under full autonomy with no one watching.
A new lym on the farm must never strand it until the operator runs the peer setup script by hand.

## What holds today

The calling machine reaches the farm over SSH, but the login's forced command is the farm's own `lym`
(`lymnet/peerengine/linkline.go`), and a new release reaches the farm through that same `lym`.
A `lym` there that starts but cannot serve, or cannot take the next release, leaves no way in:
the fix the caller pushes next goes through the broken binary.
`PATTERN-lym-release`'s probe catches only a `lym` that fails to start.

## What to build

The calling machine drives the update, not the farm:

- The farm's login gets one path that runs no `lym`: a small root-owned script, written by the peer setup script,
  that takes a binary on stdin from the paired caller's key, checks it against the release signature the farm trusts,
  installs it beside the old one and swaps it in.
- On a deploy, the caller copies its verified release over that path, starts the farm server on it,
  and checks that the server serves within a bounded time: it starts, accepts the caller's peer link and reports its release.
- When the check fails, the caller copies back the release the farm ran before, which it keeps, and starts the server on it.
  It posts the failed release and the swap back to its hub's orch as a status line,
  and pushes no release older than or equal to the failed one to that farm again.
- The path takes only a release the farm's trusted key signed and runs nothing else,
  so it grants no more than the login already does.
- `docs/gate-farm.md` and `PATTERN-lym-release` describe the caller-driven update and the swap back.

## Tests

Extend the existing broad swap tests in `internal/farmlive`,
`TestAFarmSwapsOnlyToAVerifiedNewerReleaseAndCarriesItOn` and `TestAProbedReleaseIsInstalled`,
with a release whose server starts but fails the caller's check, and one that is unsigned.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 2)
  - first-release-falls-back-to-link-push (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-73d2f5 -->
- Ruled by arbiter on 2026-12-18, on finding F4, at round 1 at Code-Bouncer of run farm-release-swap-back: Option (a): keep the link push for a caller that keeps no release yet, guarded by the farm-side probe and restore and already described in docs/gate-farm.md; keepServed keeps the farm's running release whenever the caller holds it, and option (b) needs an offer the farm never sends to a newer caller.
  Follow-up work outside the run, filed as the board note farm-release-swa-followup-73d2f5 (Keep a farm's running release the caller does not hold).
<!-- /lym:ruling arbiter-r1-73d2f5 -->

<!-- lym:ruling arbiter-r2-f904fd -->
- Ruled by arbiter on 2026-12-18, on finding F1, at round 2 at Code-Bouncer of run farm-release-swap-back: Option (a), as ruling arbiter-r1-73d2f5 reads: keep the link push for a caller that keeps no release yet, guarded by the farm-side probe and restore and described in docs/gate-farm.md; the work to keep a farm's running release the caller does not hold is the already-filed board note farm-release-swa-followup-73d2f5.
<!-- /lym:ruling arbiter-r2-f904fd -->

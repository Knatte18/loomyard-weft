## Goal

```markdown
## Seen

The agent policy grants a tent write access to the records store's git directories (bolt-git-objects, bolt-git-refs, bolt-git-logs) so tented `lym` verbs can commit and pull there.

## Idea

Once every records write goes through creel's broker, drop the three grants from the agent policy and from tenter's test data, and add the three directories to the tent check's write probes.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-15): tenter's copy of the agent policy changes in tenter, then go.mod bumps

Decision: The orch asked ten:orch (creel #8312) to drop the three Bolt git grants from tenter's cli/testdata/lym-agent/grants.yaml and tag a release. The run edits nothing in the tenter repository; once the orch mails the version, the run bumps tenter in go.mod and go.sum to it, and the parity test passes as it stands.

Rationale: tenter's repository belongs to its own hub; the parity test is right to fail until both copies match.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 1)
  - tenter-pin-untagged-pseudo-version (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-2f1343 -->
- Ruled by arbiter on 2026-12-15, on finding F1, at round 1 at Code-Bouncer of run tent-drop-bolt-git-grants: Keep the pin v0.7.1-0.20261215110401-37bce16a5b99. It is the version the orch mailed the run (creel #8404: pin tenter commit 37bce16, a later task moves to v0.8.0), so it meets the record's decision. The v0.8.0 bump belongs to tent-login-outside-session.
<!-- /lym:ruling arbiter-r1-2f1343 -->

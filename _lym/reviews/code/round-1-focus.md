---
round: 1
focus:
  - "internal/gatecli/scope.go narrowDiffOnlyTiers: the call's scope keeps form `all` and `whole: true` while one tier takes a narrower or empty share. Trace every consumer of the scope (green record and carry/reuse, run record and summary line, skip lists, farm path, anything reading `sc.whole` or `sc.modules` instead of `forTier`) and settle whether a narrowed diff_only run can be recorded, reported or reused as a whole run."
  - "internal/gatecli narrowDiffOnlyTiers: how does a narrowed or empty share behave for a diff_only tier whose command holds no {targets}/{test_targets}, whose targets hold no package with a test of the tier, that is carry: false, that is covered by or covers another listed tier, or under --no-carry, --upto and --tier? Settle whether any of these runs the tier whole, runs nothing silently, or fails."
  - "internal/gatecli narrowDiffOnlyTiers and the guard step: with and without --tier0-base, settle whether guard tests or `//lym:watch` skips of the narrowed tier, or of the other listed tiers, are lost, doubled or wrongly applied once only the diff_only tier's share is replaced."
  - "internal/gatecli narrowDiffOnlyTiers error and fallback paths (no parent branch, unreadable merge base, derivation error, whole fallback, inert-only diff, dirty worktree): do code, doc comments, internal/gatecli/doc.go, internal/gateslot/template.yaml and the change description agree on what runs in each?"
  - "gate.tiers.<tier>.diff_only as a new setting: check that every place a tier key is declared, validated, listed, rendered or documented (hub config write and reconcile, key names, specs and docs naming tier keys or the set of tiers, the claim in internal/gatecli/keynames.go) accepts it and stays correct, and that anything enumerating tiers up to tier3 handles tier4."
  - "internal/prreview/review_realgithub_test.go against the record's added entry: does the test, in both the token and unauthenticated paths, run under the hermetic test environment without reading or writing real user state, fail naming PR #2 when the PR is closed, merged or its branch gone, and exercise the verb's checkout and review path rather than a test-only substitute for it?"
  - "pattern/PATTERN-test-speed.md and _lym/landing/summary.md: check each claim against the diff and the record, including what the lower tiers' GitHub stand-ins are, what `Finalize` runs given that the change ships no hub config, the verification claims, and the Merge danger door and blast radius."
---

Seed focus for round 1.
The answer key is the decision record alone: the board entry under `## Goal` plus the parent's added entry of 2026-12-03.

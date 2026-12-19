---
round: 3
focus:
  - "pattern/PATTERN-test-speed.md (upkeep carve-out, near line 219) and _lym/landing/summary.md (under Design decisions, near line 34): an arbiter ruling of 2026-12-19 reads \"Reword the upkeep carve-out in pattern/PATTERN-test-speed.md to say that this tier5 .NET test runs at a task key whose change touches a gate.tiers.tier5.watch_paths path, and that this is accepted because a farm change must be proved before it lands. Replace \"tier5 already keeps the test out of every task gate\" in _lym/landing/summary.md with that same account.\" Do both texts now carry that account, and is each statement in them true of when the test runs, including a call under --no-carry or carry: false?"
  - "tools/deploy/main.go (way-forward text printed when the release gate fails or is undeclared, near line 820) and internal/gateslot/keynames.go: does the message name the config key in full as PATTERN-config-key-names requires, rendered through the key-name helper from named constants, and does the printed line read correctly?"
---

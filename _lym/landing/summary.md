# PATTERN-test-speed: state why a refused RunGit call still bars tier0

A `tier0` test whose `gitexec.RunGit` call is refused before git starts spawns nothing,
yet the rule that bars `RunGit` by name in a `tier0` test file still forces it into `tier1`.
The rule stands, and `pattern/PATTERN-test-speed.md` now states why, beside it.

## What changed

- **`## tier0 tests spawn nothing` gives the reason for the bar.**
  The purity scan in `cmd/lym/tierpurity_test.go` reads source text, so it cannot tell a refused call from one that spawns.
  A test that relies on the refusal would start git at `tier0` unseen once the refusal stops working.
  Such a test belongs in `tier1`.

## Design decisions

- No code changes: the scan keeps matching banned names whole, with no exception for a refused call.

## Merge danger

**Door:** two-way
**Blast radius:** docs

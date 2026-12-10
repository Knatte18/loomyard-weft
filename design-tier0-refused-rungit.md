# Tier-0 purity guard still forces a refused RunGit call into tier 1

`tier0-refused-rungit` · Task · enhancement, pattern, gate, git · starting · Worktree-Create

Imported from [issue #429](https://github.com/Knatte18/loomyard/issues/429).

A tier-0 test whose `gitexec.RunGit` call is refused before git starts is still forced into tier 1, because `pattern/PATTERN-test-speed.md` bars `RunGit` by name in tier-0 files.

## Decision (orch, 2026-12-10, operator approved)

The rule stands. State its reason in `pattern/PATTERN-test-speed.md`, beside the rule:
the purity guard reads source text and cannot tell a refused call from a spawning one,
and a test that relies on a refusal would start git at tier 0 unseen the day that refusal stops working.
Such a test belongs in tier 1. No code changes.

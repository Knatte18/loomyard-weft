---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Fixer report, round 1

## What changed

- **F2** (`internal/gitkit/hermetic.go`): the file header names the refused https, ssh and git transports and the stopped prompts.
  The local `promptlessNetworkFreeEnv` is now `promptlessTransportEnv`.
  The inline comment's opening sentence, which claimed git reaches no hosted origin, now names https and ssh.
- **F3** (`pattern/PATTERN-test-isolation.md`): "for every test" is replaced by the test binaries whose `TestMain` calls `HermeticGitEnv`.
- **F5** (`internal/gitkit/hermetic.go`, `internal/gitkit/doc.go`, `pattern/PATTERN-test-isolation.md`): "every credential prompt" is now "every credential prompt git or an askpass helper makes".
  The PATTERN bullet carried the same phrase, so it changed too.
- **F4** (`internal/gitkit/gitkit_test.go`): the doc comment says what the test checks.
- **Self-check** (`hermetic.go`, `doc.go`, PATTERN): "hosted origin fails at once" is now "https or ssh origin".
  This also rewords godoc lines the review's F2 `fix` said to leave.

Commits: `d4dc2b048` (F2, F3, F5), `3da0c6500` (F4), `693957b3e` (self-check).
`lym gate test --tier 1 ./internal/gitkit` passed after the last edit, with 23 passed, 0 failed and 3 skipped.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal, MEDIUM, the "hosted origin fails at once" sentences still cover plain http: fixed as proposed in `693957b3e`.
- fix-affected-set: no findings.
  Its note on the same residue is covered by the line above.

## Disputed

## Deferred

## Rulings

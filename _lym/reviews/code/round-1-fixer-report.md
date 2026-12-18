---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
---

# Fixer-report, round 1

F3 is a `decision`-class finding held by the parent; it is left out.

## Changes

- F1 (`5cc92048d`): `missingCapabilitySkip` in `internal/gatecli/counters.go` gains the alternatives for an unprivileged network or PID namespace refusal, the cpu controller not handed over, no `memory.events` and no cgroup v2 path.
  Its doc comment and the package doc in `internal/gatecli/farmdoc.go` name them.
  `TestCounters` in `internal/gatecli/counters_test.go` gains rows TestO to TestR in the existing tool-skip case; discovered, skipped and TestsRun rise from 14 to 18 and each row is in `wantToolSkips`.
  Red-check: I removed the four new alternatives and ran `TestCounters` through `lym gate test --tier 0`; it failed, with TestP, TestQ and TestR missing from the tool skips.
  I restored the alternatives, and `git diff` was empty.
- F2 (`bc7fdbf0a`): `docs/gate-farm.md` gains two lines after the tenter line, naming the three reasons the diff added and the phrases F1 adds.
- F4 (`2ea90f88c`): `requireManagedPython` in `internal/gatecli/farmpython_integration_linux_test.go` logs uv's stderr with `t.Logf` first, then skips with the reason alone, so the reason is the test's last printed line.
  This test is not red-checked: it needs a uv-less host to reach the skip, and no assertion changed.

Gate: `lym gate test --guards ./internal/gatecli` passed before the commits.
`lym loom lint-comments` passed after I reworded two wrapped-break comment lines.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-code-consistency, LOW: other host-property skips stay unmatched (`/proc` children listing, dpkg status, symlink skips).
  Deferred: the review named no such phrase, no evidence shows a farm peer lacking them, and the rubric excludes improvements the review did not ask for.
  Closing it needs the parent to name which of those skips should move to the local rerun.

## Disputed

None.

## Deferred

None of the review's findings.
The consistency fork's LOW finding above is deferred for the reason given there.

## Rulings

None.

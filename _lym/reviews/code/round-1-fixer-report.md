---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed constant `lock.ProbeGrace + 350*time.Millisecond` cannot pass the tier0 sleep scan: `sleepDurationAtLeastOneSecond` (cmd/lym/tiersleep_test.go:76-79) reports any binary expression other than a product as unresolvable, and tierPurityFailures flags that as a long sleep. The literal 600 ms stays, and releaseLoopLockAfterProbeGrace fails the test when it is under ProbeGrace + 350 ms."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

## Changes

- F1: `pattern/PATTERN-test-isolation.md` lists `internal/testkit/execkit` among the kits exempt from the `os/exec` ban, with its bound.
- F2: `internal/dobbyengine/loop_test.go`, as in the reason above.
  Red-checked at tier0 with the hold set to 500 ms: both subtests that call the helper failed with `loopLockHoldTime = 500ms; want at least 600ms`.
  The hold was then restored.
- F3: `pattern/PATTERN-test-speed.md` names the `execkit` forms in the tier0 bar and in the coverage scan's out-of-process list.
  The header of `cmd/lym/tierpurity_test.go`, which listed the banned spawns without them, was corrected too.
- F4: the exception for `internal/proc`'s in-package tests is in `internal/testkit/doc.go` and `pattern/PATTERN-test-speed.md`.
  The `execkit` package doc states it in general form, and the test-speed bullet also covers the network module's tests, which cannot import the kit.
- F5: the proposed restore alone would have grown `PATTERN.md` past its headroom line, so the fallback in the `fix` key applies:
  the entry is back to its merge-base text.
- F6: `internal/orchcli/moveaccount_integration_test.go` builds one command. Its package's tier1 run passed.
- From the self-check: `_lym/landing/summary.md` no longer says the `PATTERN.md` entry names the two kits (`lym loom validate-description` passes),
  and the two test-speed lines F3 lengthened are broken within the line limit.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM, change description still naming the `PATTERN.md` entry: fixed.
- fix-code-consistency, LOW, two test-speed lines over the length limit: fixed.
- fix-proposal, MEDIUM, the same change-description sentence: fixed, merged with the consistency finding.

## Disputed

## Deferred

## Handed to the parent

## Rulings

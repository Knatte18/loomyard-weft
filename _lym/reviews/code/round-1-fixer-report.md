---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Code review round 1 — fixer report

## What changed

- **F1** (`218f1edb9`): dropped the load-steadiness claim from the `KernelCounts` doc in `internal/testcost/testcost.go`
  and from the package doc in `internal/testkit/costkit/costkit.go`.
  The study's table gives involuntary switches 2.661 and major faults 2.233 against CPU time's 1.285.
- **F2** (`00a28c52d`): bound the reaping claim to daemons that exit before the cost line is printed,
  in `pattern/PATTERN-test-isolation.md` and in the same claim in `pattern/PATTERN-test-speed.md`.
- **F3** (`fc864e249`): added `proc.IsZombie`, built `IsRunning` on it,
  and used it in `reapAdoptedOrphans` and `awaitZombie` in place of their own stat parses.
  - Red check: with `IsZombie` made to report false for a zombie, `TestMeasurement` (tier 1) ran and failed
    with `process 1051299 did not exit unreaped within 1m0s`.
- **F3, self-check** (`91565ee24`): declared `IsZombie` in `internal/proc/proc_windows.go` and named it in `internal/proc/doc.go`.
  `GOOS=windows go build ./internal/proc` passes.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, LOW, `IsZombie` had no Windows declaration: fixed.

## Disputed

## Deferred

## Rulings

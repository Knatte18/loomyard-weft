## Batch 01-measure-before, attempt 1

Before figures for the six packages are in docs/benchmarks/test-cut-landing-fabric.md; all six passed on their first tier1 call.
Its other sections (Redundancy runs, Deleted tests, After, Baseline rises) are empty headings for later cards.
Read a package's cost with jq over `lym gate report`: `.package_costs[] | select(.package|endswith("/internal/<pkg>")) | {tier,latest}`; the raw report is too long to read.
A `lym gate test` result is too long to print; `tail` of its output keeps the summary.

Reads:
- `docs/benchmarks/test-cut-landing-fabric.md`: the figures file: Before table and the empty sections later cards fill

## Batch 02-landingcore-finalize-steps, attempt 1

internal/landingcore exists, with its leaf test, testmain and baseline raise (recorded in the figures file).
Shapes: Stop{Kind, Reason, HaltKind, Next}; a rule whose choice turns on reads returns the next read in Stop.Next,
as a PassStep (one enum for every step, in finalizesteps.go); the caller loops, setting facts.Last to the step it made.
landingshed maps a Stop to an ending with stopEnding (stuck.go).
syncParent moved to finalize_dirtyparent.go; finalize.go is 1469 lines, and cmd/lym's fileLengthRatchet says so.
The card gate does not run cmd/lym's file-length ratchet test: run it by `-- -run` after changing a listed file.
The card gate's comment lint wants every comment line to end a sentence or a clause and fit 120 characters.
decideHandOff is still called in pushParent alone, which this card did not edit.

Reads:
- `internal/landingcore/finalizesteps.go`: PassStep, PassFacts, NextPassStep and Finalize's other step rules
- `internal/landingcore/stop.go`: StopKind and Stop
- `internal/landingshed/stuck.go`: ending, its helpers, stopEnding and the reconcile reads
- `internal/landingshed/finalize.go` lines 321-760: Call, detachedStop, mergeUnlocked and landUnderLock asking the core
- `internal/landingshed/seam_enforcement_test.go`: landingshed's import allowlist, which already holds landingcore

---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The `.git` path component is compared without case, not for exact equality, so a case-insensitive file system cannot be written through `.GIT`. The rest is as proposed."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The tier1 run of this round ran the three live-farm flows, `TestFarmListenerLifeCycle` among them, and they passed. The change description says so instead of listing them as still to run."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "Only the executable bits are carried, not the whole permission set. The other bits follow each machine's umask, so comparing them all would chmod and report files whose tests rewrote them unchanged."
  - id: F9
    disposition: disputed
    ground: premise false
    rebuttal: "No farm result reaches the caller's stray check. The farm route calls runFarmAttempt and reports its result, while runTierChecked is reached only from the local run and the local executor, whose results hold no strayLine on entry. So a farm run cannot get a second stray line. The equality comparison the finding cites was dead code, and it is removed."
    evidence:
      - internal/gatecli/farmroute.go:336
      - internal/gatecli/executor.go:22
      - internal/gatecli/tierrun.go:188
      - internal/gatecli/farmattempt.go:751
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed-differently
    reason: "Only the case alone reads `1 file it did not name`. The and-more case has no noun (`and 1 more it did not name`), so it was already correct."
---

# Fixer report, round 1

## Changes

- F1: `farmwire.MaxWrittenNamedBytes` (16 KiB) bounds the names in `RunResult.Written`; `countNamedWritten` in `cmd/lym/farmjob.go` applies both bounds.
  No test was added: the one test of that package that reads `gateJobs.Run`'s result compares it with a stand-in that lists no written files.
- F2: `copyBack` drops a path through a `.git` entry, and a path where the worktree holds something other than a regular file, without opening it.
- F4: `TestFarmWrittenFilesCopyBack` has rows for the reporting lines, and `TestResultsFileChunks` checks the reader of written files.
  The reader's rows run as a loop with no subtest, since new subtest calls put the package past its test-count baseline.
- F7: new `RunResult` fields `written_uncarried` and `written_unknown`, named in the dropped line or in a line of their own.
- F8: `writeBackFile` carries the executable bits.
- F9: the stray-line comparison is removed.
- F10: `docs/gate-farm.md` describes copy-back, the dropped line and its way forward.
- F11: the singular line for one unnamed file.
- F5, F6: `_lym/landing/summary.md`, brought up to date with the changes above; `lym loom validate-description` passes.

## Red checks

Each was run with its code broken, failed, and was restored.

- `TestFarmWrittenFilesCopyBack`: with the `.git` test, the executable-bit write and the causes append broken, the `.git`, executable-bit, dropped and unknown rows failed.
  With the copied-back line suppressed, `ACopiedFileIsNoCause` failed on an empty stderr.
- `TestResultsFileChunks`: with the limit raised, the over-limit row got 2 chunks.
  With the path replaced and links admitted, the chunk row and the link row failed.
- `TestRunAttempt`: with the count zeroed it got 0 uncarried for 2; with the gone-from-disk test removed it got 3 for 2.
- `TestDecodePairing/FieldNames`: a renamed JSON tag failed it.

No test covers the removal under F9 or the byte bound under F1.

## Gate

`lym gate test --guards` passed on the changed packages.
A `--tier 1` run over `internal/gaterun`, `cmd/lym` and `internal/gatecli` had no test failure and skipped tests a farm run cannot run.
It exited 1 on one finding: `cmd/lym` CPU seconds 51.9, past the 29.1 its baseline of 18.7 allows, with the baseline marked as behind.
The branch lacks commits of `origin/main` that cut tests, and no parent merge was made in this round.

The verify run after this round exited 1 (`.lym/verify/verify-5.log`).
The log holds no test failure.
Its tier0 run could not start on the farm: septim runs lym build eb5f9c9c4c5c, this hub's is 2ec0afd9e444, and this machine holds no verified release.
No change in this worktree repairs that, so the repair changed no code, and the tiers the call did not reach stay unrun.
`lym gate status` still showed the farm down for this hub when this was written.

## Self-check

- fix-code-consistency, MEDIUM: the change description contradicted the code. Fixed.
- fix-code-correctness, LOW: a file git came to ignore was counted as deleted. Fixed, with an assertion in `TestRunAttempt`.
- fix-proposal, MEDIUM: F9's premise is false and the added guard was unreachable. Fixed: the guard and the dead comparison are removed, and F9 is disputed.

## Disputed

- F9, premise false: see the frontmatter.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.

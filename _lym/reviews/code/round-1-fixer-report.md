---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "The proposed help sentence puts the test command's Long text over its 2000-byte cap (TestCLIForm_EveryCommand measured 2031 bytes), so the sentence reads \"scope all runs every tier whole bar --diff, scope diff the default diff scope\". The doc.go change is as proposed."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- **F1.** The narrowing table moved from `finalize_gate_test.go` to `TestFinalize_NarrowsTheGateToTheDiff` in `verifygate_integration_test.go` (tier1).
  `newVerifyGate` wires `treePasses` over a real scratch repo, and `verifytree.Verify` writes the passes.
  The unreadable row runs over a directory that is no git repository.
  The Finalize fixture can host this: only the gate's `command`, `treePasses` and `runsWhole` are replaced, so the unverified point about `TaskHead` does not matter.
- **F2.** New `Deps.GateRunsWhole`, wired in both `verifySource` constructors in loomcli through `gateRunsWholeLookup`, with `GateKey.RunsWhole` in gateslot.
  It answers a bool rather than the scope string the finding offered as an example.
  A nil or failing lookup keeps the call as it is.
  The test rows read the scope from a real gate config written by `configengine.Set`.
- **F3.** `testRequest.words()` emits `--diff`.
- **F4.** The `gateAndFix` comment, `gatecli/doc.go`, `landingshed/doc.go` and the change description state the checked condition and the trusted parent tip.
- **F5.** The report's waiting bullet states what both tables show.
- **F6.** New `every_run.awk`, named in the method and its command block.
  Rerun on current records up to the snapshot time, the sums match the table, bar one run in the 3-slot row (1576 against 1577).
- **F7.** The change description states that `gate.slots` was set to 2 outside this diff; the hub's `gate.yaml` reads 2.
- **F8.** See the frontmatter.
- **F9.** Both PATTERN files name the narrowed landing, and `TestCrossCompileLinux` carries `//lym:guard`.
  The test also carries `//lym:watch`, so a narrowed landing's guard step runs it only on a change it watches; the PATTERN sentence says so.
- **F10.** `passedByAnotherCall` skips calls with `--` arguments and red-first calls.
- **F11.** A row fails the narrowed gate and asserts the `--diff` call, then the whole call.

After the report was first written, the round's comment lint found one over-long line (`gatecli/doc.go`)
and three comments wrapped at a fixed column (`landingshed/doc.go`, `landingshed/finalize.go`, `loomcli/roundgate.go`).
All four are rewritten as one sentence per line, with no code change, in their own commit.

The tests passed over `gateslot`, `landingshed`, `loomcli`, `gatecli`, `battencli`, `testkit/envkit` and `cmd/lym` at tier0 and tier1, after that repair.

### Red checks

Each was run with the covered code broken, failed as listed, and the code was restored.

- `TestFinalize_NarrowsTheGateToTheDiff`:
  - Without the `--` filter, the named-tests row narrowed.
  - Without the scope condition, the `diff`-scope and unreadable-config rows narrowed.
  - With `overDiff` leaked into `fz.gate`, the failed-gate row gated the diff twice.
  - With `treePasses` reading a wrong record, the two rows that expect narrowing ran whole.
  - Without the up-to-date condition, the parent-commits row narrowed.
  - Without the own-call exclusion, the own-passes row narrowed.
  - With a read error counted as a pass, the unreadable-record row narrowed.
  - Without the `--card` filter, the card-call row narrowed.
- `TestCallKeyDir` and `TestTestRequestWords_MainPackages/Diff`: without the `--diff` word, both failed.
- `TestLandingDeps_VerifyCommandReadsPlanAtCallTime`: with the lookup always true, the `code-burler-fix` assertion failed.

The red-first exclusion of F10 has no test row and is not red-checked: a row would have to record a pass of a real `lym gate red-first` command.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, MEDIUM, `//lym:guard` beside `//lym:watch` on the cross-compile: disputed, every fix worse (see Disputed).
- fix-consistency, LOW, stale doc comment of `TestCrossCompileLinux`: fixed.
- fix-proposal, LOW, the same guard and watch pairing: disputed, merged with the MEDIUM one.
- fix-affected-set, LOW, `verifySource` doc in `loomcli/arm.go`: fixed.
- fix-affected-set, LOW, the keys comment in `gateslot/template.yaml`: fixed.
- fix-affected-set, LOW, a `--card` call counted as another call's pass: fixed, with a test row and the change description updated.

## Disputed

- Self-check, guard and watch on `TestCrossCompileLinux` (ground: every fix worse).
  Dropping `//lym:guard` leaves a narrowed landing running the test only when `cmd/lym` is in the impact set, and breaks the rule that a test reading outside its package carries the marker.
  Dropping `//lym:watch` goes against `pattern/PATTERN-test-speed.md`, "Narrow tests carry `//lym:watch`", which names a cross-compile as a test that carries it.
  Patterns covering every input would match every Go file, which is the same as dropping it.

No review finding is disputed.

## Deferred

Nothing deferred.

## Rulings

No parent ruling reached this round.

## Seen outside the review

`testRequest.words()` also omits `--stop-on-fail`, so a capped agent call appears to drop it as it dropped `--diff`.
Two self-check forks noticed it.
It predates this change, no finding names it and it is not changed here.

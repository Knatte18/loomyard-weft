---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:207
    summary: "The Added after Discussion entry's redundancy command cannot do what the entry rests on. Its `-tags integration,tmux` selects tier0 alone, so no tier1 test or flow is judged. It cannot reach `lymnet/farmserve`, which is its own module. Its default `-out` rewrites the tracked `docs/benchmarks/test-redundancy.md` that D8 keeps. Its list does not exclude the tests D5 and D6 keep under their names. And a report run after the cut cannot prove that no deleted test held a rule alone."
    fix: "For the run's parent, who alone amends its entry. Choice A, amend the entry with `lym loom decision replace` or a new entry, so that: (1) the command runs with `-tags tier0,tier1`, a range `cmd/testtiming/main.go` `tierSelection` accepts, and with `-out` naming a file under `.scratch/`, so `docs/benchmarks/test-redundancy.md` stays as D8 says; (2) `lymnet/farmserve`'s deletion card works from D5's criteria and the change description's per-test list alone, since `lymnet/go.mod` makes it a separate module with no `cmd/testtiming`; (3) the listed tests are read minus D5's Kept set and D6's guards and rule tables; (4) the proof that no deleted test was a rule's only holder is the before-cut report, which listed each candidate with its covering tests, together with the per-package list the `Review: D5` criterion checks, and no longer the report run after the cut. Choice B, keep the entry and accept the gap: the record then states that tier1 and `lymnet/farmserve` deletions rest on D5's criteria and that list alone. Unverified: whether a tier1 test runs green under the redundancy mode's per-test coverage binary (not run), and `cmd/testtiming/splice.go`'s refusal to splice under other tags (not read by the handler)."
  - id: F2
    carries: F6
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:65
    summary: "D2's premise still fails for one listed family. `lymnet/farmserve`'s own-user check of the machine's needs makes no decision over read facts. Each refusal is the error of an effect, wrapped straight into the already-pure `ownUserRefusal`. A moved function could only map a failure flag to a refusal, and the cited test's other cases would lose their real substrate effect."
    fix: "In D2's `lymnet/farmserve` list, delete the bullet `the own-user mode's check of the machine's needs.`, and make the D2 acceptance criterion's list of moving families match. In D4's `lymnet/farmserve` tier1 paragraph, state that `TestOwnUserModeRefusesAMachineThatLacksItsNeeds` keeps one cited case through the real mode, and that its other cases fold into it or go, since `ownUserNeeds` and `ownUserRefusal` in `lymnet/farmserve/ownuser.go` are already pure."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: open
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
---

### [BLOCKING] The parent's redundancy-report deletion cannot reach tier1 tests or `lymnet/farmserve`, and its proof clause proves nothing

**Location:** `_lym/discussion/decision-record.md:207`

**Issue:** The entry has the coder delete each test that `go run ./cmd/testtiming -redundancy -tags integration,tmux -pkg ./<package>` lists, and names the report run after the cut as the proof that no deleted test held a rule alone.
That breaks in five ways:

- **Tier1 is never judged.** `cmd/testtiming/main.go` `tierSelection` ignores tags that name no tier and returns `"0"`, and `exportTierSelection` sets `LYM_TEST_TIER` to it. So every `tiergate.Require(t, 1)` test skips. That covers the tier1 narrow tests and the tier1 flows of D4 in `internal/driftengine`, `internal/orchcli` and `internal/beamcli`, and `lymnet/farmserve`'s `_linux` integration tests.
- **`lymnet/farmserve` is out of reach.** `lymnet/go.mod` makes `lymnet` its own module, `lymnet/cmd` does not exist, and `runRedundancy` resolves `-pkg` from the module it runs in.
- **The tracked report is rewritten.** `-out` defaults to `docs/benchmarks/test-redundancy.md` (`cmd/testtiming/main.go`, `defaultRedundancyOut` in `cmd/testtiming/redundancy.go`). That file's header names the same tags, so each per-package run splices its section in, against D8's last bullet.
- **Kept tests can be listed.** The candidate list leaves out only keep-marked tests. Cited tests with no keep marker can therefore be listed once a D2 row covers their blocks, though D5 and D6 keep them under their names: `TestACallerOfAnotherBuildIsGrantedNoRun` and `TestProbeMachine` are two.
- **The proof clause proves nothing.** A report run after the cut has no row for a deleted test, and the report's own header says coverage blocks do not see assertions.

The entry is the parent's, so the writer cannot amend it, and the class is `decision`.
It is BLOCKING because the done-when, which asks that no rule be left untested, rests on that proof, and the plan's per-package deletion cards cannot run as written for a large part of the cut.

### [MEDIUM] D2 still moves a family that has no decision over read facts

**Location:** `_lym/discussion/decision-record.md:65`

**Issue:** This carries round 1's F6, whose fix removed the already-pure orchengine and drift rules but left this family.
In `lymnet/farmserve/ownuser_linux.go`, the own-user start returns `ownUserRefusal(err)` in three places: straight after `files.Read` fails, after the `CLONE_NEWUSER` spawn is refused, and after `mapOwnUserIDs` fails.
`ownUserRefusal` and `ownUserNeeds` in `lymnet/farmserve/ownuser.go` are already pure wording over a cause.
No rule decides over facts, so moving one adds production code for nothing.
Meanwhile D4 would turn `TestOwnUserModeRefusesAMachineThatLacksItsNeeds`'s `NoSubordinateRange` and `NoUIDMapPackage` cases into rows that map a failure flag to a refusal, and those rows test no rule.

## Rejected

- interactions F-I2 (D2's lease family duplicates `TestACallerOfAnotherBuildIsGrantedNoRun`): D2's criterion asks for rows only for the cases of deleted tests, so the cited test keeps its case and no duplication is forced, as the walkthrough fork found. As a new finding it is also below BLOCKING in an incremental round.
- interactions F-I3 (the D6 criterion makes the fold of the seven keep tests mandatory): LOW. D6 decides that the one keep reason can name each test, which is D5's condition met. Not admissible as a new finding in an incremental round.
- interactions F-I4 and the D6 serial-table cost raised by bound-breaker and existing-paths: the fold set can share one table only as a serial table, which holds, since `t.Setenv` and `t.Chdir` rows run fine serially. The cost is the lost `t.Parallel` on a few tier0 tests. LOW, and not admissible as new.
- walkthrough F-W2 and existing-paths finding 3 (D7's after call is not stated as `--no-carry`): D7's after call is the run's last such call, and that refers back to the before call's whole-package tier1 call with `--no-carry`. A carried call fails D7's `latest.measured` check visibly, at review. MEDIUM at most, so not admissible as new.
- existing-paths finding 1, bound-breaker F-a, b and c, existing-paths finding 2, and interactions F-I1: merged into F1.

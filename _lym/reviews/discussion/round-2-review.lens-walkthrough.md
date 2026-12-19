```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism on one concrete case and checked the end state against the decision's purpose.

**Decisions walked**
- **D1**, case `cmd/lym` (fold only, no rule move). Purpose met: D6 settles its whole cut, and the criterion asks fewer test lines of every package but `cmd/lym`.
- **D2**, case: `lymnet/farmserve`'s "own-user mode's check of the machine's needs", with the cited `TestOwnUserModeRefusesAMachineThatLacksItsNeeds`. **Purpose not met** (F-W1).
- **D2**, case `TestACallerOfAnotherBuildIsGrantedNoRun` against the lease and update choice. Held: the cited case stays in the cited test, and D2's criterion only asks rows for the cases of deleted tests, so no duplication is forced.
- **D3**, case: farmserve rig build constraints. Held:
  - `pipeDial`, `callerPair` and `awaited` are used by the unconstrained files and by the `_linux` files, and an unconstrained rig serves both.
  - No helper declared in a `_linux` test file is used by a file outside the `_linux` set.
  - `npmlock_integration_test.go` and `treestore_integration_test.go` declare their own helpers.
  - `starthost_test.go` (unix) and `starthost_other_test.go` (!unix) each keep the `serveFarmMode` that `testmain_test.go` calls.
- **D4**, case: farmserve `tier1` cited cases. Held:
  - `TestRunnerNamespacesAndMounts` holds the install-directory mask and the no-capability start (`namespace_integration_linux_test.go:79-83`).
  - `TestServerLogsToItsRAMRoot` holds the status mask (`ramroot_integration_linux_test.go`, subtest `TheStatusRecordShowsTheRunHereAndIsMaskedFromIt`).
  - `TestRunnerMode` holds the vsock refusal and the run's caches and environment.
- **D5**, case: the root refusal credited without a test name. Held: the `RootIsRefused` row exists in `TestProbeMachine` (`probe_test.go:37`).
- **D6**, case: the two `filelength_test.go` tests plus the wiring fold set. Held:
  - The guard keeps `//lym:guard` and `//lym:only darn-guards finalize`.
  - `TestFileLength_FailuresNameTheFix` stays unmarked.
  - Every fold-set test carries no `//lym:` marker, so no gate key changes.
  - A serial table can take the rows that call `t.Chdir`.
  - `ScanKeeps` takes one keep line on the table.
- **D7**, case: the after measurement for `internal/driftengine`. **Purpose at risk** (F-W2).
- **D8**, case: the citations of the wiring fold set. Held: no `pattern/`, `PATTERN.md`, `contracts/`, `doc.go` or `cmd/lym` guard text names any fold-set test or file.
- **Added after Discussion**, case: per-package deletion from the redundancy report. This is the parent's entry, not walked for defects.

**Findings**

**F-W1** (MEDIUM, design, `_lym/discussion/decision-record.md:65`). D2 moves "the own-user mode's check of the machine's needs" into a pure function over a fact struct, but no decision over read facts exists there to move.
- Each refusal is the operating system's answer at an effect:
  - `files.Read` of the subordinate-id files fails;
  - the `CLONE_NEWUSER` spawn is refused ("a user namespace was refused");
  - `mapOwnUserIDs` cannot find or run `newuidmap`.
- Each is wrapped straight into `ownUserRefusal` (`lymnet/farmserve/ownuser_linux.go:60-90`).
- The only pure part, `ownUserNeeds` and `ownUserRefusal` (`lymnet/farmserve/ownuser.go:85-98`), is already pure.
- A fact struct could only carry "this step failed". Under D4, the cases of `TestOwnUserModeRefusesAMachineThatLacksItsNeeds` other than its cited one (`NoSubordinateRange`, `NoUIDMapPackage`, `ownuser_integration_linux_test.go:205-240`) would become rows that map a failure flag to a refusal. That drops the real substrate effect and tests no rule.
- Fix: drop that family from D2 and from the D2 criterion. The cited test keeps its one cited case through the real mode, per D4.

**F-W2** (MEDIUM, design, `_lym/discussion/decision-record.md:182`). D7 reads the after costs "right after the run's last such call", but no Decision and no plan note asks for such a call after the last change.
- The Notes for the plan writer (`decision-record.md:264`) prescribe only the before call.
- Card gate calls name their own card's packages, and a later whole-tree call may carry passes.
- A record that did not run a package gives no new `PackageCosts` entry (`internal/gatecli/report.go:328-332`). The package's `latest.measured` then predates the call, and the `Review: D7` check cannot pass.
- I inferred that a carried record holds no `PackageCosts`; I did not read it.
- Fix: D7 and the Notes for the plan writer name an after call, a whole-package `tier1` call with `--no-carry` over the six packages after the last card that changes them.

**Tool calls**
1. `internal/testcost` `Counts` fields and the farmserve helper build constraints: to confirm D7's git-call figure exists and D3's helper placement. The manifest lacked both.
2. `lymnet/farmserve/update.go` and `connection.go` refusal functions, plus a search for the own-user needs code: to walk D2's lease, update and own-user families. Not in the manifest.
3. `lymnet/farmserve/ownuser.go:80-105`, `ownuser_linux.go:55-110` and `update.go:521-545`: the production paths of the own-user check and the swap refusal, one hop past the cited tests.
4. A search of `pattern/`, `PATTERN.md`, `contracts/`, `doc.go` files and `cmd/lym` for the wiring fold set's test and file names: to walk D8 on that fold. Not in the manifest.

I created no throwaway repository.

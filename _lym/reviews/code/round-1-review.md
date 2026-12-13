---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/creelcli/smoke_broker_test.go:70
    summary: brokerApprovalStoreBeneathHome re-declares tenter's approval store path although the pinned tenter exports tenter.ApprovalStorePath, so the path is declared twice and a move in tenter goes unnoticed (PATTERN-code-conventions, Named constants)
    fix: "In approveTenter (smoke_broker_test.go:227-231), replace the user.Current() call and filepath.Join(account.HomeDir, brokerApprovalStoreBeneathHome) with `store, err := tenter.ApprovalStorePath()`, importing \"github.com/Knatte18/tenter/tenter\" (already imported by internal/tenting/agentpolicy_test.go and internal/tenternetdoc/tenternetdoc_test.go), and t.Fatalf on its error. Delete the brokerApprovalStoreBeneathHome constant (line 69-70) and the os/user import. Keep MkdirAll(filepath.Dir(store)) and its Skip. Unverified: no PATTERN entry found that limits which packages import tenter/tenter."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/creelcli/smoke_broker_test.go#newBrokerHub
    summary: the record's preferred test seam is not built, and the stated reason for taking the fallback (no seam possible without changing tenter) is not borne out, since the pinned tenter's store overrides are package string variables a test-only -ldflags -X build can set
    fix: "Build lym in newBrokerHub with lymbin.BuildWithLDFlags (internal/testkit/lymbin/lymbin.go:333; precedent internal/reedcli/smoke_switchseed_test.go:35) stamping `-X github.com/Knatte18/tenter/cli.approvalStoreForTests=<dir> -X github.com/Knatte18/tenter/internal/approval.StoreForTests=<dir>`, with <dir> a store directory outside lym's temp root (e.g. under the test's /var/tmp `outside` directory); point approveTenter's approval at that store and drop the home-store removal and its read-only-home Skip. Unverified: that tenter's CheckApprovalStore and the fitted policy accept a store at that place, that a per-test path in the ldflags fits lymbin's once-per-ldflags build cache and the test's time budget, and that every store reader in the test runs the stamped binary. If the seam proves infeasible, keep the removal and rewrite the claim in _lym/landing/summary.md (\"lym cannot add one without a change to tenter itself\") to the measured reason it fails."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/creelcli/smoke_broker_test.go:265
    summary: nothing shows the removed path is the entry the approval wrote; os.RemoveAll succeeds on a missing path, so a change in tenter's store location or entry naming silently restores the per-run leftover the task removes
    fix: "After the exit-code check at smoke_broker_test.go:265-267, add `if _, err := os.Stat(entry); err != nil { t.Fatalf(\"tenter approve wrote no approval entry at %s = %v\", entry, err) }`, so a drift in tenter's naming fails the test instead of leaking an entry. Moot for the store part if F2's seam is built."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/creelcli/smoke_broker_test.go:265
    summary: when the approve line's code file times out after `yes` is typed, the cleanup can remove the path before a still-running approval.Write renames its entry in, which then survives
    fix: "On the awaitFile failure at smoke_broker_test.go:265-266, end the pane's approve before failing: type C-c into `pane` through tmux send-keys (as typeLine does) and await the code file again for a short window, then t.Fatalf. Unverified: that the C-c reaches tenter before its rename."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/creelcli/smoke_broker_test.go:254
    summary: the unchanged comment says the approval store lies under the home the test seeded, contradicting the new comment at 225-226 and tenter, which takes the store from the password database's home and ignores HOME
    fix: "Rewrite the second sentence of the comment at smoke_broker_test.go:254 so it no longer ties the approval store to the seeded HOME: state that the seeded HOME serves the policy's home-relative paths, while the approval store follows the password database's home; or drop the sentence."
---

### [BLOCKING] The approval store path is declared a second time

**Location:** internal/creelcli/smoke_broker_test.go:70

**Issue:** PATTERN-code-conventions requires a path that can go stale to be one named constant, declared once.
The pinned tenter (`v0.3.1-0.20261213122609-6fcfd55c1e04`) declares `.local/state/tenter/approved` in `internal/grants/protected.go:25` and exports it through `tenter.ApprovalStorePath()` (`tenter/facade.go:385-389`), which reads the same password-database home.
The diff copies the literal into `brokerApprovalStoreBeneathHome` instead, so a move of the store in tenter leaves the test removing a path that never existed.

### [MEDIUM] The preferred seam is skipped on a premise the pinned tenter does not bear out

**Location:** internal/creelcli/smoke_broker_test.go#newBrokerHub

**Issue:** The amended entry asks for a test seam first and the removal only failing that.
The commit message and the change description say no seam can redirect the store without a change to tenter.
Tenter's overrides `cli.approvalStoreForTests` (`cli/command.go:160`, read by `approvalStore()` for approve and both start checks) and `approval.StoreForTests` (`internal/approval/store.go:26`, read by the `CheckApproval` facade) are plain string variables.
A linker `-X` stamp sets them in a test-built binary only, which lym's test kit already supports, and no production binary exposes them to a tented process.
The seam would also lift the read-only-home skip the entry names as the second abnormality.
Its feasibility past the build is unverified, as the fix names.

### [MEDIUM] No check that the removed path is the written entry

**Location:** internal/creelcli/smoke_broker_test.go:265

**Issue:** With the pinned tenter the derivation matches: `configdir.Find` resolves `TENTER_CONFIG_DIR` through `EvalSymlinks`, and `approval.EntryPath` takes the hex SHA-256 of that path, as `approvalEntryPath` does.
But tenter's `EntryPath` is internal and the test re-derives it, and `os.RemoveAll` returns nil on a missing path.
A drift in tenter's naming would bring back one leaked entry per run with no signal, which is the defect this task removes.

### [LOW] An approval still writing at a timeout can outlive the cleanup

**Location:** internal/creelcli/smoke_broker_test.go:265

**Issue:** `approval.Write` may wait up to its lock wait before it renames the entry in.
If the code file has not appeared within `smokePaneWindow`, the test fails, the cleanup removes a path that does not exist yet, and the approve process in the pane can finish its rename afterwards.
The window is narrow.

### [LOW] Stale comment about where the store lies

**Location:** internal/creelcli/smoke_broker_test.go:254

**Issue:** The comment says the approval store lies under the home the test seeded.
Tenter's `grants.ApprovalStorePath` reads the home from `user.LookupId(os.Getuid())` and ignores `HOME`, as the diff's own new comment at 225-226 says.

## Rejected

- Cleanup order (focus item 4): the removal runs before the runproc kill and `pairReed.Down`, but tenter checks an approval only when a start begins, so no running process loses anything; the Skip and Fatalf paths before the registration write no entry, and the Landlock skip and failed approval paths run a harmless removal.
- Other state left in the account's tenter directory (focus item 3): `approval.Write` creates the store directory and its `.lock` file once and removes its `approved.new-*` build directory itself; these do not grow per run, and removing the shared lock or store would touch other approvals.

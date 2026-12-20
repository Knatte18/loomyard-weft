---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-correctness
    location: internal/preflight/preflight_integration_test.go:539
    summary: No failure-row step confirms its restore returned the shared hub to healthy, so leftover junction drift would let every later CheckJunction row and the Reconcile step's first assertion pass without checking their own corruption
    fix: "Two choices for the run's parent, since closing the gap changes the measured figures. (a) Accept the gap: every restore traced in this round is complete and fails the step on any I/O error, and the Reconcile step's closing OK assertion catches drift Reconcile does not repair. (b) Close it: in TestHub's failure-row step closure, call assertCheckResolved(t, h.Location) right after restore(t), so each row ends by proving the hub is healthy again. That adds one CheckResolved per row and lowers the 320 to 208 drop. The summary's after figures then no longer describe the tip, and the decision record allows only one repeat of the farm call, so the parent must rule on another `lym gate test --tier tier2 --host farm ./internal/preflight` call before the figures are re-taken. Unverified: how many processes the extra CheckResolved calls add per row."
  - id: F2
    severity: NIT
    class: consistency
    origin: handler
    location: internal/preflight/preflight_integration_test.go:3
    summary: The file header says the one flow checks every pass/fail scenario on its hub, but Check outside a repository and the subpath-anchor own-state check run in other tests
    fix: "In the file-level comment, replace the line `One ordered flow builds a hub once and checks every pass/fail scenario of the tier-1/tier-2 preconditions on it.` with `One ordered flow builds a hub once and checks the tier-1/tier-2 pass/fail scenarios of a root-anchored hub on it.`, and keep the following lines as they are."
---

### [MEDIUM] Failure-row restores are never verified

**Location:** `internal/preflight/preflight_integration_test.go:539`, the step closure `TestHub` builds for each row of `failureRows`.

**Issue:** Each row corrupts the shared hub, asserts its CheckID set and calls `restore(t)`, but nothing after the restore checks the hub.
After the ConfigLoadFailed row, every remaining row expects only `CheckJunction`: the six `BrokenJunction_*` rows, and then the Reconcile step's first assertion.
If a restore left junction drift or a config that still fails to load, all of those would pass on the leftover state and not on their own corruption.
The old tests built a fresh hub per row, so this could not happen.
The first healthy assertion after the rows comes at the end of the Reconcile step, and Reconcile may already have repaired the leftover.
The restores traced this round (`rename`, `writeUntracked`, `modifyReadme`, `divergeCodeBranch`, `breakJunction`, and the ConfigLoadFailed byte restore) are complete, and `configengine` keeps no load cache, so no row passes vacuously today.
The gap is that nothing would catch an incomplete restore.
Closing it costs part of the drop the task exists to deliver, and re-measuring needs a farm call the record does not allow, so the choice goes to the parent.

### [NIT] File header claims more than the flow covers

**Location:** `internal/preflight/preflight_integration_test.go:3`

**Issue:** The header says the one flow checks "every pass/fail scenario of the tier-1/tier-2 preconditions" on its hub.
The geometry failure of `Check` outside any repository runs in `TestOutsideAHub`, and the subpath-anchor own-state check runs on the second hub.
The next line, about the second hub, softens this but leaves out `TestOutsideAHub`.

## Rejected

- Steps after the failure rows run on a changed hub. The Reconcile step ends by asserting OK. The `mode-probe` directory is empty and invisible to git. The board `_lym` is renamed back. The own-state files are exempt, and the subpath step asserts only that no geometry failure is reported, which none of them affects. Each later step still tests what its name says.
- Rules lost from the deleted tests. Every old row and step maps to a row or step, and every rationale comment is kept. The two cuts are the healthy-typed-reason cross-reference and the note that `git rev-parse --show-toplevel` keeps working, which no longer applies once `.git` is renamed. The scribe rule against cross-references in comments supports the first cut.
- Change-description figures and counts. The before figure, 320/320, matches the tier2 baseline in `lym gate report` package_costs. There were 22 hub builds before (1 + 16 + 2 + 1 + 2) and 2 after. Top-level tests go from 7 to 4, `TestReport_AddFailure` included. The repeated after call is stated as the ruling asks. The `nested` to `mode-probe` fix matches the commit's account.
- New top-level test `TestCheckResolved_LymOwnStateIsExemptBelowASubpathAnchor`. It splits off an existing test's second anchor, the summary names it and why it stays separate, and the package's test count falls.

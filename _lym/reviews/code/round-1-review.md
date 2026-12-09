---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/pickorder.go#holdOrchReserve
    summary: In SwitchAccount the excluded launched account can satisfy otherAdmits, so the orchs' account is recorded as refused because another account admits while the switch still chooses it
    fix: "Add a parameter `exclude int` to `holdOrchReserve` in pickorder.go, the number of an account the pick never takes, 0 for none, and in its `otherAdmits` predicate also require `candidate.account.number != exclude`. Document the parameter in the doc comment. Pass `excluded` from `SwitchAccount` (accountswitch.go:93) and 0 from the other callers: `admitAndReserve` (accountreserve.go:95), `pickRow` (accountrow.go:281) and `ShowAccounts` (accountverbs.go:238)."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/accountadmit.go#AccountOrder
    summary: AccountOrder's doc, the shuttleengine.AccountKeeper interface doc and doc.go still call it the order an auto pick takes, but in a task worktree it leaves out the orch reserve that every task pick now holds
    fix: "In `AccountOrder` (accountadmit.go), when `c.worktree.AccountDir != \"\"`, read the account file with `readAccountFile(c.worktree.AccountDir)`, wrapping an error as `claudeengine: read the Claude account file: %w`. Pass the order `orderCandidates` returns through `holdOrchReserve(order, c.orchReserveAccounts(file), pacing, func(account numberedAccount) bool { return loggedIn(runtime.GOOS, account) })`, with the exclude argument 0 once F1 lands. Add a line to its doc comment saying that in a task worktree the order holds the orch reserve. The interface doc at internal/shuttleengine/accountkeeper.go:90 and doc.go:191 then stay true unchanged."
---

### [LOW] The usage-limit switch's pick record misstates the orch reserve when the excluded account admits

**Location:** `internal/shuttleengine/claudeengine/pickorder.go#holdOrchReserve`, called from `accountswitch.go:93`

**Issue:** `SwitchAccount` excludes the launched account. When the run recorded no account, or recorded `default`, `excluded` is the row's account (accountswitch.go:80-85). `recordBlocked` never blocked that account (accountswitch.go:45-58), so it still admits and alone satisfies `otherAdmits` (pickorder.go:211-213). The orchs' account is then refused with "another account admits the session". `pickAccount` skips the excluded account and ignores refusals (accountpick.go:52-62), so it takes the orchs' account anyway. The chosen account is the right fallback, but the ledger's pick record shows it as chosen while also refused for a reason that is false.

### [LOW] `AccountOrder` no longer gives the order a task's auto pick takes

**Location:** `internal/shuttleengine/claudeengine/accountadmit.go#AccountOrder`

**Issue:** `AccountOrder` orders candidates with `orderCandidates` alone (accountadmit.go:54). Its own doc ("in the order an auto pick weighs them"), the interface doc (internal/shuttleengine/accountkeeper.go:90) and doc.go:191 ("AdmitAccount and AccountOrder give the same judgment outside the engine") all still claim it gives the auto pick's order. Every task pick path now applies `holdOrchReserve`, so in a task worktree whose orchs' account is past the reserve, the order it returns differs from the pick. It has no production caller today, so nothing breaks yet.

## Rejected

- Rows written before this change carry no orch mark, so the reserve covers their account only after the prime's or beam's next fresh launch, or a renew that moves the run. The summary discloses this under its design decisions, and the gap closes on its own at the next launch. It is a transitional gap, not a defect in the change.
- Merge danger `two-way` call. The account file gains an optional `orch` key, which `updateAccountFile` preserves across rewrites by builds that do not declare it (accountstore.go:104-107). The config key is new under the already machine-classified `pacing` block (config.go:88), and no setting changes meaning. The diff deletes no data and pushes nothing. A revert leaves keys that older code ignores, so `two-way` holds, and `shuttle` covers what the change can break.
- `TestClaude_ShowAccounts` pins the reserve line's exact text. It asserts runtime output, not static prose, and the existing subtests of that test pin the whole output in the same way, so it follows the package's convention.
- The new `readAccountFile` call in `admitAndReserve` takes an extra read under the ledger lock. A missing or undecodable file reads as the zero file, and an I/O error aborts the mutate before anything is written, so the failure path is sound.

## Focus verdicts

- `holdOrchReserve`: it refuses exactly the orchs' accounts whose seven-day use passes the reserve, while another logged-in account admits. It falls back unchanged when none does. Strict `>` matches "passes". `weekUsed` is 0 for a lacking or reset window, so such an account is never held. The in-place write touches only freshly built slices. One wrinkle in the switch path is raised as F1.
- Task pick paths: the hold applies in `admitAndReserve` (reservation and launch-room wait), `pickRow` through `decideRow` and `resolveSetting`, `SwitchAccount` and `ShowAccounts`. `orchReserveAccounts` returns none outside a task worktree, so orch sessions are never held. `reservedRow` takes a reservation that was admitted under the hold, which is sound. `AccountOrder` is the one ordering path left without the hold (F2).
- The `Orch` mark: `decideRow` writes it on every settle of the prime or a beam, whether launch, renew or `set`. `SwitchAccount` keeps it, and `restoreRow` restores the earlier row exactly. `DropAccount` removes it with the worktree, through beam and pair teardown.
- `claude.pacing.orch_reserve`: the template default is 85 and it is validated in `resolvePacing`. No other `PacingConfig` or `pacingSettings` literal leaves it at 0. The docs and key lists name it in full.
- `ShowAccounts`: the reserve line names the account and appears only with pacing on. The last line holds the reserve only in a task worktree, which the doc states.
- Docs and summary: the docs are true to the code. No tooling name appears that the repository does not hold as its own subject, and the summary's claims match the diff.
- Tests: the entry's required test exists (`ATaskOnAutoPassesOverTheOrchsAccountPastItsReserve`). No new test duplicates another, and no existing assertion was loosened.

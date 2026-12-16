```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, find the callers, tests, docs and rules that depend on it, and judge whether the diff leaves any of them wrong.

**Per change, the set I found:**

1. **`admitAndReserve` signature gains `orchs map[int]bool`** (`accountreserve.go:88`). Covered.
   - Its only callers are `ReserveAccount` (`accountreserve.go:62`) and `ReserveLaunchRoom` (`launchroom.go:106`). Both pass `orchs`.
   - No test calls `admitAndReserve` directly (grep over `internal` and `cmd`).
   - `holdOrchReserve` receives the same map shape `c.orchReserveAccounts(file)` gave it before.

2. **The account file is now read before the ledger hold in `ReserveAccount` and `ReserveLaunchRoom`, and the error text changes.** Covered.
   - The new read's error is `claudeengine: read the Claude account file: %w`. Before, it was wrapped inside `claudeengine: reserve an account for worktree %q: ...` or `claudeengine: ask for account room for worktree %q: ...`.
   - The new text matches the sibling reads at `accountrow.go:309`, `accountrow.go:395`, `accountkeeper.go:58` and `accountswitch.go:69`.
   - No test or caller asserts the old wrapped text. The one outside reader is `internal/shuttleengine/accountroom.go:123`, which wraps it again with `shuttle: ask for account room: %w` and does not care about the inner wording.

3. **Lock order.** Covered.
   - The remaining ledger write-holders are `recordLaunch` (`sessionledger.go:135`), `takeReservation`, `releaseReservation` (`accountreserve.go:169`, `accountreserve.go:195`), `recordPick` (`pickorder.go:392`), and the two reserve callbacks. None of them reads the account file now.
   - The account-file write-holders are `writeSettledRow` (`accountrow.go:147`), `restoreRow` (`accountrow.go:174`), `DropAccount` (`accountkeeper.go:84`) and `SwitchAccount` (`accountswitch.go:107`). Only `writeSettledRow` reaches the ledger, as a shared read via `pickRow` → `judgeStoredAccounts` (`pickorder.go:351`), which is the account-then-ledger order.
   - No package outside `claudeengine` names either lock file: the only uses of `lymdirs.ClaudeAccountsFileName` and `ClaudeLedgerFileName` are `accountstore.go:51` and `sessionledger.go:112`.

4. **New lock-order sentence in the package doc** (`doc.go:109-111`).
   - It matches the code in point 3.
   - It describes only the package's own files, so `PATTERN-code-conventions` holds.
   - The reference doc `docs/reference/claude-accounts.md:185-186` says the reservation is judged and written under one hold of the session ledger's lock. That is still true and needs no edit.

5. **New comment lines on `admitAndReserve`** (`accountreserve.go:79-80`, `86-87`). Covered: they agree with the code and the package doc. The `ReserveAccount` and `ReserveLaunchRoom` doc comments still describe one ledger hold with the stale readings taken before it, which stays accurate.

6. **New subtest and helpers** (`accountreserve_test.go`). Covered.
   - The helpers live in a `_test.go` file, which `PATTERN-test-only-code` requires.
   - The subtest runs under `TestClaude_ReserveAccount`'s tier, with no new top-level test (`PATTERN-test-speed`).
   - Nothing else refers to the new names (grep).

7. **Commit message.** The `Root-Cause:` trailer names the defect the diff removes: the account file read under the ledger lock, the reverse of `writeSettledRow`'s order. There is no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed.

8. **Rubric checks.**
   - Declared PATTERN changes: none are declared, so nothing is checked.
   - Stencil wording: no stencil is touched.
   - The change description's claims about which ledger holders touch the account file agree with the code read in point 3.

**Findings:** none.

**Tool calls:**
1. A grep over `internal` and `cmd` for callers of `admitAndReserve` and for anything asserting the changed error texts, plus a grep of `docs`, `pattern` and `PATTERN.md` for lock-order statements. The manifest read only `claudeengine`.
2. A grep of `docs/reference/claude-accounts.md` for lock statements, since the first call named that file and the manifest had not read it.
3. A read of `docs/reference/claude-accounts.md:180-195`, the reservation passage, plus a check that nothing outside `accountreserve_test.go` names the new test helpers.

I created no throwaway repositories.

```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff's changed functions and branches.

**Each function or branch, the case I ran, and whether it is correct**

- **`holdOrchReserve`, task case.** A is the orchs' account at 94 %, B is at 90 %, both admit and hold a login, and A ranks first. `held(A)` is true and B satisfies `otherAdmits`. A gets the refusal, and the stable sort gives [B, A, …]. Correct.
- **`holdOrchReserve`, fallback (B refused).** B's five-hour forecast is over target, so `otherAdmits` is false and the order is returned unchanged with A first. Correct.
- **`holdOrchReserve`, fallback (no login).** B admits but holds no login, so `otherAdmits` is false and A is kept. Correct, and it matches the summary's design note.
- **`holdOrchReserve`, boundary.** A at exactly 85 with a reserve of 85: the strict `&gt;` leaves A unheld, which fits "passes". Correct.
- **`holdOrchReserve`, plan without a seven-day window, or a window whose reset passed.** `forecastAccount` leaves `used` at 0 in both cases (forecast.go, the switch in `forecastAccount`), so the account is never held. Correct.
- **`holdOrchReserve`, nil `orchs` (prime, beam, or no worktree).** Nothing is held. The sort only re-sorts on `refusal != ""`, an order `orderCandidates` and `fitOrder` already established, so the order is unchanged. Correct.
- **`holdOrchReserve`, pacing off.** It returns early. Correct.
- **`holdOrchReserve`, blocked candidate.** `refusalUntil` always gives a blocked account a refusal, so it never counts toward `otherAdmits`. A held account sorts ahead of blocked ones, which matches "blocked after every other". Correct.
- **`holdOrchReserve`, in-place write to `order[i].refusal`.** Every caller passes a slice that `orderCandidates` or `fitOrder` just built and then uses the returned slice, so there is no aliasing. Correct.
- **`admitAndReserve`, the new `readAccountFile`.** A missing or undecodable file reads as the zero file, so no orchs and no hold. An I/O error is returned from inside the `updateCacheRecord` mutate, so nothing is written. `ReserveAccount` and `ReserveLaunchRoom` then wrap it with the `claudeengine:` prefix. Correct.
- **`admitAndReserve` with expected &gt; 0.** `fitOrder` refuses B first, so `otherAdmits` is false and A is reserved if A fits. This matches "falls back when no other admits". Correct.
- **`admitAndReserve` with a pinned letter (one candidate).** There is no other account, so no hold. Correct.
- **`decideRow`.** The prime, a beam and a task get `Orch` true, true and false. In `writeSettledRow`, `held == settled.row` now compares `Orch`, so an old unmarked row is rewritten with the mark. Correct.
- **`restoreRow` after a failed renew.** It compares the full row including `Orch` and restores the previous row exactly. Correct.
- **`resolveSetting` and `pickRow`.** For a task on auto with a usable reservation, `reservedRow` takes the reservation with no hold; the hold already ran when the reservation was admitted. Without one, `pickRow` holds and `pickAccount` (fallback on) takes B. Correct.
- **`SwitchAccount`, normal case.** The launched account is recorded, `recordBlocked` blocks it, and its refusal keeps it out of `otherAdmits`. If C admits, the switch takes C; if no other account admits, it falls back to A. The row rewrite keeps `held.Orch`. Correct.
- **`SwitchAccount`, unrecorded launch.** Here `excluded = row.number()` (B), which is not blocked and still admits, so B alone satisfies `otherAdmits`. A is refused "… and another account admits the session", but `pickAccount` skips the excluded B. `pickAccount` does not check refusals, so it takes A. The account chosen is the right fallback, but the pick record marks A as both chosen and refused for a reason that is false. This is finding 1.
- **`ShowAccounts`.** With no worktree, the zero file means no reserve line and no hold. In a task worktree, the next pick is B. In the prime, the line shows but the pick is not held. With pacing off, the line is omitted. Correct.
- **`resolvePacing`.** A reserve of 0, -1 or 101 is refused with the example `85`, and 100 is accepted. A missing key comes from the template fill (`TestLoadConfig` expects 85). No other `pacingSettings{}` or `PacingConfig{}` literal leaves the reserve at 0; the only other caller is `config.go:120`. Correct.

**Findings**

1. **LOW, design. `internal/shuttleengine/claudeengine/accountswitch.go:93` with `pickorder.go:211-221`.** `holdOrchReserve` counts the excluded launched account as "another account admits", so `SwitchAccount` records the orchs' account as refused "…and another account admits the session" while still choosing it.
   - This happens when the run recorded no account, or recorded `default`. `excluded` is then the row's account, which `recordBlocked` never blocked, so it still admits (accountswitch.go:45-58, 80-85).
   - `pickAccount` ignores refusals (accountpick.go:52-62), so it takes the held account.
   - The chosen account is right, since it is the fallback, but the pick record's reason is false.
   - Fix: leave the excluded account out of the `otherAdmits` check, for example by giving `holdOrchReserve` the exclude number or filtering it in `SwitchAccount`.

Tool calls:
- One Bash call read `accountconfig.go` 70-90 and `reinterpret.go` 15-40 and grepped for `resolvePacing` callers. My context lacked any other reader of the pacing block or any other `resolvePacing` caller that could leave the reserve at 0.

No throwaway repositories were created.

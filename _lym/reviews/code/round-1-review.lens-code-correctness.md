```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I traced each function and branch the diff adds or changes with concrete inputs.

**List: function or branch — case run — verdict**

- `dobbyengine.lookupAccountWithPlace`, task walk with a pin: Pin "B" → returns "B", source 0, the pin place. Correct.
- Task walk, chain task (no account) → beam file `account: B, task_account: C` → prime: returns C at index 1. Correct.
- Task walk where the beam file has `task_account: ""` and `account: B`: `checkTaskSetting` gives "" with set true, so the walk falls through to `account` and returns B. Correct.
- Task walk where the head entry has an account and an absent beam sits above it: the head returns before the beam is reached, as the old walk did. Correct.
- Orch walk with a beam head whose file sets only `task_account: C`, prime `account: D`: C is skipped and D at index 1 is returned. Correct.
- Orch walk over an entry place: the entry's account field is skipped. Correct per D11.
- Absent beam in either walk: returns `AccountBeamAbsentError` with `TaskIsBeam` = !head.Entry. Correct.
- Nothing set: the template's `account` gives auto. Correct.
- `task_account:` written as YAML null in a place file: refused as "must be …". Acceptable.
- `LookupAccount` and `lookupWithPlace` routing: an entry head goes to the task walk, a prime or beam head to the orch walk, `TaskAccountKey` always to the task walk. Correct. The generic walk no longer special-cases `account`. Correct.
- `checkTaskSetting(task_account, "")` returns "" with no error, also in `LoadConfig` and `CheckLocalValues`. Correct.
- `hubgeom.worktreeAccount`: a task kind sets `chain.Pin`, a beam kind forces head Entry false and ignores the pin, the prime gets a prime-only chain and the orch walk. Correct.
- `hubgeom.listedAccount` with a pinned task row "A" and entry account B: the pin wins, source 0, not inherited, so the cell reads "account A". Correct.
- `listedAccount` with an unpinned auto row whose letter is A, value inherited: "auto → A (inherited)". Correct.
- `listedAccount` when the stat fails with something other than ENOENT: the entry is marked unread and the error joins the failures. Correct.
- `readEntryAccounts`: a board that does not read gives nil, so the README shows each entry's own field. Open tasks and notes only. Correct.
- `boardcli.listedAccountCells`: a prime or board read error marks every cell not read; otherwise it maps each cell's `Text()`. Correct.
- `ListedAccount.Cell`/`Text`: an unread or unresolved cell never gets "(inherited)". A letter with a row shows the letter. auto with a row shows the arrow. Correct.
- `boardView.accountCell`/`accountText`: nil modes give the own field; an unread cell gives plain text; a resolved cell gives a code span. Correct.
- `normalizeTask`: nil RunSettings passes; `beam.task_account` in run_settings is refused for any kind, with a way forward. Correct.
- `runprofile.RefuseAccountSetting`: `task_account` is refused before `account` is checked; other modules pass. Correct.
- `claudeengine.decideRow` at launch:
  - Pinned task row A with setting B → stays A, pinned. Correct.
  - Unpinned row A with setting B → B, unpinned. Correct.
  - Unpinned auto row whose number is still mapped → the row is kept. Correct.
  - Prime holding a row marked pinned → the pin is ignored and the row is rewritten unpinned. Correct.
  - Unusable pinned row → the pin is dropped silently and the setting resolves. Acceptable.
  - The setting callback errors → nothing is written. Correct.
- `decideRow` in keep mode keeps the row, pin included. Fresh mode clears it. Pin mode sets `Pinned`. Correct.
- `accountSetting(pin)` with no `Account` callback: returns the pin, else auto. Correct.
- `SetAccount("auto")` and `SetAccount("default")`: fresh mode through the hub lookup, unpinned. `SetAccount("B")`: pin mode. `SetAccount("2")`: pinned with value "2". Correct.
- `SetAccount("auto")` when the chain resolves a letter whose number is unregistered: refused, and the refusal's way forward is wrong. **Finding 1.**
- `HeldAccount`: `Pinned` comes from `pinOf(kind)`. Correct.
- `ShowAccounts` for a task whose value comes from a beam's `task_account`: the line is labelled with the wrong key. **Finding 2.**
- `readBeamSettings`/`readBeamSetting` for `TaskAccount`: the place goes to `SetBy`, and an absent beam reads as unread. Correct.

**Findings**

1. MEDIUM · design · `internal/shuttleengine/claudeengine/accountrow.go:216-223` (`unregisteredRefusal`)
   - **Summary:** for a task worktree the refusal names `lym claude account set <auto|letter>` as the way forward, but `set auto` can no longer move a task off an account letter that the hub's settings above the task resolve to.
   - **How it fails:** `set auto` now runs the fresh resolution through `c.accountSetting`, which resolves the same letter from the chain and hits the same unregistered-number refusal. Before this change, `set auto` wrote auto into the row and so did move the task off. The refusal at launch and the refusal of `set auto` itself therefore point to a step that fails again.
   - **Evidence:** `accountverbs.go:58-60` (auto goes to fresh mode with `c.accountSetting`), `accountrow.go:136,165-167`, `accountrow.go:217`.

2. LOW · design · `internal/shuttleengine/claudeengine/accountverbs.go:186-193` (`ShowAccounts`)
   - **Summary:** the resolved line is always labelled `beam.account` (`accountSettingKeyName`), even when the value came from a beam's or the prime's `beam.task_account` or from the pin.
   - **Example:** the output reads `beam.account C, set in <beam>/beam.yaml` when `task_account: C` decided, so it names the wrong key.
   - **Evidence:** `accountverbs.go:186-193`; `accountrow.go:67`; `tasksetting.go:196-221`.

No tool calls made. I created no throwaway repositories.

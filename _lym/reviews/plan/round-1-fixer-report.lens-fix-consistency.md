```yaml
lens: fix-consistency
outcome: reported
```

**Task:** check the card 6 change (the moved test file listed under `**Edit:**`, the `**Create:**` group removed) against its surroundings.

**Findings: LOW**

1. **LOW** — `_lym/plan/06-retire-board-server.md:13` (the new Edit entry) against the decision record's wording.
   - **Summary:** the fix departs from the arbiter's entry, which prescribes a Delete plus a Create. The file is now an Edit.
   - **Evidence:**
     - The review says the entry reads "Card 6 (06-retire-board-server) names the moved test as a Delete and a Create".
     - The plan now holds no Create group, so the card and the record disagree.
     - The review's gate note says this departure needs a parent ruling.
   - **Handling:** the fixer-report should record the departure explicitly. The plan itself is consistent with the gate.

**Checked and consistent:**
- **Prose, lines 86–88:** it still describes the file as carried to `internal/hubview/owneronly_windows_test.go` and as `tier0`. That agrees with an Edit target, since the file already exists at that path.
- **No twin left behind:** the grep over `_lym/plan` and `amendment.yaml` finds the filename only in card 6. No other card or document names it.
- **Directory classification:** the Delete entry for `internal/boardserve/owneronly_windows_test.go` is unchanged (line 51). `internal/boardserve` stays `DeleteOnly`.
- **Directory gating:** `internal/hubview` still enters the card gate through the Edit target, as the Create did before.
- **Group order:** no empty `**Create:**` header is left. `**Uses:**` follows `**Delete:**` directly.

**Throwaway repositories created:** none.

**Tool calls:**
1. `grep -rn "owneronly_windows_test"` over `_lym/plan` and `_lym/loom/amendment.yaml`: to find twin references to the moved file, which my context lacked beyond card 6.

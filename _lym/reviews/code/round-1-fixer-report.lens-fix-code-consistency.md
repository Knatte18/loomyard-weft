```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the F1 fix (the widened last bullet of `## Left as they are`) for agreement with its surroundings and coverage of the finding's set.

**Unchecked sets:** none. F1's set, the `viewcli` tests that each copy a hub, was rerun and is fully covered:
- The header and inbox flow is folded.
- `TestListHubs` and the run-panel test are in the first bullet.
- The serve, dev-open, board-write and farm tests are in the changed bullet. None of those four seeds a pair.

The "about one git call" claim agrees with the first bullet.

**Findings:**

- **LOW:** `_lym/landing/summary.md`, `## Left as they are`, last bullet. The first line breaks mid-phrase, inside the list of tests.
  - **Evidence:** the line ends "`TestViewBoard_AppliesEachWriteKind` and", and `TestViewFarm_SwitchesRunTheirVerbsAndAHungChildEnds` starts the next one. The prose line-break rule says "Never break mid-phrase to meet the limit" and asks for a rewrite into shorter sentences instead.
  - **Effect:** the rendered text is unaffected.

**Tool calls:**
- One `grep` for hub and pair builds across `internal/viewcli/*_test.go`. My context held a similar search, but the lens requires rerunning the finding's search.

I created no throwaway repositories.

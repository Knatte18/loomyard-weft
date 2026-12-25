```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the code this diff changes. No findings.

**Code the diff changes**

The diff changes no function, branch or error path. Its only code change is one removed row, `docs/logging-inventory.md`, in the `vocabScanAllowlist` slice in `internal/lymcwd/enforcement_test.go`. I traced these cases through `TestEnforcement_FabricVocabulary`; I did not run the test.

| Function or branch | Case | Result |
|---|---|---|
| `vocabScanAllowlisted(rel)` skip (`enforcement_test.go:627`) | The deleted path, `docs/logging-inventory.md` | Correct: the file is gone, so the walk never yields it and needs no exemption |
| Same | A file recreated at that path that names a side token | Correct: it is now scanned and fails, so the check is tighter |
| Same | The remaining rows, such as `docs/research/` (prefix) and `docs/reference/weaving-glossary.md` (exact) | Correct: untouched, still skipped |
| Same | A file no row names | Correct: scanned as before |
| Slice literal after the removal | Compile check | Correct: `go vet ./internal/lymcwd` passes |

**Behaviour that changed sentences describe, run against the code**

| Code | Case | Sentence |
|---|---|---|
| `recordFailure`, `writeFailure` (`internal/landingshed/verifygate.go:94-111`) | A timed-out, unjudged or budget-only failure with an older record on disk: it writes none and clears the old one | gate-slot: correct |
| `gateRows`, `endedRank` (`internal/hubview/gateruns.go:259-352`) | More than ten ended runs, some failed: failed and blocked first, then latest, cut to the cap | hub-view: correct |
| `TestSide`, `keepHeadTestSide` (`internal/pythonimpact/reader.go:55`, `internal/gatecli/redfirstcheckout.go:317`) | `pyproject.toml` at the root: not test-side, so it keeps the base's text; `x/tests/helper.py`: kept from the head. The Python row's suffix is `tests` | python-hub: correct |
| `windowssetup.go:238-241` | A failed step: prints `Setup failed`, then runs `lym peer start` and pauses | gate-farm: correct |
| `loadAccountConfig` callers | `SetAccount` and `ShowAccounts` migrate the retired list; `ExplainPicks` does not call it itself | claude-accounts: correct for these three; I did not trace `account register` or `account unregister` |
| `testmain.Main` | Calls `costkit.Start` (`internal/testkit/testmain/main.go:155,168`) | child-processes: correct |

**Outside my lens**

`pattern/PATTERN-test-speed.md`, under "Every gate run takes a slot", still says "the non-tier holders `internal/gateslot`'s doc lists". The diff corrected that same claim in `PATTERN-gate-slot.md`.

**Tool calls** (4; no throwaway repository created)

1. Rest of `verifygate.go`'s `checkResult`, the gate-farm step list, the Windows script endings, and the `loadAccountConfig` and `costkit.Start` call sites: my context held only parts of them.
2. `gateRows`, the `board.html` menu, the directory suffixes, the glossary's `weaver` rows and the farm settings: `gateRows` had been read only in part.
3. `go vet ./internal/lymcwd`, a search for remaining references to the deleted file, and the uses of `vocabScanAllowlist`: the scan's skip branch was not in my context.
4. `recordFailure` and `writeFailure`, the Python suffix value, `TestSide`, `keepHeadTestSide`, and the sort and cut in `gateRows`: call 2 cut off before the sort, and the rest were unread.

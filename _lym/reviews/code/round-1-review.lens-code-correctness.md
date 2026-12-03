```yaml
lens: code-correctness
outcome: reported
```

Restating the task: I'm the code-correctness lens. I traced each function and branch the diff adds or changes with concrete inputs.

**Function and branch list**

| Function or branch | Case run | Verdict |
|---|---|---|
| `RefuseRemoval`, new `FieldPairOwnOrigin` case (`internal/fabriccore/removal.go:170`) | Remote, not local, `OwnBySuffix` set, own origin unread | Asks the field, then goes on to the merge probes. Correct. |
| Same case | `LocalMode` set | Skipped. Correct. |
| Same case | `Remote` unset | Skipped. Correct. |
| Same case | The read fails | A `ReadFailures` entry becomes `OriginUnread`, and `refusals` returns `r.originErr`. Correct. |
| Same case | Pair not on a suffix-only branch | Read order is unchanged. Correct. |
| `RemoveFacts.ownBranch` / `ownRecordsBranch` | `OwnBranch=""`, `OwnOnOrigin="me/s"` | Gives `"me/s"` and its records branch. Correct. |
| Same | Both fields empty | Empty, the old behaviour. Correct. |
| `removalOwnBranchActions` | `OwnOnOrigin` set, no local own branch (`inspectPair` returns `OwnBySuffix` only when `firstLocalPairName` found none, so `OwnTaskBranch` and `OwnSiblingBranch` are false) | No local delete is emitted. Correct. |
| `separateOwnTip` / `readOwnRecordsTip` | Same case | `OwnSiblingBranch` is false, so the tip is `""` and no own tag is made. Correct. |
| `isOwnBranchAction` | Same case | The task-branch delete is `knut/s`, not `me/s`, so it is classified normally. Correct. |
| `RemovalJob` | Same case | Main job keeps the colleague's code branch on origin (`DeleteTaskOnOrigin=false`). `Then` deletes `me/s` and its records branch on origin with `WeftTip ""`, leaving the archive to the child. Correct. |
| `RemovalResult` | Same case | `OwnBranch` is `"me/s"` with no own steps. Correct. |
| `originOwnBranch` (`internal/fabricengine/pairbranch.go:253`) | An own name on origin | Returned. Correct. |
| Same | Only one other-prefix match (`knut/s`) | Filtered out, returns `""`. Correct. |
| Same | Two other-prefix matches with records held | Returns an ambiguity error. **Wrong**: see F1. |
| Same | Transport error | Returned. Correct. |
| `removeRun.reader` for `FieldPairOwnOrigin` (`internal/fabricengine/remove.go:254`) | Success | Sets the facts and `originErr=nil`. Correct. |
| Same | Failure | `originErr` set, snapshot copied. Matches the sibling `FieldPairOrigin` reader. Correct. |
| `inspectPair` `OwnBySuffix` branch (`remove.go:511`) | `knut/s` with no local own name | Marked `OwnBySuffix`, `OwnBranch` empty. Correct. |
| `RemoveRefusal` probe vs `removePair` | Probe passes `remote=false` | Now takes a different read path from the remote removal. **Wrong**: see F2. |
| Standing-mark rows (`anchorqueue_integration_test.go`) | offBranch, noUpstream and prunedRef rows, ledger reset per row | Each is restored (checkout back, upstream reset, tracking ref restored, ledger emptied). Correct. |
| `refuseCodePushesNaming(h, "")` | Empty part | The case pattern `**` matches every ref. Correct. |
| Clone-and-reconcile failure rows (`cli_test.go`) | Row 1's healed file is left untracked on disk | Row 2 removes it and makes an empty commit. Row 1's hook is removed in its cleanup. Correct. |
| `TestReadRunPulled` dirty-board step | Cleanup | Restores or removes the board file. Correct. |
| Remaining shared-hub steps (pull, hand-over, leftover, removal seams, teardown) | — | No state leaks into a later step that it depends on. Correct. |

**F1**
- Severity: MEDIUM
- Class: design
- Location: `internal/fabricengine/pairbranch.go:253`
- Summary: A remote removal of a pair on a branch that is its own by suffix now refuses with an ambiguity error when origin holds two branches of the slug under other prefixes.
- Evidence:
  - `originOwnBranch` reads through `originPairBranch` in `PairBranchOriginOnly` mode. That mode reads `FieldPairOtherPrefix` once no own name is found (`internal/fabriccore/pairbranch.go:119-120`).
  - `runPairBranch` errors when that read is ambiguous (`pairbranch.go:74-75`), and `originOwnBranch` returns the error before its name filter runs.
  - `removeRun.reader` then records a read failure (`remove.go:254-261`), and `RefuseRemoval` refuses as `OriginUnread` (`removal.go:156-158`).
  - The own-name read only needs `FieldPairOriginTask` and `FieldPairOriginRecords`. The other-prefix listing cannot change its answer, but it can fail the removal, which went ahead before this diff.
- Fix: read the slug's own names only, through those two fields or `firstOnOrigin` over `pairBranchNames`, without the other-prefix field.

**F2**
- Severity: MEDIUM
- Class: design
- Location: `internal/fabricengine/remove.go:545` and `remove.go:102`
- Summary: The pre-teardown probe `RemoveRefusal` no longer makes the same reads as a remote removal, so the two can now drift, which both comments rule out.
- Evidence:
  - `RemoveRefusal` calls `refuseRemoval` with `remote=false` (`remove.go:546`).
  - The new case asks for `FieldPairOwnOrigin` only when `facts.Remote` is set (`removal.go:170`).
  - So for an `OwnBySuffix` pair the probe skips the origin read, and the remote removal makes it.
  - An unreachable origin, or the F1 ambiguity, refuses the removal after the probe passed.
  - `internal/pairteardown/teardown.go:233-238` uses this probe as the teardown's refusal check before it ends the pair's session and strands. The pair can be left standing with its session already ended.
  - The comments at `remove.go:102` ("makes the same read, so the two cannot drift") and `remove.go:544` are now false.
- Fix: give the probe the removal's remote flag, or keep a remote-only refusal out of the probe-checked set and update both comments.

Tool calls:
1. Read the `refuseCodePushesNaming` body, the standing-mark row setup and the non-test callers of `RemoveRefusal`. The manifest held none of them.
2. Read the standing-mark lines the diff hid (offBranch restore) and the `teardown.go` probe call site. Both were one hop beyond the manifest.

I created no throwaway repositories.

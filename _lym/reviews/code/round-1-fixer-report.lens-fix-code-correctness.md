```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of this round's change set.

I found no wrong results and no broken callers in the changed code. The removal ordering, trying both own deletes, the failed own tag path, the engine's outcome handling, and the `AheadByOnly`, `ResetToOrigin` and `ResetParentToOrigin` signature changes all hold on the inputs I traced. The added tests for F1, F2, F3, F4 and F5 were shown failing against broken code. Findings:

1. **MEDIUM** · `internal/fabricengine/destroy.go`, the new `if tip != head` refusal in `ResetParentToOrigin` (F6). No test catches its removal, and it is the only thing keeping a landing made after the judgement from being reset off the parent.
   - Evidence: the only direct test, the `ParentResetOverATrackedChangeOnARewrittenPathIsRefusedAtDirtiness` row in `broadguards_test.go`, passes the current head and is refused at dirtiness before the check is reached.
   - No `runpusher` or `loomcli` change passes a stale head.
   - A row calling `ResetParentToOrigin(pair, <older sha>)` on a clean pair and asserting that HEAD stands would cover it.

2. **LOW** · `internal/fabricengine/pendingteardown.go`, the loop over `record.WeftTip` and `record.ThenWeftTip` (F12). When the two tips are equal, the listed way forward names the identical `git push … refs/tags/archive/<slug>/<tip>` twice.
   - Evidence: `RemovalJob` sets `Then.WeftTip` to `facts.ownTaggedTip()`, which returns `OwnRecordsTip` even when it equals `taggedTip()`.
   - The `AnOwnRecordsTipTheArchiveTookIsNotTaggedTwice` row expects `checkedOutJob(after)`, so both fields are `after`.
   - The second push does nothing, so the only harm is the redundant text.

Tool calls (2 of 6):
- Grep of `remove.go` and `runners.go` for tag and outcome handling: my context lacked the engine's removal runner.
- Read spans of `remove.go` and `runners.go` (outcome loop, field reads, `runTag`) to check for position-dependent tag handling and local-tag behaviour: not in my context.

I created no throwaway repositories.

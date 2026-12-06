```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix commits for sibling text or twins the change left stale.

**LOW — `Item.Tags` doc comment is stale** (`internal/autonomyengine/item.go:52`)
- The comment reads "Tags are the creel tags of a mailbox item, zero for a dobby line."
- The F2 fix now sets `Item.Tags` for dobby lines. `handRunLine` fills it from `runNoticeTags` and `gateHoldTags`, and `dispatch` reads `item.Tags.Topic` and `item.Tags.Run` for them.
- The field's doc contradicts the new behaviour. `item.go` was not touched by the fix.
- Evidence: `internal/beamcli/dobbyautonomy.go:95-113` (`if tags != nil { item.Tags = tags(slug) }`) against the `item.go:52` comment.

**LOW — `run-notice` stencil keeps two "never relay" sentences while its `question` twin was reworded** (`contracts/stencils/autonomy/autonomy-kind-run-notice.md:13` and `:16`)
- F6's fix dropped "never relay it" from `autonomy-kind-question.md` and added the precedence sentence to the operator and held frames.
- The run-notice fragment still says "...posted to Slack: never relay it." and "Never relay a halt outside the list."
- The run-notice fragment is filled into the operator frame, whose instruction is to relay. The refused-level run-notice case in `dobbynoticestamp_integration_test.go` shows that verdict, so the contradiction F6 names is still reachable.
- The new precedence sentence resolves it, so this is only a stale twin of the rewording.
- The fixer also made no change to `autonomy-kind-run-post.md`; F6 asked for a reword there, but it holds no "never relay" text.

Everything else agrees:
- All three `handRunLine` call sites match the new signature.
- Every `settleForward` caller passes the new arguments.
- The `Deps.Runs` doc matches the new signature.
- The `orchroute/doc.go` wording no longer pins a count.

Tool calls:
1. One grep over `internal`, `contracts` and `docs` for stale references to the changed names and text, plus the `autonomyengine/doc.go` lines naming run and topic. It showed that `item.go` still carries the old `Tags` comment, and my context did not show whether other files restated the changed wording.

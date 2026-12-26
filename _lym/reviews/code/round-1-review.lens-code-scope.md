```yaml
lens: code-scope
outcome: reported
```

Task: trace every change in the diff to the goal points of the board entry, and every goal point back to the changes (lens code-scope).

**Decisions** (decision record alone; it has no `Added after Discussion` entries)
- **G1:** release the ask when the call it belongs to ends, whether allowed, denied or timed out.
- **G2:** release the ask when the agent makes its next call.

**Changes and what they trace to**

| Change | Traces to |
|---|---|
| `SessionSignalAskEnd`, `AgentID` and `Call` on the ask signals, `OpenAsks` (`openasks.go`, `sessionsignal.go`) | G1 |
| `SessionFold`: ask-end case, `interruptedTurnEnd`, `derivedIsAsk` (`sessionstate.go`) | G1; the restored state is forced, since a released ask must read as something |
| `askend.go`, and the ask and ask-end parsing in `signals.go` | G1 |
| `PostToolUse` and `PostToolUseFailure` ask-end hooks (`settings.go`) | G1, allowed and failed calls |
| `PostToolBatch` ask-end hook (`settings.go`) | G1, denied and timed-out calls; stands in for G2 |
| `open-ask` marker: `askRecordingCommand`, `askEndHookStep`, `clearAskMarker` | Forced by the G1 hooks, which run on every tool call |
| `activityStampHook` turned into `activityStampCommand` | Forced: the `PostToolUse` command now has two steps |
| `AskUserQuestion` marker touch, and asks from notifications | G1: "the ask" has one signal kind, whatever raises it |
| `hook-ask-end` verb, `AskEndRecorder` interface, registry accessor, `cli.go` wiring | Forced by the G1 hooks |
| `docs/overview.md` and the `doc.go` files | Forced docs |
| Edits to `signals_test.go`, `settings_test.go`, `hookedit_test.go`; new rows in `hookcmd_integration_test.go` and `sessionstate_test.go`; the denied write in `smoke_turns_test.go` | Tests of G1 and its verb |

No change traces to nothing, so there is no unrequested scope.

**Decisions and what builds them**
- **G1:** built by the changes above.
- **G2:** no change builds it literally. `PostToolBatch` stands in for it.

**Finding**

1. **LOW, class `scope`**, `internal/shuttleengine/claudeengine/doc.go:89-91` (the rule) and `settings.go:603-605` (the hooks).
   - **Summary:** The goal also asks for release "when the agent makes its next call", and the diff rules that out: "Never end an ask on a `PreToolUse`". No hook of a next call ends an ask.
   - **What covers it:** By the diff's own account, `PostToolBatch` fires before the agent's next call (`signals.go:35-37`). Across batches the ask should therefore already have ended by then.
   - **What stays open:** Two cases differ from the goal's wording. A later call in the same batch does not release the ask. If the batch hook is lost or its verb fails, the next call is no fallback, and the ask stands until a later batch or the turn end.
   - **Record of the departure:** The reason is in `doc.go` and in `_lym/landing/summary.md`. The commit message of `b19e996ee` does not mention it, and the decision record has no entry accepting it.
   - **Severity:** LOW, because the reason is sound: releasing on a sibling call would hide a dialog that still stands.

Tool calls: none. No throwaway repository was created.

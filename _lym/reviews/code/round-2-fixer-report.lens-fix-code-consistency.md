```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1 fix (fix-code-consistency lens).

Sets left unchecked: none. F1 is the only finding, and I reran its search (draft offer, triage-agent line, releases none) across `cmd`, `internal`, `contracts` and `docs`.

Findings:

- **LOW** — changed behaviour: a `[dobby triage-agent]` line can now ask the orch to release tasks. `contracts/stencils/autonomy/autonomy-kind-notice.md` was left as it was.
  - It says a status line "asks for no step, bar the two cases below", and that for a `[dobby piecer]` or `[dobby triage-agent]` line the orch should "read it, and settle the stop again yourself when you would have taken another call". Neither case mentions a release.
  - `Triage.Post` sends the line as `KindTriage`, so this fragment does not frame it today (`handLeveledLine`, `instructionOf`). The harm is a stale cross-reference, not a lost release.

No other disagreement found. `autonomy-kind-triage.md` does frame the new line, because a `lym` verdict picks the orch frame at `internal/autonomyengine/item.go` `instructionOf`.

Outside my lens: on a hand-on, the remaining notes' waits are computed without the agent's still-draft tasks. The only cover is the orch doc's "released since the line was sent" rule, which depends on the agent's tasks being released first.

No throwaway repositories created.

Tool calls:
- grep of draft-offer and triage-agent mentions: my context held only a partial earlier search.
- `item.go` and a grep for its stencil use: the context did not show which rules fragment a triage line gets.
- `instructionOf` body: the context did not show how a `lym` verdict is framed.

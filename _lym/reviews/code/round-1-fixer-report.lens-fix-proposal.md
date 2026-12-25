```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 proposal as carried out in `pattern/PATTERN-stencil-ownership.md`, "Engine blocks".

1. **LOW**: the exception now sits between "in Codex's terms" and the colon that introduces the term list.
   - Changed text: "- A Codex copy says what the Claude copy says in Codex's terms, / apart from a rule that works around a fault of the Claude engine's own tool:"
   - Evidence: the list after the colon ("a fresh subagent is `spawn_agent` …", "an edit is `apply_patch`", …) defines "Codex's terms". After the change it reads as an elaboration of "a fault of the Claude engine's own tool", as if those items were the excepted faults. The proposal's instruction to "leave the list of terms below it" as it is causes this. Putting the exception in its own sentence after the list, or in its own bullet, would avoid it.

2. **LOW**: the new exception does not match the sentence it was meant to agree with.
   - Changed text: "apart from a rule that works around a fault of the Claude engine's own tool"
   - Evidence: "Edit directive" says "A rule that works around a fault of one engine's own edit tool stands in that engine's copy alone."
   - Concrete case: a workaround for an `apply_patch` fault goes in the Codex `edit-directive.md` alone. "Edit directive" admits it, but line 61 still requires the Codex copy to say only what the Claude copy says, because its exception covers Claude faults only.
   - The new line is also wider in the other direction. It excepts any Claude tool in any engine block, while the only other statement of the rule is limited to the edit tool.
   - "a rule that works around a fault of one engine's own edit tool" would match.

No further tool calls, and no throwaway repositories created.

```yaml
lens: fix-proposal
outcome: reported
```

**Findings**

- **LOW — `PATTERN.md:49` (F1 run-relay insertion).** The proposed insertion leaves the trailing clause attached to the wrong part of the line.
  - Changed text: `…signed `RELAY`, at every level; with its tick record stale, straight to the orch, with one orch prompt.`
  - Before the fix, `with one orch prompt` qualified the relay route. After the insertion it follows the stale bypass, so it reads as if the stale route carries the one prompt.
  - The background at `pattern/PATTERN-run-relay.md:4` and `:33` says the orch's prompt is the same at every level, so the rule is not changed. The overview line is now ambiguous about what the prompt belongs to.
  - A reader could take it as "with its tick record stale, straight to the orch, with one orch prompt". The reviewer's proposed placement, before `, with one orch prompt`, causes this.
  - A less ambiguous wording is `…signed `RELAY`, with one orch prompt, at every level; with its tick record stale, straight to the orch.` I'd treat this as optional polish, since the meaning survives.

**No findings on the other proposals**
- F1, `lym farm` (`PATTERN.md:22`) and board writes in process (`PATTERN.md:23`): both append cleanly and keep rule texts well under the 280-character cap.
- F2 (`only`) and F3 (`mail to an untented strand only to its hub's orch`): both read correctly.
- F4: the new trigger wording in the spec and stencil is consistent with itself and with the headroom rule the reviewer cited.

**Tool calls**
1. `grep` of `pattern/PATTERN-run-relay.md` for stale/prompt: my context lacked the background's wording on the stale bypass and the orch prompt.

No throwaway repositories created.

```yaml
lens: fix-proposal
outcome: reported
```

Task: challenging the proposals the fix carried out as proposed (F1, F3, F4).

**LOW**
- **Changed text:** the Rule line of `pattern/PATTERN-agent-addressing.md`, `## Tented to untented` (F1).
- **Summary:** F1's proposal stops at the PATTERN section, so `docs/overview.md:1200` still states the refusal without the orch exception.
- **Evidence:** `docs/overview.md:1200` reads "The daemon refuses a post, reply, inject or forward from a tented strand to an untented one, in a hub,". The amended Rule line now says "bar a post, reply or forward to an orch of the sender's own hub", and `docs/overview.md:836` already carries the exception.

F3 and F4: no case found where the proposal is wrong or breaks something elsewhere.

No throwaway repository created.

Tool calls:
- Grep over `pattern`, `docs` and `internal` markdown for statements of the tented rule, plus `validateLine`: my context did not show the other statements of the rule or the post line check.
- Read `docs/overview.md:1199-1206`: the full sentence at line 1200 was not in my context.

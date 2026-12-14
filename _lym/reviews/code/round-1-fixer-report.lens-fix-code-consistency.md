```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1, F3 and F4 fixes agree with their siblings and cover each finding's whole set.

Findings whose set I left unchecked: none.

1. **MEDIUM**, F1's twin left unchanged: `docs/overview.md:1200-1202` still states the tented rule with no exception.
   - **Text:** "The daemon refuses a post, reply, inject or forward from a tented strand to an untented one, in a hub, and a post or reply across hubs and across machines".
   - **Evidence:** in one hub, `refuseTentedMail` lets a post, reply or forward through to an orch of the hub. The fixed Rule line in `pattern/PATTERN-agent-addressing.md:24` and `docs/overview.md:836` both say so.
   - **Context:** the sentences just before it give no exception either, and lines 1200-1202 show no change from `d9c0253a0`. This is the same defect as F1 in a second place.

Everything else I checked agrees:
- **F3:** `doc.go:93-96`, the pattern bullet, the `Inject` doc comment and the `forward.go` header match the new refusal. A grep for "tent" in `cli.go` found no help text to update.
- **F4:** no other copy of the reworded index heading exists. The background Rule in `PATTERN-tent-exits.md` already states the per-day bound.

Tool calls (no throwaway repositories created):
- `git grep` for statements of the tented-mail rule: my context held only some of the files that state it.
- `git grep` for the relaunch wording and Slack budget phrases: my context had no repository-wide search of these.
- `git grep` for the old and new index heading, with the `cli.go` "tent" lines, the overview sentence and the `PATTERN-tent-exits` Rule: none of these were in my context.
- `docs/overview.md:1193-1200` and its line history: to see whether an exception precedes the sentence and whether the branch had touched it.

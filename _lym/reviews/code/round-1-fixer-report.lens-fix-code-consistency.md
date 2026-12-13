```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the F1–F3 fix for agreement with its siblings.

Sets left unchecked: none.

1. **MEDIUM**: `internal/reportengine/costsplit.go`, the `CostShare` comment ("UnpricedSessions counts the group's sessions with a part of unknown cost; such a part adds nothing to CostUSD").
   - For model and role-and-model groups, this states a count the code does not make.
   - With `models [{opus,0.5},{sonnet,null}]`, the session is one of opus's sessions and has a part of unknown cost. `addRun` still does not count it in opus's `UnpricedSessions`, because `unpricedGroups[group]` is set only when that group's own part has a nil cost.
   - `doc.go` words it correctly: "A group holding such a part counts its session". The comment needs the same scoping, for example "counts the sessions whose part in this group has unknown cost".
   - The new help sentence in `internal/reportcli/cost.go` ("A session's part of unknown cost adds no dollars and counts the session as unpriced") is looser too, but it does not say which groups.

2. **LOW**: `docs/overview.md:1076`, the cost report paragraph (F3's set, a twin left as it was).
   - It still describes only the per recipe, profile and stored-record cells and the fit, with no mention of the split by role and model that the `Short` help now names.
   - Neither that paragraph nor the lines right after it mention role or model.

F1 and F2 have no other twins. The raddle "unknown cost" texts concern a different report. The group help in `internal/reportcli/cli.go` ("cost, which asks what landed runs cost in dollars and hours") and `internal/reportcli/doc.go:5` are generic enough to stay.

Extra tool calls (4 of 6), with why my context lacked each:
- Grep for unknown-cost and unpriced text across the report packages, overview and contracts: F1's twins were not all in context.
- Grep for mean-per-run text, including `costmarkdown.go`: F2's twins had not been read.
- Grep for `report cost` summaries and `Short:` strings: F3's twins had been seen only in part.
- Read `internal/reportcli/cli.go:38-56` and counted role or model mentions after the overview cost paragraph: neither was shown in full.

I created no throwaway repositories and edited nothing.

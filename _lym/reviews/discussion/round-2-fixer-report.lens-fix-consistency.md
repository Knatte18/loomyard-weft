```yaml
lens: fix-consistency
outcome: reported
```

fix-consistency: I checked whether the fixer's changes still agree with the sibling decisions, criteria and cross-references they touch.

1. **LOW.** Changed text: D4's new `requires` field and Bound. The go, dotnet and typescript bullets still say each entry carries only its docs.
   - The go bullet reads "`go` with no route, only its docs".
   - The dotnet bullet reads "`dotnet` with no route, only its docs".
   - The typescript bullet reads "`node` and `npm` with no route, only the Node.js download page's link".
   - The fix now has the parser refuse "an entry with no route and no `requires`", so each of these entries also carries a `requires` line.
   - The bullets that list each shipped row's block were left as they were, so they now contradict the parser rule and the Bound below them.

2. **LOW.** Changed text: the D4 Bound sentence "an item with no route is judged present when its program is on `PATH` … Its `requires` line names the fact the verb leaves to the operator". It also covers report-only items that have no `requires`.
   - D6's report-only `claude` program is also an item with no route, judged on `PATH`.
   - It comes from lym's own list, not the table, and no `requires` is given for it. D6 says only "Each carries a docs link, as a table entry does".
   - Read literally, the Bound claims a `requires` line for every item with no route, `claude` included. It should say "a table entry with no route", or D6 should state whether its own items carry a `requires`.

No further tool calls; no throwaway repositories created.

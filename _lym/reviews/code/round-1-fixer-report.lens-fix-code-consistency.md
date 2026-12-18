```yaml
lens: fix-code-consistency
outcome: reported
```

Findings (lens fix-code-consistency; set checked: every site stating the grant's cap rule, plus every doc naming the grant record):

- **LOW** — `docs/overview.md:1838`, the added line "A grant carried into a later generation, whose round numbers start afresh, raises the cap by one."
  - It sits at column 0, while its sibling lines at 1834–1837 and 1839 are indented two spaces.
  - Evidence: `cat -A` of lines 1834–1840 shows the new line without the indent.
  - A markdown renderer may break the list item at that line, so the carried-grant sentence falls out of the item it qualifies. The fix is to indent it two spaces.

The F1 sites the reviewer named are all updated and agree with each other:
- `internal/loomcli/circling.go:728`
- `internal/arbiterstop/budget.go:21-22`
- `internal/shedadapters/doc.go:210`
- `capgrant.go:3`
- `bouncer.go:1358`

The grep over the repo found no other site that states the grant's cap rule. Nothing outside `capgrant.go` names the grant record's file shape, so the new optional `generation` key has no doc to update.

The set I left unchecked is the readers of `HardCapGrant` in tests, such as `escalationfacts_test.go` and `bouncer_escalation_test.go`. The fixer's gate passed over those packages.

Calls made:
1. Grep for the cap-rule phrases across `*.go` and `*.md`. My context didn't hold sites outside the ones the review named.
2. Grep for the grant record's name, plus `cat -A` of `docs/overview.md` lines 1834–1840. I needed to know whether any other doc describes the record, and to see the indentation.

No throwaway repositories created.

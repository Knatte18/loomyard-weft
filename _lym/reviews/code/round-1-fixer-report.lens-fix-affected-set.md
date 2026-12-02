```yaml
lens: fix-affected-set
outcome: reported
```

Checked F1, F2, F4, F5 and F6 against their sets, with one grep each for the first and last and one combined for the rest.

No findings.

- **F1:** `isRunStatus` is the only status splitter in `board.html`, with one caller at line 573, and it is fixed.
- **F2, F5, F6:** no `Webster` remains in `driftengine/doc.go`, `boardengine/doc.go` or `docs/loomyard-overview.svg`. The only `HandbackForWebster` was the renamed row.
- **F4:** the remaining `Webster` mentions in `decision.go` and `loomcli/doc.go` refer to the Webster Master session or its done-check, so they stay accurate.
- **F3:** other places still state the two-field form, namely `loomcli/wiring.go:341`, `loomcli/wiring_commitstatus_test.go:80`, `contracts/orchrole/role-beams.md:125` and `plugins/ly/skills/board/SKILL.md:212`. Each describes the producer form, so the two-field wording is still true, and the review didn't name them. Not raised as findings.

Calls made:
1. Grepped `isRunStatus` and `split(' · ')` in `board.html`, plus `Webster` across the changed docs, SVG, `decision.go` and `status_test.go`. My context lacked the full-file view of those sets.
2. Grepped the `<state> · <producer>` status form across `*.go` and `*.md`. My context lacked the full list of sites that describe it.

No throwaway repositories were created.

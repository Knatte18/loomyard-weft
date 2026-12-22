```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the five new plan cards (25 to 29) against their sibling decisions, cards and cross-references.

1. **MEDIUM**: the search step in cards 25 to 28 can remove inventory rows that D11 says to keep and mark done.
   - **Changed text:** the "Then" list's search bullet. Cards 25 to 27 say "for each deleted test's and stand-in's name ... change each hit to the row or step that now holds the rule, or drop the mention". Card 28 says the same for helpers.
   - **Evidence:** D11 says a removed stand-in's row in `loom-landing.md` or `fabric-batten.md` "say[s] it is done and name[s] what replaced it". A row kept for named tests names them. The acceptance criteria repeat this.
   - **Effect:** cards 20 to 22 spelled this out. Cards 25 to 27 do not, although the second cut is what removes stand-ins such as `runFakes`, `removeRecorder`, `recordingRemover` and `fakeSubstrates`, or changes which tests their rows name. An implementer following "drop the mention" could delete a row, or leave it reading "Not removed".

2. **LOW**: cards 25 to 28 disagree with themselves on whether a new row may be added.
   - **Changed text:** keep rule 2 and "No test is deleted before each of its real-outcome checks stands in an existing row or flow step".
   - **Evidence:** the same cards end with "Rows the card adds to tier0 tables add under ... seconds". Card 25 also says each `autorun_test.go`, `TestParentMergeTip` and `finalize_landingrecord_test.go` rule "moves into a row or a flow step", without "existing". These are rules the review says no `landingcore` row holds.

The rest agrees:
- **Card Index:** the entries and the `After:` chain are consistent.
- **Arithmetic:** the floors, 63520, 59899 and 59900 agree across cards 25 to 29.
- **Overview:** the shared decisions scoped to cards 1 to 24 are not contradicted.
- **Named places:** every `pattern/`, inventory and Go-comment place the fixer's search found falls to one of the new cards.

I made no tool calls.

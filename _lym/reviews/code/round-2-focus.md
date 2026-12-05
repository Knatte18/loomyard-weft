---
round: 2
focus:
  - "internal/gatecli/farmroute.go and its callers in farm.go and farmchoice.go: settle whether any production code still chooses the farm language by a language literal such as go, none or dotnet, or by a map keyed on one, instead of reading a fact from the hub's langtable row."
  - "internal/langtable/langtable.go, languages.yaml and docs/languages.md: settle whether any new row fact is parsed strictly, set on every shipped row, covered by the row-facts test with literal expectations, and listed in the docs' group for it."
  - "internal/langtable/langtable.go Parse: settle whether a table file holding a second YAML document is refused, so no fact after a stray separator is dropped silently."
  - "docs/languages.md red_first_shared_build bullet and the RedFirstSharedBuild field comment: settle whether the text states only what the code does, given that no code outside langtable reads the fact."
---

Focus entries cover the areas where round 1 found defects, for the reviewer to re-check against the code as it stands.

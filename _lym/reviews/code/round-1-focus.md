---
round: 1
focus:
  - "internal/unusedimports/step.go: does the build-after-removal flow match the issue's safety rules (build once, no tests; commit and carry the gate pass on success; restore the files and add a note on failure; hub-configured skip paths honored)? Check the restore path leaves no partial edits."
  - "internal/shedrecipe/entries_format.go and entries_gate.go, internal/loomshed/formatstep.go: is the format step now placed after the gate passes (not before), and does a failed gate leave the files untouched? Check that WithFormatStep and WithFormatStepOnDone call sites and their old names are all migrated."
  - "internal/sourceformat/formatted.go and step.go: does the gate pass carry over to the formatted tree through the existing formatted-trees record, for both the format step and the import step?"
  - "internal/gateslot/config.go, keynames.go, template.yaml, langtable: does the import step have its own switch separate from sourceformat, with a config schema, template and docs that agree? Check the dotnet command line (dotnet format style --diagnostics IDE0005 --severity info --include <files>) and that only branch-changed files are passed."
  - "internal/gatecli/worktreebuild.go and redfirstcheckout.go/redfirstdotnet.go: the refactor sharing the worktree build. Check no behavior change for the red-first checks, and that the deleted tests in redfirstdotnet_test.go are covered elsewhere."
  - "Deleted and renamed tests (formatgate_test.go to formatstep_test.go, entries_implementer_test.go, entries_samplersession_test.go): do the remaining tests still check what they say?"
  - "docs/dotnet-hub.md, docs/languages.md, docs/overview.md, doc.go files, PATTERN-language-table.md: do the docs agree with the code on the step order and the switch names, and was the PATTERN change landed in the code?"
---

Seed focus from the decision record and the diff stat. The record has no Rulings section.

---
round: 2
focus:
  - "internal/gatecli/failurereport.go runKeyLints and internal/loomcli/lintcomments.go: when a gate key lists the comments lint step and the comment lint extensions are empty (a row whose extras kind is none, the template default scoper none included), does the run say it read no file, in a stderr line and in the verb's ok envelope, rather than passing silently?"
  - "internal/gateslot/config_test.go TestConfig_LanguageRowReads: does a test assert the extensions Config.CommentLintExtensions returns per language row, go giving .go and a row without Go extras giving none?"
  - "internal/weaverengine/verify.go cardHint, called from runVerify before WriteVerifyGateReport: when the gate config read fails, is the verify-failure report still written, as internal/websterengine/verifygate.go's module path seam does by degrading to no module path?"
  - "internal/langtable/literalscan_enforcement_test.go impactset exemption Why, and the change description's account of impactset.ModulePath callers: does the text name every ungated read (runModules in internal/gatecli/tierrun.go, narrowToPackages in internal/gatecli/budget.go, goModuleOf in internal/gatecli/gomodule.go) and the condition that reaches each?"
  - "docs/overview.md lint-comments paragraph, the Lint steps section of internal/gatecli/doc.go and the comments lint description in internal/gateslot/template.yaml: does each state that the comment lint reads source files only on a hub whose language row takes Go's gate extras, matching the lint-comments verb's Long help?"
  - "_lym/landing/summary.md Merge danger section: do the Door and Blast radius lines fit a diff that changes what a gate key's comments lint step does on every hub whose row takes no Go extras?"
---

The go-kind exemption sites reached outside their kind are a parent decision and need no reviewer focus.

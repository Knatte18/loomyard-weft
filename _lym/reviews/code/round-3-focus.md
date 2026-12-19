---
round: 3
focus:
  - "internal/shellguard/rows.go#Rows: a ruling chose that no foreign-script row is added when the hub's language row lists no source extension (the `none` row), so such a hub keeps every interpreter, perl, ruby and php included, while hubs whose row lists source extensions keep the refusal and its steer unchanged. Does Rows do that, and does a TestRows_PatternsDenyAndAllow case in internal/shellguard/rows_integration_test.go fail if a `none` hub gets the row?"
  - "Do the texts that describe the foreign-script row agree with that ruling: pythonRefusal in internal/shellguard/rows.go, internal/shellguard/doc.go, docs/languages.md, docs/overview.md, the deny_python comment in internal/shuttleengine/template.yaml, internal/languageconfig/doc.go, the help line in internal/configcli/configcli.go, the golden file internal/shuttleengine/claudeengine/testdata/settings-golden.json and _lym/landing/summary.md?"
  - "Do the engine tests that expect the foreign-script row, TestPrepare_WritesArtifactsAndReturnsConsistentLaunch in claudeengine and TestPrepare_InstallsGuardsFromItsInputs in codexengine, resolve gate.scoper to a row that lists source extensions rather than to the `none` default of internal/gateslot/template.yaml?"
---
The three entries all follow from the one ruling on hubs whose language lym does not know.

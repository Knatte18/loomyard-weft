```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out as proposed (F1 to F4) and look for a case where one is wrong.

No findings.

- **F1:** `strings`, `fmt` and `tiergate` are all still used by `recoverPanic` and `TestDecodeShipped`, so the deletion leaves no unused import. The tier0 gate passed after the change. No other test or code references `glossaryTerms`, since the summary's Tests section was the only other mention and was updated.
- **F2:** The new sentence in `glossary.md` and the extended rule in `glossary-core.md` agree with each other. Nothing breaks elsewhere, because the render tests compare against the embedded `glossaryCoreText` rather than a literal. The Discussion prompt reads the full glossary, so it now carries the core-line rule, which is the intended reach.
- **F3:** The narrowed condition `cmd.Name() == glossaryVerb && cmd.HasParent() && cmd.Parent().Name() == groupName` still matches `lym heddle glossary`, because its parent is the heddle group command. The group's own check on `cmd.Name() == groupName` is unchanged. The integration test that runs `glossary` outside a hub passed in the gate.
- **F4:** The core has no separate `full` line, so scoping the unattended-mode and overnight-mode bans to `full` inside the autonomy line loses nothing. The summary's design note was updated to match, and `lym loom validate-description` accepted it.

No further tool calls made; the context already held every changed file and the gate result. No throwaway repositories created.

---
round: 1
focus:
  - "Scope against the goal: the goal lists the farm keys among what the operator copies, but both presets set no farm key and the hub docs give a reason. Is that omission justified, recorded in the decision record (whose Scope, Decisions and Acceptance criteria sections are empty), and consistent with the goal's list?"
  - "internal/langtable/languages.yaml presets against docs/python-hub.md and docs/typescript-hub.md: does each preset key and value (build command, tier0 fields including dir, timeouts, inert_paths, refuse_raw, language skills/rename keys, shuttle.deny_python) match what the hub doc's later sections tell the operator to set, and do the new doc paragraphs list exactly the keys each preset writes?"
  - "internal/langtable/preset.go parsePresetSetting: a scalar is passed on as its bare text, which drops its quoting, while a mapping or list keeps it. Does setPairs / lym config --set read a bare scalar the same way the YAML author meant it (for example a quoted string that looks like a number, a bool or flow YAML)? Does the flow rendering of a mapping hold for every value shape the presets use?"
  - "internal/configcli/preset.go applyPreset: when a module's write lands but its commit fails, that module is left out of `written`, and refreshBoardAfterWrite is not run for it. Is the envelope's written list and the refusal text accurate about what is now on disk, and does the stop-and-rerun behaviour match doc.go and docs/languages.md?"
  - "internal/configcli/hubwide.go refactor (hubWrite, writeHubWide, reportHubWrite): does setHubWide and editHubWide report exactly as before (preserved field, notice, error texts, layer event recording), and is the result of writeHubWide used the same way by the preset path?"
  - "Tests still check what they say: does TestApplyPreset check every module each preset writes (language and shuttle for python are only counted through commits), and is a preset naming a module the registry lacks (the panic path) caught by a test over the shipped table? Is the langtable parse test's refusal list complete for the shapes parsePreset refuses?"
  - "Comment and doc wording across doc.go, preset.go, languages.md and the hub docs against the repository's comment conventions and wording criteria, including the cobra Long text and the docs/research changes."
---

The decision record holds only the goal, so the answer key for scope is the goal text and the hub docs it names.

---
round: 3
focus:
  - "In docs/research/platform/account-dir-trial-2026-12.md, section 5 (`## 5. Each file under the recommended design`) must answer question 5 for every file section 1 lists. Settle whether `state/hybrid-settings.json`, `state/mcp-discover-verdicts.json`, `mcp-needs-auth-cache.json`, `policy-limits.json.stamp.json` and `.config.json` each have a row, with a loaded answer that matches what session-launch-flags-digest.tsv shows for session 6 (looked up and absent, or not looked up)."
  - "In the same report, settle whether `<config>/ide/` and `<config>/dev-mods/<session>`, which session-launch-flags-digest.tsv shows session 6 listing under the launch flags, appear in section 1's config directory row and in section 5, and whether the report keeps them distinct from `~/.claude/ide/`, which section 1 marks as read whatever `CLAUDE_CONFIG_DIR` says."
  - "In the report's `## What the design leaves open` list, settle whether every config-directory path looked up under the flags and not planted (`keybindings.json`, `themes/` and any added path) is named, and whether no row claims a load the trial did not try."
  - "Settle whether every figure the new or changed rows quote matches the data files in the trial's results directory, and whether the wording `not tried` is used only for paths the trial did not plant."
---

Round 2 left one BLOCKING design finding on section 5 coverage and one decision-class finding on the run count, which belongs to the parent.

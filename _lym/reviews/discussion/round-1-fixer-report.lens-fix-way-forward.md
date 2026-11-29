```yaml
lens: fix-way-forward
outcome: reported
```

fix-way-forward lens: I checked that every refusal, step, row and test the fix introduced can be reached and leads to progress. I found two problems.

1. **MEDIUM.** Concerns D3's provider-file bound: "A provider file outside that list fails the save, naming the path, so credentials files and other sessions' files never enter a recording."
   - **Summary:** As worded, this refusal leaves no way to save a recording. The recorder runs against the operator's live config directory. Files outside the session's own transcript directory and registry entry change there in every run. Recording again changes nothing, so the save fails every time.
   - **Evidence:**
     - Claude Code writes `.claude.json` into the config directory when `CLAUDE_CONFIG_DIR` is set (`internal/shuttleengine/claudeengine/accountenv.go:24`, `doc.go:75`). It sits outside the session's transcript directory and registry entry.
     - The operator's other live sessions write their own registry entries and transcripts into the same directory during a `tier3` run (`claudeengine/resume.go:303-326`; review F4's own premise).
     - The changed text makes any such file "fail the save". The Constraints' way forward is "recorded again", which cannot succeed while those writes go on.
   - **Way forward:** files outside the bound should be left out of the recording, not fail it. The refusal should cover only a file that an engine reader in replay needs and that the bound does not admit.
   - **Second gap:** the "closed list of other paths the kit names" is never populated. If `.claude.json` must be on it, that file holds account data that the secret rule then refuses.

2. **LOW.** Concerns the Constraints line: "A recording that holds a secret is refused at save, naming the path, and is recorded again, never edited."
   - **Summary:** The record names no way to detect a secret. "Recorded again" makes no progress when the secret comes from the fixture or the launch, such as an account environment value in the launch line, because every new recording carries the same value.
   - **Evidence:** D3 lists "account environment" among the seamed readers. A value that the launch exports, or that the session prints into its transcript, recurs on every recording. The changed text names no detector, no fixture change and no exit after repeated refusals.

Calls made:
- Bash `awk` over `internal/shuttleengine/run.go:1590-1715` and a grep of `claudeengine` for config-dir files. My context lacked whether the `inputSleep` callers reach a runner clock, and which files Claude Code writes in the config directory.
  - The `inputSleep` callers are the free functions `requireReadyAgentPane` and `playInputsSent`, which take no runner. D3's clock routing therefore needs a clock parameter threaded through them. That can be done, so it is no way-forward finding.

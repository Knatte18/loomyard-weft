```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, covering whether the fix reached every member of each set-shaped finding's search.

**Unchecked findings:** none were dropped for the tool-call cap. F1, F2, F6 and F7 were re-searched. F3 (tier and build routes) was checked from context, and both are covered. F4 and F5 have no set premise.

**Findings**

1. **BLOCKING** (same class as F1)
   - **Changed text:** the new comment on `runTierShell` in `internal/gatecli/tierrun_memorycap_linux_test.go`, "runs command as the shell of a tier with no memory_mb."
   - **Summary:** the fix added a comment that names the config key by its leaf alone.
   - **Evidence:** F1 cites `PATTERN-config-key-names`, which requires `gate.tiers.<tier>.memory_mb` in a comment. This line shows up as an added line in `git diff main...HEAD`. I did not read the PATTERN text, so whether it exempts test files is unverified.

The other searches found no missed member:
- **F2:** both callers of `runTiedChild` handle the carried-cap kill.
- **F6:** every `scopeArgs` and `runMemoryCapped` caller is updated, and no weight sentence still describes `RunMemoryCapped`.
- **F7:** no wording that calls such a tier "uncapped" remains in `gateslot`, `gatecli` or the template.

Outside this lens: `internal/reedengine/template_posix.yaml:11`, which the fix did not touch, says a test run by the gate "sits in a capped scope of its own". With no pane cap and no tier cap, that scope is not capped.

Tool calls:
- `git diff main...HEAD -U0`, grepped for config keys on added lines (F1): my context had no consolidated view of the added lines after the fix.
- grep for "uncapped" and no-cap wording (F7): the earlier search predated the edits.
- grep for CPU weight, `scopeArgs` and `runMemoryCapped` (F6): the earlier search predated the edits.
- grep for statements about cap kills (F2): my context lacked the sibling statements outside the edited files.

```yaml
lens: fix-code-consistency
outcome: reported
```

The list of findings whose set I left unchecked is empty: I reran the searches for F1 and F2.

**[LOW] The change description's account of the live test is stale.** Text: `_lym/landing/summary.md:31-33`, the `TestSmokeRoleCacheLifetimeBeatsLowerSettingsLayers` bullet under `## Tests`.
- That bullet still says the test reads the transcript and requires every request to ask for `1h`, and that "It ran once against this change and passed."
- It does not mention the new control: the `CACHETTL_PROJECT_PROBE` variable in the project settings, which the session echoes into its output file.
- It also does not mention that the control was red-checked and fails when the probe key is missing.
- This control is the twin of F1's test change, and the review's F1 issue cites this same summary claim as part of its premise.
- Evidence: summary lines 31–33 as read, against the changed test, which now runs `printenv CACHETTL_PROJECT_PROBE` and calls `t.Fatalf` unless the output equals `project-layer-read`.

**F2 has no stale twin.** The search for "status line alone" and its variants under `internal` and `docs` matches only the rewritten `doc.go:565`. No other doc still says outside-hub open settings hold the status line alone.

No throwaway repositories were created.

Tool calls:
1. Grepped `internal` and `docs` for "status line alone" and its variants, and `docs` and `_lym/landing` for the test name and its project-settings wording. My context held only `doc.go`, not the other docs.
2. Read `_lym/landing/summary.md` lines 20–40 to see the matched test bullet in full, and grepped `claudeengine.go` for the `OpenLaunch` status-line doc. My context held neither.

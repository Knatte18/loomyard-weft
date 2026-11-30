```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the board entry's goal points, and each goal point to the changes that build it.

**Decisions** (the decision record has no `Added after Discussion` entries)
- G1: Drop the pawl blocks from the shipped profiles and drop pawl from the default profiles.
- G2: The README's Settings line and `lym board profiles` list only recipes a profile acts on.

**Changes → decision**
- C1, `internal/runprofile/template.yaml`: drops `defaults.pawl` and the `pawl` block from `speed`, `light`, `solid` and `wide`. Traces to G1 directly.
- C2, `internal/runprofile/reinterpret.go` and `internal/configreg/configreg.go`: adds `PawlDefaultReinterpretationID` and `ReinterpretPawlDefault`, shares `dropUncoveredDefault` with the arras rewrite, and registers the new reinterpretation before the jacquard carry. Forced by C1.
  - On an existing hub, the follow drops shipped pawl blocks. A tuned `defaults.pawl` would then name a profile that has no pawl block, and the file would not load (`internal/runprofile/reinterpret.go:84-92`).
  - PATTERN-config-layers requires a reinterpretation for this kind of meaning change (`pattern/PATTERN-config-layers.md:145`).
  - C2 also delivers G2 on existing hubs, because the defaults line is rendered from `profiles.Defaults` (`internal/hubgeom/beammodes.go:250-254`).
- C3, `internal/runprofile/doc.go` and `docs/overview.md`: rewrites prose that C1 left stale. This covers the claim that pawl's perch reads `loom.code`, and the arras-only paragraph about upgrades. Forced by C1/C2.
- C4, test updates in `internal/runprofile/runprofile_test.go`, `internal/boardcli/verbs_test.go`, `internal/configreg/configreg_test.go` and `internal/configsync/configsync_test.go`: the tests assert C1's template and C2's registration and rewrite. Forced by C1/C2.
- C5, commit `65e0f862f`: re-breaks the comment lines that C3 changed. Forced by C3.

**Decision → changes**
- G1: built by C1, with C2 carrying it to existing hubs.
- G2: built by C1 for a fresh hub and by C2 for an existing hub.
  - Both the defaults line (`internal/boardengine/beammodes.go:237-251`, via `readHubSettings`) and `lym board profiles` render from the loaded profiles, so neither needs a change of its own. `internal/boardcli/verbs_test.go:1132` pins the defaults.
  - A pawl block or default that the operator set stays. That is operator-owned config, so it is not a gap in G2.

**Findings:** none. Every change traces to G1 or G2, or is forced by a change that does. Each goal point is built.

Tool calls: none.

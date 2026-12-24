```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering everything outside the diff's lines that its changes affect.

**List: per change, the set found**

1. **`solid`/`wide` `darn` and `sampler` values in `internal/runprofile/template.yaml`** (2/3 and 3/4). All covered:
   - `internal/runprofile/runprofile_test.go` `TestTemplateLadder`: updated. `darnCode` also sets the expected `sampler` rounds.
   - `internal/runprofile/reinterpret_test.go:204,255,401,462`: read the whole template and assert no rewrite. No round value appears in the parts I read.
   - `internal/configcli/configcli_integration_test.go:489-528`: updated.
     - `solidDarn` matches only solid's block, and `lightDarn` only light's.
     - `solidDarnBase` now equals wide's block, but no later replace searches for it here.
   - `internal/hubreconcile/ensure_integration_test.go:494-501,615,651-652`: updated.
     - `solidDarnBase` equals wide's block here too. The replace with count 1 hits solid's, which comes first.
   - `internal/configsync/configsync_test.go:937-943,1090-1091,1194-1216`: uses light's blocks, or blocks it plants itself. Still true.
   - `internal/configsync/testdata/profiles-flat.yaml`: fixture of an older template, with its own values. Rightly unchanged.
   - `internal/battencli/runsettings_test.go:92-99`: uses light and the darn default (light). Still true.
   - `internal/boardcli/verbs_test.go:1254-1257`: asserts names and defaults only. Still true.
   - `internal/loomcore/riskbudget_test.go`: passes its caps in as literals. Unaffected.
   - `internal/loomcli/wiringfamily_pairbudget_test.go`: updated, comments and the round-4 escalation included. It holds what was `riskbudget_integration_test.go`, which `2e40ce8b3` folded in.

2. **Code that reads the values.** Covered, no change needed:
   - `withRiskBudget` (`internal/loomcli/riskbudget.go:41`) and `perchHardCap` (`circling.go:567`) take any valid pair.
   - Batten's Seed-Child copies the block.
   - The hub reconcile carries the new values where the file still holds the base's.

3. **Statement of the one-round cap.** Covered:
   - `template.yaml` header and `internal/runprofile/doc.go`: both corrected, and true against the blocks.
   - `docs/overview.md:759`: names the ladder without counts. Still true.
   - `README.md:67`: "The task's run profile sets each review's budget of rounds." Still true.
   - `contracts/specs/board-entry-types-spec.md:43-46`: says `solid` and `wide` give more review. For darn this is now true again.
   - `contracts/specs/beam-triage-spec.md:29,84` and `raddle-template-agent.md:82`: no round count. Still true.
   - `internal/loomengine/template.yaml:26` ("1 by default"): describes the module default, not a profile. Still true.
   - `internal/beamcli/mergeparent.go:17-24`: uses the hub's budget, not a profile. Unaffected.
   - `docs/research`: excluded by the decision record.
   - Bolt's `profiles.template-base:12` still holds the old line. The post-upgrade reconcile rewrites it, and it is outside the diff.

4. **PATTERN entries.**
   - No `PATTERN.md` or `pattern/` text I found states the cap, and no changes are declared.
   - `PATTERN-config-layers`: the change alters a template default, not a key's meaning, so it needs no reinterpretation. The entry also says to add nothing for hub files.
   - `PATTERN-config-key-names`: the new prose names no config key.

5. **Commit messages and stencils.**
   - The messages match the diff. No `Pattern-Departure:` trailer is needed.
   - The changed loomcli test file differs from the one the record names only because that file was folded into it. That is not a departure.
   - The diff changes no stencil.

**Findings:** none.

**Tool calls**
1. Searched tests for template string replaces and asserted caps, and read `mergeparent.go`'s budget comment. My context listed the test files but not these uses.
2. Searched docs, contracts, pattern files, commands and code for other wordings of a Code-Review round count. The earlier search used narrower wordings.
3. Read `runsettings_test.go`, the `loom.code` template lines, and the `reinterpret_test.go` and `configsync_test.go` template uses. My context had only truncated matches.

I created no throwaway repositories.

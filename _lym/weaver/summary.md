# Plan: each launch writes its manifest, a parity test compares the engines per seat, and lym shuttle manifest prints both

## Batches

- `01-heddle-standing-keys`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/heddleengine/render.go`, `internal/heddleengine/render_test.go`, `internal/heddleengine/target.go`
  - Pattern departures: none
- `02-manifest-record`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/shuttleengine/manifest.go`
  - Pattern departures: none
- `03-claude-manifest`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/shuttleengine/claudeengine/manifest.go`, `internal/shuttleengine/claudeengine/manifest_test.go`, `internal/shuttleengine/codexengine/manifest.go`, `internal/shuttleengine/codexengine/manifest_test.go`
  - Pattern departures: none
- `05-engines-with-seams`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/shuttleengines/shuttleengines.go`
  - Pattern departures: none
- `06-seat-parity`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/shuttleparity/fixture_test.go`, `internal/shuttleparity/parity.go`, `internal/shuttleparity/parity_test.go`, `internal/shuttleparity/seats.go`, `internal/shuttleparity/seattables.go`
  - Pattern departures: 6: Compare each seat's Codex manifest against Claude's: PATTERN-code-conventions — internal/shuttleparity names the claude and codex engines as constants, because the parity comparison is between two named engines by definition.
- `07-producer-table`: done after 1 attempt(s)
  - Files changed outside its targets: `contracts/stencils/shed/shed-template-driver-notify-watched.md`, `contracts/stencils/shed/shed-template-driver-notify.md`, `contracts/stencils/shed/shed-template-driver.md`, `internal/loomcli/battenwatch.go`, `internal/loomcli/battenwatch_test.go`, `internal/loomcli/driverprompt.go`, `internal/loomcli/driverprompt_test.go`, `internal/loomcli/driverresumeline.go`, `internal/loomcli/start.go`, `internal/loomengine/driverprompt.go`, `internal/loomengine/driverprompt_test.go`, `internal/shuttlecli/manifest.go`, `internal/shuttleparity/fixture_test.go`, `internal/shuttleparity/producers_test.go`, `internal/shuttleparity/scan_test.go`, `internal/shuttleparity/seats_test.go`, `pattern/PATTERN-engine-parity.md`
  - Pattern departures: none

## Verify gate fixes

- Fixer 1 on rung 1, ending done, was given:

```
Weaver hands this failure to a verify fixer, which fixes it and commits; Weaver then runs the verify again.
Verify gate failed (evaluation 1; the session may be re-prompted 2 time(s)).
Failing identities:
- github.com/Knatte18/loomyard/internal/lymcwd.TestEnforcement_LocationLiterals/tree-scan (test)
    internal/lymcwd/enforcement_test.go:996: lymcwd.Location composite literals found outside internal/lymcwd, use lymcwd.NamedWorktree:
    /home/knatte/Code/loomyard-LYMHUB/weaver-bench-quality-b1/internal/shuttleparity/seattables.go:321:14
Full log: /home/knatte/Code/loomyard-LYMHUB/weaver-bench-quality-b1/.lym/verify/verify-8.log
No recorded card touched a failing package.
```

- `a1b2af1fa13208361a25e9f5b72f62414a5eb4a0` fix: build the parts-plan stand-in location through lymcwd.NamedWorktree

```yaml
lens: forced-edits
outcome: reported
```

I reviewed the plan for edits that its changes force outside the members a card names. I found two build breaks, both from moving a file into package `farmserve`, plus a few smaller gaps.

**BLOCKING — card 8 (farm-rig), `serve_test.go` package switch:** after the switch, `serve_test.go` loses a helper the external package still declares, so `lymnet/farmserve`'s tests stop compiling.
- `lymnet/farmserve/serve_test.go:598` and `:643` set `opts.DpkgStatus = dpkgRecording`.
- `dpkgRecording` is declared in `lymnet/farmserve/provision_test.go`, which stays `package farmserve_test`.
- Card 8 says `serve_test.go` "uses only exported names of the package". It uses this external-package test helper too.
- No card moves `dpkgRecording` into the rig or switches `provision_test.go`'s package clause.
- Fix: add `lymnet/farmserve_test#dpkgRecording` to card 8's moved set (into `rig_test.go`). Check `provision_test.go`'s own users of it, which would then need the same switch or a copy.

**BLOCKING — card 14 (farm-run-session-flow), `listenerdial_linux_test.go` package switch:** the same break.
- `lymnet/farmserve/listenerdial_linux_test.go:60`, `:74` and `:82` call `farmExit`.
- `farmExit` is declared in `lymnet/farmserve/probe_integration_linux_test.go`, which stays `package farmserve_test`.
- Card 14 says `waitState` is the one helper that file needs. It also needs `farmExit`.
- Fix: move `farmExit` into `rig_linux_test.go` (switching `probe_integration_linux_test.go` too), or keep `listenerdial_linux_test.go` external and put `waitState` in an external-package linux support file instead.

**LOW — card 8 Intent, a wrong claim:** it says `options` is used outside `serve_test.go` (by the namespace and sshd tests). In both of those files `options` is a local variable, never the helper (`sshd_integration_linux_test.go` passes `options` to `peerengine.SSHCommand`), so nothing forces an edit there.

**LOW — card 2 (drift-rig), partial helper set:** card 2 claims that after it no tree writer or fixture helper remains outside the two rig files, but its list misses some.
- Missing: `recordTestAsk` (`judgesnapshot_test.go`), and `withKey`, `withKeys`, `templateConfig` (`config_test.go`).
- `expectationBaseline` (`expectation_test.go`) was never checked.
- It names "the judge fixture's" type without its glyph.
- Fix: list these members, or narrow the claim.

**LOW — cards 26 and 34, a guard reason that may go stale (D8):** `cmd/lym/testonlycode_linux_test.go` has two allowlist entries whose `Why` text names these packages' tests as callers.
- Line 69 names `internal/beamcli`'s and `internal/orchcli`'s tests as callers of `boardengine.WriteHold`.
- Line 75 names `internal/beamcli`'s tests as callers of `slackengine.WriteSetup`.
- Today's callers are in `internal/orchcli/underadopt_integration_test.go`, `internal/beamcli/dobbydeps_integration_test.go`, `status_integration_test.go` and `dobbydeps_test.go`.
- The cuts trim `TestUnderOwnHold` and fold the beamcli dobby tests. Neither cut card says to recheck those reasons once a package's last caller goes.
- Fix: cards 26 and 34 check that each named package still calls the function, and edit the reason when it does not.

**LOW — card 21 (orch-cut), a `//testtiming:keep` reason in scope:** at `internal/orchengine/prompt_test.go:213`, the keep reason on `TestRenderPointers_OneLineNamingTheirPaths` names `TestRenderPointers_MultiLineOverrideFails` as its covering test. Card 21 cuts the wording half of that test, which makes the reason wrong. Card 21's general "comment naming a deleted test" clause should name this line.

Calls I made, each for something my context lacked:
1. The package clauses of the farmserve test files and their uses of starthost and serve helpers: context had no package clause per file.
2. Whether package `farmserve` declares the moved helpers' names: needed for the collision check; it does not.
3. Quarry resolve of the `Uses`/`Edit` glyphs in cards 9–33 not taken from a quarry answer, plus the `testonlycode` reasons: all resolve.
4. The callers of `WriteHold` and `WriteSetup`: needed to judge the allowlist reasons.
5. A scan of external-package helpers used by `serve_test.go`, `ramroot_integration_linux_test.go` and `listenerdial_linux_test.go`: found `dpkgRecording` and `farmExit`.
6. A check that those two uses are real calls, and of serve helpers used by other external files: both real; no other user.

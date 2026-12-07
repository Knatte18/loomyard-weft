```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each signature or behaviour the diff changes, find everything that calls, reads or asserts it.

**Per change, the set found and whether it is covered:**
- **`hubregistry.Records.AreaOff` becomes `func() AreaCheck`.** The set is every `AreaOff:` composite literal: `hubregistry.go:104`, `area_test.go:27`, `hubregistry_test.go:43`, `slackcli/wiring_geometry_test.go:52`, `machinecli/sweep_integration_test.go:92`, `creelcli/cli_test.go:507`, `creelcli/hubdirectory_test.go:54,59,64` and `cmd/lym/areahubrefusal_integration_test.go:131`. The `Records` doc says StateDir and AreaOff must be set. Covered: every literal is updated.
- **The `export_test.go` `AreaOff` var becomes a func `(proc, hubPath)`.** The set is `TestAreaOff` (`area_test.go:159,167,195`). Covered.
- **`Records.IsAreaHub` now asks for a fresh check per call.** The set is `machinecli/hubs.go:74,88` and `creelcli/hubdirectory.go:238`, plus `isAreaHub` and `lookupHub` in `creelcli`. Covered: the answers are unchanged.
- **`Proc.IsAreaHub` moves from `file.go` to `inside.go` and becomes a one-shot judge.** The set is `hubgeom/areaboot.go:157`, the `inside_test.go` rows and the `file.go` file header. The header is not covered: see finding 1.
- **`areacli.findAreaHub` uses one judge per walk.** The set is `FindAreaHub` and its doc. Covered: the doc's claims still hold.
- **`claudeengine.recordedHubAccountDirs` takes the `Area` mark from `Live`.** The set is its doc ("leaves out every area hub") and `machineusage_test.go`. Covered.
- **Survey preamble and index outcome.** Judged against `PATTERN-research-preamble`: status stays `open`, the index entry opens with "open" and agrees with the report, and the rest of the report is unchanged. Covered.
- **PATTERN entries.**
  - `PATTERN-test-only-code`: `Proc.IsAreaHub` and `NewAreaJudge` are still reached from production (`hubgeom`, `areacli`, `hubregistry`), and `AreaOff` stays in `export_test.go`. Covered.
  - `PATTERN-file-length`: no file nears the cap. Covered.
  - Declared PATTERN changes: none declared, so there is nothing to land.
- **Commit messages.** The range carries no `Pattern-Departure:` and no `Loosened-Check:` trailer. The `Root-Cause:` trailer belongs to the handler's review.

**Findings**

1. LOW, consistency, `internal/areaengine/file.go:2`. The file header still says the file "tells whether a hub is an area hub", but the diff moved `Proc.IsAreaHub` out of `file.go` into `inside.go`, so `file.go` no longer holds that function. The `inside.go:2` header now claims it, so the two headers disagree. Evidence: `internal/areaengine/file.go:2`, the `file.go` symbol listing (no IsAreaHub), and diff piece 004, lines 22–33. Fix: drop "and tells whether a hub is an area hub" from the `file.go` header.

No throwaway repository was created.

Tool calls:
1. Grepped every `AreaOff:` literal, listed the `file.go` symbols and grepped `.md` mentions, because the context lacked the full literal set and `file.go`'s remaining contents.

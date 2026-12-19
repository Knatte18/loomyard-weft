# Card 26 — beam-rig

**Edit:**
- `internal/beamcli#beamHub`
- `internal/beamcli#taskHub`
- `internal/beamcli#startCreelDaemon`
- `internal/beamcli#rootHoldJSON`
- `internal/beamcli#landingHub`
- `internal/beamcli#startPrimeOrch`
- `internal/beamcli#orchMailHub`
- `internal/beamcli#writeAutonomy`
- `internal/beamcli#postedMails`
- `internal/beamcli#journaledPosts`
- `internal/beamcli#postedMail`
- `internal/beamcli#journaledPost`
- `internal/beamcli#refusalPrefix`
- `internal/beamcli#relayMailPrefix`
- `internal/beamcli#postedNotice`
- `internal/beamcli#readHubWorkspace`
- `internal/beamcli#archiveOwnerTagsOnCodeOrigin`
- `internal/beamcli#commitAnchorMarker`
- `internal/beamcli#seedBattenRun`
- `internal/beamcli#writeTextFile`
- `internal/beamcli#dobbyRunFixture`

**Uses:**
- `internal/beamcli/export_test.go`

**Intent:**
Make `internal/beamcli/hubtemplates_integration_test.go` the package's one `tier1` rig over `internal/hubforge` (D3): it holds the hub templates already, and takes the hub, creel daemon, prime orch and mail helpers the `tier1` files each declare.

- First, before any card changes the package's tests, run `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/beamcli -out .scratch/test-redundancy-test-cut-cli-misc.md` from the repository root, the overview's `## Shared Decisions` command.
  It is the package's before-cut report, taken while every test still stands, since cards 29 to 32 delete tests before the cut card runs.
  Its stderr line `redundancy: github.com/Knatte18/loomyard/internal/beamcli (<n> tests)` and its candidate list are the evidence; the file is not committed.
  When the command fails or is refused, the card names the failure in its report, and the package's deletions go by D5's criteria alone.

- From `dobbydeps_integration_test.go`: `startCreelDaemon`, `rootHoldJSON` and `landingHub`.
- From `dobbynoticestamp_integration_test.go`: `startPrimeOrch`, `orchMailHub`, `writeAutonomy`, `postedMails`, `journaledPosts`, their types and the two prefixes.
- From `dobbytrace_integration_test.go`, `dobbyleftover_integration_test.go`, `ownerarchive_integration_test.go` and `dobbyruns_test.go`: `postedNotice`, `readHubWorkspace`, `archiveOwnerTagsOnCodeOrigin`, `commitAnchorMarker`, `seedBattenRun`, `writeTextFile` and `dobbyRunFixture`.
- The file stays `untagged`: it holds no test function.
- `export_test.go` keeps exporting `BeamHub`, `TaskHub` and `StartCreelDaemon` to the external package's `tier1` files.
- The three `writeBoard` closures and the repeated config-home `t.Setenv` pairs fold into one rig helper in card 33, once its deletions leave their callers.
- The `tier0` fake worlds (`createWorld`, `landWorld`) stay per verb (D3), and `dobbyreexec_integration_test.go`'s process helpers stay with the external re-exec test.
- A move changes no name and no body, so no caller changes.

Bound: the rig adds no new kind of stand-in (D3).
No test is added or removed, so the `tier0` run time does not change.

**ImpactSummary:** Test-only inside `internal/beamcli`: about twenty helpers move into the hub-template file, names unchanged; no production file or other package changes.

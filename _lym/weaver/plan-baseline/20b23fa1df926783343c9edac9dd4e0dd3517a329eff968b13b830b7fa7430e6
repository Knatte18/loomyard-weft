# Card 21 — orchcli-rigs

**Create:**
- `internal/orchcli/harness_test.go`
- `internal/orchcli/rig_integration_test.go`

**Edit:**
- `internal/orchcli#startHarness`
- `internal/orchcli#newStartHarness`
- `internal/orchcli#fakeStarter`
- `internal/orchcli#scriptedCreel`
- `internal/orchcli#popError`
- `internal/orchcli#starterFunc`
- `internal/orchcli#saveSeedState`
- `internal/orchcli#readStateFile`
- `internal/orchcli#envList`
- `internal/orchcli#claimAnswer`
- `internal/orchcli#harnessRunsWindowTitle`
- `internal/orchcli#warningText`
- `internal/orchcli#newTestCLI`
- `internal/orchcli#runVerb`
- `internal/orchcli#fakeStrands`
- `internal/orchcli#fakeAdd`
- `internal/orchcli#fakeReplace`
- `internal/orchcli#requestAt`
- `internal/orchcli#pauseHubAt`
- `internal/orchcli#requestedAt`
- `internal/orchcli#requestedAtText`
- `internal/orchcli#startCreelDaemon`
- `internal/orchcli#startHubOrchDaemon`
- `internal/orchcli#postedMails`
- `internal/orchcli#undeliveredEntries`
- `internal/orchcli#writeBeamAutonomy`
- `internal/orchcli#refusalCase`

**Uses:**
- `internal/orchcli#fakeCreel`

**Intent:**
Give `internal/orchcli` one `tier0` harness and one `tier1` rig, separate support files (D3).

- First, before any card changes the package's tests, run `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/orchcli -out .scratch/test-redundancy-test-cut-cli-misc.md` from the repository root, the overview's `## Shared Decisions` command; the range leaves out the package's `tier3` smoke tests.
  It is the package's before-cut report, taken while every test still stands, since card 24 deletes tests before the cut card runs.
  Its stderr line `redundancy: github.com/Knatte18/loomyard/internal/orchcli (<n> tests)` and its candidate list are the evidence; the file is not committed.
  When the command fails or is refused, the card names the failure in its report, and the package's deletions go by D5's criteria alone.

- `internal/orchcli/harness_test.go`, `untagged`, folds the start harness and the verb runner: it takes `startHarness` with its methods and every helper of it from `start_test.go` (`startHarness` to `warningText` above), and the verb runner `runVerb` with `newTestCLI`, `fakeStrands` and the request helpers from `cli_test.go` (`newTestCLI` to `requestedAtText`).
  `newStartHarness` already builds on `newTestCLI`, so the file holds one CLI fake under both entry points: `startHarness.run` for a start and `runVerb` for a cobra verb.
- `internal/orchcli/rig_integration_test.go`, support only and `untagged`, is the rig over `internal/hubforge`.
  It takes the creel and hub-orch daemons and the mail readers of `pushnotifier_integration_test.go` and `writeBeamAutonomy` of `notifyhalt_integration_test.go`, the helpers the kept flows of D4 use.
  Card 24's flows open their hubs with `hubforge.CopyHub` and `AddPairWith` through it.
  `refusalCase` of `refusal_integration_test.go` moves into it too, beside the daemons, since card 24 deletes that file and folds its refusal rows into `TestOrchInBeam`.
- `runDobbyHelper` and its environment names stay in `enddobby_integration_test.go`, since `TestMain` re-executes the test binary into that stand-in process; `fakeCreel` stays in `fakecreel_test.go`.
- A move changes no name and no body, so no caller changes.

Bound: neither file adds a new kind of stand-in (D3).
No test is added or removed, so the `tier0` run time does not change.

**ImpactSummary:** Test-only inside `internal/orchcli`: about twenty-five helpers move into two support files, names unchanged; no production file or other package changes.

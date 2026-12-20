---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The withheld paths are resolved in the verb and passed to the stage as --unreadable flags, since the stage runs on the policy's environment, which can move them. The rules are built from the paths themselves, one except-grant per directory above each, instead of fixed levels under the home. The docs say the restore reads every path but the withheld token files, not every path but lym's credentials, since a token file a hub's policy names stays readable."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
---

## What changed

- F1: the restore's `TMPDIR` is the run directory's `lymtemp.SessionDir`, passed in as `Request.TempDir` and granted write.
- F2: `readRules` in `internal/restorebytes/stage.go` leaves out lym's credential directory, the old-place token files, gh's `hosts.yml` and fnm's npmrc files.
  The fact the fix named as unverified is `githubclient.CredentialDir`, read in `internal/githubclient/credentialdir.go`.
- F3: the events file lies in a second temp directory, passed as `Request.EventsPath`, which the restore may not write.
- F4: the node-count claim is gone from the report and the change description.
  The C# row rests on the multi-node estimate, and the proposed figure is unchanged.
- F5, F6: the package doc and the report state that UDP is neither fenced nor counted, and describe the real home; the `agent` column value is `real`.
- F7: `docs/tenter-network.md` points at the measured cold restores.
- F8: `Summary.Refused` counts refused requests, printed as `refused_requests`.
- F9: Reproducing has the loomyard call and `dotnet nuget locals all --list`.
  The report did not record which command ran the migration;
  in an empty `HOME` on this machine that command created `.local/share/NuGet/Migrations/1`.
- F10: the report states that none of the three hubs sets `beam.gate_host`, so each resolves `auto`, which names no one gate host, and that every run was made on `neve`.
- F11: the restore gets `Pdeathsig` (`stage_linux.go`, `stage_other.go`), started on a locked OS thread.
  That the signal follows the starting thread is what `internal/proc/tied_linux.go` states.
  A process the restore itself starts can still outlive it, and the `RunStage` doc says so.
- F12, F13, F14: the refusal texts and the `BudgetEvent` doc.

Commits:

- `fdd6c5070`: every finding but F7.
- `6fc3d1830`: F7.
- The last commit on the branch: the self-check changes.

Red-checked, each through `lym gate test --host local` with the code broken:

- `TestRestoreBytes_MeasuresAConfinedRestore/TheStageReadsNoWithheldPath`: with no path added to the withheld set, the stage exited 0 where 1 is wanted.
- `TestRestoreBytes_MeasuresAConfinedRestore/AnotherHomeStillWithholdsTheAccountsCredentials`: with the account paths dropped, the run logged no `--unreadable` for the account's credential directory.
- `TestSummarizeEvents_SumsTunnelsPerHost/TwoHostsAndABudget`: with `summary.Refused++` removed, `Refused` was 0 where 1 is wanted.

No test covers the inside-a-tent branch of `credentialPaths`, the parent-death signal (F11), or the events file's and temp directory's placement (F1, F3).
The farm refused the later runs, its lym build differing from this hub's, so those ran with `--host local`.

## Gate findings

The verify command failed before any test ran: its host is the farm, and the farm on `septim` runs lym build `3bb3ddc3280a` against this hub's `eb5f9c9c4c5c`.
No change to the repository clears that, so nothing in the tree changed.
`lym gate test --host local --gate code-burler-fix` passed on the committed tree:
tier1 452 of 452, tier5 36 passed and 1 skipped, tier0 guard 211 of 211.
The verify command fails the same way until the farm takes this hub's runs or the gate's host admits this machine.
The parent was told in creel message 10424.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.

## Self-check

- fix-code-consistency, MEDIUM, a call with another `HOME` leaves the account's credentials readable: fixed; the account home's token paths are withheld too, through `githubclient.DefaultTokenPaths`.
- fix-code-consistency, LOW, the report's Method sentence names one writable measurement directory: fixed.
- fix-code-correctness, MEDIUM, the stage refuses inside a tent, which cannot list `/`: fixed; the verb withholds nothing inside a tent, whose own start check already does, and the rows that pass `--unreadable` are left out there. Not run inside a tent.
- fix-code-correctness, LOW, no test fails if the verb stops passing the credential paths: fixed with a row that reads the logged stage arguments.
- fix-proposal, MEDIUM, the same in-tent refusal: fixed, one change with the correctness finding.
- fix-proposal, LOW, the 31 KB estimate is not shown to be the larger cold case: fixed; the report and the change description say no cold multi-node restore was measured.
- fix-proposal, LOW, token files a hub's policy names stay readable: fixed by stating it in the package doc.

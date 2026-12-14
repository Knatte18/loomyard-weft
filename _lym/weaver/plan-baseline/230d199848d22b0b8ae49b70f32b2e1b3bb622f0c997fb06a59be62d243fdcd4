# Card 6 — start-script-keeps-release

**Create:**
- `plan:cmd/lym#farmRefuseReleaseCommand` -> `func farmRefuseReleaseCommand(args []string)`

**Edit:**
- `cmd/lym#runFarm`
- `cmd/lym#farmExitUnknown`
- `internal/gatecli#startScriptRun`
- `internal/gatecli#renderStartScript`
- `internal/gatecli#farmStartCmd`
- `internal/gatecli#startFarmOverSSH`
- `internal/gatecli/farmdoc.go`
- `internal/gatecli#TestStartScript`

**Uses:**
- `internal/gatecli#newStartScriptRig`
- `internal/gatecli#startScriptRig`
- `internal/gatecli/doc.go`
- `plan:internal/farmserve#RefuseStoredRelease`
- `plan:internal/farmwire#RefuseReleaseMode`
- `plan:internal/farmwire#RefusePreviousFlag`
- `plan:internal/lymdirs#FarmPreviousReleaseDirName`
- `plan:internal/testkit/releasekit#Signer`
- `plan:internal/testkit/releasekit#Release`
- `plan:internal/testkit/releasekit#Plugin`

**After:**
- `3-farm-pin-and-records`
- `4-farm-takes-pushed-release`

**Intent:**
The start script `lym gate farm start` writes no longer replaces a server that runs a release (D5).
It brings back only an earlier release, recording the failed one as refused first (D4).
This closes the root cause's second path.

`cmd/lym`'s farm modes gain `lym farm refuse-release [-previous] <cause>` (`farmwire.RefuseReleaseMode`, `farmwire.RefusePreviousFlag`).
`runFarm` dispatches a first argument of `farmwire.RefuseReleaseMode` with a cause to `farmRefuseReleaseCommand`.
That command calls `farmserve.RefuseStoredRelease` on the install directory, the directory of the running executable as `farmServe` takes it, with the cause and `promote` set by the flag.
It exits 0 once written, and `farmExitFailure` with the error otherwise.
The mode runs no start probe, so a binary whose probe failed for a cause other than the machine still runs it.
`farmExitUnknown`'s usage line names the mode, and `runFarm`'s doc comment names it and drops its paragraph on a caller of another build updating the server, which card 4 ends.
The mode is what the decision record's Exports call the `lymfarm` subcommand the start script needs, now that the farm server is `lym`.

`renderStartScript` adds to the script's header values:
`release_sig`, the stored release's signature (`<install dir>/lym-release/manifest.sig`, from `lymdirs.ReleaseDirName` and `ReleaseSignatureFileName`);
`release_manifest`, the stored release's manifest (from `lymdirs.ReleaseDirName` and `ReleaseManifestFileName`);
`previous_sig`, the previous-release record's signature (from `lymdirs.FarmPreviousReleaseDirName` and `ReleaseSignatureFileName`);
`refuse_mode` and `refuse_previous`.
Its header comment says a farm holding a release runs the installed or previous release and fetches nothing.

`startScriptRun` gains a branch ahead of today's logic, taken while `release_sig` or `previous_sig` exists, that is, while the farm holds a release or a promotion of the previous one was cut short.
Every run of the refuse mode in this branch is the refuse step:
- It runs `"$server" "$farm_command" "$refuse_mode"` under the server's lock (`unlocked`), with a cause, and with `"$refuse_previous"` where the bullets below say.
  The step first runs `unlocked true`, whose status tells a held lock apart from a failed run.
  While a server holds the lock, the script records nothing and execs the installed server's serve mode, which hands the pairing to the running server.
- When the installed binary cannot run it, it runs the same command with the previous server, when one is executable.
- When neither succeeds it runs nothing and stops.
  When a run exited `farmExitFailure`, the mode ran and failed its write, and the way forward is: free the install directory of whatever blocks the write, then start the farm again.
  Otherwise no binary ran the mode, and the way forward is: remove the stored release, `<install dir>/lym-release`, on the farm machine as the farm user, then start the farm again.
  With no stored release, the directory it names is the previous-release record's.

The branch then goes in this order:
- While `release_sig` is absent and `previous_sig` exists, a promotion was cut short.
  Before any probe the refuse step runs with `"$refuse_previous"`, which finishes the promotion and records nothing.
- It probes the installed server. A pass runs it; a failure on the machine stops the script as `probe_or_stop` does.
- A probe that exits 0 but prints another version than `$version`, of this server or of the previous one below, records nothing and runs nothing.
  The script stops with the way forward: a signed deploy whose `lym` speaks handshake version `<n>`.
  `probe` returns a status of its own for it, which the rest of the script treats as any other failure.
- On any other non-zero exit, when the update record already names the installed server's SHA-256 and `release_manifest` does not, an earlier start was cut short after it recorded the failure.
  The script records nothing more.
  A previous server whose SHA-256 `release_manifest` names and whose probe passes is put at the installed path as below.
  Its probe failing on the machine stops the script as `probe_or_stop` does; otherwise, without such a server, the script stops with the remove-the-stored-release way forward.
- Otherwise it probes the previous server when one is executable and `previous_sig` exists; a failure on the machine stops the script.
  It then records the failed release before it runs anything, through the refuse step, with `"$refuse_previous"` when that probe passed and a cause naming the installed release's failed start probe.
- With a previous server whose probe passed, the record has made the earlier release the stored one.
  The script then puts the previous server at the installed path under the server's lock (`unlocked`), as `restorePrevious` does, and runs it.
  A move that fails stops the script with the blocked-write way forward, so the failed `lym` is never left installed beside a stored earlier release.
- With no previous release that passes, the record has dropped the failed release, and the script goes on to today's logic as a farm holding no release.
  Its run loop then skips `lymfarm.previous`, which is no release that passes.
- It fetches nothing in this branch.

`startFarmOverSSH`'s doc comment says the script fetches this hub's build only while the farm holds no release.

Without a stored release, today's logic runs as it does now (D5: it still fetches the pairing's build or bootstraps when the farm holds no release).
One change: no fetch, the early one or the last one, takes a build the update record names as refused.
When that build is the pairing's and no installed or previous server passes its probe, the script stops instead.
The stop's way forward is a newer signed deploy on the key-holding machine, whose start then bootstraps its new `lym`, or, on a hub with no release key, a hand deploy of a new `lym` on the hub's machine (D4).
So a hub whose build is the release that just failed stops there rather than fetching that build again.

`farmStartCmd`'s `Long` text and `internal/gatecli/farmdoc.go`'s paragraph on the start script say the farm swaps to a release only by update,
and that while it holds one the start runs the installed or previous release and fetches nothing.

Test `TestStartScript` (tier1) gains these subtests on `newStartScriptRig`, whose built `lym` carries the refuse mode.
Each that runs the refuse mode writes a copy of the built `lym` into the install directory under a name of its own.
A failing installed release is a script that execs that copy for the refuse mode and exits 1 for its probe, so the mode's executable directory is the install directory.
- `AnInstalledReleaseWhoseProbePrintsAnotherHandshakeVersionStopsAndRecordsNothing`: the install directory holds an installed script that prints another version and a stored release naming it.
  The script stops with the handshake-version way forward; the installed server and the stored release are unchanged, the update record names nothing and no fetch file appears.
- `AFarmHoldingAReleaseRunsItsInstalledServerAndFetchesNothing`: the install directory holds an installed `lym` of another build than the pairing's (`buildOf`-style appended bytes) and a stored release naming it.
  The installed server starts, and no fetch file appears.
- `AnInstalledReleaseThatFailsItsProbeStartsThePreviousReleaseAndRecordsTheFailure`: the installed release fails its probe, the previous one is the built `lym`, and the previous-release record names it.
  The previous server starts from the installed path, `lymfarm.previous` is gone, the stored release becomes the previous record's, and the update record names the failed build and serial.
  The script run a second time starts the same server, and the update record still names only the failed serial.
- `AnInstalledReleaseThatFailsWithNoPreviousIsRecordedAndItsBuildNotFetched`: the installed release fails its probe, no previous server exists, and the pairing's build is the failed release's `lym`.
  The script stops with the newer-signed-deploy way forward; the update record names the failed build and serial, the release directory holds no release, and the listener answered no bootstrap request.
The existing subtest `AnInstalledServerOfAnotherBuildTakesTheHubsBuildUnlessTheFarmRefusedIt` holds unchanged, since its farm holds no release.

**ImpactSummary:** the start script's text, `cmd/lym`'s farm dispatch and the start's docs change; the script stays frozen in its existing modes and gains one; `TestStartScript` is the only test that runs the script.

**Commit:** 6: Keep a farm's release through its start script

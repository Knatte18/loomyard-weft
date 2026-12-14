```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the code paths that already run and touch what D1–D8 introduce or change.

**Findings**

1. **BLOCKING — D5 / D4: the farm's start script still installs an unsigned build.**
   - `lym gate farm start` writes the starting hub's start script on the farm, and a gate call can also start it in the background.
   - That script fetches the pairing's build whenever the installed server is a different build and no server is running. The fetch checks only the SHA-256 the pairing named, then probes the new binary and installs it. The previous server is kept.
   - OSL46, with its own hand-made `lymfarm`, can therefore put its build back on the farm. It only needs to start the farm while the farm's server is down, for example after Septim reboots or after a drain.
   - This undoes D5's rule that only a verified, newer release changes the farm's server. The record covers the listener's update frames only and says nothing about the start script or the bootstrap fetch.
   - Evidence: the comment on `startScriptRun` in `internal/gatecli/pair.go` says "It first fetches the pairing's build when the installed server is of another build. It does so only while no server runs … A fetched build whose probe passes takes the installed server's place". The bootstrap request in `internal/farmlisten/bootstrap.go` serves any binary the hub keeps, by digest.
   - Fix: D5 should cover the start-script fetch and the bootstrap. Either the script fetches only a release's `lymfarm`, verified against the farm's pin, or it never replaces an installed server that is a verified release.

2. **MEDIUM — D4: rolling back to the previous server leaves the stored release out of step.**
   - When a start finds that the swapped server fails its probes, it restores `lymfarm.previous`. The farm's update record also refuses a failed build for good.
   - After a rollback, the release the farm stored still has serial N, but the server running is the older binary.
   - D4 then offers release N to listeners, and they install a `lym` whose `lymfarm` the farm cannot run.
   - Evidence: the explore result on `restorePrevious`, and the `startScriptRun` comment "Otherwise it runs the installed server, or else the previous one".
   - Fix: the farm should offer only the release whose `lymfarm` hash matches the server it is running, and should drop or mark a stored release whose swap failed.

3. **MEDIUM — D6: the listener restarts itself partway through its own install.**
   - The listener is one of the `selfexec` callers (`gatecli/farm`). D6 step 2 renames `lym` over the running binary, and steps 3 and 4 (the plugin mirror and the release record) come after it.
   - Once the new file has shown on two polls, the listener can re-exec before steps 3 and 4 finish. That leaves the plugin cache stale and no release record written.
   - A machine that has no release record cannot push or verify a later offer at the right serial. The record is silent on this.
   - Evidence: the explore result that `internal/selfexec` re-execs every listed long-lived caller when the file's identity changes on consecutive polls.
   - Fix: write the plugin cache and the release record first and rename `lym` last. Alternatively, hold the re-exec while the install lock is held.

4. **MEDIUM — D6: a hand deploy on a linked machine is silently overwritten.**
   - D6 installs whenever the offered release's `lymfarm` hash differs from this machine's.
   - So a `tools/deploy` run by hand on OSL46, even at a newer commit, is replaced by Neve's release at the next offer.
   - That may be intended, since every machine is to run one version, but D6 and Scope never say so. An operator who hand-deploys a fix to a linked machine would lose it without warning.
   - Fix: state it in D6. Alternatively, make `tools/deploy` on a machine with a pin warn or refuse.

5. **LOW — D7: the deploy cannot start listeners when run from a tent.**
   - The listener start refuses inside a tent (`hubgeom.RefuseHubDaemonInTent` in `internal/gatecli/farm.go`).
   - If an agent session runs the production deploy, D7's listener start fails, and the record does not say what the deploy does then.
   - Evidence: `internal/gatecli/farm.go` line 101, which my context held.
   - Fix: D7 should say that a refused start is reported and the deploy still succeeds.

6. **LOW — D4 / D6: the bootstrap may not find the release's `lymfarm`.**
   - The listener answers bootstrap requests only from the kept binaries in the hub's `.lym/farm/lymfarm-bin`.
   - After a D6 install, the new `lymfarm` must be kept there too, or a fresh farm bootstrapping from this hub finds no binary with the release's digest.
   - The record does not say whether the keep step runs after an install. I did not confirm when that directory is filled.

**Paths traced**

- D1, release written by `tools/deploy`
  - `otherLymBinaries` build-info check: survives.
  - `configengine` build stamp, which reads the binary's commit info: survives.
  - `stencilstore` production channel: survives.
- D2, static `lym`
  - `buildvcs.OfFile` and the commit stamp: survive. A static build keeps the commit info.
- D3, pin file and key
  - `machinecli` verbs and the credential dir: survive. No existing path writes either file.
- D4, farm verifies and swaps
  - Update path with its probe and refused-build record: survives if gated.
  - `restorePrevious` and the start probe rollback: breaks (finding 2).
  - Per-hub pairings: survive.
- D5, no unsigned swap
  - Listener update frames: fixed by D5.
  - Start-script fetch and bootstrap request: breaks (finding 1).
- D6, install
  - `selfexec` re-exec of the listener and other long-lived processes: breaks on step order (finding 3).
  - `tools/deploy` hand deploy on a receiver: overwritten silently (finding 4).
  - Plugin cache mirror: survives.
  - Kept-binary dir for bootstrap: unclear (finding 6).
- D7, listener start
  - Tent refusal: breaks when the deploy runs in a tent (finding 5).
  - Start lock: survives.
- D8, glossary: no code path.

**Tool calls**

1. `grep` for `lymfarm.previous`, `FarmServerBinDirName`, `restorePrevious` and bootstrap in `internal/gatecli` and `internal/farmlisten`: my context lacked who installs and keeps farm binaries outside the update path.
2. `sed` of the start-script section of `internal/gatecli/pair.go`, plus a grep of `farmssh.go`: my context lacked the rules the start script uses to fetch and install a server.

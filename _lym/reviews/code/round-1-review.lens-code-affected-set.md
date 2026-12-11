```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change the diff makes, I looked for what reads, calls or asserts it, and judged whether the diff left that set wrong.

**Per change: the set I found, covered or not**

- **`planReconcile` and `ownWindowsHoldingNoStrand` gained `recordBound`.**
  - Set: `reconcileLocked` and `TestPlanReconcile`; no other caller shows in the diff.
  - Covered.
- **`Resume`, add `--if-absent`, the dead-name reclaim, `RemoveStrand`, `ReplaceStrand`, `launchStrandLocked` and `EndStrandProcess` now route through the record-pane helpers.**
  - Set: `reedengine/doc.go`, `identity_test.go`, `reconcile_test.go` and the `lifecycle.go` file-length ratchet.
  - Ratchet: `cmd/lym/filelength_test.go` moves `lifecycle.go` from 1278 to 1256, which matches the 22 net lines removed.
  - Covered.
- **`RemoveStrand` is now selected in `internal/strandbroker`.**
  - Set: the `cmd/lym/removestrand_test.go` allowlist, the `PATTERN-shuttle-provider-seam.md` bullet and the `Loosened-Check:` trailer on `c6ebdc3`.
  - All three land together. Covered.
- **New hidden `loom broker-run` verb.**
  - Set: the `resolvePersistentPreRun` skip, `loomcli/doc.go`, the `docs/overview.md` loomcli line and the `runproc` role and doc.
  - Covered.
  - The grep found no other enumeration of loom's hidden verbs in tests or docs.
- **Prompt-engine guard and launch-spec parity guard.**
  - Set: `promptengine_enforcement_test.go`, a new `HandWrittenInForwarder` row and `shuttleparity` `skippedPlaces`.
  - Each exempts `brokerrun.go` by file name, as the parent amendment asks. Covered.
- **New creel broker verbs.**
  - Set: `protocol.go`, `server.go`, `creelengine/doc.go`, `creelcli/doc.go`, the `docs/overview.md` creel entries and `server_test.go`.
  - Covered.
- **`ErrDaemonNotSpawnedUnderTest` and the dobby tick.**
  - Set: `spawn.go`, `creelcli/doc.go`, `beamcli/doc.go`, the `docs/overview.md` beamcli line and the tier1 tick test.
  - Covered.
- **`RunAndSync` in `webstercli`.**
  - Set: `lym webster run`, which still carries its own copy of the same logic.
  - Not covered; see finding 2.
- **`strandbroker` package docs.**
  - Set: `doc.go` and the `docs/overview.md` entry.
  - Mostly covered; see finding 3.
- **The D9 note.**
  - It is on the board as the `creel-mail-sender-identity` note in `closed-area`. Covered.
- **`lymdirs` names.**
  - `ReedIdentityDirName` and `BrokerRunDirName` are already in the base, in `lymdirs/dirs.go` and `doc.go`, and are not changed by this diff. Covered.
- **Declared PATTERN changes.**
  - This diff changes only `PATTERN-shuttle-provider-seam.md`, which matches the allowlist change. I read no list of declared changes beyond that.

**Findings**

1. **MEDIUM, class `consistency`: the `Pattern-Departure: PATTERN-lym-files` trailers name an entry that does not forbid the change.**
   - Location: commits `80e9816a` and `628974f1`.
   - Evidence:
     - `pattern/PATTERN-lym-files.md:57-61` says a worktree's state a confined session must not reach sits under the per-user state directory.
     - `pattern/PATTERN-lym-files.md:97-102` names `ReedIdentityDirName` and `BrokerRunDirName` as such directories.
     - The rubric counts a trailer on an entry that does not forbid the way as a finding.
   - Fix: drop the trailers.

2. **LOW, class `consistency`: `RunAndSync` copies `runCmd`'s run, sync and error-composition body instead of sharing it.**
   - Location: `internal/webstercli/run.go:53-67`.
   - Evidence:
     - The copy is the same logic as `runCmd`'s `RunE` at `run.go:143-167`: the `ErrRunBusy` skip, the `run &lt;outcome&gt;` or `run ERROR` label, the two failure messages.
     - Two copies of the message wording can drift.
     - The run-wide fix is to have `runCmd` call a shared helper, or `RunAndSync`.

3. **LOW, class `consistency`: the `strandbroker` docs say it does no I/O beyond its run directory, but the package also holds the shell.**
   - Location: `internal/strandbroker/doc.go:1-3` and the `strandbroker` line in `docs/overview.md`.
   - Evidence:
     - `handler.go`, `handlerfacts.go` and `handlereffects.go` in the same package read reed, fabric and shuttle config, and spawn and register processes.
     - `doc.go` also says "Handler is the shell" in its `# Handler` section.
     - The opening sentence and the overview line state the pure-core claim for the whole package. Reword both to cover the core only.

**Tool calls**
1. `git grep` for `RunAndSync`, hidden-verb lists such as `pusher`, and doc mentions of `broker-run` and `request.json`. My context had no other callers.
2. `Read` of `internal/webstercli/run.go` lines 78-168, for `runCmd`'s body. Only the diff of `RunAndSync` was in context.

I created no throwaway repositories.

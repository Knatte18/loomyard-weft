```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I traced what reads, asserts or describes it, and checked whether the diff leaves any of it wrong.

**Per change, the affected set and whether it is covered:**

1. **The start script's order** (`startScriptRun`: fetch first, the lock, the refused-build check, `install_fetched`).
   - `docs/gate-farm.md` 67–73: covered.
   - `internal/gatecli/farmdoc.go` Farm section: covered.
   - `pair.go` `farmPairCmd` Long text, lines 97–99: covered.
   - `farmssh.go` `farmStartCmd` Long text, lines 411–414: covered.
   - `startFarmOverSSH` doc comment: covered.
   - `startScriptRun` doc comment: covered.
   - The `renderStartScript` header line written into the farm's script (`pair.go:700`): **not covered** (finding 1).
   - `lymdirs.FarmPreviousServerName` and `FarmServerLockName` doc comments (`internal/lymdirs/dirs.go:334-347`): **not covered** (finding 2).
   - `TestStartScript` subtests that put a server of another build in place first (`cut` at lines 242 and 253, the other-version script at line 269): their names and comments still hold, because the fetch-first path ends in the same outcome.
   - `ABootstrapAnswerOfAnotherDigestIsDeletedAndNeverExecuted`: updated to allow the lock file.
2. **New script values `record` and `lock`.** Only the script reads them, and both use the existing lymdirs constants. Covered.
3. **`probe`'s return-code contract (0, 1, 2) and the new `probe_or_stop`.** Only the script calls them. The stop message on a machine failure is unchanged, and the tests at lines 291 and 311 assert it. Covered.
4. **`pruneFarmServers` and the `farmServerKeepPrefix` constant.**
   - Both call sites of `startFarmOverSSH` prune: `pair.go:279` and `farmssh.go:478`.
   - `keepFarmServer` now uses the constant.
   - `farmlisten.Options.Binaries` comment (`run.go:41-44`) and the `lymdirs.FarmServerBinDirName` comment (`dirs.go:251-253`): both still true.
   - `docs/gate-farm.md`, `farmdoc.go` and the start Long text: covered.
   - `TestPruneFarmServersKeepsOnlyTheBuildsInUse` was added.
5. **Rule documents.**
   - `PATTERN-gate-farm`: the farm binary already travelled over the bootstrap request, so no clause changes.
   - `PATTERN-lym-files`: the `.lym` cache directory is pruned and nothing new is placed.
   - `PATTERN-test-isolation`: the new subtest starts the script through `rig.start`, which goes through `lymbin.StartFarm`.
   - This directive declares no PATTERN changes, so there is nothing to land.
6. **Commit trailers.**
   - `Root-Cause:` on 5f97da424 names the probe-before-fetch order, and the diff removes it. Holds.
   - `Loosened-Check:` names the widened install-directory assertion and its cause: the lock file the script now creates before its first fetch. Holds.
   - No `Pattern-Departure:` trailers.
7. **Stencil wording.** The diff changes no stencil.

**Findings:**

1. **LOW, consistency, `internal/gatecli/pair.go:700`.** The header comment `renderStartScript` writes into the farm's start script still reads "fetching it from the hub when no installed one passes its probe". The script now fetches the hub's build first whenever the installed one is another build and the farm did not refuse it. Evidence: `pair.go:700` against `startScriptRun` at `pair.go:646-668` in the diff.
2. **LOW, consistency, `internal/lymdirs/dirs.go:334-347`.**
   - `FarmPreviousServerName` says the file "keeps the farm server an update replaced". The start script's `install_fetched` now also moves the installed server there.
   - `FarmServerLockName` says the running farm server holds the lock. The start script now also takes it, through `unlocked`, to check that no server runs and to install under it.

   Neither comment changed with the behaviour. Evidence: `dirs.go:334-347` and the diff's `unlocked` and `install_fetched` in `pair.go`.

Tool calls:
1. A search of the docs and code for the old start-order wording and `lymfarm-bin`, plus `pair.go` 225–260 and the PATTERN mentions. The manifest had no repository-wide search for other descriptions of the start order.
2. The callers of `startFarmOverSSH` and the comments on `FarmServerBinDirName` and `farmlisten.Options.Binaries`. The manifest did not show the pair path's start call or those comments.

I created no throwaway repositories.

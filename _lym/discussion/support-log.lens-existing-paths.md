```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. For each file, list and invariant the record changes, I traced the code paths that read it to see whether the decision's result survives.

**Findings**

1. **MEDIUM, D6 (scanner fold): the fold pairs a support file with its test file, and the record doesn't say which file the definitions stay in.**
   - `cmd/lym/gitkitspawn_test.go`, `cmd/lym/tmuxkitspawn_test.go`, `cmd/lym/tiersleep_test.go` and `cmd/lym/treesitterlink_test.go` have no `Require` call. They are support files that hold the scanner sets and lists: `gitkitSpawnReference`, `tmuxkitSpawnReference`, `allowedLongSleepers` and the chain search.
   - The `*reference`, `*forms` and `*findings` partner files are each already the scanner's one `tier0` self-test file.
   - Paths that read these files by path:
     - `pattern/PATTERN-test-speed.md` says the set "is defined once in `cmd/lym/gitkitspawn_test.go`" and in `cmd/lym/tmuxkitspawn_test.go`.
     - Comments in `cmd/lym/tierpurity_test.go` cite the same two files.
     - The tier-purity failure text points at `allowedLongSleepers in cmd/lym/tiersleep_test.go`.
     - The `test-cut-reed` run edits that allowlist.
   - If a fold moves a definition into the partner file, the background's "defined in" claim and the tierpurity message go stale. D8 only covers citations of a removed test's name, not "defined in this file" claims, so it doesn't catch this.
   - Each pair is already one table site per scanner, so the fold may cut nothing.
   - Fix: state that the definitions and allowlists stay in the support files under their names, or drop this bullet.

2. **LOW, D6 (root wiring fold): the record doesn't say which test the wiring tests fold into.**
   - `cmd/lym/clitree_test.go` carries a `//lym:` marker. Its `TestCLIForm_EveryCommand` is named in `PATTERN-test-speed` with a `//lym:only` that lists every key but `upkeep`.
   - If the wiring tests become rows of that test, they inherit its marker and guard-step handling. That means they would skip at `upkeep`, and they would run as a guard even when the impacted set leaves `cmd/lym` out.
   - Fix: say the fold builds a new unmarked `tier0` test, separate from `TestCLIForm_EveryCommand`.

3. **LOW, D2 (`internal/beamcli/dobbydeps.go` rule moves) against the peer `test-cut-dobby-batten`.**
   - That run's record relies on "the one production builder (`internal/beamcli/dobbydeps.go`, out of scope)" leaving its new seam unset.
   - D2 extracts the landing-seam and intake rules out of the same builder. The builder still leaves that seam unset as long as the extraction only moves decisions and assigns no new deps field. Review D2 ("no change of behaviour") holds that.
   - Fix: add a line under Open risks, next to the other merge-conflict risk.

**Paths traced**

| Decision | Path | Result |
|---|---|---|
| D2 | `cmd/lym/daemonwakeups_test.go` wait-file lists (orchengine `watchloop.go`/`dobbywatch.go`, orchcli `dobbywatch.go`, driftengine `wait.go`/`spawn.go`, farmserve `connection.go`, `dial.go`, `entry.go` and others) | Survives under D2's bound that a moved function holds no wait or ticker. |
| D2 | `internal/orchengine/seam_enforcement_test.go` | Survives. It checks a package-wide import allowlist over production files, so new pure files pass if they import only stdlib or listed paths. |
| D2 | `cmd/lym/testonlycode_linux_test.go` | Survives. Moved functions are called by production. The production export `driftengine.UpdateScope` is kept for driftcli's and loomcli's tests and is not an export-for-test, so D5 doesn't remove it. Say so to be safe. |
| D2, D8 | `cmd/lym/filelength_test.go` ratchet (`internal/beamcli/dobbydeps.go` 1137, `internal/driftengine/verify.go` 1314, `internal/orchcli/start.go` 1029, `internal/orchengine/watcher.go` 1153) | Survives; D8 lowers or removes each entry. |
| D2, D3 | Directory-keyed lists: `cmd/lym/ghguard_test.go` (`internal/beamcli/`), `cmd/lym/removestrand_test.go` (`internal/orchcli/`), `cmd/lym/farmroute_enforcement_test.go` (`lymnet/farmserve/`) | Survive; new files fall under the same directory keys. |
| D8 | `cmd/lym/networkmodule_test.go` `lymnet/farmserve/a_test.go` | Survives. It is a made-up fixture path in a self-test row, not a real file. |
| D5 | `tierpurity` and `hermeticenv` path-keyed allowlists | Survive. They key only `cmd/lym` guard files, and D6 keeps every guard file. |
| D5 | Other guards' lists naming test-file paths of the five non-cmd packages | None found, so deletions there break no list. |
| D4 | One test file names one tier (`impactset.FileTier`) | Survives where D3 keeps the `tier0` harness and the `tier1` rig in separate files (orchcli, beamcli) and the folded drift `tier1` cases stay in `tier1` files. |
| D7 | `lymnet/farmserve` cost line | The record's claim holds: `lymnet/testkit/testmain` has no cost code, so the git-call figure has no source. |

**Tool calls**

1. Grep of repository lists naming test files of the six packages. My context had only the `daemonwakeups` and `networkmodule` hits.
2. Grep of the orchengine seam guard's scan and of the test-only allow list. Neither was in my context.
3. Grep of `cmd/lym` list entries keyed by the packages' paths. I needed this to look for path-keyed lists beyond the ratchet.
4. Tiers and markers of the files D6 folds. My context didn't show which files were support files.
5. Grep of `gate.tiers.tier5.watch_paths` in `gate.yaml` and `_lym/config`. It found nothing, so whether a farmserve test file rename falls outside the `tier5` watch paths is unchecked.

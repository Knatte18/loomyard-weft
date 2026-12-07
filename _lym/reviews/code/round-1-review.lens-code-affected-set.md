```yaml
lens: code-affected-set
outcome: reported
```

**Lens: code-affected-set.** I checked everything outside the changed lines that the diff's changes reach, and whether each member is still right.

**Per change, the set found:**
- **Setup script moved from the hub's `.lym/farm/` to `farm-machines/&lt;host&gt;-&lt;port&gt;/` under the per-user state dir.**
  - `lymdirs` `dirs.go` and `doc.go`, `farmdoc.go`, the help text in `pair.go`, and `docs/gate-farm.md` lines 25–46 and 90–95: covered.
  - `docs/overview.md`: covered.
  - `gateslot` `doc.go:131`, `template.yaml:87`, `config.go:113`, the messages at `farmserve` `provision.go:319` and `probe.go:117`, and `pattern/PATTERN-gate-farm.md` "Root steps only in the setup script": these still read correctly, so they are covered.
  - `pattern/PATTERN-lym-files.md` "Machine-wide state": not covered (F2).
  - The old per-hub `.lym/farm/lymfarm-setup.cmd` and record seeding: not covered (F2).
- **The probe comes before the start, and a refused key is no longer a refusal.** This lets pair exit 0, skipping the start, where the old code refused.
  - `docs/gate-farm.md` "Moving a root-paired farm", step 1 at line 105, still says the start fails and "the refusal names the script": not covered (F1).
  - The final lines of `docs/gate-farm.md` "Moving…" ("Repeat steps 1 and 3"): covered.
  - `farmrun_integration_linux_test.go`'s `sshPairing` callers face an unreachable port, which goes down the same skip-the-start path: covered.
- **`sshRefusal` now wraps `errFarmKeyRefused`.** Its callers are `startFarmOverSSH` (its result is read by `runFarmStart` and `runFarmPair`) and `probeFarmPackages`. The message text is unchanged, and `errors.Is(err, errFarmUnreachable)` at `farmssh.go:505` still does not match a refused key: covered.
- **`farmSSHCommand` was extracted.** Its callers are `startFarmOverSSH` and `probeFarmPackages`, with identical arguments: covered.
- **The JSON envelope gains `farm_trusts_key` and `farm_lacks`, and the printed text changed.** `setup_script` has no reader in code. No test asserts the old "Run … on the farm machine." line beyond the cases the diff updated: covered.
- **Commit messages and departures.** Neither commit in the range carries a trailer, yet the change departs from the board entry: not covered (F3).
- **Declared PATTERN changes.** The directive declares none: nothing to land.

**Findings:**

F1. MEDIUM · consistency · `docs/gate-farm.md:105`
Step 1 of "Moving a root-paired farm to the farm user" still says "Its start fails until the script has run … and the refusal names the script." After the diff, a root-paired farm has no `lymfarm` user, so the probe's login gets "Permission denied (", which `sshRefusal` now wraps as `errFarmKeyRefused`. `runFarmPair` takes that branch at `internal/gatecli/pair.go:291`: it prints "Run &lt;script&gt; on the farm machine", skips the start and exits 0. There is no failed start and no refusal any more. The fix is to describe step 1 as pair naming the script to run and starting nothing.
Evidence: `docs/gate-farm.md:103-105`, `internal/gatecli/pair.go:291-297`, `internal/gatecli/farmssh.go:324-327`.

F2. LOW · consistency · `internal/gatecli/farmmachine.go:189`
The diff moves state from a hub's `.lym` to the machine-wide directory, but `machine.json` starts empty. A hub paired before the upgrade is not in it until that hub pairs again. The shared script the first pairing writes after the upgrade installs only that hub's packages. Meanwhile the old per-hub `.lym/farm/lymfarm-setup.cmd` stays behind, unmentioned by any doc.
The `PATTERN-lym-files` background bullet "A move of state from a hub's `.lym` to the machine-wide directory keeps every hub's older copy readable across the upgrade" asks the move to account for older copies. Its list of machine-wide directories also names `HubsDirName` and `ClaudeRegistryDirName` but not the new `FarmMachinesDirName`. The fix is to either note in `docs/gate-farm.md` that every earlier-paired hub pairs once more, or remove or ignore the old file, and to add the farm-machines directory to the pattern background.
Evidence: `pattern/PATTERN-lym-files.md` ("Machine-wide state" bullets), `internal/gatecli/farmmachine.go:198-202`, `_lym/landing/summary.md` ("old `.lym/farm/lymfarm-setup.cmd` … is left in place").

F3. MEDIUM · scope · commit `7c64585a9` (range `1183a61e2..HEAD`)
The amended board entry asks that a new hub "sets up its own token, listener and packages over SSH". The diff installs no package over SSH; a lacking package still sends the operator to the setup script. The only justification is in the change description: root steps stay in the setup script, per `PATTERN-gate-farm`. Neither commit carries a `Pattern-Departure:` trailer naming that entry, so under the rubric's "Commit messages and departures" the difference stands unexplained. The fix is to add a commit with a `Pattern-Departure: PATTERN-gate-farm` trailer stating that installing packages needs root, which only the setup script may do.
Evidence: `git log 1183a61e2..HEAD` (no trailers), `_lym/discussion/decision-record.md:16`, `_lym/landing/summary.md` "Packages are not installed over SSH".

**Tool calls:**
1. A grep of "setup script", `lymfarm-setup` and "farm directory" across Go, markdown and yaml: my context held only the diff's files, not every other reader of the setup-script wording.
2. Reads of the "Moving a root-paired farm" section of `docs/gate-farm.md`, the message in `farmserve` `provision.go`, the files naming "farm pair", and the test asserts on the old output: the diff showed only fragments of these.

I created no throwaway repository.

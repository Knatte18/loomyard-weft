```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each changed signature, output or behaviour, find what reads or describes it and report what the diff leaves wrong.

**Per-change affected set**

1. **`language` interface gains `systemPackages`** (`internal/farmserve/language.go:40`).
   - Implementers: `goLanguage` and `dotnetLanguage` both implement it. A grep found no fake or other implementer under `internal`. Covered.
   - Readers: `provisionPackages` is the only one. Covered.
2. **`provisionPackages` feeds both `machine.provision` and `rememberPackages`.** The next Hello now reports on the language's own packages too.
   - `machine.state` and `packagesToInstall`: covered.
   - `farmlisten.provision` (`internal/farmlisten/provision.go:101`) always sends `want.Packages` and never compares them with `hello.Packages`. Unaffected.
   - **Not covered:** `dialer.named` field doc (`internal/farmserve/dial.go:34`), the `namedPackages` doc (`dial.go:73`) and the package doc's Hello paragraph (`internal/farmserve/doc.go:153`) still say "the packages the caller named". See F2.
   - `doc.go:166` provisioning paragraph and the `provision.go` file header: covered.
3. **Package docs for .NET runtime libraries.**
   - `docs/gate-farm.md:141` replaces the ICU advice. Covered.
   - `docs/gate-farm.md:131` still describes only `gate.farm.packages` plus git and tmux, but line 141 of the same section adds the .NET libraries. Acceptable.
   - `docs/overview.md:1077-1078`: covered.
   - `internal/gateslot/doc.go:119` describes the key only. Unaffected.
4. **`tierFailedRun` can now put the log's last error line into `unparsed`.**
   - Renderer `reportLines`: unchanged. The line goes under `its output:` at four-space indent.
   - Report parsers `PackagesFailedOutsideTests` and the failure-name reader in `gateslot/runlog.go` skip four-space lines (`runlog.go:999`) and the `ReportOutputLine` line (`runlog.go:1017`). Covered, and the summary's claim holds.
   - `copies.go:181,188` callers get the same behaviour per copy. Covered.
   - **Not covered:** the `failedRun.unparsed` field doc (`failurereport.go:80`), the `renderFailureReport` doc (`failurereport.go:226-227`) and the `vstestCounter.Unparsed` doc (`counters.go:690`). See F3.
   - **Not covered:** the research study `docs/research/farm-dotnet-live-trial.md` and its index entry. See F1.
5. **Commit messages and departures.**
   - `2fa91a320` and `1bb26bf24` each carry a `Root-Cause:` that names the defect their diff removes.
   - `815f2b290` only reflows comments, so it needs no trailer.
   - No `Pattern-Departure:` or `Loosened-Check:` trailer appears, and none is needed: no existing assertion is widened.
6. **Declared PATTERN changes:** the directive declares none. Nothing to check.
7. **PATTERN entries touched:**
   - `PATTERN-gate-farm`: only packages are installed; nothing new travels from the caller. Holds.
   - `PATTERN-research-preamble`: violated, see F1.
   - `PATTERN-code-conventions`: package names are named constants (`dotnet.go:24,28`). Holds.

**Findings**

- **F1 — BLOCKING, design.** Location: `docs/research/farm-dotnet-live-trial.md:3-12` and `docs/research/README.md:240-244`.
  - The diff acts on the `farm-dotnet-live-trial` study but leaves its preamble and index entry as they were, which `PATTERN-research-preamble` forbids.
  - What the diff acts on: the study's "What would let the trial run" asks to "Make `dotnet` start in a farm run on Septim" (line ~97). Its "Other observations" quotes the exact silent report line this diff replaces (line 83).
  - What stays stale: `status: open`, and the `outcome` names only the umask fix.
  - Evidence: `pattern/PATTERN-research-preamble.md` Rule ("A change that acts on a study … updates the report's preamble and its index entry in the same change"); `docs/research/farm-dotnet-live-trial.md:83`; `README.md:240-244`.
  - Fix: extend the preamble's `outcome` and the index entry's outcome to name the runtime libraries the farm now installs and the report's last error line. Keep `status: open`, since the shared build and the timed runs are still open.
- **F2 — LOW, consistency.** Location: `internal/farmserve/dial.go:34` and `dial.go:73`; `internal/farmserve/doc.go:153`.
  - These docs still say the remembered list, and the packages the Hello reports, are "the packages the caller named in its last Provision". They now also hold the packages of the caller's language (`connection.go:208`).
  - Evidence: `dial.go:34`, `dial.go:73-74`, `doc.go:153`, `connection.go:208`.
- **F3 — LOW, consistency.** Location: `internal/gatecli/failurereport.go:80`, `failurereport.go:226-227` and `internal/gatecli/counters.go:690`.
  - `failedRun.unparsed` is documented as "the first lines of the run's output no test event carried". For a silent farm run it now holds the log's last error line instead.
  - The `renderFailureReport` doc still names only first lines or the log pointer.
  - The `vstestCounter.Unparsed` doc says "the failure report points at its log instead". That is no longer true for a farm run whose log holds an error line.
  - Evidence: `failurereport.go:80,99-104,226-227`; `counters.go:690`.

**Tool calls**

1. Grep for other `language` implementers, readers of `.Packages` in farmlisten, gateslot and farmwire, and readers of the report's output line: the manifest lacked callers outside farmserve and gatecli.
2. Read `farmlisten/provision.go` around the Provision send, the `farm-dotnet-live-trial` study and its index entry: the first grep turned these up and the manifest lacked them.
3. Listed the farm research files and read `PATTERN-research-preamble.md` and the `runlog.go` report parser: needed for the preamble rule and the parser claim, and not in the manifest.
4. Read `runlog.go:975-1000`, the head of the parser loop, to confirm the indent filter: the earlier read began past it.

I created no throwaway repositories.

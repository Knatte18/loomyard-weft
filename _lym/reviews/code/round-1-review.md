---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: docs/research/platform/landlock-cost-2026-12.md:96
    summary: Finding 3 says the new-binary runs and the git workload show no cost beyond the load's spread, but the report's own table shows every restricted new-binary first run slower than every plain one, and the first two restricted runs slower than the slowest plain run on most git steps
    fix: "In docs/research/platform/landlock-cost-2026-12.md, rewrite finding 3 (lines 96 to 98) to state what the Results table holds. The new-binary first run read 8.3, 8.4 and 2.2 ms restricted against 1.1, 1.8 and 1.3 ms plain, so all three restricted runs are slower than every plain run, the third by 0.4 ms over the slowest plain one; name it as the one start-side measurement where the restricted runs separate from the plain ones, and drop \"the new-binary runs\" from the no-cost heading. For git, replace \"as slow as the slowest plain run\" with the table's figures: the first two restricted runs are slower than the slowest plain run on init (3.8, 4.3 against 3.2 ms), clone (10.4, 10.5 against 9.9), commit (4.4, 4.7 against 3.9) and push (28.0, 31.0 against 23.9), and within the plain spread on add; the third restricted run matches the plain runs. Keep the claim that the third run matches. Check that finding 4 and the summary's Findings on Neve still agree after the rewrite."
  - id: F2
    severity: MEDIUM
    class: design
    location: docs/research/platform/landlock-cost-2026-12.md:89
    summary: Finding 1 puts the restriction's cost at a fraction of a microsecond per lookup and far below a millisecond for thousands of files, which the mkdir and rmdir row contradicts and the stat row does not support at that scale
    fix: "In docs/research/platform/landlock-cost-2026-12.md line 89, replace the sentence with the rises the table gives per operation. stat rose from 0.7 to 0.9 us plain to 1.0 to 1.1 us restricted, about 0.1 to 0.4 us; a mkdir and rmdir pair rose from 15.8 to 19.1 us to 19.9 to 28.2 us, about 1 to 12 us per pair. Drop \"far below a millisecond even for a test that opens thousands of files\", or state the product for a named count from those rises (3000 stats at 0.4 us is 1.2 ms). Make the same change to the first bullet of Findings on Neve in _lym/landing/summary.md line 26, which repeats the fraction-of-a-microsecond claim."
  - id: F3
    severity: LOW
    class: consistency
    location: docs/research/platform/landlock-cost-2026-12.md:17
    summary: The report credits the 3 ms per process start on OSL-1046 to gate-test-xdr.md, which holds gate test timings and no per-start figure
    fix: "In docs/research/platform/landlock-cost-2026-12.md line 17, keep the link to ../../benchmarks/gate-test-xdr.md but describe it as that machine's gate test timings, and stop saying it has the per-start figure; name the 3 ms per start as OSL-1046's machinecost probe figure. Unverified: where that probe's report lives in the repository, since a grep of docs/benchmarks/gate-test-xdr.md for start, us and machinecost found no such figure; if no file holds it, state the figure without a source link."
  - id: F4
    severity: LOW
    class: consistency
    location: tools/machinecost/main.go:44
    summary: With -landlock the probe also creates a lym temp root inside the area's temp root and leaves it, which the package doc's list of what the probe creates and leaves does not name
    fix: "In tools/machinecost/main.go line 44, extend the -landlock sentence to say the probe's temp folder then lies under a lym temp root inside the area's temp root, and that the probe leaves both that root and the area's temp root. Grounding: restrictToArea sets TMPDIR to the area root before lymtemp.MkdirTemp runs, lymtemp.ProcessRoot resolves its root from os.TempDir() on each call, and lymtemp.Remove deletes only the run directory."
  - id: F5
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md:20
    summary: The change description says the marketplace check moved from the file builder into the writer, but the check was in writeInitialAreaFile before the diff and stays there; the diff only extracted the file builder initialAreaFile out of it
    fix: "In _lym/landing/summary.md, replace \"that check moved from the file builder into the writer\" with \"that check stays in writeInitialAreaFile, and the new initialAreaFile, which builds the file, runs none\"."
---

### [BLOCKING] Report finding 3 contradicts the report's own table

**Location:** `docs/research/platform/landlock-cost-2026-12.md:96`

**Issue:** The study exists to say what the restriction costs, and its finding 3 states the new-binary runs show no cost beyond the load's spread.
The Results table shows the opposite for the new-binary first run: restricted 8.3, 8.4 and 2.2 ms against plain 1.1, 1.8 and 1.3 ms, so every restricted run is slower than every plain one, including the third restricted run that finding 2 leans on as the quiet one.
For git, "the first two are as slow as the slowest plain run" understates the table: they exceed the slowest plain run on init, clone, commit and push (push 28.0 and 31.0 ms against 23.9 ms).
A reader acting on the study would conclude the restriction costs nothing on exec of a freshly written binary, the one row where the data separates the modes.

### [MEDIUM] Finding 1's per-lookup cost and its scaling are not what the table shows

**Location:** `docs/research/platform/landlock-cost-2026-12.md:89`

**Issue:** "A fraction of a microsecond per lookup" fits the stat row (about 0.1 to 0.4 µs more), but the mkdir and rmdir pair, cited in the same finding, rose by about 1 to 12 µs.
"Far below a millisecond even for a test that opens thousands of files" fails at the stat row's own upper rise: 3000 lookups at 0.4 µs is 1.2 ms.
The change description repeats the fraction-of-a-microsecond claim.

### [LOW] The 3 ms per-start figure is credited to a file that does not hold it

**Location:** `docs/research/platform/landlock-cost-2026-12.md:17`

**Issue:** `docs/benchmarks/gate-test-xdr.md` holds OSL-1046's gate test timings; a search for a per-start, µs or machinecost figure in it finds none.
The task asks the report to link that file for the OSL comparison, which the report does; only the claim that it has the per-start figure is wrong.

### [LOW] The probe's doc does not name the lym temp root it leaves inside the area root

**Location:** `tools/machinecost/main.go:44`

**Issue:** `restrictToArea` points `TMPDIR` at the area root before `runProbe` calls `lymtemp.MkdirTemp`.
`lymtemp.ProcessRoot` reads `os.TempDir()` on each call, so the probe's run directory lands under a new lym temp root inside the area root.
`lymtemp.Remove` deletes only the run directory, so that root stays behind beside the area root the doc already says is left.

### [LOW] The change description misstates where the marketplace check went

**Location:** `_lym/landing/summary.md:20`

**Issue:** `areaengine.CheckMarketplaces` ran in `writeInitialAreaFile` before the diff and still runs there.
The diff split the file building out into `initialAreaFile`, which `RestrictionToMeasure` reuses without the check; nothing moved into the writer.

## Rejected

- `area init` behavior: `writeInitialAreaFile` still refuses a hub with a local marketplace inside it, writes the same file, and creates the config directory only after every check, as before. The one change is that `gatherMachine` now runs before the shortname check, so on a hub that fails both, the machine error is reported first; each refusal names its own way forward, so this is no defect.
- Ruleset parity: for a hub without an area file, `RestrictionToMeasure` builds the file through the same `initialAreaFile` and the rules through the same `areaengine.Ruleset(hostGeometryOf(...))` the area's inside path uses; the area root is computed before `TMPDIR` moves. Dropping rules on missing paths is documented and needed, since `Restrict` fails opening them. The one difference is that `lymDir` comes from the timed lym on PATH, not the running binary, which the doc states.
- Failure paths: an unsupported platform, a kernel that refuses the ruleset or filter, and a resolution error each return from `restrictToArea` and end the probe with exit 1 before any measurement; the probe never runs unrestricted under `-landlock`. `Restrict` runs on a locked OS thread with TSYNC, so every thread and every later child inherits it.
- Run cap: the report names one restricted attempt that stopped before its first measurement; it produced no figures and is not a seventh measured run.
- Research location and preamble: the report is under `docs/research/platform/` with the five preamble fields, an index entry whose outcome opens with `open`, the machine, kernel and Landlock ABI, and the link to `docs/benchmarks/gate-test-xdr.md`, as the added decision asks. The `by` value follows the index's own example form.
- Tests: `cli_test.go` only adds fields to the round-trip report and one flag-parsing row; no assertion is widened or removed. The report decodes with `json.Unmarshal`, which accepts the new keys in older reports.
- `go vet ./internal/areacli ./tools/machinecost` passes; every changed file is far under the length cap.

```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the Goal's Idea bullets in the decision record.

**Decisions** (the record has no `Added after Discussion` entries)
- **I1:** when the farm provisions a .NET toolchain, it also installs the system libraries the .NET runtime needs, as it installs `gate.farm.packages`.
- **I2:** a farm tier run that ends with no test read names the log's last error line in the gate's report.

**Changes and what they trace to**
- **C1:** traces to I1. It adds `systemPackages` to the language seam: .NET names `libunwind8` and `libicu-dev`, Go names none. It also adds `provisionPackages`, which `machine.provision` and `connection.beginProvision` → `rememberPackages` now use (`internal/farmserve/language.go:38-40`, `dotnet.go:21-29,103-106`, `golang.go:91-94`, `provision.go:70-82,462-463`, `connection.go:208`).
- **C2:** forced by C1. These are the doc updates: the farmserve `doc.go` Provisioning line, the `provision.go` file header, `docs/gate-farm.md:141`, which replaces the now-stale advice to name ICU in `gate.farm.packages`, and `docs/overview.md:1077-1078`.
- **C3:** forced by C1. These are the tests: `TestProvisionPackages` and the `ProvisionPackages` export in `export_test.go`.
- **C4:** traces to I2. It adds `errorWord`, `lastErrorLine` and the silent-farm-run branch in `tierFailedRun` (`internal/gatecli/failurereport.go:60-61,86-87,99-117`).
- **C5:** forced by C4. It adds a line to the gatecli `doc.go` report section (doc.go:768 in the diff).
- **C6:** forced by C4. It adds the test `TestTierFailedRun_AFarmRunThatReadNoTestListsItsLogsLastErrorLine`.
- **C7:** commit 815f2b2 only re-breaks comments that C1 and C4 add, at sentence boundaries. It belongs to those changes.

**What builds each decision**
- I1 is built by C1, with C2 and C3 forced by it.
- I2 is built by C4, with C5 and C6 forced by it. C4 covers I2 more narrowly than its text; see Finding 1.

**Findings**

1. **LOW, class `scope`, at `internal/gatecli/failurereport.go:99-100`.** C4 names the last error line only when a farm run read no test **and** has no failures, causes or unparsed lines. I2 asks for it on every farm run that ends with no test read.
   - A .NET farm run that read no test but carries a cause gets no error line. Examples are a timeout, a stray-file line or a memory stop; the causes come from `farmattempt.go:466-469` and `finishTierRun`.
   - A Go farm run whose counter kept unparsed lines also gets none. Its own unparsed lines are a reasonable stand-in.
   - The case the board entry saw is covered: the report printed "no failing test or error line was read", which appears only when causes are empty (`failurereport.go:329-330`).
   - `_lym/landing/summary.md` says "added for farm runs only, as the requirement asks", but it never names the narrowing to silent runs as a departure.
   - Fix: either widen the condition to `host != "" &amp;&amp; Discovered == 0`, appending the line where no unparsed output exists, or state the narrowing and its reason in the change description.

Nothing in the diff traces to neither decision, and both decisions are built.

Tool calls: none; the inherited context held the diff, the decision record, the summary and the definitions. No throwaway repository was created.

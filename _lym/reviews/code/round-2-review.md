---
verdict: APPROVED
findings:
  - id: F1
    carries: F1
    severity: LOW
    class: design
    location: internal/gatecli/counters.go:105
    summary: missingCapabilitySkip still misses two host-property skips, so on a farm peer that gives them their tests stay skipped with no local rerun; one is in internal/proc/memorycap_linux_test.go:314, a file the focus names
    fix: "In internal/gatecli/counters.go, add to missingCapabilitySkip the alternatives `\\bdoes not list a process's children in /proc\\b` (matches internal/proc/memorycap_linux_test.go:314, `this kernel does not list a process's children in /proc`) and `\\bkeeps no dpkg status\\b` (matches lymnet/farmserve/provision_integration_linux_test.go:87, `this host keeps no dpkg status at %s`). Extend the variable's doc comment, the package doc in internal/gatecli/farmdoc.go and the list in docs/gate-farm.md after line 607 to name both, in the style of the lines the round-1 fix added. Add one skip row per phrase to the existing table case in TestCounters (internal/gatecli/counters_test.go), raising discovered, skipped and wantTestsRun by two and listing each in wantToolSkips. Unverified: whether any farm peer gives either reason today; the run directory of call 1797452787313008557-815929 no longer exists, so its skip reasons could not be read."
  - id: F2
    carries: F3
    severity: MEDIUM
    class: consistency
    location: "_lym/landing/summary.md#Cost"
    summary: The Cost section does not yet state the added cost as a projection from call 1797452787313008557-815929, as the arbiter's ruling on the old F3 requires
    fix: "Rewrite the `## Cost` section of _lym/landing/summary.md per the ruling: \"Accept the log-derived figure as the Measure. The fixer rewrites the Cost section of the landing summary to state it as a projection from call 1797452787313008557-815929. It names what that projection says: 19 more top-level tests in four packages, and two more test binaries (internal/proc and internal/reedengine), each built, vetted and run. It quotes the `lym gate report` counts the section already cites (45,030 passed, 163 skipped). It says the report folds the local rerun into the farm record, so no post-change reading can show the rerun separately.\" The section today names the call only as \"that call\", does not name the call ID, and does not call the figure a projection. Open the section with a sentence naming it a projection from call 1797452787313008557-815929, keep the 19 tests, four packages and two added test binaries, keep the 45,030 passed and 163 skipped counts, and replace the folding sentence with one saying no post-change reading can show the rerun separately."
prior:
  - id: F1
    status: open
    answer: The four alternatives F1's fix named landed, with doc lines and table rows; two host-property skips the fix did not name remain unmatched, carried as F1 at LOW.
  - id: F2
    status: resolved
    answer: docs/gate-farm.md lines 608-609 name every phrase missingCapabilitySkip now matches, the round-1 F1 additions included.
  - id: F3
    status: open
    answer: Ruled in scope and narrowed by the arbiter's ruling on F3; the Cost section has not been rewritten to that ruling yet, carried as F2.
  - id: F4
    status: resolved
    answer: requireManagedPython now logs uv's stderr before t.Skipf, and no cleanup is registered before the call, so the reason is the test's last printed line.
---

### [LOW] Two host-property skip reasons still fall outside the local rerun

**Location:** `internal/gatecli/counters.go:105`

**Issue:** The round-1 fix added every alternative F1 named, and each skip in the six files the focus lists now matches, bar one.
`internal/proc/memorycap_linux_test.go:314` skips with `this kernel does not list a process's children in /proc`, a kernel property, and `lymnet/farmserve/provision_integration_linux_test.go:87` skips with `this host keeps no dpkg status at %s`, a host property.
Neither matches `missingToolSkip` or `missingCapabilitySkip`, so on a peer that gives them the test runs nowhere before a landing.
The first is reached only once the host has a systemd user manager, so a peer like Septim, which lacks one, skips earlier on a matched reason.
The subordinate-id skips in `internal/gatecli/farmlink_integration_linux_test.go` and `lymnet/farmserve/ownuser_integration_linux_test.go` need no phrase: both tests call `farmkit.SkipInsideFarmRun` first, whose reason already matches.

### [MEDIUM] Cost section not yet rewritten to the arbiter's ruling

**Location:** `_lym/landing/summary.md#Cost`

**Issue:** The ruling on the old F3 accepts the log-derived figure and asks the fixer to state it as a projection from call `1797452787313008557-815929`.
The section still reads as a measurement of "that call", never names the call ID inside the section, and never calls the figure a projection.

## Rejected

- Focus 2: `docs/gate-farm.md` lines 605-609 and the `farmdoc.go` package doc name every phrase `missingCapabilitySkip` matches, and each added row in `TestCounters` matches one phrase, bar `TestN`, which pins a reason that must not match.
- Focus 3: in `TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns`, no cleanup is registered and nothing prints after `requireManagedPython` skips, and `observeTest` drops go test's status lines, so the `no uv-managed CPython` line is the last line the counter reads.
- The change description's title and opening section describe only the three phrases the first commit added, not the namespace, cpu-controller and cgroup phrases the round-1 fix added; the study preamble in `docs/research/finalize-webster-gate-time.md` has the same gap. It is not raised: the round is incremental, and it is not BLOCKING.
- Naming the task slug in the study's preamble and index outcome follows the index's own convention for outcomes, so it is not flagged as naming the tooling.

```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens. I attacked every claim, bound and guarantee in the decision record and support log.

**Claims attacked**

1. D1, bashlookup has two tests, one a table (`bashlookup_test.go:13`, `:108`, plus `TestMain`): **held**.
2. D1, no other test-cut entry names the engine subpackages: **held** as far as `lym board list` shows.
3. D2, the attach disposition is a rule entangled in a run loop: **broken**, see F2.
4. D2, the wait outcome classification is entangled: **partly broken**. `classifyStartupWindow` and `classifyDeadlineExpiry` already exist as separate methods (`wait.go:1738`, `:1750`), and both are audited sites.
5. D2, a rule moved into a new file keeps the ratchet in step: **held**. The ratchet lists `run.go`, `send.go` and `wait.go` (`filelength_test.go:50-52`).
6. D3, the tripwire still fails on an added exit while its audited sets stay unedited: **broken**, see F1.
7. D4, capabilities fold into `fakeEngine` "set by options": **broken**, see F3.
8. D5, each `claudeengine` tier1 kind runs "under `sh`": **broken**. `envfile_integration_test.go:110` runs `bash -c`.
9. D5 with the support log's rejection that the hook tables' `sh` processes are all counted by the kit: **broken**, see F5.
10. D5 and D2, the sandbox probe's exit mapping is separable from its exec: **held**. The exec and the mapping sit in one function (`sandbox.go:38-48`), so a split is possible, and it is in a package the scan does not cover.
11. D6, the kept tests exist under the names it lists: **held**. They are in `tenter_test.go`, `tenterreach_test.go` and `brokered_test.go`. The tent-policy record also names `TestForAgent` as a home (its line 285); D6's "among them" covers it.
12. D6, the `codexengine` guard-row check is kept: **held** (`TestInstalledGuards_CoverEveryRow`, `guards_test.go:36`).
13. Constraints, the snapshot takes its costs "from the latest `tier1` row of `lym gate report`'s `package_costs`": **broken**, see F4.
14. D7, the before costs come from a whole-package tier1 call over the unchanged packages: **broken**, see F4.
15. Open risks, `tent-policy-agent-cache` is "at Plan-Burler-Review": **broken**. The board shows `running · Plan-Burler-Fix`.

**Findings**

- **F1 — MEDIUM, design, `decision-record.md` D3 Bound**
  - D3 says the unedited tripwire "still fail[s] on an added exit". It does not for D2's moves, because D2 puts each moved rule in a new file.
  - The scan reads only the six files in `completionSignalScannedFiles` (`completionsignal_enforcement_test.go:36`, and `forEachScannedFunc`'s `wanted` set).
  - Counterexample: a moved function in a new file returns `OutcomeDied`, and neither assertion trips.
  - The file's own doc says a file that grows a verdict "belongs in this list". D3 forbids editing that list, and nothing enforces D3's "returns only the package's own decision value".

- **F2 — MEDIUM, design, `decision-record.md` D2, root family list ("the attach disposition of a candidate run")**
  - The record calls this family entangled in a run loop. The decision already sits in pure functions: `dispositionCandidate` and `leftoverThenAgeVerdict` (`attach.go:509`, `:594`).
  - `attach_asking_test.go:48` already table-tests `dispositionCandidate` directly.
  - Their returns are audited sites (`completionsignal_enforcement_test.go:107-110`, `:157`, `:160`). So moving either function to a new file changes D3's counts.
  - The list's premise about current code is false for this family.

- **F3 — MEDIUM, design, `decision-record.md` D4, root package bullet and the D4 Review criterion**
  - The root package detects each capability by a Go type assertion, for example `crashresume.go:111` `if _, ok := engine.(SessionResumer); !ok`, `accountrelaunch.go:58`, `dialog.go:53` and `interruptguard.go:70-72`.
  - A single `fakeEngine` cannot drop a method by an option. If it implements every capability, the "capability absent" branches can no longer be reached.
  - `fakes_test.go:546-547` states this already: the wrapper exists "so the plain fake keeps satisfying Engine alone".
  - "Set by options for … capabilities" can only hold by keeping per-capability wrapper types, which contradicts the fold D4 describes.

- **F4 — MEDIUM, design, `decision-record.md` D7, the Constraints snapshot and the D5 process-count criterion**
  - `lym gate report --slug test-cut-shuttle` returns `package_costs` rows for the four packages at `tier: 2` only.
  - Each such row holds only `baseline`, with no newest-cost field. The snapshot's 82 and 26 processes are those tier 2 baselines, not tier1 figures.
  - The report's help says `package_costs` gives "each Go test package's baseline per tier inside a hub, its stated rises and its newest cost". These rows are hub baselines, not this run's measurement, and `--slug` does not narrow them: `cmd/lym`'s row carries another slug's `raised_by`.
  - D7's before call runs over the unchanged packages. `lym gate test --help` shows `--no-carry: run every tier of the call even where its last green run covers the unchanged tree`, and D7 does not ask for `--no-carry`. A carried pass runs no test and measures no cost.
  - So both the before and the after figures can be figures this run never measured.

- **F5 — LOW, design, `support-log.md` Turn 4 rejection ("process counts miss processes the code under test starts"), carried into D5's tier1 criterion**
  - `pluginhook_integration_test.go:68` calls production `RunPluginHook`, which starts its process outside `execkit`. Under `PATTERN-test-speed` that process goes uncounted.
  - If D5's table replaces it with a rendered command run through `execkit` `sh`, a process that was not counted before becomes counted.
  - The counter in the rejection's stated reason is therefore false for this hook kind. The "after not above before" criterion can fail, or fail to show a saving, because what gets counted changed rather than the cost.

- **F6 — LOW, consistency, `decision-record.md` D5, the `claudeengine` tier1 bullet**
  - The env-file test it replaces runs `bash -c` (`envfile_integration_test.go:110`), not `sh`.
  - "Runs, under `sh`, one rendered command of each hook kind" does not match that kind.

- **F7 — LOW, consistency, `decision-record.md` Open risks, first bullet**
  - It says `tent-policy-agent-cache` is "at Plan-Burler-Review". `lym board get tent-policy-agent-cache` shows `running · Plan-Burler-Fix`.

I created no throwaway repository.

**Tool calls**

1. Read the launch method of `pluginhook_integration_test.go` and `statusline_integration_test.go`, and `codexengine/sandbox.go`'s exec and exit mapping. My context did not show how those tests and the probe start their processes.
2. Read `lym gate test --help` for carry behaviour and `lym board list --project test-cut`. My context lacked the carry rule and the project's other entries.
3. Searched the decision records of other runs for the kept tent test names. My context lacked `tent-policy-agent-cache`'s record.

```yaml
lens: code-affected-set
outcome: reported
```

My lens is code-affected-set: what the diff's changes force outside the lines it touches.

**Per change, the set found and whether it is covered**

1. **Removed `statusLines`, `statusJobPattern`, `statusFormats`, `setStatusFormats` and the `reed_no_jobs` case.**
   - Callers in the package (`typinglag_linux_test.go`, `typist_test.go`): no reference remains, so these are covered.
   - Field comment `childStarts` (`typinglag_linux_test.go:128`): it still names "status jobs" as the server's child processes. Not covered.
   - Log filter `show-options -g` on `@lym_*_command` (`:661`): it matches the click and binding command options in `internal/reedengine/bindings.go:52-82`, and the gate run logged them. It does not look for jobs, so it is covered and not stale.
   - Report `report.md:23,75,80,107,128`: these lines name the jobs and `reed_no_jobs` as the measured run's set-up and figures. As a dated measurement record they are fine, apart from item 3 below.
   - Bench doc `neve-gate-parallelism-bench.md:96-97`: it describes the failing assertion and says the finalize key skips the test. This is a dated record of that bench, so it is covered.
   - `TestStatusFormats_RunNoJob` (`internal/reedengine/bar_test.go:161-171`): it agrees with the removal, so it is covered.
2. **Doc comment of `TestTypingLag` (case list and "Each reed case draws the status bar as reed pins it").**
   - The case list matches the variants slice at `:671-697`.
   - The status-format lines the gate run logged (status-format[0..3]) draw `@lym_*` options. The watchdog that pushes those options is spawned by `reed attach` (`internal/reedcli/attach.go:90`). Under the separately built binary `testing.Testing()` is false, so the spawn is not suppressed. Covered.
3. **Marker `//lym:only darn-write finalize` and "It runs by hand for the study, and before a change lands".**
   - Marker readers: `internal/impactset/only.go` `onlyTestsInFile` parses the keys. `internal/gatecore/marked.go` `PartitionOnlyTests` marks the test for `--gate finalize` and holds it back for every other key. `finalize` is a key the hub config holds (tiers [0,1,2,4], scope all), so no refusal fires.
   - Searches of `internal/` and the docs found no other skip list naming the test. Covered.
   - `report.md:56` still says "It runs only by hand, one call per repeat". That is in its "The measurement" section, which describes the linked current test file in the present tense, and the diff left it as it was. Not covered.
   - `PATTERN-test-speed` § "A package stays within its time budget" (`pattern/PATTERN-test-speed.md:312-330`): the package now runs at `finalize`. The gate run on this tree measured 100.3 s against the 60 s default budget, and the package is not in `package_budget_exempt`. Not covered (finding 1).
   - `PATTERN-test-speed.md:260`: "No test compares a measured real time to a bound a loaded machine can reach". `measureTyping` fails when more than keysPerCase/10 keys miss `keyTimeout` (2 s) (`typinglag_linux_test.go:479-481`). Only the marker change makes that bound part of a landing gate. Not covered (finding 2).
   - `PATTERN-research-preamble`: the diff changes the study's instrument but neither acts on nor declines the study, so the preamble needs no update. Covered.
4. **Commit message c3b255c67.**
   - Its claims hold against the diff and `59ce71b62`: no `#()` jobs by design, the case dropped, the test now runs before landing.
   - The `Root-Cause:` line names the test's stale assertion, which is the defect the diff removes.
   - The range carries no `Pattern-Departure:` trailer, and none excuses the budget breach. Covered, apart from finding 1.
5. **Declared PATTERN changes:** the directive declares none. Nothing to check.

**Findings**

1. **BLOCKING, design.** Location: `docs/research/reed/typing-lag/typinglag_linux_test.go:621`, the `//lym:only darn-write finalize` marker.
   - Summary: the marker puts a package that takes about 100 s into `finalize`'s tier 2, against `PATTERN-test-speed`'s 60 s default package budget, and the package has no exempt entry.
   - Evidence: the gate run on this tree printed "tier2 github.com/Knatte18/loomyard/docs/research/reed/typing-lag took 100.3s on neve, over its budget of 60s, the default, and 97.5s on neve in its re-run". The hub's gate config has no `package_budget_exempt` entry for this package. `pattern/PATTERN-test-speed.md:321-323` says a touched package still over budget fails the call.
   - Consequence: this change's own finalize fails on a quiet host. Only the load seen during this run made the overrun "unconfirmed".
2. **MEDIUM, design.** Location: `typinglag_linux_test.go:479-481`, reached at landing through the `:621` marker.
   - Summary: the test now runs at finalize and fails when more than 10 % of keys exceed a 2 s real-time echo bound, which a loaded machine can reach. `pattern/PATTERN-test-speed.md:260` forbids such a bound.
   - Evidence: `report.md` records p99 echo times of 90 to 900 ms with busy windows at load 11 to 56. The finalize tier 2 runs this test beside other packages at `-p=4`.
3. **LOW, consistency.** Location: `docs/research/reed/typing-lag/typinglag_linux_test.go:128`.
   - Summary: the `childStarts` comment still gives "its status jobs" as the example of processes the server starts. Reed's bar starts none now.
   - Evidence: the `:128` grep hit. Commit `59ce71b62` says "A redraw therefore starts no process".
4. **LOW, consistency.** Location: `docs/research/reed/typing-lag/report.md:56` and `:80`.
   - Summary: "The measurement" describes the linked test as running "only by hand" and as having the `reed_no_jobs` variant. The test file the report links now has neither.
   - Evidence: the grep hits at `report.md:56` and `:80`. The `:621` marker and the variants slice at `:671-697` show the change.

Tool calls:
- One grep over the study directory and the research docs, for leftover references to the removed symbols and the "only by hand" or "status jobs" wording. My context held only targeted spans of those files.

I created no throwaway repository.

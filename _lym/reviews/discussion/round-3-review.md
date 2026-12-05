---
verdict: APPROVED
findings:
  - id: F20
    carries: F19
    severity: MEDIUM
    class: design
    location: "_lym/discussion/decision-record.md#Open risks"
    summary: "The Open risks bullet still defers one fact the farm design rests on: that a uv-managed CPython runs from the directory the farm copies it to. No uv document states it, and the record hands the observation to the operator. The other two facts F19 named are now pinned."
    fix: "Both choices are open to the run's parent, and the writer cannot take the second: observing the fact needs a Python run, which `shuttle.deny_python` refuses in the writer's session, and `shuttle.deny_python` is a hub-wide config key that a task session may not write. (a) Accept the gap. Keep the bullet and add to D6's Bound what a failure costs: a toolchain that does not run from the farm's directory makes the farm's `uv venv` build step fail. Unverified: whether the gate reads a failing build command on the farm as a failing tier or as no verdict. I read `internal/gatecli/farmattempt.go:547-562`, which maps only a refusal, low free space and a missing result to no verdict, and I did not read how a failing build exit is judged, so the writer reads that before stating the cost. (b) Build what is missing. The hub orch or the operator, working from the prime worktree, sets `shuttle.deny_python` to false for one observation: copy a uv-managed CPython install and a `.venv` made from it into another directory and run the copied `bin/python` there. The writer then records the command, its output and the uv version in Constraints with the date, as the other observed uv facts are, and drops the bullet. Under either choice the tier1 farm acceptance row stays, since it observes the fact on the farm."
prior:
  - id: F16
    status: resolved
    answer: "D3's farm paragraph now names the carrier: the hub renders `--junit-xml=\"$LYM_JUNIT_FILE\"` with the name one `farmwire` constant, the request gains a field, and the farm sets the variable in the run's final env to a file in the temp directory it makes. I read the cited sites and each holds: `farmattempt.go:255` renders with `run.args` and `:260` sends the finished line, `runner.go:173-179` copies each sent line into a command run as sent, `runner.go:163-171` builds `gaterun.FinalEnv.Set`, `runner.go:126` makes the temp directory, and `tiers.go:451` quotes only the `{args}` words, so an unquoted word of the gate's own is expanded by the farm's shell. D3 states that only the tier's `{args}` carries the word, that `farmBar` keeps a multi-invocation `results: junit` tier local as `farmroute.go:182` does for vstest, and that the file returns in results-chunk frames ahead of the result, which `farmwire` supports through `MaxChunkBytes` and `UpdateChunk`. The tier0 acceptance row names the variable, the build command and the multi-invocation case."
  - id: F17
    status: resolved
    answer: "The fixed-differently disposition holds. I read pytest 9.1.1's `_pytest/main.py` on disk, in the uv cache. A file-path argument that fails to import reaches `pytest_runtestloop`'s `Interrupted` unless the flag is given. A node-id argument that fails to import has its collect failure reported, is added to `_notfound`, and raises `UsageError`, which maps to exit 4 while `pytest_sessionfinish` still runs. The flag therefore changes nothing for node ids, and dropping it is right. D4's red rule, failure rule, Constraints fact and tier1 row now agree on exit 4 with the collection error in the XML. D4 names the judge's channel, a JUnit file red-first owns and the gate leaves in place at any exit code. That answers `redfirstdotnet.go:126` and `:131`, which hand the judge only the exit code and captured output, and `tierrun.go:836-839`, which removes the local results directory after counting. It reads exit 5 as unjudged from a file with no test case, so D3's mapping of exit 5 to 0 does not hide it."
  - id: F18
    status: resolved
    answer: "D6 now states where the toolchain is resolved: once at listener start, in the anchor (`internal/gatecli/farm.go:139-144`, extras at `:154` and `:196`, as I read). It states that only that distribution is sent (`provision.go:114-125`) and that the farm refuses a version it does not hold (`runner.go:233-236`), which the attempt reads as no verdict (`farmattempt.go:551-552`). D6 takes option (a): the anchor holds `gate.build`'s `.venv` (D8), the listener's state record gains the provisioned toolchains and those the farm's hello reports. That is a real field, `farmwire.Hello.Toolchains` at `messages.go:60-61`. An attempt whose worktree toolchain is none of those falls back before sending, naming both versions and a way forward, and the listener drains on a changed anchor toolchain beside its existing drains. The version form `3.12.7+uv0.13.9` is named, and D6's tier0 acceptance row covers the fallback, the version form and the drain."
  - id: F19
    status: open
    answer: "The fixed-differently disposition is accepted for the two facts it pinned: the `uv python dir` location, a venv's reference to its install, the flat find-links directory and `uv venv --relocatable` are cited by documentation sentence in Constraints, and D5 and D7 use them. The remaining Open risks bullet defers the third fact, that a uv-managed CPython runs from another directory, to the operator. The original fix said such a fact stays a finding for the parent to settle, so it is carried as F20 with both choices named."
---

### [MEDIUM] A uv-managed CPython's relocatability is still deferred to the operator

**Location:** `_lym/discussion/decision-record.md#Open risks`

**Issue:** D6 sends a uv-managed CPython install to the farm, which runs it from the farm's toolchain directory, and D5's kept build runs a `.venv` from another directory.
Constraints cite no uv sentence that a managed CPython runs after being copied; "self-contained, highly-portable" is the nearest, and the Open risks bullet says so and hands the observation to the operator.
That leaves a fact the design rests on to be found out later, which the rubric counts as a finding.
The writer cannot observe it, since `shuttle.deny_python` refuses Python in its session, so the finding carries both choices for the run's parent: accept the gap with its cost stated, or have the hub orch or operator observe it once from the prime.
F16, F17 and F18 are resolved and no new defect was found on a changed hunk.

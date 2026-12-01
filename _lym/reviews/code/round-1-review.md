---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/detachfront_integration_test.go:561
    summary: The subtest "a launch that fails exits 1 at once" starts its one-minute clock before its first gate call, so the heavy-tree wait inside startGate counts against a bound that should time the call alone.
    fix: "In internal/gatecli/detachfront_integration_test.go, in the subtest opening at line 556, add `holdHeavyTree(t, gateTreeUnits)` on its own line directly before `started := time.Now()` at line 561, with a one-line comment saying the unit is taken before the clock starts so a wait for a free unit is not timed. Both files are package gatecli, and holdHeavyTree and gateTreeUnits are declared in the untagged internal/gatecli/heavytree_test.go. The later rig.call then finds this test among the holders and takes nothing."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md:43
    summary: The board entry asks to lower gate.memory_quit_mb in the hub's gate.yaml back to 4096; the change defers this to after landing, and no added entry in the record rules on that deferral.
    fix: "Leave the code and the summary as they are and defer this finding to the run's parent. Lowering the setting is a hub configuration step outside the committed diff and outside the fixer's write surface. The parent either accepts the deferral, so the step is done after landing, or files it as a board note for a follow-up task."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/landing/summary.md:19
    summary: The goal is for the package's tiers to stay under 4096 MB. The summary and commit 123d627cc claim the bound trades wall time for memory, but they give only before figures (4.2 to 9.6 GB) and no figure measured under the bound.
    fix: "Two choices for the parent. (a) Accept the gap: in _lym/landing/summary.md line 19, reword the claim as a bound on concurrent heavy trees (at most six units instead of up to twelve tests), with no claim that memory drops. State on line 20 that it is unverified whether the tiers stay under 4096 MB until the hub's cap is lowered. (b) Build the measurement: take the peak of `lym gate test --tier 2 ./internal/gatecli` from the current code and put the before and after figures in the summary. The gate's run records hold no peak field (grep for Peak in internal/gateslot and internal/gaterun found none), so (b) needs a measuring tool this repository does not have."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: handler
    location: internal/gatecli/heavytree_test.go:1
    summary: The board entry asks to fix two defects, the memory peak and the farm fallback, and no commit in the range carries a Root-Cause trailer naming the defect the fix removes.
    fix: "The fixer's commit for this round carries a `Root-Cause:` trailer that names the defect, not the symptom. For example: `Root-Cause: gatecli's tests started a gate or farm process tree per parallel test with no bound below -parallel, and each farm rig read the lym and farm server binaries into the test heap, so the trees together passed the per-binary memory cap.` Add a second trailer only if the parent accepts a cause for the fallback. The summary says none was found, so the trailer names the memory defect alone."
  - id: F5
    severity: LOW
    class: design
    origin: handler
    location: internal/gatecli/scopes_integration_test.go:1506
    summary: The subtest "RunGate tells its observer each tier it starts and ends…" runs RunGate in-process. Its tiers and shared build start the test binary as stand-ins. These calls run before the subtest's first f.gate takes a unit, so they skip the heavy-tree bound.
    fix: "In internal/gatecli/scopes_integration_test.go, in the subtest opening at line 1504, add `holdHeavyTree(t, gateTreeUnits)` directly after `f := newScopesHub(t)` at line 1506. Both files are package gatecli. The later f.gate call then finds this test among the holders and takes nothing."
  - id: F6
    severity: LOW
    class: design
    origin: handler
    location: internal/gatecli/farmattempt_integration_linux_test.go:365
    summary: Each drains row of TestRunFarmAttempt builds and starts a second farm rig and server. Its subtest takes no units because the parent holds the shared rig's two, so two farm servers run under farmTreeUnits.
    fix: "In internal/gatecli/farmattempt_integration_linux_test.go, directly before `shared := newFarmRig(t)` at line 365, add `holdHeavyTree(t, 2*farmTreeUnits)`, with a one-line comment saying a drains row starts a second farm while the shared one runs. newFarmRig then finds the test among the holders and takes nothing more. Four units stay within heavyTreeUnits (6), so the hold cannot wait forever."
  - id: F7
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/farmroute_integration_linux_test.go:263
    summary: The record check that asserts the farm host, records[0].Host != rig.machine, still reports without the call's stderr, which names why the run fell back. The diff added stderr only to the phases check.
    fix: "In internal/gatecli/farmroute_integration_linux_test.go line 263, append `; stderr %s` to the format string and pass `stderr.String()` as its last argument, as line 248 does."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/gatecli/farm_integration_linux_test.go:86
    summary: When TestFarmRunMatchesLocal's new wait for an empty farm times out, it fails with only "timed out waiting for gate status shows what the test waits for". It never shows the holders or queue that kept the farm busy.
    fix: "In waitFarmStatus in internal/gatecli/farm_integration_linux_test.go, replace the eventually call with a loop of its own that keeps the same 30 s deadline and 10 ms tick and the same per-iteration body. On timeout it calls `t.Fatalf(\"timed out waiting for gate status to show what the test waits for; last output: %s\", last)`, so every caller's failure prints the last status."
  - id: F9
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/testkit/lymbin/lymbin.go:44
    summary: The CopyExecutable doc says dst is created or truncated with mode 0o755, but truncating an existing file keeps that file's mode.
    fix: "In internal/testkit/lymbin/lymbin.go line 44, change the first doc line to `// CopyExecutable copies the file src to dst, creating dst with mode 0o755 or truncating an existing dst in place.`"
---

### [MEDIUM] A timed window covers the heavy-tree wait

**Location:** `internal/gatecli/detachfront_integration_test.go:561`
**Issue:** `started := time.Now()` runs before `rig.call`, the subtest's first `startGate`, which waits for a free unit. While farm tests hold all six units, the wait counts toward the `elapsed > time.Minute` check at line 566. The subtest then fails, saying the call did not end at once. Commit d34a17ed0 fixed this same ordering for `startRunner` but missed this site.

### [MEDIUM] The hub cap is not lowered back to 4096

**Location:** `_lym/landing/summary.md:43`
**Issue:** The board entry's second step under "What to do" is to lower `gate.memory_quit_mb` to 4096. The summary defers it to after landing as a hub-wide setting. The record has no added entry that accepts the deferral, so the parent has to rule on it.

### [MEDIUM] The memory goal has no measurement under the bound

**Location:** `_lym/landing/summary.md:19`
**Issue:** The goal is for the tiers to stay under 4096 MB. The summary says the bound "trades wall time for memory", and commit 123d627cc quotes 4.2 to 9.6 GB from before the change. Neither gives a figure taken under the bound; line 20 says none was taken. The claim of improvement is unbacked, and the goal is unverified.

### [MEDIUM] No Root-Cause trailer

**Location:** `internal/gatecli/heavytree_test.go:1`
**Issue:** The answer key is a decision record alone and asks to fix two defects. `git log 18ba50b..HEAD` shows no commit that carries a `Root-Cause:` trailer.

### [LOW] An in-process RunGate subtest runs before its unit is taken

**Location:** `internal/gatecli/scopes_integration_test.go:1506`
**Issue:** The subtest's `runGate` closure calls `RunGate` in this process. The closure is at lines 1550-1565, and its tier and build commands are `os.Args[0]`. Its first call, at line 1569, runs before `f.gate` at line 1576 takes a unit, so stand-in test binaries start outside the bound.

### [LOW] Drains rows run a second farm under the parent's two units

**Location:** `internal/gatecli/farmattempt_integration_linux_test.go:365`
**Issue:** The parent's `shared := newFarmRig(t)` takes `farmTreeUnits`. A drains row calls `newFarmRig` and `startFarm` on its subtest. The nested-holder rule then takes nothing, and the shared farm server keeps running beside the row's own.

### [LOW] A farm host check in farmroute still lacks the fallback output

**Location:** `internal/gatecli/farmroute_integration_linux_test.go:263`
**Issue:** The board entry asks every farm test that asserts a farm host to print the fallback reason on a miss. The two-record check at lines 262-263 prints only the records.

### [LOW] An empty-farm wait that times out names no holder

**Location:** `internal/gatecli/farm_integration_linux_test.go:86`
**Issue:** `waitFarmStatus` delegates to `eventually`, whose failure names only the `what` string. The last `gate status` output is logged only when it has no farm object. A timeout in the new wait at `farmrun_integration_linux_test.go:929` therefore never shows what kept the farm busy.

### [NIT] The CopyExecutable doc overstates the mode it sets

**Location:** `internal/testkit/lymbin/lymbin.go:44`
**Issue:** `os.OpenFile` with `O_TRUNC` applies its mode only when it creates the file. Every current caller writes a fresh path, so only the doc is wrong.

## Rejected

- code-tests LOW: there is no deterministic test of `treeBound`'s cap, wait, release and nested skip. Rejected because `treeBound` is test support in a `_test.go` file and no product code relies on it. A broken bound shows in this package's own run as a hang or a guard kill. A test of a test helper pins no behaviour other code relies on.

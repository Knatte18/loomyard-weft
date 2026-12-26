---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: "lens:code-correctness"
    location: internal/gateslot/baseline.go:327
    summary: "foldCPU gives a kept CPU time the CPU count of a later, costlier measurement when it had none, so a farm outside WSL is then judged on CPU time alone against a baseline whose CPUs nobody knows"
    fix: "In foldCPU, store the count only together with the time it belongs to. Inside the block that takes `seconds`, after `delete(b.CPUCounts, host)`, add `if count > 0 { b.CPUCounts = withEntry(b.CPUCounts, host, count) }`; drop `counted = 0` there and the whole `if counted == 0 && count > 0` block after it. In the doc comment, replace the sentence \"A CPU time it keeps takes count as its own when it has none.\" with one saying that a CPU time it keeps also keeps its own count, or none. Do not let a counted measurement replace an uncounted lower one, since a WSL farm limited unseen would then raise its baseline. Extend the steps table of TestPackageBaselines in internal/gateslot/baseline_test.go with two rows after the last one, both on septim with slug s9, keep and settle set, now lapsed: cost(70, 72, 10) with no cpus, wanting `baseline(70, 72, map[string]float64{\"neve\": 16, \"septim\": 10}, lapsed)` with no CPUCounts; then cost(70, 72, 20) with 24 of 24 CPUs, wanting that same baseline unchanged."
  - id: F2
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: internal/gatecli/ratchet.go:280
    summary: "confirmed marks a finding as not repeated because of a CPU rise it then takes out as lone, so a sleep rise the re-run did repeat is reported as one it could not measure again"
    fix: "In confirmed, in the branch that moves the CPU rise from `rises` to `lone` (the `if at := slices.IndexFunc(rises, isCPU); at >= 0` block), also set `repeated = true`. Only the branch on cpuStands sets it false, and that branch concerns the CPU rise alone, so every rise left in `rises` was measured again."
  - id: F3
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: internal/gatecli/ratchet.go:278
    summary: "confirmed splits off a loaded CPU rise before the lone one, so a rise that should pass with a notice lands in CostUnconfirmed and the run's pass is not carried"
    fix: "In the block `if host.cpuBasis(baseline) == cpuBesideCount && !countRose(rises)`, also move what `loaded` holds to `lone` and set `loaded` to nil; `loaded` only ever holds the CPU rise. The case is a first run on a WSL farm with git calls and CPU up, whose re-run falls back to this machine while it is at least half busy, clears the git calls and is past the CPU allowance again."
  - id: F4
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: lymnet/peerengine/windowshost.go:269
    summary: "A Linux hold left by a killed feed is never lifted when the gaming settings name no CPUs or no program by the time the next feed starts, so the farm stays held until the distribution stops"
    fix: "In Update-LinuxCpus, first return when `$gaming.settings` is not set, then use `$wanted=[string]$gaming.held` and drop the `$wanted -eq $null` test from the next condition. A null `held` then reads as the empty list, which differs from the null `$gaming.linux` of a new feed, so the first round with settings gives every CPU back once. Say in the comment of farmGamingFunctions that the first call clears a hold an earlier run of the feed may have left, whatever the settings name. In docs/gate-farm.md, the sentence \"It runs nothing inside the distribution as root, except that gaming mode sets the farm user's CPUs so.\" and the matching one in lymnet/peerengine/doc.go must then also cover the start of the feed. Unverified: the script's behaviour on Windows, where this review could not run it."
  - id: F5
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: internal/gateslot/template.yaml:100
    summary: "Four texts still say that a tier with no tier_parallel entry takes the farm machine's thread count, while it now takes the CPUs the lease names"
    fix: "In the tier_parallel comment of internal/gateslot/template.yaml, the TierParallel field comment in internal/gateslot/config.go (line 137), internal/gateslot/doc.go (line 149) and docs/overview.md (line 1667), replace the farm machine's thread count with the number of CPUs the farm's runs may use as the lease is granted. Unverified: whether a test or a stored hash holds the template's text."
  - id: F6
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: pattern/PATTERN-daemon-wakeups.md:227
    summary: "The list of what a feed round on a farm spawns leaves out the two wsl.exe calls of the new Linux hold"
    fix: "In the bullet on the status feed of a Windows host, after the clause on the gaming mode's settings, add that a change of the CPUs the farm is held to also spawns `wsl.exe` twice, to list the running distributions and to set the CPUs as root, and that a failed one is tried again once a minute."
  - id: F7
    severity: NIT
    class: design
    origin: "lens:code-correctness"
    location: lymnet/farmserve/runsession.go:412
    summary: "A failed CPU reading after the run replaces a held reading before it with the zero CPUs, so the held run counts as one of unknown CPUs and can set a CPU baseline"
    fix: "In runCommands, change the condition on the second reading to `if ended := s.cpus(); ended.Allowed > 0 && (cpus.Allowed == 0 || ended.Allowed < cpus.Allowed)`, so a reading that failed never stands in for one that did not."
  - id: F8
    severity: NIT
    class: consistency
    origin: handler
    location: lymnet/farmwire/doc.go:106
    summary: "The doc says a RunResult names the fewest CPUs its run had, but the farm reads them only before and after the run, so a hold that came and went in between is missed"
    fix: "Change the sentence to say that each RunResult names the fewer of the CPUs the farm read before and after its run, as lymnet/farmserve/doc.go already does."
---

The diff makes every change the decision record asks for, and I found no unrequested one.
I ran tier 0 and tier 1 over the six changed packages with `lym gate test`: 2549 tests passed, 3 were skipped and none failed.
That covers the new tests, which the change description says had not been run.
The PowerShell and systemd steps of the hold were read only, since no Windows machine was at hand.

### [MEDIUM] A kept CPU baseline takes the CPU count of another measurement

**Location:** `internal/gateslot/baseline.go:327`

**Issue:** Take a baseline of 6 s with no count, as every CPU baseline from before this change is, and a landing that measures 20 s with 24 CPUs.
`foldCPU` keeps the 6 s and its source, and then stores 24 as their count.
On a farm of 24 CPUs outside WSL, `cpuBasis` in `internal/gatecli/ratchet.go` then goes from `cpuBesideCount` to `cpuAlone`.
A CPU rise with no count's rise so fails the run against a baseline whose CPUs are unknown, which the decision record rules out.
The documentation of `CPUCounts` is false for such an entry too.
All three lenses found this.

### [LOW] A removed CPU rise still marks the finding as not repeated

**Location:** `internal/gatecli/ratchet.go:280`

**Issue:** On a WSL farm where git calls, sleep seconds and CPU time rose, a re-run that clears the git calls and repeats the other two sets `repeated` to false for the CPU rise.
That rise is then moved to `lone`, and the finding holds the sleep rise alone.
`CostFindingLine` says its re-run "could not measure every rise again", though it did.

### [LOW] A lone CPU rise can end as unconfirmed

**Location:** `internal/gatecli/ratchet.go:278`

**Issue:** A re-run on a busy caller's machine moves the CPU rise to `loaded` before the lone split looks for it.
With the git calls cleared, the comment of `confirmed` has that rise returned as lone, which passes with a notice.
It is recorded in `CostUnconfirmed` instead, and the run's pass is not carried.

### [LOW] A hold left by a killed feed can stay on

**Location:** `lymnet/peerengine/windowshost.go:269`

**Issue:** `Stop-Feeder` kills the feed with no cleanup, as when the farm script runs with `on` during a game.
When the settings name no CPUs or no program by the time the new feed reads them, `Update-Preference` never sets `held`, and `Update-LinuxCpus` returns on its null.
The farm then keeps the fewer CPUs until the distribution stops, and its runs set no CPU baseline.
The Windows preference had this gap before; the Linux hold is new.

### [LOW] Four texts name the old source of a run's parallel

**Location:** `internal/gateslot/template.yaml:100`

**Issue:** `runFarm` now sizes a run by the CPUs of the lease answer.
The operator's config comment, `internal/gateslot/config.go`, `internal/gateslot/doc.go` and `docs/overview.md` still name the farm machine's thread count, which is wrong while gaming mode holds the farm.

### [LOW] The feed's spawn list lacks the new hold

**Location:** `pattern/PATTERN-daemon-wakeups.md:227`

**Issue:** The entry lists what each round of the Windows feed spawns.
`Set-LinuxCpus` adds one `wsl.exe` for `Test-Running` and one as root, at each change and each minute while it fails.

### [NIT] A failed second reading hides a held run

**Location:** `lymnet/farmserve/runsession.go:412`

**Issue:** `currentCPUs` returns the zero CPUs when a read fails.
After a first reading of 16 of 32, `0 < 16` puts the zero CPUs in the result, and those do not count as held.

### [NIT] The wire doc claims more than the farm reads

**Location:** `lymnet/farmwire/doc.go:106`

**Issue:** The farm takes two readings, one before and one after the run.
A hold that began and ended in between shows in neither.

## Focus verdicts

- **Life of the hold:** it matches what Linux has in every sequence traced but the one in F4.
  `Set-LinuxCpus` also reports success when the distribution is stopped, but the farm window then closes and the next start brings a new feed, so nothing lasting follows.
- **The slice and the CPU numbers:** the farm user's server starts from an sshd login.
  With PAM's systemd session, as this Ubuntu machine has it, that login and every process it leaves lie in the user's slice.
  The Septim machine's own PAM setup was not read; the decision record reports that the same hold worked there.
  Holding CPUs 0 to count-1 matches the record, which asks for as many CPUs and not the same ones.
- **The farm's own reading:** the affinity call sees a change of the cgroup's CPUs at once, and the kernel's release tells WSL where no environment variable does.
  An unreadable value names no CPUs, and the judgment then needs a count's rise.
- **Stored baselines:** F1 is the one path where the stored time and count describe two measurements.
  Raising, reporting and settling handle the new field.
- **Judgment:** the combinations follow the record's three points, but for F1, F2 and F3.
- **Version skew:** every new field may be left out or dropped, through the listener's socket too, and the caller then falls back to the thread count and to the rule that needs a count's rise.
  The new wording on `ProtocolVersion` holds for these fields.
- **Runner start allowance:** the row's commands may run 2 s from their own start, and the old bound ended the runner 3 s after its start.
  A start slower than about a second so lost the result, which fits the failure the record names, though that failure was not reproduced.
  The two adjusted tests still check what their names say.
- **Scope and texts:** all sizing paths use the lease's count, and `tier_parallel` still wins.
  F5, F6 and F8 are the texts that do not match.

## Rejected

- The separate consistency finding on the `cpu_counts` texts: the same defect as F1, whose fix makes those texts true.
- A rise of sleep seconds alone still fails a run on a held farm: the decision record limits the change to CPU seconds.
- A WSL farm limited by another tool can still set a first CPU baseline that is too high: the farm cannot see that limit, and the record asks for no baseline only from a farm known to be held.

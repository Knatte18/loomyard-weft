---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: docs/research/dotnet-clr-crash-cause.md:65
    summary: The occurrence table undercounts. The 12-06 20:10 tier run holds two crashes and the 20:17 run three, so the logs hold 27 crashes (25 farm, 2 Neve), not 24 (22 farm), and the 12-07 per-day count of tier runs with a crash is 9, not 10.
    fix: "In docs/research/dotnet-clr-crash-cause.md, change the 12-06 20:10 row (line 62) to `same, run 2, twice` and the 12-06 20:17 row (line 65) to `same, run 1 once and run 2 twice`. These are separate `-count` iterations in _bolt/.lym/gate/runs/20261206T201048Z-tier1-1151135.log (failing iterations starting at lines 15 and 44) and 20261206T201746Z-tier1-1183522.log (failing iterations at lines 23, 53 and 90), each with its own `Internal CLR error` line. Rewrite line 78 to say that those two rows hold two and three crashes, so the table holds 27. Change the 12-07 `Tier runs with a crash` cell (line 89) from 10 to 9; the 16:30 stand-in run is not a crash. Then carry 27 total and 25 farm through every place that quotes the old figures: line 21 and the next lines of `Result in short`, the evidence bullet `22 of the 24 crashes` in `The candidate cause`, and the index entry at docs/research/README.md:253 (`24 crashes, 22 of them in farm runs`). The rate figures that depend on these counts are F2."
  - id: F2
    severity: MEDIUM
    class: consistency
    location: docs/research/dotnet-clr-crash-cause.md:182
    summary: The before figure counts the umask test's two crashes in its numerator but leaves that test's runs out of its denominator. The 165 also includes the study's own five reproduction runs.
    fix: "Make the numerator and the denominator count the same test. 165 is the packages test's passed plus failed runs from 12-06 to 12-08 (61+18, 66+8, 10+2), and line 183 says the count leaves out the umask test. The numerator must then be the packages test's crashes: 23 once F1's counts are applied (25 farm crashes minus the umask crashes at 12-06 17:58 and 19:09). Write `23 crashes against 165 passed or failed runs`, and name the unit as a run of the test, since one run starts `dotnet test` twice and stops at its first crash. Either drop the five reproduction runs of 12-08 11:33 to 11:35 UTC from the 165, giving 23 against 160, or say that the figure includes them. Then recompute line 207 from the chosen pair. 23/165 is about one in 7.2, and 0 in 5 at that rate has probability (1-23/165)^5 ≈ 0.47, so `about one in seven` and `about 0.5` still hold. Apply the same figure in _lym/landing/summary.md (see F7)."
  - id: F3
    severity: BLOCKING
    class: design
    location: docs/research/dotnet-clr-crash-cause.md:102
    summary: The crash reports do not show what the study says they show. In all three, the thread the runtime flags `crashed` has only native frames (wait4 and libcoreclr) and no managed frames. NuGet lookup frames appear only in the 12-08 09:57 report. In the 17:55 and 07:38 reports, the JIT is compiling MSBuild code, and the workload-check thread has not reached a lookup.
    fix: "Rewrite `The crash reports` (lines 97 to 120) and the `Result in short` bullets at lines 24 to 28 from the three reports in _bolt/.lym/gate/runs/20261207T175558Z-tier1-1465345.log (from line 13583), 20261208T073853Z-tier1-2469690.log (lines 6753 to 12801) and 20261208T095744Z-tier1-306368.log (lines 49 to 7397). In each report, the `crashed: true` thread (0x2f) carries the ExecutionEngineException and only native frames, in wait4 under libcoreclr, with no managed frame. In 17:55, thread 0x28 is in the JIT inside `WorkloadManifestUpdater.UpdatedAdManifestPackagesExistAsync`, before any NuGet call, and thread 0x2a is in the JIT inside MSBuild's `BuildManager.PerformSchedulingActions`. The report holds no NuGetPackageDownloader frame. In 07:38, the workload thread 0x28 is blocked in `Task.Wait` under `BackgroundUpdateAdvertisingManifestsWhenRequiredAsync`, and the one JIT thread, 0x30, is in MSBuild evaluation (`EvaluationContext..ctor`). The report holds no NuGetPackageDownloader frame. In 09:57, thread 0x31 is in the JIT inside the `GetLatestPackageVersions` continuation, and threads 0x32, 0x33, 0x36 and others in the same state machine wait on pthread_mutex_lock. Then restate what the reports share: a live workload-check thread and the JIT compiling on another thread. Weaken `The candidate cause` (lines 150 to 162) to match: the evidence bullet `every crash with a report crashed in the workload check's lookups` is false and must go. The claim that the JIT was compiling the exception path holds for 09:57 only. Update the index entry at docs/research/README.md:253 (`every crash report on the SDK's background workload update check failing offline`) and the second Findings bullet of _lym/landing/summary.md to the same corrected picture. Whether the candidate still ranks strongest after this is the writer's call. The proposed change may stay, if the report says it rests on the check being present in all three crashes, not on it being the crashing frames."
  - id: F4
    severity: MEDIUM
    class: design
    location: docs/research/dotnet-clr-crash-cause.md:145
    summary: The sentinel access-time reading is a guess, and the Open points section treats it as fact. Neve's home is mounted relatime, which moves the access time on any read once it is a day old, so a daily access time says nothing about how the SDK keys its interval. Yet line 218 concludes from it that the check was not due at 15:29.
    fix: "In docs/research/dotnet-clr-crash-cause.md, replace lines 145 to 147 with what the observation supports: the home filesystem is mounted `relatime` (`findmnt -no OPTIONS -T $HOME`). Under relatime, any read of a file whose access time is over 24 hours old updates it. So an access time that moves about once a day fits any daily reader, and does not show that the SDK keys its interval on the access time. Rewrite the Open points item at lines 216 to 219 so that it no longer says the candidate does not explain the 15:29 crash. Say instead that whether the check was due on Neve's home at 15:29 UTC is unknown. Unverified: whether the SDK reads the sentinel's access time or its modify time. No SDK source was read for this review."
  - id: F5
    severity: MEDIUM
    class: scope
    location: docs/research/dotnet-clr-crash-cause.md:138
    summary: "`What changed around 2026-12-06` leaves out two commits that change the environment a farm run hands dotnet. `653960392` (2026-12-05 20:30 UTC) moved each farm run's namespaces into an unprivileged user namespace and stopped raising the core limit. `84d4f84c1` (2026-12-06 18:34 UTC) made the gatecli farm tests share one live farm in the middle of the crash window."
    fix: "Add a row, or extend the `Network` row at line 138, for `653960392` (\"Run the gate farm as an unprivileged farm user, never root\", 2026-12-05 21:30 +0100). Since that commit, each farm run's namespaces come from a user namespace the farm user makes without root, and the server no longer raises its core-file limit past its hard limit. State what bearing this has, or that none was found. In the `Test parallelism` row at line 137, add `84d4f84c1` (2026-12-06 19:34 +0100, \"share one live farm\"). It changed how many farm .NET tests run at once during 12-06's crashes. Correct line 138's `This predates 2026-12-06` so that the user namespace is shown as one day older than the crashes."
  - id: F6
    severity: LOW
    class: scope
    location: docs/research/dotnet-clr-crash-cause.md:71
    summary: The two crashes on Neve do not name the crashed command. The task asks for the command of every occurrence, and the farm crashes get it.
    fix: "For the 12-07 08:31 row (line 71), name the command: the gate's shared build `before tier0`, which crashed after 0.6 s with exit 134. Take the exact command from the build log named at line 4373 of _bolt/.lym/gate/runs/20261207T083150Z-tier1-3837033.log, or from the fixture hub's shared-build setting. If that log is gone, say so. For the 12-07 15:29 row (line 73), name the command that `the base build` ran, from _bolt/.lym/gate/runs/20261207T152959Z-tier1-1154424.log line 27. The red-first envelope there names `Fixture.Tests/Fixture.Tests.csproj` ending with exit 134. Put both commands in the sentence at line 47 next to the farm crashes' command."
  - id: F7
    severity: MEDIUM
    class: consistency
    location: _lym/landing/summary.md:12
    summary: The change description repeats the figures and crash-report claims that F1, F2 and F3 show are wrong. It says 24 crashes with 22 on the farm, says 22 against 165 runs, and says the threads throwing from GetLatestPackageVersion and JIT on two of them are the same in all three reports.
    fix: In _lym/landing/summary.md, change the first Findings bullet to 27 crashes, 25 of them on the farm. Rewrite the second Findings bullet to the crash-report picture F3's fix gives. Change the before figure under `Proposed change` to the numerator and denominator F2's fix settles on.
  - id: F8
    severity: NIT
    class: consistency
    location: docs/research/dotnet-clr-crash-cause.md:139
    summary: "The time given for `60e98a509` is local time (10:06 +0100), but the study says its times are UTC. In UTC the commit is 09:06, the same minute as the first crash in the table."
    fix: "At line 139, write `2026-12-06 09:06 UTC` for `60e98a509`. Optionally note that the first crash, at 12-06 09:06, came from a run started within a minute of that commit."
---

### [BLOCKING] The occurrence table undercounts the crashes

**Location:** `docs/research/dotnet-clr-crash-cause.md:65`

**Issue:** The farm .NET packages test runs several times within one tier run (`-count`), and each run that fails holds its own `dotnet` crash.
The 12-06 20:10 log has two failing runs, each with a crash at `run 2`.
The 20:17 log has three: `run 1`, `run 2` and `run 2`.
The table records one and two.
The 20:14 log's two crash lines are one crash quoted twice, so that row is right.
Counted per failing run across the 24 crash logs, leaving out the 16:30 stand-in log, there are 27 crashes: 25 on the farm and 2 on Neve.
The study gives 24 and 22.
The per-day table says 10 tier runs with a crash on 12-07, but 12-07 has 9 crash logs once the stand-in run is left out, as the study itself says it should be.
The Passed, Skipped and Failed columns match the logs exactly: 8/14/0, 61/25/18, 66/13/8 and 10/2/2.

### [MEDIUM] The rate's numerator and denominator count different tests

**Location:** `docs/research/dotnet-clr-crash-cause.md:182`

**Issue:** The study counts 165 as the packages test's passed plus failed runs (61+18+66+8+10+2), and says the umask test is left out.
But the 22 crashes it sets against that number include the umask test's two crashes (12-06 17:58 and 19:09).
The 12-08 count also includes the study's own five reproduction runs, which all passed.
With F1's counts, the packages test has 23 crashes against 165 runs, about one in 7.2.
That still supports "one in seven" and "about 0.5" for 0 in 5 (≈0.47), but the figure the proposed change will be judged against must count like with like.

### [BLOCKING] The crash reports are misread

**Location:** `docs/research/dotnet-clr-crash-cause.md:102`

**Issue:** The study describes the crashing thread's managed frames as `NuGetPackageDownloader+<GetLatestPackageVersion>d__38.MoveNext` and the frames that called it, and says all three reports show the same picture.
That does not match any of the three reports in the gate logs.
In all three, the thread flagged `"crashed": "true"` (0x2f, holding the `ExecutionEngineException`) has only native frames: libc `wait4` under libcoreclr, with no managed frame.
Only the 12-08 09:57 report holds NuGetPackageDownloader frames.
The 12-07 17:55 report holds no NuGetPackageDownloader frame. Its two JIT threads are the workload thread inside `UpdatedAdManifestPackagesExistAsync`, before any lookup, and an MSBuild scheduler thread.
The 12-08 07:38 report holds no NuGetPackageDownloader frame either. Its workload thread is blocked in `Task.Wait`, and its one JIT thread is in MSBuild evaluation.
The evidence bullet "every crash with a report crashed in the workload check's lookups" is therefore false.
The index entry and the change description repeat the claim.
What the reports do share is a live workload-check thread and the JIT compiling on some other thread.
That is weaker evidence for the candidate than the study states.

### [MEDIUM] The access-time inference is treated as fact

**Location:** `docs/research/dotnet-clr-crash-cause.md:145`

**Issue:** `findmnt` shows Neve's home mounted `relatime`.
The sentinel's access time now reads 2026-12-08 11:33 UTC, the minute of the study's own reproduction runs.
Under relatime, any read of a file whose access time is a day old updates it.
So "the SDK appears to key the interval on the access time it sets" is one explanation among others, and the study hedges it with "appears".
The Open points item then uses it without that hedge, concluding that the check was not due at 15:29 and that the candidate does not explain that crash.

### [MEDIUM] The window's history misses the farm's move to an unprivileged user namespace

**Location:** `docs/research/dotnet-clr-crash-cause.md:138`

**Issue:** The task asks for what landed around 2026-12-06 that changes the environment a gate run hands `dotnet`.
`653960392`, landed the evening before the first crash, runs every farm run's namespaces from an unprivileged user namespace and drops the raised core limit.
The Network row says the namespaces predate 2026-12-06 and does not mention the user namespace.
`84d4f84c1` changed the farm tests to share one live farm partway through 12-06, between the 17:58 and 19:59 crashes.
The parallelism row cites only the 12-04 and 12-05 commits.

### [LOW] The two crashes on Neve do not name their command

**Location:** `docs/research/dotnet-clr-crash-cause.md:71`

**Issue:** The farm crashes get their command (`dotnet test 'Library.Tests/Library.Tests.csproj'`).
The 08:31 crash, in the gate's shared build before tier0, and the 15:29 crash, in red-first's base run of `Fixture.Tests/Fixture.Tests.csproj`, get only a test name, plus "the base build" for 15:29.
The task asks for the crashed command of every occurrence.

### [MEDIUM] The change description carries the wrong figures and claims

**Location:** `_lym/landing/summary.md:12`

**Issue:** The change description's Findings and Proposed change repeat 24/22, the 22-against-165 figure, and the claim that the same NuGet threads and two JIT threads appear in every report.
F1, F2 and F3 show the diff does not support these.

### [NIT] The commit time is given in local time

**Location:** `docs/research/dotnet-clr-crash-cause.md:139`

**Issue:** The study says its times are UTC, but gives `60e98a509` as 10:06, which is +0100 local time.
In UTC the commit is 09:06, the same minute as the table's first crash.

## Rejected

- Per-day Passed, Skipped and Failed figures: they match the logs exactly.
- Cited commits `9ad177766`, `b0f0b3fdc`, `18ba50b15`, `f653c2ddb`, `03fd19805`, `3bef79e21`, `efed314ed` and `00c04d2fe`: their dates and subjects match the descriptions.
- Code claims hold. `dotnetSDKToolchain.settings` sets `DOTNET_ROOT` and the crash-report settings. `homeSettings` sets `HOME` and `TMPDIR`. The run namespace brings up loopback only. `dotnetEnv` and the `cmd/lym` list set the three DOTNET opt-outs. Nothing in the repository sets `DOTNET_CLI_WORKLOAD_UPDATE_NOTIFY_DISABLE`.
- `/var/log/dpkg.log` dates the runtime 10.0.15 and SDK 10.0.115 install to 2026-11-12.
- The reproduction stays within the caps: 5 farm runs, 5 red-first runs and 5 direct builds. The logs show all ten gate runs reaching the tests and passing, not skipping. The direct builds' scratch-pane, `-nodeReuse:false` and removal follow the added decision.
- The research preamble and the index entry's shape follow `PATTERN-research-preamble`. The `by` field matches the other studies' convention.
- Merge danger `two-way` with `docs` fits a change that adds only a doc and its index line.

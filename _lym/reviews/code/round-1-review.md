---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-scope
    location: internal/hubregistry/hubregistry.go#areaCheck
    summary: The diff does not show that the loop it cuts is the one behind the walk's 3.3 million cgroup reads, and the survey's own setup suggests it is not, so the board entry's first ask (find which loop) is unmet and the Root-Cause trailer and change description rest on an unchecked premise.
    fix: "site not found — find the call site that made the creel daemon's cgroup reads inside the area, then cut that loop. Cheapest route: read the walk's raw strace output kept under the survey's raw directory (`surveyRawDir` in internal/areacli/survey_linux_test.go). For each burst of `/proc/<n>/cgroup` opens by the creel daemon, find the open that comes just before it (an area file under the config dir, a Bolt config, `area-hubs.json` or `hubs.json`); that shows which judgement started the scan. Unverified: whether the raw trace is still on disk, and whether `AreaOn` answers true inside the area for the area's own hub, since `UserConfigDir` inside may name a directory other than the one `lym area start` wrote the area file to. If the trace shows that hubregistry's per-hub judging is the loop, for example because `AreaOn` answers false inside for the own hub or the registry held more entries than the one rig hub, put that evidence into the change description's Cause section and the commit's Root-Cause trailer. Also replace the claim that the registry 'carried many stale entries'. If the trace points elsewhere, cut that loop as well, and update the survey's outcome lines in docs/research/area-outside-needs-survey.md and docs/research/README.md to say what was acted on."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: handler
    location: internal/hubgeom/areaboot.go#areaStanding
    summary: The Slack relay's liveHubGeometries still scans every process once per live hub, because each SlackGeometryOf call reaches areaStanding, which builds a fresh one-hub judge through Proc.IsAreaHub. This is the per-hub multiplication the change removes from hubregistry.
    fix: "Give areaStanding (internal/hubgeom/areaboot.go:137) a `judge *areaengine.AreaJudge` parameter and call `judge.IsAreaHub(configDir, hubPath)` at line 157 in place of `proc.IsAreaHub`, keeping `proc.Self()` for the inside test. Add the same parameter to SlackGeometryOf (internal/hubgeom/slackgeom.go:71). In liveHubGeometries (internal/slackcli/wiring.go:177), make one `areaengine.HostProc().NewAreaJudge()` before the loop over entries and pass it to every SlackGeometryOf call. Every other caller passes `areaengine.HostProc().NewAreaJudge()`: areaBoot and RefuseSpawnOutsideArea in areaboot.go, SlackGeometry in slackgeom.go:47, internal/slackcli/areasetup.go:75 and internal/areacli/relay.go:38. Unverified: how often the relay calls liveHubs (internal/slackengine/keeper.go:278, holder.go:443, bridgein.go:707)."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/hubregistry/area_test.go#areaRecords
    summary: No test pins the fixed behaviour that one read or write of the records judges every hub with one check. If Live, Record, RecordArea or findAreaHub went back to one judge per hub, every test would still pass.
    fix: "In internal/hubregistry/area_test.go, add one row to TestAreaHubsInLiveLookupAndFind. Its Records.AreaOff stub counts its own calls and answers a check that reports every hub off. Seed the area registry and the machine record with several entries each, call Live, Record and RecordArea once each, and assert that each call made exactly one AreaOff call (a count of 1, taken from a literal). Unverified: that the row fails once Live calls r.AreaOff() inside its loop. Confirm it by temporarily breaking the code on the branch."
  - id: F4
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/creelcli/hubdirectory.go#recorded
    summary: One creel daemon operation still makes several whole-machine scans, so the scans multiply per operation, though no longer per hub. Each of Lookup, Geometry, RepositoryName and Startable opens a pass of its own with a fresh check. A cross-hub receive scans three times (receive.go:133,260,282) and every outbound attempt twice (outbound.go:338,345), on every retry.
    fix: "Let hubDirectory hold one AreaCheck for the operation in progress, or give hubregistry.Records a way to run Find and Lookup over a given AreaCheck, as areaHubs already does inside the package. Then the Geometry and Startable calls of one outbound attempt, and the Lookup, Geometry and RepositoryName calls of one receive, share a single reading. If that is judged out of scope, say in the change description that the bound is one scan per records pass, not per daemon operation."
  - id: F5
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/landing/summary.md#Design decisions
    summary: The change description and the survey's outcome lines claim the reads drop from once per hub to once per pass, with no before or after figures. The description says no counts were taken.
    fix: "Two choices for the run's parent. (a) Take the figure: the count of /proc/<n>/cgroup opens per records.Live call with, say, five registry entries that have no area file, measured at eacf7df42 and at HEAD. Only a build of the base commit gives the before figure. (b) Accept the claim as structural, and reword the description's 'Design decisions' bullet and the outcome lines in docs/research/area-outside-needs-survey.md and docs/research/README.md so that they say what the code does (one reading per pass) and claim no drop in the walk's count."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: The blast radius names only creel, yet the description itself says a wrong judgement misroutes the area guard's refusals too. The judgement also decides which hubs' Claude account directories are read (claudeengine) and which registry entries Record and RecordArea drop.
    fix: "Change the **Blast radius:** line in _lym/landing/summary.md from `creel` to `machine`, since a wrong judgement reaches every hub on the machine through the hub records, the area guard and the Claude usage reads."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/areaengine/file.go:2
    summary: The file.go header still says it tells whether a hub is an area hub, but the diff moved Proc.IsAreaHub to inside.go, whose header now claims it.
    fix: In internal/areaengine/file.go line 2, drop "and tells whether a hub is an area hub", so the line reads "It also names the area's directories."
---

### [BLOCKING] The loop the change cuts is not shown to be the walk's loop

**Location:** `internal/hubregistry/hubregistry.go#areaCheck`, and the cause the change description and the `Root-Cause:` trailer give.

**Issue:** The board entry asks first to *find which loop* read every process's cgroup about 3.3 million times, the creel daemon over half of them, in the survey's walk inside a closed area.
The change description's Cause section blames per-hub judging in hubregistry's passes, multiplied by "many stale entries" in the registry the survey ran against.
The survey contradicts that premise:
- Its method says the user's home is a fresh temp directory (`docs/research/area-outside-needs-survey.md:67`).
- `newAreaRig` (`internal/areacli/area_test.go:71`) gives each rig its own state directory, so its area registry holds only the rig's one area hub, which `RecordArea` writes at area start.

Inside the area, `Live` judges only the registry's entries (`hubregistry.go:290` skips judging machine-record entries when `Inside`).
For the rig's own hub, `AreaOn` finds the area file and the switch on, or fails to read it, and either way it answers without scanning (`internal/areaengine/inside.go:134-137`).
With one entry, a pass made at most one scan before the change and makes at most one after.
So the walk's count would not fall, unless an unverified condition holds, such as `AreaOn` answering false inside for the own hub.
No count, trace or test in the range ties the creel daemon's reads to this path.
The change is a sound refactor, and every answer is unchanged (see the correctness lens), but the board entry's diagnosis is not shown to be done.

### [MEDIUM] The Slack relay's live-hub loop still scans once per hub

**Location:** `internal/hubgeom/areaboot.go#areaStanding`

**Issue:** `liveHubGeometries` (`internal/slackcli/wiring.go:177`) calls `records.Live()`, which is now one scan, and then `hubgeom.SlackGeometryOf` for each entry.
Each such call reaches `areaStanding`, which outside an area calls `proc.IsAreaHub` (`areaboot.go:157`).
That call is now a fresh judge each time, so every live hub with no area file costs a full `/proc` scan.
The relay reaches `liveHubs` from its keeper, holder and bridge reader (`internal/slackengine/keeper.go:278`, `holder.go:443`, `bridgein.go:707`).
The focus asked for repeated callers outside hubregistry, and this one keeps the per-hub pattern the change removes elsewhere.

### [MEDIUM] No test pins one check per pass

**Location:** `internal/hubregistry/area_test.go#areaRecords`

**Issue:** The fixed behaviour is that one `Live`, `Record` or `RecordArea` call asks for one check, so it reads the processes at most once.
Every records stub in the diff (`areaRecords`, `hostRecords`, `fixedAreaCheck`, and the stubs in `machinecli`, `slackcli` and `cmd/lym`) returns a fixed answer and counts nothing.
The new `AreaJudge_JudgesEveryHubByOneReadingOfTheProcesses` row tests only a hand-built judge.
If `Live` went back to calling `r.AreaOff()` inside its loop, the regression the `Root-Cause` trailer names would return with every test passing.

### [MEDIUM] A creel daemon operation still makes several scans

**Location:** `internal/creelcli/hubdirectory.go#recorded`

**Issue:** `Geometry` and `RepositoryName` both go through `recorded`, then `Find`, then `Live`. `Startable` calls `Find`, and `Lookup` calls `Live`. Each pass asks `Records.AreaOff()` for a fresh check.
A cross-hub receive makes three passes (`internal/creelengine/receive.go:133,260,282`), and each outbound attempt makes two (`internal/creelengine/outbound.go:338,345`), on every retry.
The creelcli verbs `lookupHub` and `hubGeometry` add a further `Records.IsAreaHub` pass after `Lookup` or `Find`.
The board's "read it once per process, or only on a change" therefore holds per pass, not per daemon operation, and the change description does not say so.

### [MEDIUM] The claim of fewer reads carries no figures

**Location:** `_lym/landing/summary.md#Design decisions`

**Issue:** The description, the commit message and the survey's new outcome lines all state that a pass now reads every process's cgroup once instead of once per hub.
The description says no before or after counts were taken.
The rubric requires before and after figures for a claim of improvement.
The before figure needs a build of the base commit, which the fixer cannot make, so the call is the parent's: take the figure, or reword the claim as a structural statement.

### [LOW] The blast radius names less than a wrong judgement can break

**Location:** `_lym/landing/summary.md#Merge danger`

**Issue:** The prose of the Merge danger section names the area guard's refusals besides creel.
The changed judgement also feeds `findAreaHub`'s area-hub refusal, the Claude account directories `recordedHubAccountDirs` reads, and the entries `Record` and `RecordArea` drop from the hub records.
`creel` covers only part of that.
The `two-way` door stands: the diff moves no record format and adds no deletion of its own.

### [LOW] The file.go header still claims the moved function

**Location:** `internal/areaengine/file.go:2`

**Issue:** The header says the file "tells whether a hub is an area hub", but `Proc.IsAreaHub` now lives in `inside.go`, whose header also claims it.

## Rejected

- Focus 1, whether AreaJudge gives the former answers: no defect. The correctness lens ran each branch (switch on, unreadable switch, no file with and without a held scope, a deleted scope, an unreadable `/proc` root, a failed cgroup read) and found the former answer in each. A scan error is cached for the rest of one pass and returned for each hub that leaves the answer open, which is the same answer the former per-hub scan gave.
- Focus 2, a judge outliving one pass or a reading reused after a lock wait: no defect. `Record` and `RecordArea` build the check before `state.UpdateJSON`, but the judge reads `/proc` lazily inside the mutate function, under the lock, and each call builds a new check.
- Focus 5, the Area mark in claudeengine: no defect. Outside an area `Live` marks only registry entries judged on, and keeps any other entry only when its hub is judged off. Inside an area the function returns before `Live`.

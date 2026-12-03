---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    location: docs/research/farm-dotnet-live-trial.md:55
    summary: "Result item 2 says the cause of `dotnet: Permission denied` was not traced, then places it anyway: \"so the denial lies in what a run on Septim may execute\". That conclusion was not measured, and the code read does not rule out other causes."
    fix: "In docs/research/farm-dotnet-live-trial.md, replace lines 55-56 (\"The toolchain's tar stream keeps each file's mode and the farm's unpack applies it, / so the denial lies in what a run on Septim may execute, which this trial could not read.\") with a statement of what was read and what was not, with no conclusion. For example: \"The toolchain's tar stream carries each file's mode, and the farm's unpack creates each file with it; / whether the sent host arrived executable, and what a run on Septim may execute, were not read.\" Keep \"Its cause was not traced.\" on line 54. Grounds: internal/farmlisten/provision.go writeEntry builds headers with tar.FileInfoHeader from the resolved file, and internal/farmserve/unpack.go writeEntry opens each file with header.FileInfo().Mode().Perm(), which the process umask still filters. An EACCES from sh also arises when the PATH entry named `dotnet` is a directory, or when the run's sandbox or mount refuses exec. The study measured none of these."
  - id: F2
    severity: LOW
    class: scope
    location: docs/research/farm-dotnet-live-trial.md:70
    summary: The entry asks for restore and build times per side, but L3, the local baseline for the self-building tier, gives only the tier's whole wall, with restore and build written as "in the tier".
    fix: "site not found — unverified: I could not read L3's run log under lym-csharp's `.lym/gate/runs` on Neve. If that log holds dotnet's restore and build timings, for example the `Restored ... (in N ms)` lines and the build's elapsed time, put them in L3's Build cell in docs/research/farm-dotnet-live-trial.md:70 and give its Tests cell the remaining time. If the log does not hold them, add a line under the table's notes saying that L3's restore, build and test times were not separated, and why."
  - id: F3
    severity: LOW
    class: consistency
    location: docs/research/farm-dotnet-live-trial.md:36
    summary: "Line 36 says every call was `lym gate test --wait --all --no-carry`, but the table runs two tiers on two hosts. `--all` selects targets, not a tier (internal/gatecli/cli.go:146), so the tier2 and --host calls as written could not be repeated."
    fix: "In docs/research/farm-dotnet-live-trial.md:36, name the tier and host flags each call added. For example: \"Every call was `lym gate test --wait --all --no-carry` with `--tier` naming the table's Tier and `--host` its Host asked, from the hub's `dotnet` directory, one at a time.\" Use the flag spellings the calls actually used."
  - id: F4
    severity: NIT
    class: consistency
    location: docs/research/farm-dotnet-live-trial.md:93
    summary: "The notice is quoted as `tier0 builds with GOFLAGS=\"-trimpath\"` for every .NET tier run. internal/gatecli/tiers.go trimpathLine prints the run's own tier name and its full GOFLAGS, so a tier2 run's notice says tier2."
    fix: "In docs/research/farm-dotnet-live-trial.md:93, quote the notice with the tier left general, for example: \"Every .NET tier run printed the Go notice `<tier> builds with GOFLAGS=...` about `-trimpath`,\". Keep the rest of the bullet."
  - id: F5
    severity: NIT
    class: consistency
    location: _lym/landing/summary.md:16
    summary: "The change description says the warm run \"sent nothing new\", while the study says F2 sent no packages and \"almost no tree\" (docs/research/farm-dotnet-live-trial.md:85)."
    fix: "In _lym/landing/summary.md:16, replace \"and the warm run sent nothing new in under 1 ms\" with \"and the warm run sent no packages and almost no tree, in under 1 ms\"."
---

### [MEDIUM] The study places the cause of the farm's `dotnet` denial after saying it was not traced

**Location:** docs/research/farm-dotnet-live-trial.md:55

**Issue:** Item 2 of the Result says "Its cause was not traced." Its next sentence still concludes that "the denial lies in what a run on Septim may execute". That conclusion rests on two code facts: the toolchain tar keeps each file's mode, and the unpack applies it.
Both facts hold in the code. `farmlisten`'s `writeEntry` builds headers with `tar.FileInfoHeader` from the resolved file, and `farmserve`'s `writeEntry` opens each file with the header's permission bits. But together they do not exclude other causes. The umask still filters the mode on unpack. A `dotnet` directory on PATH gives the same `Permission denied`. So does an exec refusal from the run's sandbox, and that one does fit the study's wording.
The trial measured none of these, so a reader acting on the study would start in the wrong place if the cause is one of the others.

### [LOW] The local self-building run gives no restore or build time

**Location:** docs/research/farm-dotnet-live-trial.md:70

**Issue:** The board entry asks for wall time, package-send time, restore and build times, and test results, for each side.
For tier0 the study gives the shared build's time and says restore was up to date after L1. For L3, the tier2 run that the summary calls the baseline for the farm runs, restore, build and tests are folded into "in the tier".
The farm side has no figures because `dotnet` never started, and the study says so. The local side's breakdown is missing without saying whether the log could have given it.

### [LOW] The quoted command does not name the tier or host

**Location:** docs/research/farm-dotnet-live-trial.md:36

**Issue:** `--all` runs every tier over its all_targets (internal/gatecli/cli.go:146). It selects neither tier2 nor the farm.
The table shows calls on tier0 and tier2, on local and farm hosts. So the "Every call was ..." sentence leaves out the flags that made the calls differ, and a reader cannot repeat F1, F2 or L3 from it.

### [NIT] The notice is quoted with tier0 for every run

**Location:** docs/research/farm-dotnet-live-trial.md:93

**Issue:** `trimpathLine` in internal/gatecli/tiers.go formats its line from the run's own tier name and the full GOFLAGS value. A tier2 run therefore printed `tier2 builds with ...`, not the `tier0` line the bullet quotes for every run.

### [NIT] The change description and the study describe the warm transfer differently

**Location:** _lym/landing/summary.md:16

**Issue:** The study says F2 sent no packages and almost no tree. The change description says the warm run sent "nothing new", which overstates the study's own reading.

## Rejected

- Run cap (focus 1): the table holds L1, L2 and A on tier0, then F1, F2 and L3 on tier2, which fits the two added entries: tier0 calls before the tier2 entry, then farm cold, farm warm and one local, with no rerun. The prose tally of three local runs, one farm-asked call that ran locally and two farm runs matches the table's six rows.
- Result item 1 (focus 2): `farmRoute` in internal/gatecli/farmroute.go:134 holds `!run.tier.SharedBuild` with no `--host` exception. In internal/gatecli/run.go:679-701 the notice line prints only inside the `onFarm` branch, so a tier `farmRoute` refuses runs locally with no line. `record.Host` is set only in internal/gatecli/farmattempt.go:477, so the missing `host` field is the only mark of the difference. The study's claim holds.
- Figures (focus 4): 13 packages (the bullet names 13), 2.14 s, 0.0009 s, 138 of 138, 18.7 s, 2.4 s and 1.8 s agree between the study and the change description, except for F5.
- Preamble and index entry (focus 5): all five fields are present and no others. `status: open`, and the outcome opens with `open`. The index entry ends with that outcome. `commit` is the merge base 3e7c123d1. The entry sits in the `gate` section, which also lists reports at other paths.
- Merge danger (focus 6): the diff adds one report and one index entry and changes no code, record format or setting, so `two-way` and `docs` are right.
- Names of the tooling (focus 7): the only tooling name is the preamble's `by` field, which the index prescribes. `farm-dotnet-warm-tree` is a task slug, which this repository's research reports cite as their own subject, as the index's outcome lines do.

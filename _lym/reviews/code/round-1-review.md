---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    location: docs/research/farm-csharp-offline-proof.md:53
    summary: The report and the change description claim 17.12.0 was the package the restore used to miss and that the run proves 83c515604 works, but cite no before record and nothing that isolates 17.12.0 as the missing package
    fix: "In docs/research/farm-csharp-offline-proof.md, under `## The package the restore used to miss`, add the before record: the hub's farm call `20261204T083801Z-tier2-2011306` on Septim failed its test projects' restore with `NU1301` (`Unable to load the service index for source https://api.nuget.org/v3/index.json`), from a binary that predates `83c515604`, and its record holds no `sent_dependencies`, so it names no missing package. Then state the inference at the strength the records carry: the restore that failed before `83c515604` now succeeds with `Microsoft.TestPlatform.ObjectModel@17.12.0` among the sent packages, which fits the diagnosis that it was the missing package; no run restored without it to confirm that. Rename the heading to `## The package the change adds`. In _lym/landing/summary.md, replace the sentence that says the report proves `83c515604` works with a sentence saying the report shows the restore that failed with `NU1301` before `83c515604` succeeds after it, and name the before record. Unverified: the exact commit of the binary behind the 08:38Z record, which the record does not hold; its time precedes `83c515604`'s commit time (09:29Z) and it lacks the `sent_dependencies` field the later binary writes."
  - id: F2
    severity: LOW
    class: design
    location: docs/research/farm-csharp-offline-proof.md:62
    summary: NU1900 shows only that the vulnerability audit could not reach nuget.org, not that the farm had no feed to fall back on
    fix: "In docs/research/farm-csharp-offline-proof.md line 62, replace `which shows the farm had no feed to fall back on` with `which shows the run could not reach nuget.org, so the restore drew on the sent packages`."
  - id: F3
    severity: LOW
    class: consistency
    location: docs/research/farm-csharp-offline-proof.md:73
    summary: The claim that the local run skipped its build as up to date is not in its log, which shows restore up to date but prints every project's build output line
    fix: "In docs/research/farm-csharp-offline-proof.md lines 73-74, replace `which the local run skipped as up to date` with `while the local run found every project up to date for restore and built over an existing build`; make the same change to the `**Wall times.**` bullet in _lym/landing/summary.md, which says the local run skipped a restore and build."
---

The range is one commit, `1b3caa9c2`, adding `docs/research/farm-csharp-offline-proof.md` and its index entry.
I checked the figures against `/home/knatte/Code/lym-csharp-LYMHUB/_bolt/.lym/gate/runs/20261204T111417Z-tier2-582117.{json,log}` and `20261204T111503Z-tier2-647026.{json,log}`.

What holds:
- Host, counts (138/138/0 on both), wall (11.85 s, 13.98 s), transfer (2.35 s), the three test projects' 5.57 s restores, the fourteen `sent_dependencies` with both `ObjectModel` versions, the absence of `NU1301`, the `NU1900` lines and the `VSTEST_ARTIFACTS_DIRECTORY` line, quoted as a prefix of the logged line.
- The local record's placement cause is `no farm is connected to the farm listener`; it has the same command, run directory and `scope_form: all`, and its log shows the tests ran.
- `83c515604` is an ancestor of `68436b76c`, which is on `origin/main`.
  The hub's HEAD is `93bbb45`, with four `src` projects and three test projects, no `packages.lock.json`, and each test project referencing `Microsoft.NET.Test.Sdk` 17.14.1, `NUnit3TestAdapter` 5.0.0 and `NUnit` 4.3.2.
- `NUnit3TestAdapter` 5.0.0's nuspec depends on `VSTestBridge` 1.5.3, whose nuspec names `ObjectModel` 17.12.0.
  Each test project's assets file lists only `Microsoft.TestPlatform.ObjectModel/17.14.1`.
- The preamble fields, `status: open`, and the index outcome agree and follow `PATTERN-research-preamble`.
  The entry sits in the `gate` section, and the `by` value follows the index's example.
  The report names `lym`, which is this repository's own subject.
- Scope matches the amended entry: the second added entry replaced the `--host local` call with the 11:14 record as the reference, and the change description says so.
  `two-way` / `docs` fits a docs-only diff.

Neither record holds a hub commit, the `--no-carry` flag, or the lym binary's commit.
The report's statements about them rest on the hub's current clean HEAD and the run's own account.

### [MEDIUM] The before state and the necessity of 17.12.0 are claimed without evidence

**Location:** docs/research/farm-csharp-offline-proof.md:53

**Issue:** The heading `The package the restore used to miss` and the summary's `proves that 83c515604 works` state an improvement and a cause.
The report cites only the after run.
The failing farm call that shows the before state, `20261204T083801Z-tier2-2011306` with `NU1301`, exists in the same runs directory but is not named.
`83c515604`'s own message says no record names the package the failed restore missed, and the new run does not isolate 17.12.0, since no run restored without it.

### [LOW] NU1900 does not show the absence of a fallback feed

**Location:** docs/research/farm-csharp-offline-proof.md:62

**Issue:** The `NU1900` warnings say the audit could not load nuget.org's service index.
That shows nuget.org was unreachable from the run.
It does not show what other feeds the run had.

### [LOW] Local build skip is not in the local log

**Location:** docs/research/farm-csharp-offline-proof.md:73

**Issue:** The local log prints `All projects are up-to-date for restore.` and then each project's `->` build line.
It says nothing about whether the build was skipped, so the record supports only the restore half of the claim.

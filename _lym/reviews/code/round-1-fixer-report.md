---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "`84d4f84c1` is recorded as moving the other farm tests onto the shared farm, not as changing how many farm .NET tests run at once. Both .NET farm tests start a farm each (`newDotnetFarmRig` and `rig.startFarm`), and the commit changes no .NET test file."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

## Changes

- `docs/research/dotnet-clr-crash-cause.md`:
  - F1: 27 crashes, 25 on the farm; the 20:10 and 20:17 rows and the 12-07 tier-run count corrected.
  - F2: before figure is 23 crashes against 160 runs, without the study's five reproduction runs.
  - F3: the crash-report section and the candidate's evidence rewritten from the three reports.
  - F4: the access-time reading replaced with the `relatime` fact; both local crashes are now an unknown.
  - F5: rows for `653960392` and `84d4f84c1`.
  - F6: both local crashes name the shared build command, taken from the fixture's `gate.yaml`, since the build logs are gone.
  - F8: `60e98a509` given in UTC.
  - Beyond the findings: the Reproduction section said the logged crashes came during whole tier runs, which the 20:10 and 20:17 logs disprove; it is corrected.
- `docs/research/README.md`: the index entry's figures and crash-report claim.
- `_lym/landing/summary.md` (F7): findings, before figure and the local-crash design decision. `lym loom validate-description` passes.

No code or test changed, so no test was red-checked and no test gate ran.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, MEDIUM, `Result in short` still stated the exception burst as the mechanism: fixed.
- fix-consistency, MEDIUM, the `grep -l` recount does not match the before figure: fixed.
- fix-consistency, LOW, the load claim in `Reproduction` was too broad: fixed.
- fix-proposal, MEDIUM, `grep -l` recount: fixed (duplicate of the above).
- fix-proposal, MEDIUM, exception burst in `Result in short`: fixed (duplicate of the above).
- fix-affected-set, MEDIUM, exception burst in `Result in short`: fixed (duplicate of the above).
- fix-affected-set, LOW, `bf54a3bdd` missing from the changes table: fixed.

## Disputed

## Deferred

## Rulings

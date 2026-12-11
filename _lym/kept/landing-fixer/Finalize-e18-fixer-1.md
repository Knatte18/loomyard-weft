verdict: fixed

## Parent changes

## Fixes

- c8949b51f — adds `Landing.Tented` to envkit's `nilLegal` set: the task's new `landingshed.Deps.Tented` seam documents nil as outside a tent, so `NilSeams` now skips it; fixes `TestFullEnv_FillsEverySeam`, `TestNilSeams_ReportsExactPaths` and `TestNilSeams_SkipsNilLegalPaths` (envkit tier2 run: 22 passed, 0 failed).

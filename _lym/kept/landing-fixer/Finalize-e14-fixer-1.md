verdict: fixed

## Parent changes

## Fixes

- db3f1b683 — listed `InnerRun.ResumeStop` in envkit's `nilLegal` set, since a nil value switches the resume re-step off, and filled it in `FullEnv` beside `HandBack`; this fixes TestFullEnv_FillsEverySeam, TestNilSeams_ReportsExactPaths and TestNilSeams_SkipsNilLegalPaths in internal/testkit/envkit and TestWire_EverySeamFilled in internal/loomcli, which all four pass in tier 2.

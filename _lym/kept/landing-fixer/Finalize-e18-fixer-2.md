verdict: fixed

## Parent changes

## Fixes

- c8949b51f — adds `Landing.Tented` to envkit's `nilLegal` set, since the task's new `landingshed.Deps.Tented` seam documents nil as outside a tent; fixes `TestFullEnv_FillsEverySeam`, `TestNilSeams_ReportsExactPaths` and `TestNilSeams_SkipsNilLegalPaths`.
- 0ce89d00a — removes `Landing.Tented` from loomcli's `intentionallyNil` list, since `landingDeps` wires it to `tenting.Inside`; fixes `TestWire_EverySeamFilled`.
- 93a128946 — moves the tented import's `close` payload note from the `lym board intake import` help into the boardcli package doc, bringing the help under its 2000-byte cap; fixes `TestCLIForm_EveryCommand`.
- dd31642a9 — moves `parentPushBlocks` from finalize.go to finalize_pr.go and `parentTipsReader` from landingdeps.go to landingparentpush.go, with no logic change, and lowers both ratchet entries to the new counts (1682 and 1317); fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`.
- 68c428c62 — moves the task's tier0 `TestDropTransportKeysFromConfigEnvList_KeepsOnlyNonTransportEntries` out of the tier1 gitkit_test.go into hermetic_test.go; fixes `TestTierTags_OneTierPerTestFile` and `TestTierPurity_UntaggedTestsSpawnNothing`.

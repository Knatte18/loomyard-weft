```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fixer's changed code (`IsAreaHub`, `RefuseSpawnOutsideArea`, the `Enabled` error, the new and changed tests) by running concrete inputs through each.

1. **MEDIUM — `slackRelayRecordFiles` in `internal/areacli/cli_test.go` can fail spuriously.**
   - The helper does `filepath.Glob(dir/*/*.json)` and then `os.ReadFile` and `runproc.DecodeRecord` on each match, calling `t.Fatal` on any error.
   - The `_bolt` owner directory holds the background push's record while the push runs. That record is removed when the push ends. The fixer found the owner directory persisting and the push's lifetime unbounded.
   - If the push ends between the glob and the read, `ReadFile` returns not-exist and the test fails. This is the same race F6 set out to remove.
   - A record file caught mid-write fails `DecodeRecord` the same way, if `state.WriteJSON` is not atomic. I did not check that.
   - Fix: skip `os.IsNotExist` on `ReadFile`, and skip a file that does not decode.

2. **Checked, no finding.**
   - **`IsAreaHub`:** `err != nil || on` returns `true, nil`. The callers `hubregistry`, `findAreaHub` and `areaStanding` still hold. When `AreaOn` fails, `HubRefusal` reaches the same error again, so the refusal still surfaces it.
   - **`IsAreaHub` and `Stat` errors:** a non-not-exist `Stat` error on the area file now also counts as an area hub. That is the same fail-closed direction.
   - **`RefuseSpawnOutsideArea`:** I traced the `switch`. With an error it returns the error. Inside, or off Linux, it returns nil. Outside it gives the old refusal. Otherwise it reads `Enabled` and refuses when it is on.
   - **New `Enabled` read on every spawn:** a hub with no area file and an unreadable `area.yaml` now blocks a dobby or creel daemon spawn. `areaBoot` already blocks its boot the same way, and F12's way-forward text covers both.
   - **Tests:** the new `IsAreaHub` row (`enabled: [`) and `TestSwitchOnWithoutAreaFileRefusesBootAndSpawn` both fail with the defect in place, per the fixer's gate runs.
   - **Off-Linux behavior of the `IsAreaHub` tests:** the row passes off Linux, because `Enabled` fails there and that counts as on. The existing `AreaFileAndSwitchOff` row is not skipped off Linux (its `switchOn` is false), so there it would now get `true` where it wants `false`. Before the fix it errored. This is untested here and outside this change.

Throwaway repositories created: none.
Tool calls made: none; my context already held every changed file.

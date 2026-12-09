```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the changed `configChangeNotice` branch in `internal/landingshed/finalize.go`. The changed code is correct; the only finding is a NIT.

**Cases run** (the skip condition is at `internal/landingshed/finalize.go:975-976`; key values come from `ChangedKeys` at `internal/configengine/changedkeys.go:32-77`):

1. **Task landing, new key** (beam record seam is nil; `shuttle.model` is absent on base and parent, `x` on tip): `beamLanding` is false and `ownKey` is false, so the key is named as before. Correct.
2. **Beam landing, beam's own new key** (`beam.pull_request` absent on base and parent, `trail` on tip): the key is skipped. Correct per the Goal.
3. **Beam landing, key the tip removes** (base `1`, tip absent, parent `1`): Base is not the sentinel, so the key is named, as the old code did. Correct.
4. **Beam landing, key the parent gained** (base absent, parent `2`, tip `3`): Parent is not the sentinel, so the key is named. Correct.
5. **Beam landing, key the parent removed** (base `2`, parent absent, tip `3`): Base is not the sentinel, so the key is named. Correct.
6. **Beam landing, whole new file** (base and parent files absent, every key absent on both): every key is skipped, the file is not listed, and with nothing else to report the function returns `""`. Correct.
7. **Beam landing, unparseable file**: `ChangedKeys` fails, so the file goes to `unread` before the skip runs and is still reported. Correct; the error path is unchanged.
8. **Read error on either `ConfigChanges` call**: returns before the changed code. Unchanged and correct.
9. **Operator precedence**: `ownKey || beamLanding && base-absent && parent-absent` parses as intended, since `&&` binds tighter than `||`. Correct.
10. **Parent moved between the two reads**: `contents.Parent = now.Parent` (`finalize.go:965`), so `key.Parent` is the later read's. A parent that gained the key since then makes the key named. Correct.
11. **What counts as a beam landing**: the beam record seam is wired only for the pawl recipe (`internal/loomcli/landingdeps.go:94-95`, "Only a pawl run lands a beam"). So `beamLanding` is true exactly on a beam's landing. Correct.
12. **Sentinel collision**: a key whose value is the string `absent` on both base and parent (tip changed) gets Base and Parent equal to `configengine.AbsentValue`. A beam landing then skips it although both revisions hold it. No shipped yaml value is `absent`. Only a NIT.

**Findings**

- **NIT · design** · `internal/landingshed/finalize.go:976`
  - Summary: the "neither revision holds the key" test compares the rendered values against `configengine.AbsentValue`. A key whose literal value is `absent` on base and parent is therefore wrongly left out of a beam's notice.
  - Evidence: `internal/configengine/changedkeys.go:14` (`AbsentValue = "absent"`) and `changedkeys.go:54-66`, where a present value overwrites the sentinel with its text. `KeyChange` has no presence flag, so the two cases can't be told apart.
  - Practical risk: none today, since no shipped config yaml holds `absent`.

Tool calls:
1. Grepped repository yaml for a config value of `absent` and Go code for the string `"absent"`, to check whether finding 12 can happen. The context had no inventory of config values.

No throwaway repositories created.

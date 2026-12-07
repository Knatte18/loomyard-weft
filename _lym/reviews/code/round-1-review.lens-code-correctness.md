```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. For each function and branch the diff adds or changes, I ran one concrete input through the code step by step.

**Per function or branch, the case run, and the result**

- `AreaJudge.IsAreaHub`, area file present and switch on: `AreaOn` answers true and no processes are read. Correct, same as the former `Proc.IsAreaHub`.
- `AreaJudge.IsAreaHub`, switch unreadable (`AreaOn` errs): answers `true, nil` and nothing is read. Correct, same as before.
- `AreaJudge.IsAreaHub`, no area file, process root empty: `heldScopes` reads an empty map, so the answer is `false, nil`. Correct.
- `AreaJudge.IsAreaHub`, no area file, one scope marked ` (deleted)`: the raw scope string goes into the map and `IsScopeOf` rejects it, as `ScopeHoldsProcess` did through `processesIn`. Correct, same as the `OnlyDeletedScope` row (`inside_test.go:131`).
- `AreaJudge.IsAreaHub`, `os.ReadDir(Root)` fails: `scopesErr` is cached and `false, err` comes back. Every later hub in the same judge gets the same error. The former code got `false, err` from its own scan of each hub. Correct within one pass (`inside.go:138-144`).
- `AreaJudge.IsAreaHub`, a cgroup read fails with an error that is neither ENOENT nor ESRCH: the partial map and the error are both cached, and the error is answered first. Correct.
- `eachScope` / `processesIn` / `heldScopes`, a name that is not a number or an entry that is not a directory: skipped, same as before. A process that vanishes mid-scan (ENOENT or ESRCH), or a file with no v2 line: skipped. Correct (`inside.go:180-193`).
- `Proc.IsAreaHub` wrapper, used by `hubgeom/areaboot.go:157`: one fresh judge per call, so each call scans once, as before. Correct.
- `areaCheck`, `UserConfigDir` fails: `false, err` per hub, same as the former `areaOff`. Correct.
- `Open` off Linux: answers off for every hub, same as before. Correct.
- `Records.IsAreaHub`: a fresh check per call. Correct.
- `Record`, entry with no area file whose path is gone, checked against an empty process root: off and gone, so it is dropped. Check error: `areaErr` is set and the entry kept. The condition `err == nil && off && entryGone` equals the former `err == nil && !area && entryGone`, because `IsAreaHub` answered `!off`. `state.UpdateJSON` calls `mutate` once, under the write lock (`state.go:162-173`). The judge is built before the lock, but it reads `/proc` lazily inside `mutate`, so the reading is taken after the lock and is fresh. Correct.
  - Side effect: a scan error is now cached for every remaining open-answer entry of that pass, where before each hub rescanned. Every one of those entries is kept and the same error is returned, so no data is lost.
- `RecordArea`, same cases: `off && err == nil` drops the entry, an error keeps it and sets `offErr`. Correct.
- `AreaHubs` / `areaHubs`, an empty registry or a check that errs: answers `nil, err`, same as before. Correct.
- `Live`, outside an area with a machine entry that is an area hub missing from the registry: `areaOff` answers false, so the entry is skipped unread, as before. A machine entry with no area: off, then the Bolt read decides. Correct.
- `Live`, inside an area: machine entries are not judged and registry entries are judged with the shared check, same as before. Correct.
- `recordedHubAccountDirs`, outside an area:
  - `Live` marks `Area` true only on registry entries judged not off.
  - It keeps a machine-record or legacy entry only when that hub's area is off. `Area` is `json:"-"`, so such entries carry `Area` false.
  - So `hub.Area` equals the former per-hub `IsAreaHub` answer for every entry `Live` returns, timing races aside.
- `recordedHubAccountDirs`, inside an area: the production `areaDir` is `areaengine.EngineConfigDir` (`claudeengine.go:99,110`). It uses the same `HostProc().Self()` test as `hubregistry.Open` (`env.go:150`), so the function returns early before `Live`. The only case where `Records.Inside` could be true while `inside` is false is a `Claude` with a nil `areaDir`, and production never builds one. Correct.
- `findAreaHub`, walk from `/a/b/c` with no area file at any level: the first open ancestor reads once and the rest reuse that reading, until the walk returns false at `/`. On a scan error it returns at the first ancestor, as before. Correct (`areacli/hub.go:79-91`).
- `AreaOff` in `export_test.go`: a fresh check per call. It has no branch for other systems, and the former `areaOff` had none either. Correct.

**Findings**

None. Every changed function and branch gives the former answer within one pass, and no error is swallowed or misreported.

**Tool calls**

1. Read `state.UpdateJSON` (`internal/state/state.go:157-179`) and `claudeengine.areaConfigDir` (`accountenv.go:243-256`): the manifest did not show whether `mutate` runs once under the lock, or how claudeengine tells it is inside an area.
2. Grepped where `areaDir` is set in claudeengine (`claudeengine.go:99,110`, `usersetup.go:60`): I needed the production value to know whether the nil-`areaDir` case can happen.
3. Read `areaengine.EngineConfigDir` (`env.go:149-159`): to confirm its inside test is the same `Self()` call that `hubregistry.Open` makes.

I created no throwaway repository.

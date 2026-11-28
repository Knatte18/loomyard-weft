```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with one concrete input.

**Per-function list**

- `greenRun.reuses`
  - `noReuse=false` with tier3, `tier.Manual`, `NoCarry`, or a plain tier0: returns false, false, false, true. Correct.
  - A guard step of tier3 or of a manual tier: `guardStepRun` gets its tier through `cfg.Tier(number)` and keeps `number` (`internal/gatecli/tierrun.go:898-905`), so it is excluded. Correct.
  - A manual-flag call with an empty gate key: `noReuse` stays false and a manual tier is still excluded through `tier.Manual`. Correct.
- `openGreen`
  - `gate=""` gives `noReuse=false`. Correct.
  - A key with `reuse: false` gives `Reuses()` false, so `noReuse=true`. Correct.
  - A key missing from `cfg.Gates` reads as the zero `GateKey`, whose `Reuses()` is true. `gateKeyRefusal` already refused it earlier in `runTest`. Correct.
- `GateKey.Reuses`: nil, `&true` and `&false` give true, true, false. Correct.
- `greenRecord.covered`
  - One whole entry returns `&r.Entries[i]`. The pointer is into the record slice, read at once, and the slice is not changed in between. Correct.
  - No match returns `nil` and the package union. Correct.
- `newestWholeAncestor`: now returns the entry. `diffBaseGroups` reads `entry.Commit`, and on found=false the zero entry is ignored. Correct.
- `carriesOverInert`
  - Every early return gives `greenEntry{}, false`.
  - When `found` is true but the diff since the ancestor is not inert, it returns false.
  - When found and inert, it returns the base entry. Correct.
- `subtract`, whole-entry branch: appends `whole.Run`, which is `""` for an old entry. Correct.
- `subtract`, inert-carry branch: appends `inertCarry{key, base.Run}` and also `reusedFrom`. Correct.
- `subtract`, go-scoper package branch where the remainder is empty (`case len(remainder) == 0`): the invocation is dropped and nothing is appended to `reusedFrom`.
  - With one invocation, the plan has no invocations and `reusedFrom` is nil. `reportCarried(run, nil)` then writes a carried record with no `reused_from`, and the `len(reusedFrom) > 0` guard prints no reuse line.
  - The tier is skipped and names no earlier run. **Wrong** (F1).
- `subtract`, mixed invocations, where one is whole-carried and another is fully package-carried: `reusedFrom` lists only the whole one's run. **Incomplete** (part of F1).
- `subtract`, partly narrowed invocation (`default` case): the tier runs. The packages carried from earlier entries are never named and the record is not marked as reuse. The entry's "naming the earlier run" is unmet for the skipped packages (part of F1, lower weight).
- `recordInertCarried`: each written entry gets `Run: carried.run`. With an ancestor entry whose `Run` is `""`, the new entry is `""` too. Correct.
- `reusedLine`
  - `["", "", "/a.log"]` gives one placeholder phrase and `/a.log`, without repeats. Correct.
  - An empty slice is never called, because of the caller's guard.
- `reportCarried`: with `reusedFrom` nil it writes no field and no line. With a non-empty one, the line comes before the summary that `report` prints. Correct for the inputs it gets; the gap is upstream (F1).
- `report` / `runEnd.log`
  - When `writeRecord` fails, it returns the literal `"(not written)"`. That becomes `end.log`, and `recordPass` stores `Run: "(not written)"` in `green.json`.
  - A later carry then puts `reused_from: ["(not written)"]` in its record and prints "run (not written)", treating a sentinel string as a log path. **Wrong** (F2).
- `recordPass` with a log, whole invocation: `Run=log`. Correct.
- `recordPass`, entry made whole from carried packages plus a passed remainder (`coversAllTargets`): `Run` names only the remainder's log. A later reuse names one run while the coverage came from several. **Incomplete** (F3).
- `recordPass` package entry merged in `with` with an older same-key package entry: the union keeps the newest `Run` only, so the older packages' run is lost. Same root as F3.
- `recordPass` in a retried run: `end.log` is the final report's log path, which is the run that passed. Correct.
- `recordPass` on a failed or halted run: never called (`end.code == 0 && !end.halt`). Correct.
- The checkout-root red-first path sets `noCarry=true`, which makes `tier.NoCarry` true (`internal/gatecli/tiers.go:123`). `subtract` therefore keeps everything and `recordPass` returns before writing, so the worktree-root tree is never keyed to a checkout run. Correct.

**Findings**

- **F1 — MEDIUM, design**, `internal/gatecli/green.go:404` (`case len(remainder) == 0:` in `subtract`).
  An invocation fully carried by package entries under the go scoper adds nothing to `plan.reusedFrom`, because `covered` returns only a package union and no entries.
  A tier skipped that way gets a carried record with no `reused_from` and prints no reuse line (`internal/gatecli/run.go:433-435`). With mixed invocations, only the whole-carried runs are named.
  The test row "a package entry naming every target carries under the go scoper" in `internal/gatecli/green_test.go` expects `wantReused` nil, which pins this gap.
- **F2 — LOW, design**, `internal/gatecli/run.go:444` with `internal/gatecli/run.go:819-820`.
  When the run record write fails, `runEnd.log` is the sentinel `"(not written)"`. `recordPass` stores it as `greenEntry.Run` (`internal/gatecli/green.go:506`).
  Later carries then report `reused_from: ["(not written)"]` and "run (not written)" as if it were a log path, instead of the empty value meant for "names no log".
- **F3 — LOW, design**, `internal/gatecli/green.go:506` and `internal/gatecli/green.go:525-526`.
  A whole entry built from carried packages plus a passed remainder stores only the remainder run's log. A package entry merged in `greenRecord.with` (`internal/gatecli/green.go:158-159`) keeps only the newest run.
  A later reuse therefore names one run, while the earlier runs whose packages make up the coverage go unnamed.

I made no tool calls; everything I needed was already in my inherited context.

```yaml
lens: code-correctness
outcome: reported
```

Task: run the code-correctness lens over the diff. It changes no code line, only comments, so each case checks the changed comment against the code it describes.

**List: function or branch, case run, result**

discussionparser and kwinplace:
- `WriteCarryOver`: append, removal with and without a blank line before the entry, entry directly under the heading, no entry and no findings. Correct.
- `kwinplace/doc.go`, script lock: a query run, a kept arm run, and `Disarm` outside the lock. Correct.
- `kwinplace/doc.go`, homes: passed home, untiled overflow, orch not found, off mode with no home. Correct. Off mode with an existing home, and a placement that fails: **wrong** (finding 1).
- `kwinplace/doc.go`, home kept while still a desktop: same desktop with the home present, and with the home gone. Correct.
- `kwinplace/doc.go`, planned desktop never shown elsewhere first: a desktop is told, and none is told. Correct for a window that has its title when KWin adds it. I did not settle the late-title path in `arm.js`.
- `flowRun.disarmed`: empty `Armed`, failing `Disarm`. Correct.
- `movedWindow`, `planMovedWindows`, `RecordMovedHomes`: untiled on its home, home gone and tiled on the last desktop, home gone and untiled. Correct.
- `updatePlaces`: the entry names a newer PID. Correct.
- `decodeReport`: end, no-output and undecodable lines. Correct.
- `Retile`: failure of the screen, the lock, the first query and the second query. Correct.
- `planWindow`, `recordedExec`, `scripts`, `answer`: load, refused load, run, unload. Correct.

weaverengine:
- `commitOnBranch`: branch already present, so `checkout -b` fails. Correct.
- `JournalEntry`: empty journal. Correct.
- `commitRecords`: nil seam, failed commit, empty and told step. Correct.
- `Reset`, `resetRefusal`, `ResetResult.Finished`: held lock, absent state with and without a marker, marker with nothing pending, corrupt state, partly failed strand stop, foreign path, no start commit. Correct.
- `stopRecordedStrands`: fixer with an outcome and a nil `Record`. Correct.
- `planDirDisplay`: plan directory inside, outside, and with a `Rel` error. Correct.
- `finishRun`: first fixer, lost fixer, spent rung, verify re-entry. Correct. Batch or needs-parent re-entry: **wrong** (finding 3).
- `scriptedVerify.drop` and `dropped`, `setup` in `TestRun`: correct.
- `RunDeps`: each field nil, against `checkDeps`. Correct, and `Rename.Run` documents its own nil.
- `runVerify`, `verifyOutcome.Halts`: budget-only with a nil `MergeParent`, no baselines behind, merge that moves nothing, merge that moves the tree, second budget-only result, rerun pass with budget findings, unjudged rerun. Correct.

yamlengine:
- `FollowTemplate`: base nil, base a mapping, base a scalar, file lacking the key. Correct.
- `layers.go` header: correct.
- `SetSparse`: unshaped entry with `{`, `[`, blank before `{`, and a plain value. Correct. Shaped entry: **wrong** (finding 2).
- `Move`: `MoveKeys` with a prefix and with none, and `MoveBetween`. Correct.
- `walkAndExpand`: nil, key, alias, sequence. Correct.
- `KV`: correct.
- `SetResult.Unknown`, `SetValues` known keys: absent key, open-map entry, per-name entry. Correct. Key a shape does not reach: **wrong** (finding 4).
- Inline comment before the pair loop in `SetValues`: correct.

**Findings**

1. MEDIUM, `design`, `internal/kwinplace/doc.go:43-45`: the rewritten homes paragraph is false for two cases the old wording covered.
   - The old text said a window "left where it opened" takes no home. The new text limits that to a missing parent orch's window.
   - Off mode, remembered home A, window opens on B: `Landed` is B, but `placed.Home` is not empty, so `updatePlaces` keeps A (`places.go:280-285`, reached from `flow.go:300-304`). The doc now says the window takes B as its home.
   - A window whose plan has no target or whose apply fails is left where it opened (`flow.go:340-342`, `354-356`). It then goes through `Settle`, which sets no home (`places.go:129-145`).
   - Fix: say that a window without a home takes the desktop it lands on, off mode included, and that a window whose placement failed takes none.

2. MEDIUM, `design`, `internal/yamlengine/layers.go:165-166`: the new sentence says an open-map entry's value is a string unless it starts with `{` or `[`. That is false under a shaped open map.
   - With entries shaped as a single value, `P.a=5` goes through `setShapedValue` and is written as `!!int` (`layers.go:248-252`, `set.go:541-543`).
   - With a text shape, a value starting with `[` is written as a string (`set.go:533-534`).
   - `SetValues` states the shaped rule separately (`set.go:137-139`). `SetSparse` names shapes at lines 179-180 without the value forms. `configengine/set.go:242` passes shapes to `SetSparse`, so the case occurs.
   - Fix: limit the sentence to an open map without a shape, and state the shaped value forms.

3. LOW, `design`, `internal/weaverengine/run.go:825`: "the first fixer of a re-entry runs on the last rung" holds only for a re-entry of a verify stop.
   - `reentryFixer` requires `st.Stop.Kind == stopKindVerify` (`run.go:856-859`). After a re-entered batch stop, the first fixer takes `nextFixerRung`, which is the first rung when none ran (`run.go:907-910`).
   - `FixerState.Reentry` already says "a verify re-entry" (`state.go:101`).
   - Fix: write "the first fixer of a verify re-entry".

4. LOW, `design`, `internal/yamlengine/set.go:103-104`: a key that a shaped open map does not take is not reported as unknown.
   - The text makes a key known when "an open map or a per-name map takes" it, and says a key that is not known makes `SetResult.Unknown` non-empty.
   - For shape `Fields{a}` and the pair `m.b=1`, `unknownKeys` accepts the key (`layers.go:346-350`). `shapedKeyError` then returns an error with an empty `SetResult` (`set.go:215-217`, `497-500`).
   - Fix: say that a key below a shaped open map its shape does not reach is an error, not an `Unknown` entry.

**Tool calls**
- One search in `internal/weaverengine` and `internal`: `RenameTooling`, `Geometry.git`, `reenter`, and the users of `OpenMapShapes`. My context lacked the nil rule of the rename seam, which stops set a re-entry, and whether `SetSparse` receives shapes in production.

I created no throwaway repository.

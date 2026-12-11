---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/boardengine/board.go#Rerender
    summary: Rerender, whose only job is the render, now returns nil when RenderToDisk fails, so `lym board rerender` exits 0 on a failed render and the new warning sends the caller to that same verb
    fix: "In internal/boardengine/board.go add an unexported marker type (for example `type rerenderOnly struct{}`), have Rerender's fn return `rerenderOnly{}, nil` instead of `nil, nil`, and in boardCriticalSectionRollingBack's RenderToDisk branch return `nil, fmt.Errorf(\"render: %w\", err)` when `result` is a rerenderOnly (that write changed nothing, so no retry hazard exists), keeping the logger.Warn for every other write. Reword Rerender's doc comment to say it returns the render's error. Add a second assertion to TestRenderFailureAfterTheSaveKeepsTheWrite in internal/boardengine/board_test.go: with the Home.md directory in place, b.Rerender() returns a non-nil error. That restores the error paths at internal/boardcli/cli.go:440 and internal/configcli/configcli.go:849 unchanged."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardcli/cli.go:251
    summary: The promote help still shows `lym board promote '{"handle":"S3","depends_on":["other-task"]}'` on a Sketch handle, a command the new rule refuses
    fix: "In internal/boardcli/cli.go's promote help, change the last example to a note handle, for example `lym board promote '{\"handle\":\"B4\",\"depends_on\":[\"other-task\"]}'`, and append to the \"depends_on\" field line at cli.go:245 that a Sketch takes none."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/boardengine/board.go:274
    summary: The goal asks for the saved write's result with a render warning, but the warning goes only to logger.Warn (stderr and the trace file); no result, JSON `warning` key or Go caller sees it
    fix: "Two choices for the run's parent: accept the stderr-only warning as meeting the goal's render warning, or build it into the result, so that the write methods' reports (for example WriteReport and PromoteResult) carry a render warning and the board CLI prints it under its existing `warning` key. The second widens the change across every write method's return path."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/orch-role.md:214
    summary: The orch role holds a Sketch's promotion back until what it waits for has landed, while the autonomy notice promotes it at once and the goal says a raddle task waits on nothing
    fix: "In contracts/orchrole/orch-role.md:214-215 drop `, once what it waits for has landed`, so the line reads that the orch promotes it on their word with `lym board promote` and no `depends_on`, since a raddle task waits on nothing and the parts its run files carry the waits; keep the `Put it to the operator` line above it."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-affected-set
    location: internal/loomcli/wiring.go:309
    summary: sketchRefusedNotice's second way forward, an upsert giving the draft task recipe raddle, is now refused whenever the task still holds a depends_on
    fix: "In internal/loomcli/wiring.go's sketchRefusedNotice change the raddle upsert in the format string to `lym board upsert '{\\\"slug\\\":\\\"%s\\\",\\\"recipe\\\":\\\"raddle\\\",\\\"depends_on\\\":[]}'`, matching the Sketch alternative that already clears depends_on."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/raddlefile.go:227
    summary: Filing a raddle run's parts repoints open dependents of the run's entry onto the sink parts, so an open raddle task that held a wait on that entry from before the rule gains new slugs and the whole filing is refused
    fix: "In internal/boardengine/raddlefile.go's repoint loop (lines 227-234), for an open dependent with Kind KindTask and Recipe shedrun.RecipeRaddle, remove the run entry from its depends_on instead of replacing it with the sink parts, so the filing adds no wait to a raddle task."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-affected-set
    location: internal/boardserve/write.go:177
    summary: The web promote passes nil depends_on, so a Sketch whose note carries depends_on is refused with a way forward, `"depends_on":[]`, the web caller cannot give
    fix: "In internal/boardserve/write.go's promote handler pass `[]string{}` as dependsOn when the entry is a Sketch (boardengine.IsSketch on its kind and labels), keeping nil otherwise; unverified whether the handler already holds the entry or must read it with GetTask before the call."
---

### [BLOCKING] `lym board rerender` reports success when its render fails

**Location:** `internal/boardengine/board.go#Rerender`, through the render branch at `internal/boardengine/board.go:271-275`
**Issue:** `Rerender` writes nothing but the render, through `boardCriticalSection`.
With the render error now logged and dropped, `Rerender` returns nil, and `lym board rerender` (`internal/boardcli/cli.go:440-443`) prints success and exits 0.
The new warning names `lym board rerender` as the way to write the files again, so the one recovery it offers cannot report its own failure.
`refreshBoardAfterWrite` (`internal/configcli/configcli.go:840-855`) loses its own failure branch the same way.
The goal's retry hazard, an entry already there or already gone, does not exist for a write that changed nothing.

### [MEDIUM] Promote help example gives a Sketch handle a depends_on

**Location:** `internal/boardcli/cli.go:251`
**Issue:** The diff rewrote the help's Sketch paragraph but kept the example `lym board promote '{"handle":"S3","depends_on":["other-task"]}'`.
S3 is a Sketch handle, as the example two lines above it and the skill show, so the help now teaches a command `checkRaddleWaits` refuses.

### [MEDIUM] The render warning reaches no result

**Location:** `internal/boardengine/board.go:274`
**Issue:** The goal says to return the saved write's result with a render warning.
The diff returns the result and logs the warning through `logger.Warn`, which reaches stderr at the default threshold and the trace file (`internal/logger/logger.go:347`).
A `lym board` caller reading the JSON output gets no `warning` key, though the CLI reports its other warnings that way, and a Go caller such as the web server, dobby or loom gets nothing.
The change description names this as a design choice; whether it meets the goal is the parent's call.

### [LOW] Orch role and autonomy notice disagree on when a Sketch is promoted

**Location:** `contracts/orchrole/orch-role.md:214`
**Issue:** The orch role now says to promote "once what it waits for has landed", which keeps the wait as an orch-side hold.
The autonomy notice says to promote at once with no `depends_on`, and the goal says raddle never needs to wait on anything.

### [LOW] Loom's refused-Sketch notice offers a way forward the new rule refuses

**Location:** `internal/loomcli/wiring.go:309`
**Issue:** The notice's second way forward upserts `"recipe":"raddle"` on the draft task and leaves its `depends_on`.
A task that still lists a dependency, a done one not yet pruned included, did not hold that wait as a raddle task, so `checkRaddleWaits` refuses the upsert.

### [LOW] Raddle filing is refused when an older raddle task waits on the run's entry

**Location:** `internal/boardengine/raddlefile.go:227`
**Issue:** Filing repoints every open dependent of the run's entry onto the sink parts (`repointedDependencies`).
An open raddle task whose wait on the run's entry predates the rule gains part slugs it never held, and `checkRaddleWaits` refuses the whole filing with a refusal naming another entry.
Only a board stored before the rule holds such a task.

### [LOW] Web promote cannot follow the new refusal's way forward

**Location:** `internal/boardserve/write.go:177`
**Issue:** `PromoteTo(request.Slug, "", "", nil)` keeps a Sketch note's own `depends_on`, so the promotion is refused for any Sketch that carries one.
The refusal tells the caller to pass `"depends_on":[]`, which the web request cannot carry.

## Rejected

- Partial board files after a failed render: `RenderToDisk` stops at the first failed write and keeps the old manifest, and the next render overwrites the files and removes stale ones, so the event record, sync and `DecisionRecordError` return see no inconsistent state.
- Grandfathered waits on open raddle tasks: the rule refuses only a wait the write adds. The change description records this choice, and the goal asks the board to refuse a new `depends_on`, not to strip stored ones.
- Missing tests for upsert, merge, rename and reopen paths of `checkRaddleWaits`: the rubric makes a missing test for a single path no finding, and `TestDiscussedPromotion` covers the promote and set-deps refusals.

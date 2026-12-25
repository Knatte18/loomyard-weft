```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. I looked for everything outside the changed lines that the diff forces.

**Affected set, per change**

| Change | Set found | Covered? |
|---|---|---|
| `launch` holds `start.lock`, sets `StartPending`, clears it at the end | Every starter: `Start`, `StartGated`, `StartSession`, `RunGated` | Yes, all go through `launch` |
| | Account relaunch inside a start | Yes, it runs under the held lock |
| | `relaunchForReprompt` and the Wait-path relaunch | Yes, both run after the mark is cleared |
| | `Open` | Not affected: it has no task to send and writes no run record |
| | Comment at `run.go:721` on the window before the first record | Still true |
| New `startPending` key in `run.json` | Attach | Yes, it clears the key |
| | Stop | Yes, a terminal outcome excludes the run |
| | Orphan sweep and carry-over | Not affected |
| | Rewrites through `internal/state` | Yes, by `PATTERN-tolerant-records` |
| | Tests that compare whole records | None found that break |
| New `start.lock` file in the run directory | Scans over run directories | Yes, they read entries of the root, not files inside a run |
| | `PATTERN-lym-files` | Yes, "shuttle run directories" are listed as cache, and the lock goes through `internal/lock` |
| `cutOffStartRoles` | Cold agents in a dobby's worktree: intake, triage, board-tidy, describer, piecer, friction reflection | Yes |
| | The relay's answerer | **No**, finding 1 |
| `Deps.CutOffStarts` over the dobby's own worktree | Agents a dobby starts in its own worktree | Yes, apart from the answerer |
| | The driven beam's describer, started in another worktree | **No**, finding 2 |
| New `[dobby cut-off start]` line through `Notice` | The run relay route | Yes, as `PATTERN-run-relay` asks |
| | The orch's instruction for that kind, `autonomy-kind-notice.md` | **No**, finding 3 |
| | `internal/dobbyengine/doc.go` | Yes |
| | `docs/overview.md` | **No**, finding 4 |
| Moved functions (`sendStartPrompt`, `noticeStartPromptHeld`, `postRefusedReexec`) | Callers in the same packages, file headers, the ratchet entry | Yes |
| New test in `intake_test.go` | The file's header | **No**, finding 5 |
| Declared PATTERN changes | None declared | Nothing to land |
| Commit message | `Root-Cause:` trailer present, no departure trailer | Yes; its "each such cold agent" is wrong because of finding 1 |

**Findings**

1. **MEDIUM, design**, `internal/dobbyengine/cutoffstart.go:23`: the role list leaves out the run relay's answerer.
   - The answerer is a cold agent the dobby starts in its own worktree through the same shared start (`internal/relayengine/answerer.go:308`, wired at `internal/beamcli/dobbyrelay.go:122`).
   - Its relay entry is written only after `Start` returns (`answerer.go:312-316`). A dobby killed mid-start therefore leaves an idle answerer that no record names and that this step skips.
   - No other process resumes it, so it meets the list's own stated criterion.
   - Fix note: `relayengine` imports `dobbyengine`, so the role must come from `agentname.RoleAnswerer`, as `PiecerRole` does with `agentname.RolePiecer`. The way-forward text must also hold for it.

2. **MEDIUM, design**, `internal/beamcli/dobbydeps.go:595`: the shuttle covers only the dobby's own worktree.
   - `drivenDescriber` starts the describer in a root-driven beam's worktree (`internal/beamcli/dobbyagents.go`, `drivenDescriber` and `beamDescribeDeps`), and such a beam has no dobby of its own.
   - A cut-off start there is never listed, named or ended. `landing/summary.md` states this as a limit, but the board entry says to fix the shared fault where other starts have it.

3. **LOW, consistency**, `_bolt/_lym/stencils/autonomy/autonomy-kind-notice.md:4-5`: the orch's instruction for a dobby notice contradicts the new line.
   - It says a notice "asks for no step, bar the cases below", and no case covers `[dobby cut-off start]`.
   - For the intake agent the line does ask for a step: start it again with `lym board intake start` (`cutoffstart.go:78-79`).
   - Some existing notices, such as `[login]`, already carry a way forward with no case there, which is why this is LOW. The fix belongs in the stencil's source in the repository.

4. **LOW, consistency**, `docs/overview.md:1273-1296`: the dobby's section lists the lines it sends and the agents it ends, but not the new step or its line. The diff updates only the package doc.

5. **NIT, consistency**, `internal/dobbyengine/intake_test.go:1-4`: the header says what the file pins, and does not mention cut-off starts, which it now also pins.

**Tool calls (4)**
- Search for dobby line prefixes in docs, stencils and specs, plus `autonomy-kind-notice.md`: my context lacked the readers of the notice kind.
- Search for run-record keys, run-directory files and directory scans: my context lacked the outside readers of the record and the directory.
- `internal/relayengine/answerer.go` (spec, start, settle) and part of its `doc.go`: my context held only search hits for them.
- Search of `docs/overview.md` for the cold agents, and of the shuttle tests for whole-record comparisons: neither was in my context.

I created no throwaway repositories.

```yaml
lens: code-correctness
outcome: reported
```

Restating my task: the code-correctness lens. I ran each function and branch the diff adds or changes on one concrete case.

**Per function or branch: the case I ran, and the verdict**

- `setLiveEntries`, called with no entries after the `--hold` step. It sets `Live` to nil and leaves `Resumed` as it was. No step before the hub-wide resume moves an entry to `Resumed`, so the `len(done) != 1` check at `cli_test.go:340` still starts from an empty `Resumed`. Correct.
- `writeBattenRecord` and the two constants moved over unchanged. Correct.
- **Pause-geometry step (`cli_test.go:209-225`)**, on a fresh hub with an empty strand. The result is the same as the old parallel test. `newShuttlePair` writes no reed state that `startParentOrch` later depends on, because `startParentOrch` overwrites it. Correct.
- **Already-paused and `--hold` steps (`:227-243`)**, with a seeded `pairSlug` entry and no batten record yet. The `--hold` intent path stats a missing batten file and commits nothing, so the records HEAD check at `:349-356` still holds. Correct.
- **`PausePair` run twice after a clear (`:245-256`)**. It writes one entry, and the clear afterwards leaves the hub-wide pause at `:258-271` starting from empty `Live`. Correct.
- **Catch-up step (`:427-453`)**, run after the batten step, with live entries cleared and `Resumed` holding the hub and `pairSlug` entries. `pauseFromIntent` reads only `Live`, and the error still names `unreadable`. It leaves four untracked batten records behind. Later steps commit only `pairSlug`'s path (`runintents.go` `commitRunIntent`), and no later assertion reads the other runs' records. Correct.
- **Bolt-hold step after the catch-up clear**. The appended entry is the only live one, the same as before. Correct.
- **Failed-push step, moved last (`:516-550`)**, with a Bolt hold and a bolt-hold live entry standing. If an earlier push had failed, the step would fail loudly rather than pass, so the step itself is correct. Its starting state differs from the old fresh hub; that is the handler's to judge against the focus.
- **`pairProbeDone` (`:793-802`)**. It is called on both the pass and the `Errorf` path, so the shared hub's in-flight marker directory is empty before the board rows. If `PauseGeometry` fails, the flow ends. Correct.
- **Board rows on `h` (`:815-835`)**, each with `t.Cleanup(probeDone)`. The rows are serial, so each row's marker is removed before the next row runs. If row 2's install failed silently, the row 1 gate would still mark slug `child`, the `Slug ""` check would catch it, and the reverse holds for row 1. Correct.
- **Process-kind rows on `h` with `setLiveEntries` per row (`:866-883`)**. `GateCovered` reads only `Live` and the installed gate. I walked through each row with a gate left over from the row before (see finding 1). All but row 2 come out the same as before.

**Findings**

1. **LOW, design. `internal/tendercli/cli_test.go:856`, row `HubScopeIgnoresTaskSlugEntry`.**
   This row can now pass on the gate the row before it left behind.
   - `InstallNetworkGate` returns silently on any resolve or preflight error (`gate.go:64-80`), which keeps the previously installed process-wide gate.
   - The row before, `DeferrableUnderHubEntry`, now installs its gate on the same hub's record with slug `child`.
   - Under row 2's `pairEntry`, that leftover gate reads uncovered, which matches row 2's `wantCovered: false`.
   - At the base, row 1's gate pointed at row 1's own hub, where `hubEntry` was live. A failed install in row 2 then read covered and failed the row.
   - So a row 2 install that fails silently is no longer caught by its coverage check. Only its run-process-mark check remains, and that check does not exercise the gate.

   The other rows are unaffected: their leftover gates either give the opposite answer, as rows 4 and 7 do, or gave the same answer at the base as well, as rows 5, 6, 8, 9 and 10 do.

   Fix: make row 2's outcome depend on its own install. For example, order the rows so that the row before row 2 leaves a gate that reads covered under `pairEntry`. Or have row 2 check the installed gate's slug or hub scope in some other way.

   Evidence: `cli_test.go:855-856,874-878`; `gate.go:64-80`; `hold.go:292-306`.

No other correctness defect was found in the changed code.

Tool calls: none. Throwaway repositories created: none.

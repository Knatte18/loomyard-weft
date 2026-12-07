```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change, I listed what reads, calls or describes it and checked whether the diff left any of them wrong.

**Per-change set**

- **`stopclass` row `ActionNudgeAwait` (`actions.go`)**
  - `TestDecide_ActionRows`: covered.
  - `actionOrder`: covered.
  - The rendered autonomy table in `docs/overview.md`, between the markers: **not covered**. The row is missing between "re-run a landing…" (`docs/overview.md:2400`) and "start a cold piecer…" (`:2401`).
  - `TestOverviewAutonomyTable_MatchesTheRenderer` (`internal/orchengine/autonomytable_test.go:65`): **fails** in the handler's `lym gate test ./internal/orchengine` run.
  - `pattern/PATTERN-autonomy-table.md` ("the overview's autonomy block is rendered from it"): **violated**.
- **`chaseStall` signature gains `nudge *NudgeState`**: its only caller is `knockoff.go:416`, which the diff updates. Covered.
- **`KnockOffState.Nudge` field (JSON `nudge`, `omitzero`)**
  - `holdKnockOffs` and `sameKnockOffs`: covered.
  - The `KnockOffState{}` resets at `knockoff.go:329` and `state.go:214`: they drop the field, which is the intended reset. Covered.
  - Tolerant records: an additive key. Covered.
- **`activityStamp.agent` and `d.rowAgents`**
  - `judgeAgents`, `runNotice` and the `runNotices` reset: covered.
  - `AgentRun.Producer` is filled from `reading.StrandName` (`battencli/wire.go:631`), so it is a creel strand address. Covered.
- **`GoClient.ReplyOutcome`**: its one caller is `beamcli/dobbycreel.go`. The creel verb `wait-reply` (`server.go:407`, `verbs.go:974`) is unchanged. Covered.
- **The open-questions seam moved from `dobbydeps.go` to `dobbycreel.go`**: `dobbydeps.go` is 1402 lines, which matches the lowered ratchet entry. The new file is 68 lines, under the cap. Covered.
- **File lengths of the other touched files**: `knockoff.go` 889, `loop.go` 927, `runnotice.go` 636, `goclient.go` 336, `actions.go` 459, `doc.go` 803. All are under 1000. Covered.
- **The chase line gains the nudge tail, still opening `[dobby chase]`**
  - Piecer stencil `beam-template-piecer.md:31-32`: covered.
  - `contracts/orchrole/role-chases.md:21`: covered.
  - `role-chases.md:17` ("A row past its usual time: … nudge the one holding the row") stays consistent once read with line 21.
- **New orch-bound line opening `[dobby nudge]`** (`recordNudgeSettle`, when the settle is not batched): **not covered**.
  - `contracts/orchrole/orch-role.md:131-141` lists every dobby line kind the orch gets and points each to its handling. It does not name `[dobby nudge]`.
  - `role-chases.md` is loaded only "on a line opening `[dobby chase]`" (`orch-role.md:45`).
- **Nudge text from the dobby's program name to an agent strand**: it reaches agents as mail from a lym program of the hub, which agent prompts already tell them to act on. Covered.
- **Docs**: the `docs/overview.md` paragraph and the `dobbyengine/doc.go` section cover the step. The rendered table is the one gap, listed above.
- **Commit messages and departures**: the range has one commit, `5c2119d36`, with no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed for the set above. No PATTERN changes are declared, so none are owed.

**Findings**

1. **BLOCKING · design** — `docs/overview.md:2400-2401` (autonomy table block). The diff adds the settlement-table row `nudge-await` (`internal/stopclass/actions.go`, at `ActionNudgeAwait`) but does not put its rendered row into the overview's autonomy block. This breaks the rule in `PATTERN-autonomy-table` that the overview renders the table. `TestOverviewAutonomyTable_MatchesTheRenderer` fails, as the handler's run of `lym gate test ./internal/orchengine` shows (`internal/orchengine/autonomytable_test.go:77`).
   - Fix: insert `| nudge the agent holding an idle or overrun row through creel and read its reply, before a piecer or the orch takes the stall | none | none | lym |` between the "re-run a landing…" row and the "start a cold piecer…" row.
2. **LOW · consistency** — `contracts/orchrole/orch-role.md:135-141`. The new `[dobby nudge]` line that `recordNudgeSettle` sends to the orch (`internal/dobbyengine/nudge.go`, `nudgePrefix` and `recordNudgeSettle`) is missing from the orch role's list of dobby line kinds. So the orch gets an unlisted line, with no word that it is informational, a stall lym already settled.
   - Fix: add a bullet saying that a line from the same senders opening `[dobby nudge]` reports a stall that ended after the dobby's nudge, and asks for nothing.

No throwaway repositories created.

Tool calls:
1. Grepped for callers of `chaseStall`, `holdKnockOffs` and `KnockOffState{`, for the table renderer, and for the piecer and orch-role nudge lines. My context held only the definitions.
2. Grepped for the dobby line prefixes and `[dobby nudge]` across contracts, docs and internal, to find where the orch's line kinds are listed.
3. Read `orch-role.md` lines 128-160, the list of dobby line kinds, which my context did not hold.
4. Ran `wc -l` on the touched production files and grepped their ratchet entries, to check `PATTERN-file-length`.
5. Ran `wc -l` on `loop.go` and `doc.go` and grepped the ratchet for `dobbyengine` entries, to finish the file-length check.

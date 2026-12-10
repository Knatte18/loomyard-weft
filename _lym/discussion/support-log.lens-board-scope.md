```yaml
lens: board-scope
outcome: reported
```

I reviewed the decision record and the support log through the board-scope lens. I found no contradiction with the board and no `decision`-class question. Two findings are about the study preamble and the peer that has since landed, and one is about missing loss statements.

**Findings**

1. **MEDIUM — D10 (consistency): D10's status rule contradicts the preamble as it already stands.**
   - D10 says the study's status "becomes `acted-on` only when every rank is acted on or declined". That implies the status is not `acted-on` today.
   - The preamble in this worktree already reads `status: acted-on`, with "ranks 3 and 6 are open" in its outcome.
   - The landed parent commit `74d48ec` (`ts-cmdlym-one-parse`) keeps `status: acted-on` and rewrites the outcome to "The rest of rank 4 and ranks 3 and 6 are open."
   - As written, a Plan writer could read D10 as asking to set the status back to `open`. That would fight the landed text.
   - Fix: drop the status clause. Have D10 add rank 3 and its figures to the outcome, and update the open-ranks sentence and the index entry over what `74d48ec` landed.

2. **LOW — Open risks (consistency): the risk line about the peer is stale.**
   - It says `ts-cmdlym-one-parse` is "at Finalize" and edits the same preamble.
   - `lym loom peers` now lists it only as parent commit `74d48ec`, so it has landed.
   - The merge-overlap risk is gone. What remains is the D10 wording in finding 1, so this line can go or be folded into D10.

3. **LOW — D5 and D6 against the entry's "what each cut flow's checks lose":** D4 states its accepted loss, but D5 and D6 state none.
   - D4 lists what the queue cut gives up.
   - D5 cuts parent push and local landing steps "whose decision … already holds", and names no loss.
   - The exploration found several steps covered nowhere else, for example the dropped run owned elsewhere, the failed hand-over and the push-lock wait. They may survive as kept steps under D2, but the record does not say what goes.
   - D6 folds tests without cutting steps, so it may lose nothing, but it should say so.
   - Fix: add one accepted-loss line to D5, or say that every step listed as "only here" stays as a kept step under D2. Add a one-line "no step lost" to D6.

**Goal points of the entry**

- **Every tier1 and tier2 group, with what moves to tier0 and which flows remain:** met (D3 to D6, D9).
- **What `internal/landingshed`'s tests prove:** met (Constraints).
- **What each cut flow's checks lose:** met for D4, partly met for D5 and D6 (finding 3).
- **The rig of run templates and prebuilt hubs:** met (D7).
- **The split into tasks:** met (D11). The operator makes the tasks, and no Decision creates one.
- **Tier1 under 15 s and tier2 under 30 s with room:** met (D1 sets 12 s and 25 s).
- **Stencils reconciled once per binary (rank 3):** met (D7).

**Entries, peers and parent commits checked**

- **`ts-cmdlym-one-parse`, landed as `74d48ec`:** it acted on rank 7 and edited the study preamble and index entry. The only conflict is D10's status wording (finding 1).
- **`held-notice-during-answerer`, at Describe:** it touches `internal/autonomyengine` and `docs/overview.md`. No conflict.
- **`hub-events-commits-unpushed` (note):** it is about the board-branch pusher. The record puts "whether a verb should leave a `lym loom pusher` behind" out of scope. No conflict.
- **`ts-gatecli-task-followup-10b2e5` (note):** it re-measures `internal/gatecli`, which the record puts out of scope. No conflict.
- **`closed-area` and its notes, `heddle-shared-operator-layer`, `farm-uv-go-tiers-followup-1e9e5f`, `codex-web-hook-probe`, `area-trial-lyt`:** unrelated. No conflict.
- **Decision notes:** no `Decision for ts-loomcli-collapse:` note exists on the board, so there was none to read. The record holds no `Added after Discussion` entries.

**Tool calls**

- `lym board list` and `lym loom peers`, filtered: my context held them only from before the write, and the peer's status had changed since.
- `lym loom peers` in full and `git show 74d48ec` for the report and index: my context lacked the landed parent commit's preamble change.
- `git show 74d48ec:` of the preamble and index entry: to read the exact landed status and outcome that D10 edits over.

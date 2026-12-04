```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: one concrete case run step by step through each decision's mechanism, end state checked against the decision's purpose.

**Decision, case, purpose met or not**
- **D1.** The toggle clicked at `off` steps to `halts`, writes the value, and the bar and board view show it. Met.
- **D2.** A prime whose own `beam.yaml` holds `autonomy: true`, written by the toggle. The walk renames it to `halts`. **Not met:** the boolean is never renamed (W2).
- **D3.** A budget escalation at `full` with no open BLOCKING finding and a green gate. **Not met:** two rows answer it with different verdicts (W1).
- **D3 and D4.** The circling accept at `full` with an open BLOCKING finding gets `held` and refuses. With an unread level it reads the `full` column, gets `held` and refuses. Met.
- **D4.** The arbiter's budget accept at `halts` asks its own row and gets `lym`. An unread level reads `off` and gets `none`. Met.
- **D5.** The role file is rendered at its placeholder and the overview block is compared by a test. Met.
- **D6.** A note labelled `enhancement` under a beam with `triage_types: bug,enhancement`. It is covered, and its module labels drop `enhancement`. Met.
- **D7.** A beam's dobby lists a note under its own beam while the beam's orch is down. The post fails, nothing goes to the prime, and a later tick posts it. Met.
- **D8.** A batch note filed after the last tick: fresh, no line before 60 minutes, a line after, a due line at `triage_wait_h`. A note whose type joins `triage_types` later is held. Met.
- **D9.** At `full`, a covered note past `triage_wait_h` is taken by the sweep; an uncovered note is taken at once. **Not met:** the orch cannot tell which notes are covered (W4).
- **D10.** Glossary lines. Met.
- **Added entries (motif at `full`).** A note at `full` that needs a Discussion. **Not met:** the D3 body and the added entries disagree (W5).

**Findings**

- **W1 — BLOCKING, design.** `_lym/discussion/decision-record.md:70-72` (D3 rows "accept a review round with no open BLOCKING finding and a green gate" and "accept a review round past its spent budget").
  - Summary: a clean round past its spent budget matches both rows. At `full` one row says `orch` and the other `held`, so the accept site gets two verdicts. That breaks D3's "each verdict maps to one behaviour" and D4's "never compares a level itself". The `held` cell also narrows today's `full` behaviour, against D3's rationale and the record's goal that the orch at `full` never stops to ask.
  - Evidence:
    - `internal/arbiterstop/budget.go:38` and `:53` show the clean budget round as its own case (`nothingToFix`).
    - `internal/loomcli/circling.go:155-166` and `:280-291` refuse an accept at `full` only over an open BLOCKING finding, a red gate or an unreadable input.
    - `contracts/orchrole/role-autonomy.md:237-242` lists only those cases.
  - Fix: narrow the budget row to "past its spent budget with an open BLOCKING finding or a red gate" or fold it into that row. Otherwise state which row wins and make its `full` cell `orch`.

- **W2 — MEDIUM, design.** `_lym/discussion/decision-record.md:42-45` (D2).
  - Summary: D2 follows the `unattended` rename, but those rename steps match text only. A layer or `run_settings` holds `true` and `false` as booleans. So a worktree's `beam.yaml`, a board entry's `run_settings` and a machine-local file holding `true` are never renamed. After the rename that value is refused and reads as `off`. Only the YAML-node rewrites of the hub file and the profiles file see `"true"`.
  - Evidence:
    - `internal/dobbyengine/config.go:351` (`value.(bool)`).
    - `internal/dobbyengine/reinterpret.go:321` (`values[key].(string)`), `:366` (`beam[key].(string)`), `:471` (flag check) and `:167` (carry compares to text).
    - `internal/dobbyengine/hubdefaults.go:177-178` (plain YAML decode).
    - Node-based rewrites: `internal/dobbyengine/reinterpret.go:422` and `:226`.
    - The toggle writes the worktree file: `internal/beamcli/autonomytoggle.go:161-163`.
  - Fix: D2 states that every rename step, in every store, matches the boolean `true` and `false` as well as their text.

- **W3 — LOW, consistency.** `_lym/discussion/decision-record.md:45` and the D1, D2 criterion at `:265`.
  - Summary: the precedent's once-per-machine carry skips the prime's local file and only flags it. D2 says the carry rewrites "this machine's local beam.yaml files", and the criterion expects a machine-local `true` to read `halts`.
  - Evidence: `internal/dobbyengine/reinterpret.go:150-162` (`if worktree.Main { continue }`) and `:177`.
  - Fix: state whether the prime's local file is rewritten or flagged with a way forward, and match the criterion to it.

- **W4 — MEDIUM, design.** `_lym/discussion/decision-record.md:196-197` (D9).
  - Summary: the `full` sweep must tell each note covered or not, which depends on its chain's `triage_types` and `triage_cadence`, possibly its own `run_settings`. Uncovered notes are taken at once; covered ones only past `triage_wait_h`. The orch has no read of a note's resolved triage keys. `lym config beam --resolved` reads only its own worktree, and D6's board view shows each place's values, not a note's.
  - Effect: a misread either takes a covered note before its line or holds back an uncovered one.
  - Evidence: `contracts/orchrole/role-autonomy.md:182-185` (today's sweep reads only the worktree's `--resolved`); `_lym/discussion/decision-record.md:136` (view per place).
  - Fix: name the read the orch uses for a note's coverage, such as a coverage mark on each note in the triage line or in `lym board get`, or define the sweep's rule from what the board view shows.

- **W5 — MEDIUM, consistency.** `_lym/discussion/decision-record.md:85`, `:20`, `:84`, `:260-261`. This overlaps prior F12 and F13, so the handler should dedup.
  - Summary: for a note at `full` that needs a Discussion, the D3 body's unsplit row still answers `operator`, while both "Added after Discussion" entries split it so the motif-task cell is `orch`. Open risks and the Question ledger (Q13, Q14) still hold the settled questions.
  - Conflict: the parent's entry has the orch at `full` release the raddle split "without asking". Scope Out and the row "approve a raddle split at a split perch" keep the operator at every level.
  - Evidence: `_lym/discussion/decision-record.md:219` against `:21` and `:84`; `_lym/discussion/support-log.md:67`, `:88-89`.
  - Fix: fold the added entries into D3's table, Open risks, Rejected alternatives and the ledger. Say whether the split approval at `full` stays the operator's (Scope) or passes with no perch because `loom.raddle.auto_approve` is forced on, which is lym's verdict at `full`.

**Tool calls**
1. Read `internal/dobbyengine/reinterpret.go` 406–535, `internal/beamcli/autonomytoggle.go` 125–190 and `layerValues` in `internal/dobbyengine/hubdefaults.go`. My context lacked how the hub-file and worktree renames match values, which layer the toggle writes, and how layer values decode.

No throwaway repositories created.

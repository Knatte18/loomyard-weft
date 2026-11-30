```yaml
lens: board-scope
outcome: reported
```

Task: review the decision record's fit with the board (board-scope lens).

**Findings**

1. **MEDIUM**, `consistency`, D14 and D16. D14 lets the orch create tasks, but the glossary still says only the operator does.
   - Evidence: D14 has the orch under `full` promote bug notes to darn light tasks. The prompt's glossary line reads "**task**: an entry a run works; only the operator makes or promotes one."
   - The entry's Open section already says the orch role must change so that under `full` the orch files and starts bug tasks. So the change is in scope, but the record leaves the glossary contradicting it.
   - D16 adds only the intake agent line. The `task` line needs changing too, for example to "only the operator, or the orch triaging bug notes under full autonomy, makes or promotes one". The intake agent and run agents keep the guard (D15).

2. **MEDIUM**, `design`, D6 against `parked-run-state` and `dobby-parked-runs`. D6 can chase a run that is legitimately parked.
   - Evidence: D5 exempts a park mark, but D6's "no wait live" does not name one. D6's rationale is the darn writer idle at `ahead-await-merge`, which is the very wait the parked-run tasks turn into a park.
   - `parked-run-state` (T22, running) adds runfsm's Parked state, ordered above Halted and Running, built on ahead-await-merge's park mark. `dobby-parked-runs` (T24) then frees a parked run's slot and session.
   - So D6 should treat a committed park mark, or `runfsm` Parked once it lands, as a declared wait, the way D5 does. Otherwise it contradicts both entries' meaning of a park as a legitimate wait.
   - The record's Open risks covers this for D5 only.

3. **LOW**, `scope`, D10. D10 also moves the orch's operator-asked intake, under `true` and `false`, onto the new agent and shrinks `role-intake.md`.
   - Evidence: the entry asks only for an agent "bound to the intake rules the orch role gives its intake fork today". It does not rule the change out, and one source of rules is defensible.
   - Only a finding if the parent wants the orch's fork kept.

4. **LOW**, `consistency`, D9. Who receives the mail is worded differently from the entry.
   - Evidence: the entry says "mail the run's parent orch", and the operator's 2026-11-30 decision says "the orch or orchs it concerns". D9 says "the run's nearest live orch", which is the existing chase's `NotifyRunFrom`.
   - A sentence in D9 saying that the nearest live orch is the run's parent orch would close it.

**Goal points of the entry**
- Halt or awaiting state with no settling action: met (D5).
- Arbiter not started within minutes, or past its deadline, mailed at once: met (D4).
- Agents idle with no recorded wait: met (D6); see finding 2.
- Gate or verify past its budget: met (D7).
- Status unchanged longer than the row's usual time: met (D8).
- Each mail names the run, what is stuck, since when and the action: met (D9, plus a Review criterion).
- Trace and fix #319: met (D2, D3 and the Constraints). The error text is still unknown, which the record states.
- Intake listing at no model cost: met (D11).
- Intake agent bound to the fork's rules: met (D10).
- One line to the orch with the notes filed and issues closed: met (D12).
- New bug notes found and mailed to the orch for triage: met (D13).
- Bundle by package, chain, start as darn light: met (D14).
- Report what was started: met (D14's Slack line).
- Open: what is never started on its own: met (D14).
- Open: how the levels combine: met (D1).
- Open: the orch role change: met (D14).
- Open: period, bounds and shared home: met (D1, D4, D8, D11).

**Entries, peers and commits checked**
- `self-healing-autonomy` (P3): no conflict. The record builds on `eba83180a` and changes none of its three kinds.
- `p0-is-the-hub-beam-value` (T1, running): text-only overlap in dobbyengine config; no finding.
- `parked-run-state` (T22, running): see finding 2.
- `dobby-parked-runs` (T24): see finding 2.
- `fabric-core-pull-replay`, `plan-ahead-plan-inputs`, `darn-asks-parent-deferred-428132`, `kwinplace-shared-desktop-hubs` (peers): no conflict.
- Parent commits: `lym loom peers` lists none.
- Decision notes: no `Decision for full-autonomy-dobby-check:` note appears in `lym board list`; none to read.

**Tool calls**
- One call: `lym board get` for `p0-is-the-hub-beam-value` and `parked-run-state`. My context held only their list rows, not their bodies, which I needed to check the config overlap and the Parked-state ordering.

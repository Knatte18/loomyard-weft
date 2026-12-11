```yaml
lens: board-scope
outcome: reported
```

Board-scope review of the decision record and support log for `autonomy-presence-levels`: three MEDIUM and one LOW finding, no BLOCKING finding and no `decision` finding.

**Findings**

1. **MEDIUM — D2, cells kept with the operator at `halts` (class: scope).** D2 leaves some steps with the operator at `halts` that are none of the entry's five.
   - The entry says that at `halts` the orch "settles every run-level call" and the operator is asked "only about scope, new directions, hub config, heddle and deploy".
   - `adopt` stays `operator` at `halts`, but taking runs over from another machine is a run-level call, not one of the five.
   - `set-triage-keys` is per-worktree beam config, not hub config, yet it stays `operator`.
   - D2 keeps `cancel` as scope, which can be defended, but gives no reason for `adopt` or `set-triage-keys`.
   - Fix: move them to `orch, reports` at `halts`, or state per row which of the five kinds it falls under.

2. **MEDIUM — D10 against the entry's point that the role and stencils render from the resolved table (class: scope).**
   - The entry says: "The orch's role and stencils render their autonomy lines from the resolved table, so an override reaches them too."
   - D10 instead has the prose name row ids and point at `lym beam autonomy`. It meets the purpose (an override reaches the orch) but not the stated mechanism.
   - The reason, PATTERN-autonomy-module's same-prompt rule, is only in D10's rationale. It is not in `## Constraints` as a departure from the entry.
   - Fix: name the departure and the PATTERN that wins in `## Constraints`. The prompt says a PATTERN entry beats a conflicting instruction, but that must be said, not chosen silently.

3. **MEDIUM — D5, Slack posts that are neither knock-offs nor replies (class: scope).**
   - The entry says: "Slack gets only what needs the operator: the knock-offs and the orch's direct replies."
   - D5 narrows only the reply hook. The relay's own `[slack relay]` notices and `[lym-bridge]` bridge posts into the channel, which the Slack exploration listed, go unmentioned.
   - Fix: either narrow them at `halts` and `full`, or state that they are relay plumbing outside the "what reaches Slack" rule, and why.

4. **LOW — `## Open risks`, peer status.**
   - The line names `escalation-forward-settled` as in Code-Burler-Fix. `lym loom peers` now shows it at Describe.
   - Its changed paths, `internal/loomcli/circling.go` and `contracts/orchrole/role-run-calls.md`, overlap this record only as text.
   - Its record speaks only of re-reading the run's state before a forward. No design conflict.

**Goal points of the entry**
- The levels mean presence: met (D1).
- Only the operator sets the level, and lym never changes it: met (D1, which drops the step that changes the level).
- At `halts` the orch settles every run-level call, the held accept included, and reports: partly met (finding 1).
- Routine board work by standing rules:
  - Releasing raddle's tasks is met by commit 4b3bfd58d plus E4.
  - Follow-up notes is met by `scope-note`.
  - Tasks from approved notes is met by the operator verdict.
- At `full` the orch decides everything it can, and an item waits only on itself: met (D4).
- At `full` the operator talks over Slack or Remote Control and the level stays `full`: met (D1).
- Slack gets only knock-offs and direct replies: partly met (finding 3).
- Every cell is enforced by code or names its text: met (D7).
- Per-cell config override, marked overridable, refused outside: met (D8, D9).
- The role and stencils follow the resolved table: purpose met, mechanism differs (finding 2).
- The resolved overview with each override and its layer, in the CLI and as a page: met (D11).
- The five "Open for Discussion" points: all addressed (D2, D3, D4, D5 and D6, D8 and D11).
- The held accept moves to the orch at `halts` and `full`: met (D2).

**Entries, peers and parent commits checked**
- `escalation-forward-settled`: text overlap only, no conflict.
- `raddle-files-rel-followup-772b50` (E4): excluded properly, no conflict.
- `tent-creel-dobby` (budgets tented Slack posts): not read; no design overlap is visible from its title.
- `tent-github-writ-followup-63b137`, `farm-over-ssh-only`, `friction-handoff-close-window`: none.
- Parent commit 09a5cf5 (tent tokens): none.
- Commit 903ebe180: superseded in intent by D10, which is no conflict.

**Decision notes**
No `Decision for autonomy-presence-levels:` note exists on the board, and there was none I could not reach.

**Tool calls**
1. `lym loom peers`: my context lacked the peer list and the parent commits.
2. `ls` of the `escalation-forward-settled` record: to confirm its decision record exists before reading it.
3. grep of that record for autonomy, `halts`, `held` and `full`: to check for a design conflict with D1, D2 and D10.

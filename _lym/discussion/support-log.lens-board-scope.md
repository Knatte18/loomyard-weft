```yaml
lens: board-scope
outcome: reported
```

Task: check the decision record against the board, through the board-scope lens.

**Findings**

1. **LOW: D2, D7 and Auto-mode assumptions. The hold is not the per-script setting the entry asks for, and the record does not say that it departs from the entry.**
   - The entry lists "It can hold back landings" under "Settings of a script in config, which a deploy turns on and most scripts leave off".
   - D2 says the opposite: "Whether an action holds back landings is the entry's own `holds` list and needs no setting." The assumptions add that "any script may be used with it".
   - So an orch could hold any task's landing behind any script, for example a cleanup, where the entry has that off by default.
   - Fix, one of two:
     - Add a script setting, default off, without which a write of `holds` is refused.
     - Keep the design, and state in D2 or the assumptions that it departs from the entry's text, and why.

I found no `BLOCKING` or `MEDIUM` finding, and nothing of class `decision`.

**Goal points of the entry**

| Goal point | Result |
| --- | --- |
| Own kind beside task, note and project; no agent, no landed code | met (D1, Goal) |
| Scripts named in hub config; the entry names a script, never a command line | met (D1, D2) |
| Waits through `depends_on`; the dobby starts it | met (D3) |
| Other entries can wait on it | met (D3, D5) |
| Runs in the prime, at the parent branch's tip | met (D4) |
| Tells the orch the commit, or the failure with output; what waits stays waiting | met (D5, D8) |
| Section `Actions`, handle `A1`, no project, `A` reserved, row contents, glossary | met (D1, D9, D12) |
| Setting: the operator releases it, no agent and no level | met (D6, guarded by D2) |
| Setting: holds back named tasks' landings | behaviour met (D7), not as a script setting (finding 1) |
| Setting: replaces lym, and the outcome survives it | met (D4, D5) |
| To settle: whether landings wait while a script runs | settled: yes, always (D4) |
| To settle: what becomes of `landing.deploy` | settled: kept (D11) |
| The case that raised it | expressible: waits on two tasks, holds `peer-join-and-roles`, and `rewrite-trial-rest` waits on the action; that draft is still released by hand, as any draft is |

**Entries, peers and parent commits checked**

- `away-for-auto-and-slack` (record read, with its added parent decision on one auto button): no conflict. It keeps knock-offs going to Slack while away and says away widens no right, which fits D6 and D8. The record names the overlap in its Open risks.
- `peer-join-and-roles` (record searched for the packages and terms this design touches, not read whole): no conflict found. It only makes small changes in `internal/stopclass` and `internal/relayengine`.
- `cut-landing-pr-config`: no conflict by its board title, which is test cuts in `landingshed`. I did not read its record.
- `lint-static-limits-before-commit`: no conflict by its board brief. I did not read its record.
- `rewrite-trial-rest`: no conflict. Its body says a wait on the board cannot express its need for an install, which this design makes possible.
- `run-agents-push-through-lym`, `farm-starts-own-server` and `unattended-nights`: no conflict by title and brief. None owns this work.
- Parent commit `618d86e` (gatecli tests): no conflict by its subject line, which concerns tests only.

**Decision notes**

The board list shows no note titled `Decision for script-entries:`, and the record has no `Added after Discussion` entry. There was none I could not reach.

**Tool calls**

- `lym board list` with `lym loom peers`: my context held an older copy, and statuses, peers and a parent commit had changed since.
- The decision record of `away-for-auto-and-slack`: my context held only its board entry, not the added parent decision.
- A search of the decision record of `peer-join-and-roles`: my context held only its board entry and changed paths.

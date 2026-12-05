```yaml
lens: board-scope
outcome: reported
```

Task: review the triage-agent decision record for contradictions with the board (board-scope lens).

**Findings**

1. MEDIUM, class `decision`. Concerns D4, the Auto-mode assumptions, and the operator's decision on `depends_on`.
   - Summary: the triage agent sets `depends_on` itself, but the entry's operator decisions keep `depends_on` with the orch.
   - Evidence: the entry body, under "Operator decisions (2026-12-05)", says: "The orch keeps the overview: work across runs, overlap and `depends_on`, account pacing and scope."
   - D4 has the agent set `depends_on` by the Releasing-notes rule and release the task at once. The record reads the operator's line as "the orch overrides through the digest".
   - An override comes too late. A task released without the right `depends_on` can already have started its run beside an overlapping one before the orch reads the digest.
   - The entry also says the agent "bundles and releases darn tasks". Releasing safely needs `depends_on` set first, so the two lines conflict, and only the parent can settle which one gives way.
   - Question for the run's parent: should the triage agent set `depends_on` and release, with the orch overriding afterwards? Or should it leave tasks whose `depends_on` would name a running or released task draft, for the orch to set `depends_on` and release?
2. LOW, concerns D2.
   - Summary: the brief's "a fitted model, such as Sonnet for bug notes" may mean a model chosen per note type. D2 sets one key for every type.
   - Evidence: the entry's brief. The record's rationale (a line mixes types, and one agent takes the whole line) settles this within the writer's remit. It needs no parent call; I report it only because the board text could be read the other way.

**Goal points of the entry**
- The dobby starts a cold one-shot agent on a `[dobby triage]` batch at `full` instead of waking the orch: met (D1).
- A fitted model: met with one key, defaulting to `sonnet` (D2); see finding 2.
- The agent bundles and releases darn tasks by the board policy's rules: met (D4, D3).
- A board guard keeps the agent to its batch's notes: met (D5).
- The agent seats in the table `full-autonomy-real-rules` landed: met. The seating row in `role-autonomy.md` changes (D7), and the settlement-table rows are added (D3).
- Triage covers enhancement and feature notes as well as bugs: met. This coverage exists already at `full`, and the record keeps it.
- A board flag that full autonomy skips: met. `triage_skip` exists, and the record keeps it in scope as existing work.
- The agent may set that flag with its reason: met (D3 `triage-agent-skip`, D4, D5).
- The orch keeps the overview of work across runs, overlap, `depends_on`, account pacing and scope: partly met; see finding 1. Account pacing and scope stay with the orch, and the agent escalates on the cross-run view.
- The agent writes its why to the event record, and the orch reads a digest and may override: met (D6, D7).

**Entries, peers and parent commits checked**
- `slack-action-lines-only` (T4, running): no conflict. Its record removes the `[operator] released` line from Slack, and D4 has the triage agent post nothing to Slack and no `[operator]` line. Both runs edit the full-stamped steps of `role-triage.md`, which is text-only overlap.
- `full-knock-off` (T12, done; this task's `depends_on`): no conflict. The record uses no "severe halt" wording that the knock-off rename removed.
- `spawn-fits-window` (T11): no conflict. The triage agent launches through the shared cold-agent path, so any future admission rule covers it.
- `autonomy` project (P2): no conflict. Its aim lists "triage at full".
- `language-table-gate`, `orch-resume-skips-role-inject`, `area-access-probes` (peers): no conflict. Their changed paths do not touch dobbyengine, stopclass, the boardengine guards or the orch triage texts.
- Parent commits: `lym loom peers` lists none. The landed piecer commit `1946d5254` is the base the design builds on; no conflict.

**Decision notes**
- The board list shows no `Decision for full-triage-agent:` note, so none was read and none was unreachable.

**Further tool calls**
- One Bash call: listed `slack-action-lines-only`'s discussion directory and grepped its decision record for triage and released lines. My context held that entry's board body but not its record.

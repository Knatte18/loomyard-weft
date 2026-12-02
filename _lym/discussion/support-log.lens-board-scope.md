```yaml
lens: board-scope
outcome: reported
```

Board-scope lens review of the intake-under-full-autonomy decision record.

**Findings**

1. MEDIUM (class `design`), D7: triaged tasks are never placed in the `fix-wave` project, which goes against the board's own convention.
   - Evidence: P5 `fix-wave`'s body says "Groups the darn tasks bundled from the board's bug and enhancement notes… Each triage of the root project's notes adds its tasks here (operator, 2026-12-02)."
   - D7 promotes and releases each bundle with no project. On this hub its autonomous triage would scatter fix tasks outside the project the operator set up for them.
   - Fix: D7 places each triage task in the project the hub's board policy names for bundled fixes. On this hub that is `fix-wave`.

2. MEDIUM (class `decision`), D7 and D12: they move task creation and release from the operator to the orch under full autonomy. The entry left that open, and it reverses an invariant the operator has set more than once.
   - Evidence, entry Open: "Whether the orch's triage under `full` files its bundles as draft tasks the operator releases, or releases them itself; the glossary says only the operator makes or promotes a task."
   - Evidence, board policy: "Release a task only on the operator's explicit go-ahead naming that release."
   - The writer self-picked "releases itself" (Q1) and rewrote the glossary's `task` line.
   - Question for the parent: under `full`, should the orch release its triage bundles itself, or file them as drafts for the operator?

3. MEDIUM (class `design`), D7: it lets triage start darn `solid` tasks, which the entry names as an example of what triage might never start.
   - Evidence, entry Open: "What the orch's triage never starts on its own, such as raddle splits, projects, features, and darn solid or wide."
   - The earlier operator-approved draft (`full-autonomy-dobby-check` D14) bounded triage to darn `light` alone.
   - D7 sets `solid` for every bundle, and the support log carries no rationale for widening that bound against the entry's own example.
   - Fix: either keep triage at `light`, splitting what does not fit, or record in the support log why `solid` for bundles is within the operator's intent.

4. LOW (class `design`), D12: it edits `plugins/ly/skills/board-policy/SKILL.md`, while note F6 `heddle-renders-board-policy` plans to move that skill into heddle.
   - F6 is only a note, so there is no conflict today.
   - Consider phrasing the full-autonomy exception so it carries over when F6 moves the skill into heddle.

**Goal points of the entry**

- A `lym` verb opens an intake agent in its own window, as board-tidy does: met (D2).
- The dobby starts intake every N minutes under `full`, N in config and shown on the board, 60 by default: met (D3, D11).
- The dobby checks for open issues before starting an agent, at no model cost: met (D3).
- Triage follows an intake that filed new bug notes: met (D6).
- The orch triages, not a cold agent, and the dobby tells it: met (D6, D7).
- The orch bundles notes by package, chained against running and waiting tasks: met in substance (D7 by module label and `depends_on`). Project placement is missing (finding 1).
- Notes wait until two can be bundled, or for about a day: met (D6, D7).
- The event record holds every event, whether the operator is present or not: met (D8, D9). Row-by-row status writes are excluded with a reason.
- One file per hub, updated as events happen, in time order: met (D8).
- Old lines are pruned past a retention bound: met (D8). It prunes in the writer; the entry's `lym cleanup` was only an example.
- Intake and the orch's triage write their choices: met (D9, D7).
- Digest by entry of what landed, what runs or is halted, what was chosen and what waits: met (D10).
- Open questions: all six are answered (the ledger's Q1 to Q7). Q1 and Q3 raise findings 2 and 3.

**Entries, peers and parent commits checked**

- P5 `fix-wave`: conflict (finding 1).
- P3 `self-healing-autonomy`: no conflict. Its "only severe halts reach Slack" is kept, since D7 posts nothing to Slack.
- F6 `heddle-renders-board-policy`: low-level overlap (finding 4).
- F7 `project-lanes`: no conflict; it changes the dobby's start order, not intake or triage.
- E8 `fixer-outcome-record`: no conflict; it is a gate record, separate from the hub event record.
- T7 `config-version-skew`: no conflict; the new keys only add defaults.
- T8 `loom-stop-races`: no conflict; D9 only adds event writes and a `--why` flag to the circling verbs.
- T12 `board-project-members` (at Finalize): text-only overlap in boardengine and boardcli, so no finding.
- Peers `account-registry`, `budget-only-verdict-sites`, `fabric-git-reads-typed`, `recipe-config-by-recipe` and `plan-lenses-profile-key`: no conflict.
- The account-* chain (T20, T22, T23, T26, T30, T31, T32): text-only overlap in dobby and `beammodes.go`, so no finding.
- Parent commits: `lym loom peers` lists none.
- The earlier `full-autonomy-dobby-check` record's added entry "Intake folds never reach a task" is respected by D5's fold-into-note-only rule.

**Decision notes**

- No `Decision for intake-under-full-autonomy:` note exists on the board, and the record has no `Added after Discussion` entries.

**Tool calls**

- One call: `lym board get` for `fixer-outcome-record`, `heddle-renders-board-policy` and `project-lanes`. My context held only their list rows, not their bodies.

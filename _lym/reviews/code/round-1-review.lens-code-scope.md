```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced each change in the diff to a decision in the amended board entry and checked each decision for the change that builds it.

**Decisions**
- G1 (goal 1): the notice names no program, strand, run or hub. The `Added after Discussion` entry narrows this to the reading dobby's hub, the tenter start id and the events file, and moves program and run attribution to a board note.
- G2 (goal 2): notices repeat at a high rate, and the idea asks for one notice per start. The entry drops this as item 3 and keeps one line per `session_bytes` and `daily_bytes` event.
- G3 (goal 3): the relay forward carries an empty sender.
- Idea, routing: send the notice only to the orch of the hub whose start it is. The entry moves this to the board note.
- Entry item 1: name the dobby's program as sender on relay forwards of lines it hands in process.
- Entry item 2: the budget line names the reading dobby's hub, the start id and the events file, and says that every hub on the policy shares that file.
- Entry item 3: dropped; keep one line per event.
- Entry item 4: file a board note, with no dependency, for a caller-set tenter start label and for lym-side attribution and routing.

**Changes and what each traces to**
- C1, sender default. `internal/relayengine/relayer.go` `Hand` fills an empty `Item.Sender` from `Deps.Sender`. With it come the new line in `internal/relayengine/doc.go` and the run-notice assertion in `relayer_test.go`. This traces to entry item 1 and to G3.
- C2, budget alert attribution. `internal/dobbyengine/tenterbudget.go` gains the `Start` field, the `budgetSource` type and the extended `tenterBudgetLine`. With it come the new bullet in `internal/dobbyengine/doc.go`, the bullet in `docs/tenter-network.md` and the expected-line updates in `tenterbudget_test.go`. This traces to entry item 2 and to G1 as narrowed.
- C3, `internal/dobbyengine/doc.go` rewording (commit `9817be3`). It merges the Land-episode refusal and failed-post sentences and joins the two stall-chase sentences. C2 forces it: C2 adds two lines to a file that now stands at exactly 1000 lines, the `PATTERN-file-length` cap. It is not unrequested scope.

**Decisions and the changes that build each**
- G1 as narrowed: C2.
- G2: no code change. The entry drops it, and the diff adds no cap and keeps the one-line-per-event rule, which `doc.go` still states. This is correct.
- G3: C1.
- Idea, routing: no code change, as the entry defers it. Board note E2, `tenter-start-label-attribution`, carries it.
- Entry item 1: C1.
- Entry item 2: C2.
- Entry item 3: honoured. No change adds a per-day cap.
- Entry item 4: done outside the diff. Note E2 is on the board as `kind: note` with `depends_on: []`, titled "Name the program, run and hub of a tenter budget alert, and send it only to that hub orch". That covers both the start label and lym-side attribution and routing.

**Findings**
None. Every change traces to a decision or is forced by one, and every decision is built, deliberately dropped as the entry says, or handed to the board note the entry asks for.

I created no throwaway repositories.

Tool calls:
1. `lym board list`, filtered for tenter, start label and attribution entries: to confirm entry item 4's board note exists with no dependency, since that note lives on the board and not in the diff.

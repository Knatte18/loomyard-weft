```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the Goal points of the decision record.

**Decisions (the Goal of the board entry; the record has no `Added after Discussion` entries)**
- G1: when a task is filed, a task write whose body asks the writer to clone a hub, write hub-wide config or create tasks on another hub gets a warning.
- G2: the warning names those steps as the orch's or the operator's, so the body moves them into the steps taken before the run starts.
- G3: no trial profile gains the power to build a hub.

**Per change**
- C1, `internal/boardengine/outsidesteps.go` (the check, its patterns and the warning text): traces to G1 and G2. It adds a step outside the three the decision names (finding 2).
- C2, the `StepsWarning` fields and their wiring in `siblings.go` `UpsertTaskReporting` and `board.go` `PromoteTo`: traces to G1. It covers only some task writes (finding 1).
- C3, `internal/boardcli/cli.go` (envelope `"warning"` join and help text for upsert and promote): forced by C2, since the warning has to reach the CLI caller.
- C4, the `# Steps outside a run` section in `internal/boardengine/doc.go`: forced by C1 and C2, since it documents the package's behaviour.
- C5, `internal/boardengine/outsidesteps_test.go`: forced by C1 and C2.
- C6, the outcome lines in `docs/research/README.md` and `docs/research/typescript-hub-trial.md`: forced by PATTERN-research-preamble, since the change acts on the study.

**Per decision**
- G1: built by C1 and C2, with C3 surfacing it. Only partly built (finding 1).
- G2: built by C1's warning text, "the operator or the hub orch takes those steps, so move them into the steps taken before the run starts".
- G3: no change is needed and none is made. The diff touches no profile, guard or sandbox code, so it holds.

**Findings**

1. MEDIUM · scope · `internal/boardengine/board.go:442` (also `board.go:411`, `internal/boardserve/write.go:134`, `internal/boardengine/raddlefile.go:172`, `internal/boardcli/cli.go:787`)
   G1 says "a task write", but the diff warns only through `UpsertTaskReporting` and `PromoteTo`. Five task writes stay silent:
   - `lym board upsert-batch` goes through `UpsertTasksBatch`, which returns siblings only (`board.go:442-447`); the CLI outputs only a count (`cli.go:873-877`).
   - `lym board merge` goes through `MergeTasks` (`board.go:411-425`, `cli.go:1273-1277`). It can upsert a new task or change a body, and gets no warning.
   - `upsert --record-file` goes through `UpsertTaskWithRecord` (`cli.go:787`), which never sets `StepsWarning`.
   - The web page's create, edit and promote call `UpsertTaskReporting` and `PromoteTo` but discard the result (`boardserve/write.go:134,164`), so the warning never reaches the person writing the body.
   - Raddle filing creates tasks through `store.UpsertTask` (`raddlefile.go:172`) with no check.

   The change description gives reasons for some of these, but the decision record has no ruling or added entry excusing them. Each is a place where someone files a task or changes a task's body.

2. LOW · scope · `internal/boardengine/outsidesteps.go:118-121`
   The third step widens from what the decision names to "creating tasks or starting runs on another hub", matched by `\b(tasks?|runs?)\b`. The decision's list is "clone a hub, write hub-wide config or create tasks on another hub". "Starting runs" is in neither the decision nor any added entry. It also widens what triggers a warning: any paragraph with the word "run" plus an other-hub phrase, as in my probe "A task's run on a new hub shows Go-only output". Starting a run appears only in the entry's background ("start one run there"), not in its decision. The same wording goes into the doc comments and the doc.go section (`doc.go:477`), the help text and the research outcome lines.

Not findings: the exemptions for hardener tasks, notes, projects and done tasks narrow G1 in line with the entry's own background (the clone refusal does not apply inside `.lym/harden-sandbox`). The phrase "the operator or the hub orch" matches G2.

Tool calls: none. Every file this lens needed was already in context. I created no throwaway repository.

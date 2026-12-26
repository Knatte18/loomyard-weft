```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**Affected set, per change**

1. **The `feature-note` row opens to the orch under an approved goal** (`stopclass.Reading.GoalApproved`, `goalOpens`)
   - Code readers:
     - `dobbyengine/triage.go:135,147`: covered.
     - `beamcli/dobbytriage.go:136`: covered.
     - `boardengine/releaseplan.go:73`: covered.
     - `boardengine/triageguard.go:130`: covered.
     - `dobbyengine/triageagent.go:666`, and through it `boardcli/triagestart.go`: covered, they read the same `NoteView`.
   - Texts that point at the row and still hold: `board-policy-tasks-spec.md:11`, `board-entry-types-spec.md:15`, `board-policy-operator-word-spec.md:9`, `beam-triage-spec.md:78,108`, `autonomy-kind-draft-offer.md:13`, `releaseoffers.go:31`, `overview.md:2987-2989, 3064, 3086, 3091, 3172, 3261`, `dobbyengine/doc.go:878,962`, `beamcli/doc.go:31`.
   - **Not covered:** `internal/triageagent/agent.go:58-59` (F1), `internal/dobbyengine/doc.go:944` (F2), `docs/overview.md:1322-1324` (F3).
2. **The triage strand may release a `feature` task under an approved goal** (`judgeTriageRelease` signature)
   - Its one caller is updated, and so is `overview.md:3086`.
   - The prompt that tells the agent what it may do is not (F1).
3. **A reached budget holds a start** (`heldByEntry`, `TaskView`, `WaitingTask.BudgetReached`)
   - Covered: `view.go` `Ready`, `overviewdobby.go:173`, `dobbyengine/doc.go:104-108`, `overview.md:1353`.
   - **Not covered:** the list of waits in `internal/beamcli/doc.go:204-207` (F4).
4. **`ClaimRunStart` counts and may refuse**
   - Callers `owner.go:84` and `commitstatus.go:167`: signature unchanged. `seedstatus.go` handles the new error, and `arm.go:844` maps `preDriveRefusal` as before.
   - `SetOwners`' claim (`owner.go:248`, `wire.go:959`) sets the status without counting. It runs at Worktree-Create, after the seeding claim. I raise nothing on it here; it belongs to the correctness lens.
5. **`startReady` reads the board at `beam.max_runs: 0`**
   - The function's docstring says so. `dobbyengine/doc.go:109` ("starts nothing") stays true.
6. **New board fields and payload keys**
   - Covered: `UpsertPayloadKeys`, the replay table, `cloneTasks`, `actionentry.go`, upsert help, `boardcli/doc.go`, the payload tests.
7. **New spec, topic and verbs**
   - Covered: `specs.go`, `specs_test.go`, `policy.go`, `heddleengine/board-policy.md`, `overview.md:682-686`, `boardcli/doc.go`, `payload_test.go`, `verbs_test.go`.
   - `.claude/skills/board-policy/SKILL.md` also exists. I did not check whether it is tracked or carries the new topic.
8. **`ParseGoal` as a sole parser**: covered in `PATTERN-sole-parsers.md`. No PATTERN change was declared.
9. **`entrymerge.Field.Join`**: optional, so existing tables are unaffected. The package doc is updated.
10. **Commit messages**: seven read. None carries a departure or loosened-check trailer. The one ratchet edit tightens the limit (1416 to 1415).

**Findings**

- **F1. MEDIUM, `design`, `internal/triageagent/agent.go:58`**
  - Summary: the triage agent's release write still forbids releasing any task with the `feature` label, so the release the diff opens in the board guard is never used.
  - Evidence:
    - `agent.go:58-59` reads "unless it carries the `feature` label or its body records an operator hold".
    - `internal/boardengine/triageguard.go:130,237` now admits that release under an approved goal.
    - `docs/overview.md:3086` says the agent releases it, "bar a `feature` task under no approved goal".
    - The commit message of `812ce6693` says "the triage strand may release it".
  - Effect: each such task stays a draft until the draft offer reaches the orch (`beam-triage-spec.md`, "Every other draft task the agent made comes back to you as the draft offer"). It is delayed, not lost.
  - Fix: word the exception as a `feature` label under no approved goal, and say how the agent tells, such as `lym board goal <project>`. I did not verify that the strand's guards let it run that verb.

- **F2. LOW, `consistency`, `internal/dobbyengine/doc.go:944`**
  - Summary: the package doc still says the agent "releases it, bar a feature task", with no exception for an approved goal.
  - Evidence: `doc.go:944`, against `docs/overview.md:3086` and `triageguard.go:130`. The diff updated the same file's coverage lines at 876-878 but not this one.

- **F3. LOW, `consistency`, `docs/overview.md:1324`**
  - Summary: the dobby section says triage covers `feature` notes under an approved goal, then says without condition that it leaves out "a `feature` note, which the `feature-note` row keeps for the operator".
  - Evidence: `overview.md:1322` against `1324`. The parallel passage at `2989` has the right condition, "while the table's `feature-note` row reads `operator`".

- **F4. LOW, `consistency`, `internal/beamcli/doc.go:206`**
  - Summary: the `status` doc lists what a released task can wait on and leaves out the reached budget the section now prints.
  - Evidence: `beamcli/doc.go:204-207`, against `internal/battencli/overviewdobby.go:173-174` ("a reached budget: ").

- **F5. NIT, `consistency`, `internal/boardengine/replay_test.go:155`**
  - Summary: an edit broke the helper's doc comment, which now reads "withParkedgives the entry reason…". Restore "withParked gives".
  - Evidence: `replay_test.go:155`.

**Tool calls** (6; no throwaway repository created)

1. Grep for every consumer and text of the `feature-note` row, plus the diff stat: my context held only a partial list of texts.
2. `wire.go:925-985`, the callers of the claim and status writers, and the texts on waiting tasks: the caller set was not in context.
3. Grep for sibling board fields and policy topics: to find other places that list them. The output was cut to its first 2 KB, and I did not read the rest.
4. Commit messages, and the verb and spec listings: the message bodies were not in context.
5. `triageagent/agent.go`, `dobbyengine/doc.go`, `beamcli/doc.go`, `overview.md:3054-3070`, `triagestart.go`, `beam-triage-spec.md` and `releaseplan.go`: mainly for the agent's prompt and the untouched doc passages, which I had not seen. The last two were partly in context already.
6. Grep for other renderers, fingerprints, field lists and `max_runs` 0 texts, plus the `replay_test.go` line: the first four were not in context, and the last gave the line number.

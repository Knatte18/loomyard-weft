# Card 10 — strandbroker-host-kinds

**Create:**
- `plan:internal/strandbroker#KindFabricMerge` -> `const KindFabricMerge GatedKind = "fabric-merge"`
- `plan:internal/strandbroker#KindWebsterReset` -> `const KindWebsterReset GatedKind = "webster-reset"`
- `plan:internal/strandbroker#MergeStepIn` -> `const MergeStepIn = "merge-in"`
- `plan:internal/strandbroker#MergeStepStage` -> `const MergeStepStage = "merge-stage"`
- `plan:internal/strandbroker#MergeStepContinue` -> `const MergeStepContinue = "continue"`
- `plan:internal/strandbroker#MergeStepAbort` -> `const MergeStepAbort = "abort"`
- `plan:internal/strandbroker#RuleGatedCaller` -> `const RuleGatedCaller Rule = "gated-caller"`
- `plan:internal/strandbroker#callerScope.admitGatedCaller` -> `func (s callerScope) admitGatedCaller(req Request, target Worktree) error`

**Edit:**
- `internal/strandbroker#checkGatedRequest`
- `internal/strandbroker#callerScope.decideStart`
- `internal/strandbroker#Action`
- `internal/strandbroker#RunRequest`
- `internal/strandbroker#Handler.spawnRunner`
- `internal/strandbroker#callerScope.liveRunToJoin`
- `internal/strandbroker#Handler.brokeredRuns`
- `internal/strandbroker#BrokeredRun`
- `internal/strandbroker_test#TestDecide`
- `internal/strandbroker_test#TestRunFiles`
- `PATTERN.md`
- `pattern/PATTERN-strand-broker.md`

**Extends:**
- `internal/strandbroker/doc.go`

**Uses:**
- `internal/strandbroker#KindWebster`
- `internal/strandbroker#RuleGatedKind`
- `internal/strandbroker_test#gated`

**After:**
- `7-fabricengine-host-git-verbs`
- `9-broker-gated-args`

**Intent:**
D10's two gated kinds beside `KindWebster`, admitted by the caller's identity record `Name`, which the broker placed from credentials, never from a name the request sends.

`checkGatedRequest` admits the two kinds in its closed set, and its way forward names all six.
A `fabric-merge` request must carry a step of the four `MergeStep*` values, paths only with `MergeStepStage` and at least one there, each path local to the worktree (`filepath.IsLocal`, so no absolute path and no `..`), and no batch.
A `webster-reset` request must carry a batch above 0 and no step or paths.
Every other kind refuses a step, paths or a batch; each refusal is `RuleGatedBody`, naming what the kind takes.
The paths are caller text: the host stages them only after `fabriccore`'s flow finds each one conflicted (`MergeStageResolvedRule`), so a path no side lists refuses there.

`decideStart` calls `admitGatedCaller` after the target is placed:
`fabric-merge` admits only a caller whose parsed name satisfies `darnengine.IsMergeTaskWriter`, as the role guard admits the merge verbs in-process (`internal/fabriccli/roleguard.go`);
`webster-reset` admits only the worktree's Master strand: role `websterengine.MerriamStrandRole` and the target worktree's slug, the name `<shortname>:<slug>:webster`.
Any other caller refuses with `RuleGatedCaller`: `fabric-merge`'s refusal names the merge task's writer as the one session that runs the merge steps, and the operator's merge from a host shell;
`webster-reset`'s names Master as the session that runs the reset, and the operator's `lym webster reset --to report-head` from a host shell.
Both kinds start only in the caller's own worktree, as every task strand's start does today, and the input that reaches each refusal is a start of the kind from any other strand of that worktree.
strandbroker imports `darnengine` and `websterengine`, neither of which imports strandbroker.

`Action` and `RunRequest` gain `Step`, `Paths` and `Batch`, which `decideStart` copies from the request and `spawnRunner` writes into the run's request file for the runner (card 13).
A gated start joins a live run by kind and target, which would hand a `continue` the result of a running `merge-in`.
`BrokeredRun` gains `Step`, `Paths` and `Batch`, `brokeredRuns` copies them from the run's request, and `liveRunToJoin` joins a `fabric-merge` run only on an equal step and equal paths, and a `webster-reset` run only on an equal batch.
`doc.go`'s Requests section states that no request carries a command line, an argv, an environment or a key, and that the only caller text is what a kind states: `fabric-merge`'s step and `merge-stage`'s paths, checked against facts read on the host.

`PATTERN-strand-broker` changes as the decision record's `## PATTERN changes` declares (the parent's added entry); `PATTERN.md`'s entry line becomes:

```
- `PATTERN-strand-broker` — No request carries a key, a command line, an argv or an environment, or caller text bar what its kind states: fabric-merge's step and merge-stage's paths, checked against facts read on the host. None starts an orchestrator. (test) — [background](pattern/PATTERN-strand-broker.md)
```

`pattern/PATTERN-strand-broker.md`'s closed-request-set bullet "No request carries caller text, a key, ..." is rewritten the same way, naming the two kinds' admission by the identity record's `Name`, and its opening paragraph, which restates the rule, is brought to the entry's new text.
strandbroker importing `darnengine` and `websterengine` makes no cycle: `go list -deps` of both packages lists no `internal/strandbroker`.

`TestDecide` gains rows: a merge task writer's `fabric-merge` of each step is admitted with its fields copied into the action; a stage with no paths, with an absolute path and with a `..` path refuses `gated-body`; a step outside the four refuses;
a `fabric-merge` from the worktree's other strands refuses `gated-caller`; the Master strand's `webster-reset` is admitted with its batch, and one from a darn writer refuses `gated-caller`; a batch on a `webster` start refuses `gated-body`;
a live `fabric-merge` run of `merge-in` is joined by a second `merge-in` start and not by a `continue` start, and a live `webster-reset` of one batch is not joined by a start of another.
`TestRunFiles` round-trips the three new request fields.
They add about 0.1 seconds to a tier0 run.

**ImpactSummary:** Two kinds join the closed set and three fields travel to the runner and into the live-run facts; the four existing kinds and every other verb decide as before, since the new checks and join conditions fire only for the new kinds or for fields no current client sends.

**Commit:** 10: Admit the fabric-merge and webster-reset gated kinds by caller name

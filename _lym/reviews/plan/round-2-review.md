---
verdict: BLOCKING
prior:
  - id: F1
    status: resolved
    answer: "Card 5 lists internal/fabricengine_test#builderCallCap under Edit and states the cap rises by the flow test's builder calls. Card 8 adds none: its test builds on newBroadHub and writes the config with os.WriteFile."
  - id: F2
    status: open
    answer: "The outcome decisions now sit in fabriccore.BoltSquashRule with one tier0 row each, which settles what the finding named. The owed push, the pull and the closing pull still run as state-changing field readers that keep their answers in boltSquashRead, not as actions the rule lists, which the finding's own fix asked for. Carried as F16."
  - id: F3
    status: resolved
    answer: "Card 5 makes BoltSquashResult embed fabriclayout.MutationRecord first, appends KindRemoteBranchUpdated after the leased push, and adds the row to destructiveGuardMutatingResultTypes, which structFirstFieldLine matches."
  - id: F4
    status: resolved
    answer: "Card 9 edits pattern/PATTERN-fabric-core.md and names boltsquash.go's leased push as the one exception in the Execution stays in the engine bullet."
  - id: F5
    status: resolved
    answer: "Card 9 files the note with the one label enhancement, which lym board upsert --help accepts for a note."
  - id: F6
    status: resolved
    answer: "Card 9 rewrites the Store housekeeping opening sentence and the no-destructive-primitive bullet."
  - id: F7
    status: resolved
    answer: "Card 6 edits internal/hubevents#Important, names the doc sentence and carries the ImpactSummary."
  - id: F8
    status: resolved
    answer: "Card 5 and card 2 end a held skip switch as failed, naming the switch and that nothing was read or pushed."
  - id: F9
    status: resolved
    answer: "The fixer's different fix is sound: the baseline skew holds until a newer commit ages past the cutoff, and card 2 and card 5 agree on the sentinel and the way forward."
  - id: F10
    status: resolved
    answer: "Card 8 names internal/fabricengine/broadsquash_test.go for its tier1 test."
  - id: F11
    status: resolved
    answer: "The overview's Shared Decision and card 9 now say the dropped rules stay in the background's Fabric isolation section, which exists in pattern/PATTERN-fabric-boundary.md."
  - id: F12
    status: resolved
    answer: "Card 7 drops the nil Owner and nil Enabled branches and grounds the no-prime-owner bound in OwnedElsewhere reading an empty owner as not elsewhere."
  - id: F13
    status: resolved
    answer: "Card 4 drops the detached-HEAD branch and states the invariant realignBolt already holds."
  - id: F14
    status: resolved
    answer: "Card 1 says m1 is the commit made with commitApart."
  - id: F15
    status: resolved
    answer: "Card 3 names the Two backends paragraph of gitrepo/doc.go."
findings:
  - id: F16
    carries: F2
    severity: BLOCKING
    class: design
    location: _lym/plan/05-bolt-squash-verb.md:72
    summary: "Card 5 runs the owed push, the pull and the closing pull as state-changing field readers that memoize their answers in boltSquashRead, and card 2's BoltSquashFacts holds their read flags and errors. The rule lists none of them as an action, so they skip the action list, the runner registry, outcomeClassOf and snapshot.Outcomes. That breaks PATTERN-fabric-core: the core's output is an action list of typed effects, one runner per action kind, and a runner keeps no state that a later read copies into the snapshot. The existing ActionBoardPull already runs a Bolt pull as an action."
    fix: "In 02-squash-fold-rule.md drop the owed-push, pull and closing-pull read flags and errors from BoltSquashFacts and make BoltSquashRule list them as actions, reading their results from snapshot.Outcomes as BoltPullVerdict reads ranKind. List a new owed-push action kind first, then fabriccore.ActionBoardPull with Path set to the board path for the pull, and list a second ActionBoardPull for the closing pull after the leased push lands, told from the first by the push outcome already in the snapshot. A failed owed push ends the attempt as failed with that outcome's error. A pull outcome whose Produced.Pulled holds a Skip or an Err ends it as failed, and the closing pull's is kept for the caller. Add under Create in card 2 `plan:internal/fabriccore#ActionBoltSquashOwedPush` -> `const ActionBoltSquashOwedPush ActionKind = \"bolt_squash_owed_push\"` and under Uses `internal/fabriccore#ActionBoardPull`. In 05-bolt-squash-verb.md add under Create `plan:internal/fabricengine#runBoltSquashOwedPush` -> `func runBoltSquashOwedPush(env *runEnv, action fabriccore.Action) (fabriccore.Produced, error)`, which runs `NewBolt(action.Path).PushRecorded(env.sync, env.rec)` as the existing push does, and register it in runnerRegistry beside the two others. Add under Uses `internal/fabriccore#ActionBoardPull` and `internal/fabricengine#runBoardPull`, which already runs `NewBolt(action.Path).Pull(env.sync, env.rec)` and produces `Produced.Pulled` with Skip, SkipDetail and Err (internal/fabricengine/hubpull.go:96). Rewrite step 2 and step 7 of the Intent and the paragraph at line 72 so boltSquashRead holds only the pure reads (the fetch, the tips, the chain, the chain read back), keeps no memo, and Squash sets `env.sync = opts` on the runEnv it passes to runRule, as pull.go:195 does. The new names are the fixer's to choose. The target changes passed `lym loom validate-plan --overlay` against the baseline with no new finding. The Intent rewrites were not overlaid. Unverified: that the first ActionBoardPull is told from the closing one by the push outcome alone, since the rule may instead count the ActionBoardPull outcomes already in the snapshot with countRun."
---

### [BLOCKING] Owed push and both pulls run as state-changing field readers, not as listed actions

**Location:** `_lym/plan/05-bolt-squash-verb.md:72`, with the fields they fill at `_lym/plan/02-squash-fold-rule.md:73`.

**Issue:** The round-1 fix for F2 asked that the rule answer each phase with a refusal or an action list, the owed push and the pull among them. Card 2 now holds every outcome decision in `BoltSquashRule`, and its tier0 rows cover each one, as `BoltPullRule` is covered. The three state-changing verbs are still not in the rule's action list. Card 5 says each one's field reader runs its verb at most once and keeps its answer in `boltSquashRead`, and the publisher copies that answer into `BoltSquashFacts`. PATTERN-fabric-core (`The action list`) makes the core's output an action list of typed effects, one runner per kind, and says a runner "keeps no state that a later read copies into the snapshot". A push that moves origin and a pull that moves the board branch are effects. Run as reads, they leave no entry in `snapshot.Outcomes` and take no class from `outcomeClassOf`. The rule has to read raw errors from facts instead of an outcome class. The repository already has the shape the pattern asks for: `hubpull.go` lists `ActionBoardPull`, and `runBoardPull` runs `NewBolt(path).Pull(env.sync, env.rec)` and returns the skip and error on `Produced.Pulled`. The Bolt pull itself runs its fetch before the rule and passes the result in, so it is no precedent for a reader that pushes and moves branches.

## Rejected

- Card 5's builder cap: `internal/fabricengine_test#builderCallCap` is under Edit, the Intent says the cap rises by the flow test's builder calls and names the const's comment, and card 8 adds no call. `scankit.RequireFixtureBuilderCap` counts call sites into hubforge and gitkit, which card 5's `commitFileAt` and flow test add and card 8's `os.WriteFile` does not. No defect.
- Card 5's `BoltSquashResult`: it embeds `fabriclayout.MutationRecord` as its first field, which `structFirstFieldLine` and `isMutationRecordEmbed` read, records the leased push with `KindRemoteBranchUpdated`, and has its row in `destructiveGuardMutatingResultTypes`. `boltsquash.go` joins `destructiveGuardAllowlist` for `.UpdateRemoteBranchLeased(`. No defect.
- Card 5's lease mapping: `gitrepo.ErrLeaseRejected` is returned bare by `UpdateRemoteBranchLeased` (internal/gitrepo/push.go:437), so a case placed before `ErrPushRejected` in `outcomeClassOf` reaches it and no other class. No defect.
- Card 9's pattern text: the declared `PATTERN-fabric-boundary` and `PATTERN-bolt-squash` lines are copied word for word, the fabric-core and fabric-boundary sentences the squash and the reflog expiry falsify are edited, and the label count is one. No defect.
- Card 8's config test: `newBroadHub` returns a `*hubforge.Hub` with `Location` and `Path`, `ConfigDirs` reads the Bolt checkout's config from disk, and the helper's commit is its only other effect. No defect.

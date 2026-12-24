---
round: 1
focus:
  - "Writes where the board itself moves or strips a depends_on slug (removal, prune, merge-tasks, rename, beam end, raddle filing, replay): settle, for each, whether an action's stamp, status and running/done locks treat it as D6 and D9 say. Start at actionWrite.prior and settleActions' ownRewrite (only set for releasedFiling) in actionguard.go, and at checkActionLocks."
  - "Board write paths that reach board.json without boardCriticalSectionRollingBack's settleActions (pushed writes, replay, any other direct store save): can any of them give an action a status, script, depends_on or stamp that D1 or D6 forbids?"
  - "The release and stamp logic (releases, settleActions/stamp, applyDraftRule, stampReleases, in that order): walk every way a status reaches empty or draft on an action (set-status, upsert with null or empty, new entry, project release, unpark, kind or park interactions) and check the stamp, the operator_release refusal and the release time follow D6."
  - "D3's depends_on rules: checkAddedWaits and checkCycle with frontWaits. Do writes that do not pass Store.validateWrite (front filing, status changes that reopen a front task or an action, merges) keep the cycle and open-beam rules, and are the board's own rewrites excepted from the beam refusal?"
  - "D1's writer rule: check that run agents, the triage agent, the run relay and the autonomy module are each refused by isOperatorOrOrchSession on create, change and removal, and that kind-specific guards elsewhere (intake, triage, task guards) do not misjudge an action."
  - "The action config guard and loader (D2): every write path to the module (--set, --unset, editor, menu, any other writer of hub-wide config files) against refuseAgentActionWrite; LoadConfig called with Dirs{Board} only, against the layers the other readers use; and the per-name shape changes in yamlengine for their effect on other modules' --set."
  - "Every place that enumerates entry kinds or project membership (README, project pages, root listing, list layers and depth, static page, hub view): are actions placed as D9 says? Compare how a done action is shown across README, hub view and static page."
  - "Removed or shortened help text in configcli.go and boardcli/cli.go: was anything a reader needs dropped to fit a length cap, and do the help and doc.go statements about actions match the behavior?"
  - "New and changed tests against the acceptance criteria: does each criterion of D1 and D2 (including the --unset and editor paths, and the refusals for every other-kind field) have a case that would fail without the change?"
---

Seed pass: the entries name where round 1 should look; none of them states a verdict.
The review range is `c5ad797dd76f8e3475010d460dc626a493716d9b..HEAD`, and the answer key is the decision record.
The new behaviour sits in `internal/boardengine/actionguard.go` and `actionentry.go`, with its hooks in `board.go`, `runlock.go` and `store.go`.

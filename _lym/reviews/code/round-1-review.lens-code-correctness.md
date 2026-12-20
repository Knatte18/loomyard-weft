```yaml
lens: code-correctness
outcome: reported
```

My task: the code-correctness lens over the production code the diff changes (test rewrites belong to the other lenses and the handler).

**Result: no findings.** I compared each moved function with its removed code by reading; nothing was run.

| Function or branch | Case run | Result |
|---|---|---|
| `Bouncer.settledEntry` / `decideEntry` | no `Subject`; settle read fails; settle record found and live read fails; live and not live; no generation record; no judged subject; subject read fails or finds none; compare fails; unchanged and changed | correct |
| `Bouncer.settle` / `unearnedCircling` / `decideSettleVerdict` | CONVERGED, CONTINUE, CIRCLING; unreadable or existing decision file; round below and at the checkpoint; no evidence | correct |
| `settleUnconverged` / `decideUnconverged` | unreadable decision; no decision; continue at and below the hard cap; `retireContinue` fails; settled and pending accept | correct |
| `settleUndecided` / `decideUndecided` | soft cap reached (hard cap not read); hard cap alone; blocking detail; harvest and replay; red live state; `recordAutoAccept` fails; stalemate; redeferred; unreadable escalation record | correct, same read order |
| `softCapRule` / `decideSoftCap` | unreadable review or ledger; no design-wrong key; hard cap; CIRCLING; round 1; unreadable previous decision or ledger; key open in both rounds; `recordAutoContinue` fails | correct |
| `routeDecisions` / `decideDecisionRoute` | escalation off; findings read fails or is empty; other cause; unreadable decision with and without the record; undecided; continue; settled and pending accept | correct |
| `settleDecisionContinue`, `settleDecisionAccept`, `haltHeldAccept` and their rules | refused and admitted; open BLOCKING keys; budget and hard cap on each side; `retireContinue` fails | correct; `openBlockingKeysOf` is now read eagerly but is pure |
| `judgeCall` tail / `decideJudgeEnd` | recorded verdict over a run error; run error; died; api-error; timeout; done but unparsed | correct |
| `BurlerReviewProducer.Call` / `decideHalf` | fork mismatch on attempts 1 and 2; other run error; done; died twice; died after a fork failure; `ErrHalfNotStopped` | correct |
| `probeLiveReview`, `BurlerFixProducer.Call`, `probeLiveFix` | resume fork mismatch with a zero result; other resume error; done; died; timeout | correct |
| `MultiLLMProducer.mapOutcome` / `decideLead` | writer ended the step; done with no outputs; failed gate; never started with and without a start error; died; timeout; unrecognised | correct |
| `WebsterProducer.Call` / `decideWebster` | each halt error with a zero result; other error; done; stuck; unknown outcome | correct |
| `dependencyAwait.Call`, `settle`, `decideAwait` | no record; settled and amended; amendment read fails; pending read fails; park; unpark fails; paused, failed or refused merge; empty tip; mark fails; realign and settle | correct |
| `redFirstGate.exempt` / `decideRedFirstExempt` | no bug label; record read or parse fails; record lifts the check; no merge base; diff read fails; prose only | correct |
| `verify`, `arrival`, `final`, `redFirstFailure`, `decideRedFirstRun` | passed, skipped, dirty; exits 3, 4, 5 and 9; timeout; unjudged | correct on every reachable path; a failed exit 5 that did not time out and was judged never reaches `redFirstFailure` |
| `PlanReviewSkippable` / `liveRound`, `implementerGuard` / `implementerBlocks` | first card 0; no matching round; nil state; own implementer | correct |
| `stepLocked`, `decideOutcome`, `rerouteStuck` | cancelled or failed call; reroute with no route, below and at the cap; halt; budget boundary; exempt; generation start; awaiting; terminal and routed Done; yield; unrecognised | correct |
| `persistMarked` / `resumeMarks`, `resumeWriteDue` | pending label onto a done and a skipped entry; marked resume over each halt state | correct |
| `stepCmd` / `stepRefusal` | locked-check refusal; busy with and without a message; producer error; unset busy kind | correct for every kind production sets (`KindBusy`) |
| `stepUntilStop` / `decideChildStop` | success (continue, halted, condition pause); no envelope; busy; transient first and second time; left to driver; nil `LeavesToDriver` | correct |
| `loopExitEvidence` / `decideExitEvidence`, `unmarkedExitCause` | recorded mark; reconcile marks only; no start mark; boot id same, different, unreadable or empty | correct |
| `goDriver.facts` / `wakeRestarts` | read error; no stamp; no counted re-step; below and at `wakeRestartGap` | correct |

Tool calls:
1. `grep` for `childResult.ok()` in `internal/shedverbs/loop.go`: the manifest lacked its body, which decides whether the success path can see a nil envelope.

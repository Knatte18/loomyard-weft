```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens, running each changed function and branch with concrete inputs.

**Verdict: no code-correctness findings.** Every case below came out correct. This was a static trace against the base lines in the diff; I ran no code.

| Function or branch | Case run | Result |
|---|---|---|
| `PlanReset`, pre-fix and last-batch-head refusals | empty pre-fix head, no terminal head, batch 0 | correct |
| `PlanReset`, missing-commit branch | nothing missing (clause `""`), pre-fix head absent, no latest head, unknown target (refused earlier) | correct |
| `PlanReset`, reach and dirt checks | unreachable sha for start and for other targets, foreign dirt, own dirt only | correct |
| `noStartToMoveTo`, `resolveResetSHA` | no starts, a missing start, no oldest start (octopus) | correct |
| `refuseBatchPairing`, `refuseForeignBranch`, `refuseBatchStart` | batch 0 and non-zero, nil reader, read error, parent-read error, nil record | correct |
| `refuseReportHeadBatch` | recovery strand live, strand read fails, reed nil | correct |
| `reportHeadSHA` | unreadable report, unresolved sha, head missing, head equal to start, ancestor read fails | correct |
| `ownTrackedPaths` | no writes, failed write, repeated path, `TrackedRel` error | correct |
| `earlierPreFixHead` | nil state, load error, each read failing in turn, no last batch head | correct |
| `recordGatePass` | no fixed head, unchanged head, walk clean, mismatched and failed | correct |
| `newVerifyGate` arrival | unreadable outcome, dirty tree, `fail` error, rejected commit, commit log error | correct |
| `newVerifyGate` run, rerun and route | pass, skip, dirty, timeout, unjudged, budget, hang, flaky pass, first-run budget, log read error | correct |
| `ClassifyViolation` | every class string, nil `readOnly`, each probe failing, read order | correct |
| `AcceptPendingAudit` | kept notes only, no differing paths, contract clause, pathless, part order | correct |
| `reconcileAcceptHead` | read failure at each step, empty fixed head, fixed head equal to last | correct |
| `splitRecordsSidePaths` | off records, clean, kept, changed | correct |
| `refuseMidMerge`, `reconcileHead`, `walkParentMerges` | 0 or 1 parents, rejected merge, no merges | correct |
| `resolveParentTips`, `parentMergeRejection`, `fixCommitRejection` | nil func, branch error, no refs, no tips, each git read failing | correct |
| `Rebaseline` begun-card switch | unhashed, unchanged, done, uncheckable, unnamed, restamp | correct |
| record and recover post-batch switch, secret check | card not done, other error, amendment, no hits, unresolved head | correct |
| `Run`, `finishMasterDone`, `mapMasterDone` | start failure, each master end, gate demotion with a rebaseline warning, warning order | correct |
| `verifyEveryBatchDone`, fork shortfall | nil record, waiting with a nil digest, non-done terminal | correct |
| `refuseCovered` | zero geometry, unreadable record, strand lookup fails, claim lifted | correct |
| recover-batch CLI answer | rechecked, no digest, state reload error, failed, drifted, not done, sync failure | correct |
| `reset` CLI mode, sync answer and push | host, fabric and standalone; sync failed with and without a commit; handed over; push failed | correct |
| `resetTented` | other target, nil runner, no broker | correct |
| `fabricSync`, `scopedValidate` | nil opener, `SkipGit`, commit error, nil state, nil batcher, zero begun | correct |

Tool calls:
1. `PlanReset`'s middle section, `recordedBatchesAfter` and the enum constants: the manifest held only diff hunks, not the unchanged code or the constant values.
2. `Describe`, `MissingCommitsClause`, the waiting and shell helpers and the gate's `fail` closure: these callees were not in the diff.
3. The `Rebaseline` loop tail, the outcome switch's default and the CLI reset setup: unchanged context around the hunks.
4. The digest status constants, `Brokered` and the rest of `fail`: one hop beyond the diff.

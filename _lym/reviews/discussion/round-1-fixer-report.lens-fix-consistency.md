```yaml
lens: fix-consistency
outcome: reported
```

Task: check, through the fix-consistency lens, whether the round-1 change set agrees with the sibling decisions, criteria and cross-references it touches.

**MEDIUM: D6 keeps tests that D4, D7 and the D4 criterion still remove or delete**
- Changed text: D6's landingshed bullet, "The existing tests that reach their wiring, in `finalize_gather_test.go`, `finalize_gate_test.go` and `verifygate_integration_test.go`, stay with the stand-ins they build on, as D4 keeps a removed stand-in for the tests that build on it."
- D4's third paragraph keeps a removed stand-in only for tests that "a kept standing-fake test builds on".
- The batch-gather and narrowed-gate tests are not LLM or GitHub standing fakes. `verifygate_integration_test.go` sets `ChangedPaths` and `MergeBase` git closures, which D4 removes.
- D7 deletes a test "when a row or a kept flow covers its rule". D6 now makes the batch and narrowing choices rows, so D7 deletes the very tests D6 says stay.
- The D4 criterion ("No test file of the touched packages declares a stand-in D4 removes, bar one a kept standing-fake test builds on") fails on these files.
- The D5 rig criterion allows no other builder "bar those of kept tier2 tests and standing fakes". `verifygate_integration_test.go`'s scratch-repo builder is neither.
- D11's new third case covers only stand-ins kept "for named standing-fake tests", so these tests' stand-in rows have no state to take.
- D6's wording "as D4 keeps…" claims a D4 rule that does not cover these tests. Neither D4's kept-for-tests list nor D7's keep rule was widened to match.

**LOW: D8's rationale still expects the cost finding the new D8 text rules out**
- Changed text: D8's new sentence, "That raise drops the package's cost baselines until the landing, so no cost finding is expected in those cards."
- The D8 rationale was left as it was: "so the gate judges a tier1 run against the tier2 baseline, and new flows may raise a cost finding."
- A flow-adding card now raises the package first, so the rationale's twin is stale.

**LOW: D2's queue bullet still lists "batch take" as moving**
- Changed text: D2's queue bullet now opens "the landing queue, where Finalize still decides it inline over reads: leader, batch take, …".
- The new line below it says `takeBatchEntries` "stays where it is".
- "Batch take" is that function's choice, so the list names a rule the next sentence keeps in place.
- The same holds for "late arrival" against `joiningRun`.

**LOW: D3's fabricengine list sits against the support log's rejected second pass**
- Changed text: D3's fabricengine bullet now lists about a dozen engine rule groups moving into `fabriccore`.
- The support log's Rejected alternatives is unchanged: "A full second pass over `fabricengine` and `fabriccore`: rejected; the model commits already took the method there."
- D1's rationale is unchanged too: "`fabricengine` and `fabriccore` took the method in the model commits."
- A reader now sees a large rule move under a rejection that says the method is already done there. Neither text says the rule moves are not that second pass.

**LOW: The support log's Turn 3 bullet and Review rounds section are stale**
- Changed text: the deleted Auto-mode assumption and the dropped batch flow.
- Turn 3's bullet is unchanged: "the batch flow lands two passing members, and liveness rests on `parentlock.ProcessAlive` … the assumption is recorded".
- "## Review rounds" still reads "_No rounds yet._" No round-1 entry records that the batch flow, the assumption and the gitrepo cap rejection were reversed.

No throwaway repositories were created.

I made no further tool calls; my context already held every file.

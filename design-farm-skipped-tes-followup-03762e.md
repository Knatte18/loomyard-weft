# Report the local rerun of farm-skipped tests apart from the farm record

`farm-skipped-tes-followup-03762e` · Task · enhancement, gate, farm · running · Code-Burler-Review

`lym gate report` folds the counts of the local rerun, which reruns the tests a farm call skipped for a missing host capability, into the farm call's record. So the added cost of that rerun, in tests and test binaries, cannot be read from the report. Run farm-skipped-tests-run-local had to state its Measure as a projection from one call's logs for this reason. Giving the rerun's tests run and test binaries started their own fields in the run record and report would let a later landing read that cost directly.

The arbiter of run farm-skipped-tests-run-local left this work outside the run when it ruled finding F3 of round 1 at Code-Bouncer: Accept the log-derived figure as the Measure. The fixer rewrites the Cost section of the landing summary to state it as a projection from call 1797452787313008557-815929. It names what that projection says: 19 more top-level tests in four packages, and two more test binaries (internal/proc and internal/reedengine), each built, vetted and run. It quotes the `lym gate report` counts the section already cites (45,030 passed, 163 skipped). It says the report folds the local rerun into the farm record, so no post-change reading can show the rerun separately.

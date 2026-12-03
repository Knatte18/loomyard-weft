# Tier0 table tests for the landing batch take and bisect rules

`landingshed-batch-rule-tests` · Task · enhancement, landing · running · Code-Burler-Review

## Seen (2026-12-03, broad-tests-loomcli's timing and its Code-Bouncer round 1, finding F3)

The landing batch's take and bisect rules in `internal/landingshed` (`takeBatch`, `batchMember.stands`, `bisectBatch`)
have no tier0 table tests and still mix reads with decisions.
broad-tests-loomcli deferred moving them out; the orch accepted the deferral and points here.

The judge rule is built: broad-tests-loomcli (`fdc4b4775`) split `memberMayLand` out of `judgeMember`,
with a tier0 table test of its causes in `finalize_batch_test.go`.
It also left no test that runs a batch in which only one member is left out,
to show that its cause alone does not stop the others landing.

## Idea

Move the take and bisect rules into pure functions in `internal/landingshed` and test them at tier0 with table rows.
Keep loomcli's batch as the one flow test.

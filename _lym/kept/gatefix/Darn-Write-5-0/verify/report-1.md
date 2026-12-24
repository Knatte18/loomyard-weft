The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/slack-only-answerable/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/sheddriver.TestGoDriver_HaltIdentityAndStores/a_stop_a_dead_driver_persisted_with_the_record_closed_opens_an_identity_of_its_own_before_the_step:
internal/sheddriver/stopidentity_test.go:576: hand-back notices = ["Run run-1 stopped; stop report /srv/lf/agpi/tmp/lym-1001/r4boe/TestGoDriver_HaltIdentityAndStoresa_stop_a_dead_driver_persiste4294739831/001/reports/report-1.md. Reason: the agent never became ready. Answer briefly, then continu...
internal/sheddriver/stopidentity_test.go:593: facts on the stop record = {Class:unnamed Settle:orch HaltsAtRow:3 Halt:Build/20261012T100000.000000000Z-3}; want class unnamed and settle operator

gate test: failed runs: tier1 (exit 1); the exit code is tier1's

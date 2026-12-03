# Flaky: shuttleengine concurrent sends beside a gated re-prompt

`flake-shuttle-concurrent-sends` · Task · bug, shuttle · running · Code-Burler-Review

## Seen (2026-12-03, landing gate of reed-button-and-broad-tests)

`internal/shuttleengine` `TestRun_Send_ConcurrentSendsTypeInSequence/a_send_beside_a_gated_re-prompt` failed, then passed on a second run of the same head.

## Idea

Find the timing the subtest depends on and make it deterministic.

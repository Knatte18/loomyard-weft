# DevServeKeepsItsOwnPortAndTheDevMarks fails when another process takes its port

`hubview-port-test-flake` · Task · bug, testkit · running · Code-Burler-Review

`TestRun/DevServeKeepsItsOwnPortAndTheDevMarks` in `internal/hubview` failed once in a lone gate of `07eeb1630` on Septim, 2026-12-25 12:01:43 +01:00.
A restarted server did not get its earlier port back.
The test frees that port and binds it again, so another process on the machine may have taken it in between.

Idea: make the test hold with a port that another process can take, without weakening what it proves about the restart.

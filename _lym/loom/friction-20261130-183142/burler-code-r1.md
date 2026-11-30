# Fixing code round 1 of gate-test-parallel-12

The decision record tells the run to apply `-parallel=12` itself with `lym config gate --set`,
and the review's blocking fix asks for the same, but the verb refuses a hub-wide write from a task session.
The fixer could only defer the one blocking finding to the parent.
A decision that hands a hub-wide config write to a run should instead name the orch as the one that applies it.

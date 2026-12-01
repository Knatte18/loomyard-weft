# Darn-Write stuck after gate attempts never admits lym drift amend

`darn-stuck-refuses-drift-amend` · Note · bug, darn, drift

Imported from [issue #349](https://github.com/Knatte18/loomyard/issues/349).

A darn run's Darn-Write gate failed on drift findings caused by a merged parent commit, not by the change. Dobby reported 'halted; child blocked at Darn-Write; gate did not pass after 3 attempts'. Within seconds lym loom status read state running, activity now Darn-Write, last 'Darn-Write -> stuck', and the writer was re-invoked. lym drift amend <slug> --entries <file> keeps refusing with 'Darn-Write is running, and amend is admitted only at its halt', also after lym batten pause <slug> from the beam (batten paused at Run-Shed, child still running at Darn-Write). The writer keeps re-running the gate with the same findings, so the parent has no window to amend: the drift amendment the halt asks for is unreachable. Expected: the stuck row stays blocked (or a batten pause holds it blocked) until the parent amends and resumes.
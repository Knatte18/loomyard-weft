# Tracing why the arbiter's circling verbs found no hold

The cause was invisible in every record a run keeps.
The in-flight marker is ephemeral and its writes are not logged, and the shuttle logs nothing when `Start` returns.
I could tell when the marker was written only by noticing that the driver trace for the arbiter has no `busy` session state, while every other role's trace has one.
Before that, I spent many reads ruling out path mismatches and removals.
A log line when the arbiter's marker is written, or when a shuttle start returns, would have shown it at once.

I also moved the shell with an early `cd` to the hub directory, so later `lym` and `go` calls needed `env -C`.

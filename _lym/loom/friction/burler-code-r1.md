# Fixing code review round 1 of the area grant list

`TestArea` skips on the farm host (Landlock ABI 3), so a green farm gate hid that its `PATH` assertion failed on this machine before any change to the code it covers: a tmux pane takes the `PATH` of the client that opens it, here the test's.
Only `--host local` showed it.

The local runs also waited long for a gate slot, and under that load `internal/areacli` went over its 60 s budget with every test passing.

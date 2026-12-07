# Farm gate answers green while a Landlock test is skipped on an older-ABI host

`farm-gate-capability-skips` · Note · bug, gate, farm

Imported from [issue #420](https://github.com/Knatte18/loomyard/issues/420).

## What happened

`lym gate test` on a farm host answered green while `TestArea` was skipped there, because the host has Landlock ABI 3.
The test's `PATH` assertion was failing on the originating machine, and had been before any change to the code it covers.
Only a run with `--host local` showed the failure.
The cause of that assertion failure was the test's own: a tmux pane takes the `PATH` of the client that opens it.

## Why it is abnormal

A gate that runs on a host unable to exercise a test reports the same green as one that ran it,
so the agent has no signal that coverage the local machine would give was lost.

## What to do

Have the gate report tests skipped for missing host capabilities, or route packages that need a newer Landlock ABI to a host that has it.

Provenance: task `area-shell-bashrc`, note `burler-code-r1.md`.

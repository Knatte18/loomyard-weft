# Measuring test times before and after a change

The planned timed runs did not pin a host, so `beam.gate_host: auto` sent two of three to the farm host,
and they had to be redone on this machine.
The writer's instructions for measurement calls could say that timed calls need `--host local`.

Measuring the before side by detaching HEAD in the task worktree stopped the dobby's catch-up push,
and with it scheduling in the whole hub, until the orch reported it.
Nothing warned of that when the calls were planned and granted.

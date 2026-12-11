# Cap the farm's CPU use on demand while the farm machine is in use

`farm-cpu-cap` · Note · enhancement, farm, gate

## Seen

The farm is the operator's Windows machine, running its server in WSL2.
When the operator uses that machine for heavy work of their own, such as a game,
gate runs on the farm take every hardware thread the VM has, and the machine slows down.
The levers today are all static and need a restart:
`gate.farm.slots` and `gate.farm.tier_parallel` take effect at the next `lym gate farm start` after a drain,
and `.wslconfig`'s `processors` needs `wsl --shutdown`.
Stopping the server works, since gate runs fall back to the machine the gate call runs on, but it is all or nothing.

## Idea

Let the operator cap the farm's CPU use on demand, without a restart, and lift the cap again:

- Run every farm run inside one cgroup of the server's, and set that cgroup's `cpu.max` to the cap.
  A cap inside the VM leaves the VM's other vCPUs idle, which hands that CPU back to the Windows host;
  a lower `nice` or `cpu.weight` alone would not, since Windows schedules the VM's vCPUs, not the processes inside it.
- A `lym` verb, run on the machine whose hubs call the farm or on the farm machine itself, sends the cap to the connected farm, for example as a share of its threads,
  and the farm's slot report shows the cap in force.
- A cap of zero pauses the farm: it refuses new leases and gate runs fall back to the calling machine, as a draining farm's do.

Open questions for the run's Discussion: whether the cap also lowers the slots offered or only the CPU each run gets,
and whether the cap holds across a server restart.

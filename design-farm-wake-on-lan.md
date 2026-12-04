# Wake a sleeping farm machine before a farm call falls back

`farm-wake-on-lan` · Note · feature, farm, gate

## Seen (2026-12-04, farm-connect-gap-fallback)

The loomyard hub's farm start log on Neve holds SSH starts to septim that failed with "No route to host".
The operator says septim may go into a sleep state, which would explain those failures.
A `--host farm` call then falls back to Neve.

## State (2026-12-04)

`farm-connect-gap-fallback` landed (`28433e9de`).
A call that asks for the farm now waits for a dial after a gate call started the farm's server over SSH less than `farmStartRetry` (one minute) ago and no farm has dialled since.
A start that fails leaves that wait to run out, and the call then falls back to Neve.
The change sends no wake packet.

## Idea

When an SSH start to a paired farm machine fails with no route to the host, send it a Wake-on-LAN packet and retry the start within a bounded wait.
The farm's MAC address is recorded when the machine is paired.
It waits on the operator enabling Wake-on-LAN on septim, or on keeping septim from sleeping instead.

# Exercise the Node distribution send to a farm that lacks it

`ts-farm-node-too-followup-f07ee1` · Note · enhancement, gate, farm

The ts-farm-node-toolchain trial ran a TypeScript hub's vitest tier on the farm, but the farm
already held Node v22.24.0, so the listener never sent a node-dist toolchain (no
"farmlisten: sending a farm this machine's toolchain distribution" line). Showing the send
takes a Node version the farm does not hold on the caller's PATH, or that version removed from the
farm's toolchain store. Either step falls outside that trial's bounds, so the run accepted the gap.

The arbiter of run ts-farm-node-toolchain left this work outside the run when it ruled finding F1 of round 1 at Code-Bouncer: Accept the gap. The node-dist send was not exercised because the farm already held v22.24.0, and the report already says so at lines 15 and 60. There is no wording change and no further farm run.

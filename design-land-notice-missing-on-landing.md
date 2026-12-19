# A landing notice waits for the batched dobby report instead of reaching the orch at once

`land-notice-missing-on-landing` · Task · bug, dobby, creel

Depends on: [`dobby-pass-wave-followup-a0c69b`](design-dobby-pass-wave-followup-a0c69b.md), [`lym-idle-process-memory`](design-lym-idle-process-memory.md)

## What happened

On 2026-12-19, `testtiming-redundancy-memory` landed as dea5cc256 at 19:06:56, with `land_notice: on`.
The orch got no mail of its own for it.
The line `testtiming-redundancy-memory: landed as dea5cc2561e9` came only as one of seven events in a `[dobby report]` batch, about 40 minutes later.
The orch was waiting for that landing to lift nine holds, so the runs stood still until the operator asked.

## Scope

A landing notice of a task with `land_notice` on reaches the orch as its own creel mail when the task lands, never only inside the batched report.
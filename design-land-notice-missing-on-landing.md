# A landing notice waits for the batched dobby report instead of reaching the orch at once

`land-notice-missing-on-landing` · Task · bug, dobby, creel

Depends on: [`dobby-pass-wave-followup-a0c69b`](design-dobby-pass-wave-followup-a0c69b.md)

## What happened

On 2026-12-19, `testtiming-redundancy-memory` landed as dea5cc256 at 19:06:56, with `land_notice: on`.
Its notice reached the orch only as one of seven events in a `[dobby report]` batch, about 40 minutes later.
The orch was waiting for that landing to lift nine holds.

## Cause

The shipped default `orch_wake_batched: "landing,lym-settle"` in `internal/dobbyengine/template.yaml` puts every landing in the batched report.
The loomyard hub now sets it to `lym-settle` in its own beam.yaml.

## Scope

A landing of a task with `land_notice` on wakes the orch at once in every hub:
take `landing` out of the shipped default, and make the role text and the key comment say that `land_notice` on means a wake.
# No landing notice reached the orch when a task landed

`land-notice-missing-on-landing` · Task · bug, dobby, creel · draft

Depends on: [`dobby-pass-wave-followup-a0c69b`](design-dobby-pass-wave-followup-a0c69b.md), [`lym-idle-process-memory`](design-lym-idle-process-memory.md)

## What happened

On 2026-12-19, `testtiming-redundancy-memory` landed as dea5cc256 at 19:06:56.
The prime beam config reads `land_notice: on`, and the task sets no `run_settings` override.
No landing notice reached `ly:orch`: no creel mail, no relay or autonomy forward.
The orch was waiting for it to lift nine holds, so they stood until the operator asked.
The board tidy line that came after reported 5 earlier landings and did not include this one.

## Find out

- Whether the dobby sent the notice and where it went, from its trace logs around 19:07.
- Whether the deploy that followed the landing (8f03d9513, a mid-deploy commit) dropped it.
- Fix the cause, so a landing with land_notice on always reaches the orch.
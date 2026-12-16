# Find every instruction lym states more than once, and plan one shared text for each

`one-instruction-per-job` · Task · research, stencil, orch, heddle, pattern · draft

Depends on: [`entry-type-rule-set`](design-entry-type-rule-set.md)

## Operator decision (2026-12-16)

Every instruction for one job exists once in lym, as one text shared by every agent and session that needs it.
Today the same job is often written in several stencils, orch role files, heddle files and skills, each in its own words, so readers drift apart. Triage was one case: the triage agent prompt, the autonomy module triage text and the orch triage role.

## Work

- Survey `contracts/stencils/`, `contracts/orchrole/`, `internal/heddleengine/` and the shipped skills for instructions that cover the same job in more than one place.
- For each, list the copies, where they differ, and who reads each.
- Propose for each one shared text, where it lives (a shipped file, never a skill body), and how each reader loads or renders it.
- Propose a PATTERN entry and a scan that keeps a job from being written twice again.
- Commit the report under `docs/research/`; the fixes are filed as tasks from it.

## Bounds

Read only; no code change and no gate or trial run beyond what its own recipe rows run.
Leave out the triage and entry-type texts that `entry-type-rule-set` merges, and the autonomy texts that `autonomy-full-module` redesigns, beyond noting them.
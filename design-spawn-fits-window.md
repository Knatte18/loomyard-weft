# Spawn an agent only when its expected usage fits the account window before the limit

`spawn-fits-window` · Task · feature, claude, shuttle · draft

Depends on: [`piecer-context-cap`](design-piecer-context-cap.md), [`orch-resume-skips-role-inject`](design-orch-resume-skips-role-inject.md)

## Seen (operator, 2026-12-05)

Account admission judges a fresh launch by the account's forecast burn (`35219cbd2`, `6b4f13be9`), not by what the agent about to start will use.
An agent admitted late in a five-hour or weekly window can meet the usage limit partway through its work, and its run stops mid-row.

## Idea

Judge every spawned agent, not each task: before a launch, estimate the usage of the row's agent from the usage records of earlier runs of that row, recipe and profile, and admit it on an account only when the account's window has room for that estimate before its limit.
When no account has room, the launch waits for room as a refused launch does today, so no agent starts work it cannot finish.
A row with too few earlier runs falls back to today's forecast.
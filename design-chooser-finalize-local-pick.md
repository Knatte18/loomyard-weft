# Machine choice keeps whole Finalize tier2 runs off the farm

`chooser-finalize-local-pick` · Task · bug, gate, farm

Depends on: [`finalize-tiers-off-farm`](design-finalize-tiers-off-farm.md)

## Seen (2026-12-04, Finalize verify on main)

Every whole `finalize` tier2 run went through `placeTier` (0.65–1.5 s between `wait_start` and `slots_held`, against 3–7 ms for a barred tier4) and `gateslot.ChooseMachine` placed it on Neve.
By the run records the farm's tier2 figure is about 7 s (Septim's targeted runs) against about 350 s here, so the pick should be the farm unless the farm's queue report showed a wait over five minutes.
That report was recorded nowhere, so the cause is unknown.

`finalize-tiers-off-farm` now writes each run's placement into its run record (`placement.choice`: both finishes, run times, waits, both queues) and logs it to the trace as `gate test: tier run placed`.

## Idea

- Read the `placement` of the next whole Finalize tier2 records that stayed local, and find what made the farm's finish the later one.
- Fix the chooser at that cause, with a `ChooseMachine` row for it.

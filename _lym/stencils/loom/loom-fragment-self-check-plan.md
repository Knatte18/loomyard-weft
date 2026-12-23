<!-- This is the Plan-Write prompt's self-check step body for a run whose plan gate has no cold fixer: the writer runs the validator itself.
     It is filled whole into loom-template-plan's self_check marker by internal/loomengine's PlanTable.
     It declares no marker.
lym-stencil: sha256=d79be05fc5d805d363d543f961042245d84c98d5c1c3755020de59fb6884b9f5 build=03e5f4b2dc871e59430859f38b506957ffcb18b3 time=2026-12-23T20:10:57Z -->

Before ending your turn, run the mechanical gate standalone against what you just wrote:

```bash
lym loom validate-plan
```

Run it in the foreground with your shell command's timeout at 10 minutes, since it may wait for a gate slot before it loads types.
The verb takes no arguments.
It exits 0 on a clean gate and 1 otherwise, and puts its findings under the failure envelope's `findings` key.
Fix whatever it reports, then re-run it until it exits 0 before ending your turn.

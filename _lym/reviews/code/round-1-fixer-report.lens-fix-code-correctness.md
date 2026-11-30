```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the F1/F2/F4 change set (commit fc9c65524).

**1. BLOCKING: guard steps in a `--copies` call still replay cached results**
- **Changed text:** `copies.go` `run.tier.TestCache = false`, plus "a --copies call … run with `-count=1`" in `gatecli/doc.go`, `gateslot/doc.go` and `template.yaml`.
- **Evidence:** `run.go` sets `copying := e.request.copies > 0 && !empty && !run.vetStep && !run.guardStep`. A guard step therefore gets `copiesRun = 0`, goes straight to `runTierCommands` and never reaches the line in `runTierCopies` that clears `TestCache`.
- **Concrete case:** a `--gate <key> --copies 2` call with a guard step on a `test_cache` tier gives that step `-skip=^tierN$`, so `go test` may answer `(cached)`. The listed tier's copies are correct.
- **Direction:** clear `TestCache`, or set `NoCarry` on a copy of the tier, wherever the request has `copies > 0`, not only inside `runTierCopies`.

**2. BLOCKING: guard steps in a `--no-carry` call still replay cached results**
- **Changed text:** `pool.go` `tier.TestCache && !tier.NoCarry`, plus the "--no-carry call … run with `-count=1`" sentences.
- **Evidence:** `request.noCarry` is folded into `tier.NoCarry` only in the `tiers` map of `planTierRuns` (`tiers.go:126`). `runGuard` (`run.go`) replaces the planned run with `guardStepRun(...)`, which takes a fresh `cfg.Tier(number)` (`tierrun.go:892`) and never applies `request.noCarry`. The planned guard run in `tiers.go` also reads `cfg.Tiers` directly.
- **Concrete case:** `--no-carry` with `--guards`, or with a key whose scope has a guard step, on a `test_cache` tier: `TierEnv` sees `NoCarry == false` and gives the cache key flag. This leaves F2's premise (a hardening call runs live) unresolved for guard steps.
- **Test gap:** the new integration subtest and the `pool_test` row drive no guard step, so both pass with this defect in place.

The other changed paths hold:
- `run` is passed to `runTierCopies` by value, so clearing `TestCache` stays local to that call.
- A `carry: false` tier gets `-count=1`.
- The vet step builds a tier without `TestCache`.
- Each of the three new integration cases would fail with its own covered line broken.

Outside the fix, noted only: watched or held tests add `-skip` to the command line (`tiers.go`, `watchSkipArgs`). I believe that overrides the `-skip=^tierN$` in GOFLAGS, so those runs would lose their per-tier cache key; I did not verify this.

Tool calls:
1. grep for `TierEnv`, `TestCache` and tier-run constructions: the context did not show all the callers.
2. `tiers.go` and `tierrun.go` spans: the guard and vet run constructions were not in context.
3. grep and span of `run.go` and `green.go` around `runGuard`: the guard execution path was not in context.
4. `run.go` copies span: how `copiesRun` is set for guard steps was not in context.

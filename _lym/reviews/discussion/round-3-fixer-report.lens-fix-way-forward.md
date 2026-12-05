```yaml
lens: fix-way-forward
outcome: reported
```

Lens: fix-way-forward — checking that each way forward the F20 fix added can be carried out and makes progress.

**[MEDIUM] `--host local` covers only calls someone types by hand**
- **Changed text:** the new last sentence of D6's Bound in `_lym/discussion/decision-record.md`: "So every python tier the farm runs fails until the tiers run on this machine, with `--host local` on the call."
- **Problem:** the flag exists. But it changes only the one call that carries it (`internal/gatecli/farmroute.go:27`: "the `lym gate test` flag … that replaces beam.gate_host for one call").
- **Why that is not enough:** the gate runs that lym starts by itself, such as landing gates and upkeep calls, keep `beam.gate_host`, which by default can send them to the farm (`internal/beamsetting/beamsetting.go:81-87`, `auto`). Those runs keep failing.
- **Fix:** the lasting way forward is setting `beam.gate_host: local` from the prime, or dropping python from the farm. `--host local` alone is not.

**[LOW] The failed tier never points to the way forward**
- **Changed text:** the same Bound sentences, which say the tier fails "and runs no rerun on this machine".
- **Problem:** a farm tier that fails this way only shows a failing `gate.build` exit. The failure report's header tells the reader to repeat the run on the farm (`internal/gatecli/failurereport.go:360`: "repeat it there with --host farm"). That leads back to the same failure and never names `--host local` or the Open risks bullet.
- **Fix:** have the Bound or `docs/python-hub.md` (D8) say how an operator recognises this failure, so they can find the way out.

**Checked and sound:**
- The operator's sooner observation: `shuttle.deny_python: false` set from the prime for one run. It is a hub-wide key the operator may write, and the step can be carried out.
- The tier1 farm acceptance row, which observes the fact. It stays, and it can be reached on a farm machine that has uv.

Tool calls beyond my context:
- One grep of `hostFlag` uses in `internal/gatecli` and of the `GateHost*` values in `internal/beamsetting/beamsetting.go`, to confirm `--host local` exists and how far it reaches. My context held only the constant's name and value.

I made no throwaway repositories.

```yaml
lens: fix-way-forward
outcome: reported
```

Task: check that every way forward the fix introduced can be carried out from the state it names and makes progress.

**Finding 1: MEDIUM. D6's `farmBar` case can't see the state it tests.**
- **Changed text:** D6, "A python-language hub whose listener holds none keeps its Python tier runs on this machine through a `farmBar` case naming that reason".
- **Problem:** `farmBar` runs in the gate call before placement, but only the listener knows whether it holds a python toolchain. D6 doesn't say how that fact reaches the call, so the case can't be built as written.
- **Evidence:**
  - `internal/gatecli/farm.go:139-144`: the listener's process resolves `toolchain` and keeps it local.
  - `internal/gatecli/farmroute.go:159`: `farmBar(cfg, run, e)` reads only the config, the run and the execution.
  - `internal/farmwire/runmessages.go:11-48`: neither `LeaseRequest` nor `LeaseAnswer` carries a toolchain or a "no toolchain" signal. The toolchain only enters `RunRequest` (`runmessages.go:101`), which the listener fills.
- **Way forward:** D6 should name the wire field or socket answer that carries "no python toolchain" from the listener to the call, or move the case to the listener, for example as a lease refusal that makes the call run locally.

**Finding 2: MEDIUM. The new Open risk names tests that can't observe the three facts.**
- **Changed text:** Open risks, "The tier0 toolchain test's recorded `.venv` and the tier1 farm test observe them first."
- **Problem with the tier0 test:** it resolves a fixture `.venv` and runs no interpreter. It can't show that a real managed CPython's `.venv` links below `uv python dir`, that a copied CPython or `.venv` runs, or that an offline install works.
- **Problem with the tier1 farm test:** its criterion skips only "when `uv` is not on PATH". The record's own Open risk says the machine it was written on has uv but no uv-managed CPython. There, D6 sends no toolchain and keeps the runs local, so the test neither skips nor reaches a farm run, and never observes the facts it is supposed to observe first.
- **Way forward:** drop the tier0 test from that sentence, and give the tier1 farm row a skip, or a provisioning step, for a machine with no uv-managed CPython.

Checked and fine:
- D3's missing or oversized JUnit file leads to "no verdict", then a local rerun. `farmRerunCause` turns `noVerdict` into a rerun (`internal/gatecli/farmroute.go`, "had no verdict on the farm"), so the rerun is reachable.
- D4's exit-4 failure and the `No test seam` way forward lead somewhere.
- D7's keep-local cases are decided before placement, as before.

Throwaway repositories created: none.

Tool calls:
- Grepped `farmroute.go` and `farmwire` for toolchain use, and located `farmBar`: my context lacked how the call side learns the listener's toolchain.
- Listed the `farmwire` message structs: my context lacked the set of messages between call, listener and farm.
- Read the `LeaseRequest` and `LeaseAnswer` fields: my context lacked whether a lease carries toolchain state back to the call.

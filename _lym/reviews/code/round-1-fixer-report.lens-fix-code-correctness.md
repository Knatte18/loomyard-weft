```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the fix changed (`foldCPU`, `confirmed`, `Update-LinuxCpus`, the second CPU reading in `runCommands`, the new test rows).

no findings

Traced:
- `foldCPU`: not-found, recounted, lowered with and without a count, and kept-without-count all store the right count. The second new row fails with the old logic, as the red check showed.
- `confirmed`: the loaded CPU rise now reaches `lone`, `checkCosts` notices it and leaves it out of the "came in within it" line, and `repeated` is true for the rises that remain.
- `Update-LinuxCpus`: a null `held` becomes `''`, which differs from a null `linux` and `tried`, gives a count of 0 and lifts the hold once. `''` is falsy at feed exit. I read this only, since no PowerShell run is possible here.
- `runCommands`: a failed reading on either side keeps the good one.

Outside my lens: the doc comment of `checkCosts` in `internal/gatecli/ratchet.go` still says a CPU time repeated on a loaded host is kept as unconfirmed, without the beside-count exception that F3 adds.

Tool calls made: none.

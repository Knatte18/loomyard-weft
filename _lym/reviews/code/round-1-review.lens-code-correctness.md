```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function and branch the diff adds or changes on concrete inputs.

**Cases run**

- `gateslot.ChooseMachine`, pinned path:
  - Pinned farm, `Farm` nil: the early return gives `MachineLocal`, so a pinned run with no farm waits locally. Correct.
  - Pinned farm, farm present, local finish 100s against farm 160s, `Waiting` farm: `pickMachine` would answer local, and the pin overrides it to farm. The finishes and `FarmRunTime` are still computed. Correct.
  - `Pinned` `MachineNone`: behaves exactly as before. Correct.
- `weighMachines` with `placeOn` farm:
  - Before the wait, an unreadable pool returns farm, the same as before. Correct.
  - `farmUp` false sets `Farm` nil, and the run goes local. Correct.
  - A farm that redials while the run waits on it keeps `farmUp`, so the run stays on the farm. That wait is bounded by the existing redial logic. Correct.
- `placeTier` under farm when the farm comes back after a local wait: the pinned choice moves the wait back to the farm, as designed. `moveLine` then prints "expected to finish it in &lt;FarmFinish&gt; instead of &lt;LocalFinish&gt;", which can claim a longer finish as the reason for the move. Cosmetic only, see finding 1.
- `farmRoute`:
  - `placeOn` local gives false. Correct.
  - `placeOn` farm or empty leaves today's conditions in charge. Correct.
- `runTest`: `placeOn` is set only while the farm is on. Under local the listener is not started. With the farm off, `placeOn` stays empty and `farmRoute` is already false. Correct.
- `gateHost`:
  - With `--host` given, it returns the flag value, and `flagShapeRefusal` has already validated it. Correct.
  - When the lookup fails (unreadable board, refused value, `ParentOf` error), it prints the cause with a way forward and returns auto. The error is reported, not swallowed. Correct.
- `lookupGateHost`:
  - Prime worktree: the slug becomes empty and the prime-only chain is used. Correct.
  - Slug the board lacks: the walk goes through `parentOfChain`. Correct.
  - `PrimeWithoutGit` error: propagated. Correct.
  - Matches the slug normalisation in `autonomyWithRefusal`.
- `flagShapeRefusal`:
  - `--host septim` is refused with the values and a way forward.
  - `--host ""` is read as no flag.
  - It runs in both the detached path (`detachfront.go:261`) and `--wait`. Correct.
- `testRequest.words`: when the host is set, it adds `--host=&lt;v&gt;`. The runner re-parses the words through the same cobra tree (`detachrun.go:375`), so the flag survives the detach and is part of the call key. Correct.
- `checkTaskSetting` with `GateHostKey`:
  - "farm" is accepted.
  - "septim" is refused, naming the allowed values.
  - A non-string value such as `gate_host: 1` takes the existing non-text path the other enum keys share. Correct.
- `LookupGateHost` with nothing set: the template supplies "auto". Correct.

**Findings**

1. **LOW**, class `design`, at `internal/gatecli/farmchoice.go` `moveLine`, reached from `placeTier`'s move branch (`farmchoice.go` around line 104). When a farm-pinned run moves from this machine back to a returned farm, the line reads "moves its wait from this machine to the farm …, which is expected to finish it in &lt;FarmFinish&gt; instead of &lt;LocalFinish&gt;". The pin moved it, not a faster finish. When FarmFinish is the larger figure, the printed reason is wrong. Evidence: `moveLine` in `farmchoice.go` always frames a move as an expected-finish gain, while `ChooseMachine` (`chooser.go`, the `p.Pinned != MachineNone` override) moves pinned runs whatever the finishes.

I found no other correctness defects.

Tool calls:
- Searched `internal/gatecli/detach*.go` for how the detached runner parses call words, to confirm that `--host` survives the detach. My context did not include the runner's parse site.

I created no throwaway repositories.

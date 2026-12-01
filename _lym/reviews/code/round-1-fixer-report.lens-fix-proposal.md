```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out as proposed (F1–F14), looking for concrete cases where a proposal is wrong or breaks something.

**No findings.**

Cases I built and rejected:
- **F2, new server never opens its handoff socket.** The draining-mode loop in `handOff` has no attempt bound and would retry until `ctx` ends. The old `awaitLock` also blocked for the new server's whole life, so this is not a regression. A send error in draining mode only `continue`s, so a refused or missing socket just retries at the current wait.
- **F2, waiter's version differs from the new server's.** The new server answers `Draining` again and the loop doubles its wait toward `handoffDrainCeiling`. That is the intended behaviour.
- **F2, same-version waiter against a draining server.** It gets the `join` refusal and returns the error, which is what F9 now pins.
- **F10, `s.loops.Go` after `mu` is released.** `drain` runs only from `takeHandoff`, on the `serveHandoffs` goroutine, which is itself counted in `s.loops`. The counter is therefore above zero, so the call cannot race `loops.Wait`.
- **F10, two concurrent drains.** The second returns early after `draining` is set, and the first goes on to call `sched.drain()`. The early answer `Draining` is harmless because `join` already refuses on the flag.
- **F14, handed pairing now differs from the held one.** The handed pairing replaced the identical one in the test. The `replace` path stays covered, and the red-check broke `dialer.replace` and the test failed.
- **F11, shell-script installed server.** It ignores the probe arguments and prints the wrong version. The script's `[ "$printed" = "$version" ]` check is the only thing that fails, and the red-check confirmed it.
- **F1, `fetch_template` quoting.** `quote(".fetch-XXXXXX")` yields a plain shell word that `mktemp "$dir/$fetch_template"` expands correctly. The start-script tests and `requireInstalled`'s glob pass.
- **F3 and F4, doc text.** Both match `startScriptRun`, `answerHandoff` and `serveBootstrap` as shown in context.
- **F5, PATTERN bullet.** It matches the 1 s base from `handoffRetry` and the 8 s `handoffDrainCeiling`.

Further tool calls: none. My context already held every changed file and the gate and red-check results.

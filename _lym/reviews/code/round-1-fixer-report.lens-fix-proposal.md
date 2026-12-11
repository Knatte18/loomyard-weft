```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I challenged each proposal the fixer carried out (F1, F2, F3, F4 and F6, plus F5's content) by building a case where it would be wrong.

no findings

- **F1:** Writing the key in full as `gate.farm.ssh` is correct. Nothing else in the file depends on the short form.
- **F2:** Under `direct`, `pickListenAddress` keeps a written `127.0.0.1` host. `farmCandidates` then returns that address as the one candidate, so the premise holds. After `--unset farm.listen` the fallback host is the wildcard, so "serves every interface" is true. `--listen` replaces the written host, so the second way forward also works. I found no case where the new doc line is wrong.
- **F3:** The `warnUnknownKeys` doc says the machine layer refuses a unit the template lacks. After a revert, a machine-layer `farm.transport` fails every load, so `one-way` is right. `lym loom validate-description` returned ok.
- **F4:** `farmStatusOf` (`internal/gatecli/farm.go:446-451`) adds `forward` only when the listener is `live` and the record has a forward. It holds `destination`, `up`, and `cause` only when the cause is non-empty. The new help line names exactly those three.
- **F5:** The entry matches `keepForward`:
  - the wait resets to one second after a session whose forward held;
  - it doubles to `farmwire.RedialBackoffCeiling` (30s) while none holds;
  - it gives up after `forwardAttempts`;
  - nothing wakes it while the scanner blocks on a session that holds.
- **F6:** `WaitDelay` also starts when ssh exits on its own, so stderr held by a ControlPersist master or a ProxyCommand is cut after 5s in both the context-cancel path and the natural-exit path. One effect: if ssh exits 0 with stderr still held, the cause reads `exec: WaitDelay expired before I/O complete` instead of "it exited". The listener used to hang in that case, so this is no regression.

Tool calls:
- grep of `farmStatusOf` in `internal/gatecli/farm.go`: my context had only the help text, not the fields the status object adds.
- `exec.go` lines 860-880: my context did not show how `WaitDelay` sets the error once it closes the pipes.

I created no throwaway repositories.

```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the F1 and F2 fix code.

no findings

What I traced:

- **F1, `isOrchStrand` and `orchCase`:**
  - An own prime or beam orch gives `OrchRanPause`.
  - A foreign `own:b:orch` falls through to the watcher check.
  - An empty or external caller does not parse and falls through, as before.
  - A hub with no recorded shortname gives `""`, which matches no parsed strand name.
  - `orchCase` is the only caller of the changed signature.
  - `HubDeps` is the only production constructor of `Deps` that reaches `orchCase`. The other literal, in the `hibernateengine` test, only calls `Lift`.
  - The new table row ran and failed with the comparison broken.
- **F2, `refuseCaller`:**
  - A failed chain read with a permitting sandbox returns nil.
  - A failed chain read with a sandbox that says no, or that errors, returns the read refusal.
  - A successful chain read with a sandbox error returns the sandbox-cause message, as before.
  - Agent calls and empty-slug calls never run the chain read, so `readErr` stays nil.

Outside my lens: in `internal/tendercli/doc.go`, "A failure to settle whether this hub is such a sandbox refuses the call, naming the cause" does not cover the both-fail case, where the chain-read cause is named instead.

Tool calls: none.

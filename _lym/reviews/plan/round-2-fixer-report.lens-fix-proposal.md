```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals for F16, F17 and F18 that the fixer carried out, looking for a case where a proposal is wrong or breaks something elsewhere in the plan.

no findings

- **F16 (pass rule):**
  - Card 13's acceptance test still holds. Its first candidate refuses the dial, so the pass moves to the next candidate, and the redial after the loss still has only the 1 s floor (13-farmlisten-listener.md:57-59).
  - Card 15's wrong-token row (15-gate-farm-listen.md:63) has one candidate, so the pass ends with no completed handshake and backs off, as it did before.
  - The existing row at card 11:61 ("answers with another token makes the next wait 2 s, as a failed pass") agrees with the new rule.
  - In the new rows the floor applies only after a completed connection is lost, so "records no wait" and "1 s then 2 s" match the stated rules.
  - One cost the proposal accepts: a candidate that accepts and stays silent holds the pass for `Timing.Silence` before the next candidate. This is bounded, so it is not a defect.
- **F17 (card 7):** `runTier` still calls `runTierChecked` after `untrackedBeforeRun` (internal/gatecli/tierrun.go:82-85). The empty-scope branch therefore keeps a production caller and still gets the stray check. Bypassing the seam is harmless because that run executes no command.
- **F18 (allowlist entry):** The guard uses RTA (`rta.Analyze`, cmd/lym/testonlycode_linux_test.go:142). No card calls `Register` or converts `Mux` to an interface, so `internal/farmwire.Mux.Register` stays unreachable and the entry matches. The `&lt;directory&gt;.&lt;Type&gt;.&lt;Method&gt;` key form matches the var's documented format. Whether anything else reaches `Register` stays unverified until the code exists, as the review says.

Tool calls:
1. Grepped cards 12, 13, 15 and the overview for backoff and failed-proof text, plus card 13 for `Mux`/`Serve`. My context did not hold the sibling cards that depend on the pass rule.
2. Read `internal/gatecli/tierrun.go:70-130` and the guard's analysis loop. My context lacked `runTier`'s body and the guard's reachability method.

```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens on the research report and index entry diff.

**Per change, the set found:**

- **New index entry `docs/research/README.md:297-298`.**
  - Read or asserted by `cmd/lym/researchpreamble_test.go`, which checks the entry shape, the outcome line and whether it agrees with the report's status. Covered: the entry is `- [name](path)`, its outcome opens `open;`, and the preamble's status is `open`. The test is tier 0 and the diff leaves it unchanged.
  - The rules in `docs/research/README.md:11-40` and `pattern/PATTERN-research-preamble.md`. Covered for shape. The entry is appended last in the gate section, which runs in date order.
  - The slug `farm-probe-wsl-only-on-wsl` exists on the board. Covered.
  - The outcome names the hub-less approve and the missing pairing-code prompt as faults not acted on. Not covered: see finding 1.
- **New report `docs/research/peer-machines-live-trial.md`.**
  - Preamble fields date, commit, by, status and outcome, with no extra field. Covered.
  - The report's statements about lym's behaviour against the repository doc that defines that behaviour, `docs/gate-farm.md`. Not covered: findings 1 to 3.
  - The quoted refusal texts agree with the code: `lymnet/farmlisten/state.go:169` (the "since" form), `lymnet/farmserve/peers.go:98`, `lymnet/farmlisten/deploy.go:459`.
  - The revoke note paraphrases `internal/peercli/verbs.go:424`.
  - `default_slots` and `threads` agree with `lymnet/farmserve/serve.go:155` and `threadsPerSlot = 8` at serve.go:30.
  - No other doc names the trial as pending, so nothing else goes stale.
- **Commit `28b0a764a` message.** It carries no trailers and names none of the tooling. No declared PATTERN changes exist. Covered.

**Findings**

1. **BLOCKING · design** — `docs/research/peer-machines-live-trial.md:48-53`, with the index outcome at `docs/research/README.md:298`.
   - Summary: faults 1 and 2 report behaviour the repository documents and the code implements as faults, and the report's explanation ("Septim's through tailnet discovery with no offer token") contradicts the code.
   - An approve with no token and no pending offer, for a peer that is already approved, is the documented change of hubs and slots. It takes no hub without `--hubs` and sets `--slots` to 1 without it (`docs/gate-farm.md:193-196`, `docs/gate-farm.md:394`; `internal/peercli/verbs.go:290`, `verbs.go:318-321`).
   - Approving through discovery is `approvePending`. It always shows the pairing code and asks for a yes (`internal/peercli/approve.go:35`, `approve.go:100`), and it adds `pairing_code` to the result (`approve.go:118`).
   - The output the report prints in step 2 (`peer-machines-live-trial.md:81-83`) has no `pairing_code`, so both approvals went through the path for an already-approved peer, not through discovery.
   - The index carries both items as open faults.

2. **MEDIUM · consistency** — `docs/research/peer-machines-live-trial.md:44`.
   - Summary: the report says sshd's drop-in held "on both machines", but only a farm-user machine writes a drop-in.
   - Evidence: `lymnet/peerengine/doc.go:58-59` (the drop-in's Match User block for the farm user) and `lymnet/peerengine/start.go:19` (the drop-in's Port line).
   - Neve runs in own-user mode on port 22 (report line 68), so it has no drop-in.

3. **LOW · consistency** — `docs/research/peer-machines-live-trial.md:53`.
   - Summary: "Septim's offer token named no host" is placed under a fault, but it is the documented shape of a WSL token.
   - Evidence: `docs/gate-farm.md:183` says a WSL distribution's token names a login user and port and no host, which discovery fills in. `lymnet/peerengine/offer.go:178-184` (`WithHost`) does that.

I created no throwaway repositories.

Tool calls:
1. grep of docs for references to the trial, and of `researchpreamble_test.go` for what it checks: whether another doc names the trial and what the test asserts. My context had neither.
2. grep for docs that name `lym peer`: to find the doc that describes the approve and revoke behaviour.
3. grep of `docs/gate-farm.md` for pairing code and `--hubs`: the documented approve behaviour, which my context lacked.
4. Read of `docs/gate-farm.md:160-200` and `docs/gate-farm.md:388-396`: the exact documented rules for approve, re-approve and the offer token.

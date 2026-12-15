```yaml
lens: interactions
outcome: reported
```

Task: interactions-lens review of the lym-peer-mesh decision record, round 2.

**Pairs checked**
- D1 revoke × D4 policy file (farm-user): held. The forced command and each lease reread the policy file, which the `lym peer` verbs write.
- D1 approve × D4 farm-user serving start × D5 peer setup script: held. Serving starts only after the script has run since the approval.
- D1 live-link rule (machine names) × D3 `gate.farm.ssh` as the first peer (an SSH destination): **broken**, F-I1.
- D3 carry-over × D5 per-peer key: held. After both approvals the sender logs in with its D1 key.
- D4 own-user policy file = D1 record: held.
- D4 slot cap reported in the queue × D7 `auto` / `farm-first` choice: held.
- D4 `serve off`, and a revoke on the serving side only, × D7 keep-off wait rule: **broken**, F-I2.
- D5 two setup scripts (the sender's and the peer setup script) × D5's "no local forward" bound: **broken**, F-I3.
- D5 relay checks × D3 switch and peer list: held.
- D5 relay × D1 revoke on the sender: held. The line goes, and the sender offers no lease to a peer its record no longer approves.
- D2 serving mode in the token × D4 `serve on --own-user` × D5 relay line: held. A new offer is named as the way forward.
- D6 own-user server start × D4 `serve on --own-user` / `serve off`: held.
- D6 own-user release install × D9 releases both ways: held. Same lock, Update refused.
- D9 farm-user operator `lym` by hand × D4 policy file written by the operator's `lym`: held. The version skew falls under PATTERN-tolerant-records.
- D1 granting-verb refusals × D3 "keys set by operator or hub orch" × D7 keep-off: held.
- D7 keep-off × D3 switch, `beam.gate_host: local`, `RunBar`: held. All are stated.
- D8 status record × D4 policy directory ownership × D6 masks (farm-user mode): **gap**, F-I4.
- Acceptance D1/D3/D4 × D3 carry-over: depends on F-I1, so it is broken with it.
- Acceptance D7 × D7 wait/fail rule: held. Rows are not required per case.
- Constraint: placement in `farmcore` × D7 grace facts from `farmlisten`: held, since they can enter as a fact.
- Constraint: declared PATTERN-gate-farm text × D3 carry-over: held.

**Findings**

**F-I1 — BLOCKING, design. `_lym/discussion/decision-record.md:70` (D3) against D1 `:31` and acceptance `:252`.**
- Summary: D3 makes the machine that `gate.farm.ssh` reaches "the first entry of the hub's peers", and has it take runs once D1's approvals hold. But D1's live-link rule and `gate.farm.peers` key on machine names, while `gate.farm.ssh` holds only an SSH destination. The record's own rejected alternative says "the farm-machine record holds no machine name offline" (`support-log.md:88`). Nothing maps that destination to a D1 peer entry, so neither the sender's approval check nor its per-peer key lookup can find Septim. The acceptance row "then on that farm" has no mechanism behind it.
- Fix: state in D3 how the sender resolves `gate.farm.ssh` to a D1 record entry. For example: the D1 entry whose offer's SSH destination matches it, refusing with a way forward when none or several match. Or have the operator name the machine in `gate.farm.peers` and drop the "counts as the first entry" clause.
- Evidence: `decision-record.md:70-71`, `:27-32`; `support-log.md:88`.

**F-I2 — BLOCKING, design. `_lym/discussion/decision-record.md:171-172` (D7) against D4 `:89` and D1 `:33`.**
- Summary: D7 has a kept-off run wait for a free slot on a connected listed peer, and fail only when no listed peer is connected or expected. Two cases leave a peer connected that will never take the lease:
  - D4's `lym peer serve off` stops new leases, but the record never says the server disconnects or reports zero slots.
  - A revoke on the serving side alone leaves the sender's own record approving the peer. That peer's already-started server stays dialled in and refuses every lease, because the policy is reread per lease.
- In both cases the run waits with no end and no way forward named. `farm` mode waits the same way.
- Fix: state in D4 that a server with serving off, or one refusing a peer, reports no slot for that peer (or closes its connection), and in D7 that such a peer counts as unable to take the run. That way a kept-off run fails with its way forward when no other listed peer can take it.
- Evidence: `decision-record.md:89`, `:91`, `:33`, `:171-172`.

**F-I3 — BLOCKING, design. `_lym/discussion/decision-record.md:106-109` (D5).**
- Summary: D5 has the serving machine's peer setup script set the farm user's sshd to `AllowTcpForwarding remote`, so a login opens no local forward. It also says the sender's farm setup script "keeps its other steps".
- Today that script's sshd step rewrites `/etc/ssh/sshd_config.d/10-lymfarm.conf` whole with `printf ... >` (`internal/gatecli/farmssh.go:266`). A rerun on the farm machine, for example to add a hub's packages, therefore drops the forwarding restriction if it lives there, or leaves the two scripts disputing one file.
- The key line is `restrict,port-forwarding`, so with that setting gone every peer login may open local forwards to the farm machine's loopback services. D5's Bound "a farm-user login gets back only the remote forward its transport uses" then breaks.
- Fix: state in D5 which script owns the farm user's sshd settings, and that the sender's script no longer writes any sshd setting or `authorized_keys` permission step. Alternatively, put the restriction on the key line itself, with `permitlisten` in place of a blanket `port-forwarding`, so no sshd setting carries the bound.
- Evidence: `decision-record.md:106-109`, `:129`; `internal/gatecli/farmssh.go:266`, `:298`.

**F-I4 — MEDIUM, design. `_lym/discussion/decision-record.md:185` (D8) against D4 `:92-93`.**
- Summary: D8's status record is written by the server, which in farm-user mode runs as the farm user. The record must lie outside the install dir and RAM root and be readable by the operator.
- The only directory the record has a setup step make outside those roots is D4's policy directory, which the farm user "may read ... and write neither". No decision names a directory the farm user can write that the operator can read and every runner masks.
- Fix: name in D8 the status record's directory through `lymdirs`, its owner and mode, and the peer setup script step that makes it, for farm-user and own-user mode alike.
- Evidence: `decision-record.md:184-185`, `:92-93`, `:107`.

Tool calls: none; the inherited context held everything this lens needed. No throwaway repository was created.

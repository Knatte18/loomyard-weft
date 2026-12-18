```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision on one concrete case, end to end, using the data each step actually receives.

**Walkthrough list**
- **D1 (post).** Case: machine neve has no Slack, `ly:orch` posts to `osl::zz:orch`, and the meeting record shows osl linked and mail-taking. `postMachine` gets the names, parses the address, checks the sender is an orch and the receiver is an orch. `SendReady` reads `SlackGeometry` (paths only), so `hasButton(prime)` is true, then the meeting is read and the post passes. It is journaled and `PeerMail.Outbound` hands it to the link. **Purpose met.**
- **D1 (reply).** Case: a letter from `osl::zz:orch` delivered through `DeliverMachine`, so `SendingMachine` is osl. `replyAcrossMachinesLocked` hands the gate `original.SendingMachine` and the reply passes. **Purpose met.**
- **D1 acceptance rows.** Case: an implementation whose gate ignores the machine argument and opens on any linked, mail-taking meeting. Both the `TestCreelCLI` row and the `TestSlackBridge` rows still pass. **Purpose (the bound "only for a machine the record shows linked") is not checked.** See W1.
- **D2, meeting state none.** Case: osl is already approved here, and this machine is WSL or runs no discovery, so there is no meeting. The refusal names `lym peer approve` on both machines, a step already taken. The orch that gets the refusal is also denied `lym peer approve` by shellguard's peer-grant row. **Purpose not met.** See W2.
- **D2, approved but not linked.** Case: both sides approve, and this machine's peer service was stopped cleanly, so `dropLink` wrote `linked: false`. D2 sends the sender to start the service on the other machine ("there") and names no step for this machine. **Purpose not met.** See W3.
- **D2, linked but not taking mail.** `Mail = d.Mail != nil &amp;&amp; theirs.Mail` records one combined flag, so "update lym on whichever machine…" names no side the operator can tell apart. Folded into W3.
- **D3.** Case: the relay's handover and the gate both read osl from one record. **Purpose met.**
- **D4, link dropped cleanly.** Case: osl shut down cleanly, `dropLink` recorded `linked: false`, and the message comes back `bridge-unsettled`. Step 1 (`lym peer join`) says running. Step 2 (`lym peer list`) shows not linked. D4 names a next step only "when it is" linked. **Purpose not met.** See W4.
- **D4, stale record after a crash.** Case: neve's peer service was OOM-killed, osl is off, and the record still says linked. Step 1 restarts the service or reports it running, but the record stays stale because osl is never met. Step 2 shows linked and mail. Step 3 has the sending orch "ask the operator of the receiving machine", with no Slack and a link that does not deliver. **Purpose met only out of band.** See W5.
- **D4, step 1 on a machine with no usable units.** `lym peer join` spawns a service and reports `started` whether or not one was already running. In the branch where the unit is loaded but inactive, it calls `filelock.TryAcquire` on the lock, which is the probe D1 rejects. **Purpose (check that the service runs) not met.** See W6.
- **D5.** Case: the help for `lym creel post` and the field comment of `Options.Bridge`. `daemonOptions` wires `newSlackBridge` into every daemon, so the new wording is true. **Purpose met.**

**Findings**

- **W1 — MEDIUM, consistency, `_lym/discussion/decision-record.md:152` (and `:150`).**
  - Summary: the rows on post and reply never fail for a gate that ignores the machine it is handed. The negative row is "the same post with no such meeting", which an empty record satisfies. The reply row has no negative counterpart, so a reply that skips the gate also passes.
  - Fix: the negative rows keep a linked, mail-taking meeting for another machine, and the reply row gets a refused twin.
  - Evidence: `internal/creelcli/cli_test.go:2251-2280` and `:422-424`.
- **W2 — MEDIUM, design, `_lym/discussion/decision-record.md:60-62`.**
  - Summary: D2 hands the orch that receives the refusal a `lym peer approve` step. Shellguard's peer-grant row denies that verb to every agent, the orch included. D2 also names it in the no-meeting state when this machine already approves the peer and simply runs no discovery.
  - Fix: word it as the operator's step at a terminal, as `joinApprovals` does. In the no-meeting state, name `lym peer start` here or the token flow, as `joinLacks` does.
  - Evidence: `internal/shellguard/rows.go:396-414` and `:825-832`; `internal/peercli/join.go:93-127`.
- **W3 — LOW, design, `_lym/discussion/decision-record.md:61-65`.**
  - Summary: in the approved-but-not-linked state D2 names only "there". A peer service stopped cleanly on this machine also leaves `linked: false` through `dropLink`. In the linked-but-not-taking-mail state, the combined `Mail` flag does not say which side to update.
  - Fix: name the start of this machine's peer service too, and drop "whichever" or name how to tell the side apart.
  - Evidence: `lymnet/peerservice/link.go:172-173` and `:220-234`.
- **W4 — MEDIUM, design, `_lym/discussion/decision-record.md:84-86`.**
  - Summary: after a clean link drop, D4's second check shows not linked, and D4 names no step for that outcome.
  - Fix: when `lym peer list` shows the link not linked or not taking mail, name D2's step for that meeting state.
  - Evidence: `lymnet/peerservice/link.go:220-234`.
- **W5 — LOW, design, `_lym/discussion/decision-record.md:86`.**
  - Summary: step 3 has the sending orch reach the receiving machine's operator with no route. On a machine without Slack, the only route is the creel machine mail that just failed, which `join`'s `ask_there` also suggests.
  - Fix: address step 3 to this machine's operator, who reaches the other machine's operator out of band.
  - Evidence: `internal/peercli/join.go:84-86`.
- **W6 — LOW, consistency, `_lym/discussion/decision-record.md:84`.**
  - Summary: `lym peer join` cannot show that the service runs. With units unusable it spawns one and always prints `started`. With the unit loaded but inactive it takes the peer service's lock through `TryAcquire`, the disturbance D1's Bound cites as its reason not to probe.
  - Fix: name a check that reports liveness without starting a service or taking the lock, or drop D1's lock reasoning and accept the probe join already makes.
  - Evidence: `internal/peercli/join.go:60-73`; `lymnet/farmserve/unitstarts.go:102-133`.

**Tool calls**
- Grep of `decision-record.md` for line numbers: my context held the record's text without line numbers, which the finding locations need.

No throwaway repository was created.

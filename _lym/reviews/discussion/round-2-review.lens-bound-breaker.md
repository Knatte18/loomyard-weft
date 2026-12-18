```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens. I tried to break each claim and bound in the decision record.

**Claims attacked**
1. D1 Bound, "every other check of a post across machines still runs": held. Address parse, `requireOrchSender`, the line cap and `spendSlackBudget` all run before or beside `SendReady` (`crossmachine.go:108-127`, `crossmachine.go:195-214`).
2. D1 Bound, "the relay's own checks still govern" after the handover: held. `sendOne` checks the button, then `lym approve` (`bridgeout.go:241-258`).
3. D1 Bound, "a liveness probe of the peer service would need its lock": broken (F1).
4. D1 and Constraint, "a meeting is linked only when both sides approve": broken for a short window (F7).
5. D1, "a record that does not read counts as no link": held. `ReadMeetings` returns the error, and the record's shared lock is not the service lock (`records.go:42`, `meeting.go:46`).
6. Constraint, "`DeliverMachine` calls only `Names`": held. The one bridge call on that path is `machineinbound.go:74`.
7. Constraint, the tented budget counts a post on either route: held. `spendSlackBudget` runs before the route is known (`crossmachine.go:125`).
8. Constraint, the relay "posts nothing the Slack route would refuse": held for the button and approval checks. Without a Slack setup the relay does not run.
9. Constraint, "a record left by an older version" reads as no mail: held. `Mail` is omitempty, so it reads false (`meeting.go:29`).
10. D2, way forward for "no meeting": broken (F5).
11. D2, way forward for "approved but not linked, such as a peer that is off": broken (F4).
12. D2, `lym peer approve &lt;machine&gt;` "here" as the sender's step: broken (F6).
13. D4, "check with `lym peer join &lt;machine&gt;` that this machine's peer service runs": broken (F2).
14. D4, the order promise that the first check comes before the other two: broken (F3).
15. D4 Rationale, the link offers the letter again until the hour while `Deliver` errors: held (`peermail.go:126-163`).
16. Criteria, the D1 rows "fail when the gate ignores the machine": broken (F8).

**Findings**

- **F1, MEDIUM, design, D1 Bound** (the liveness-probe sentence). The reason D1 gives for accepting the stale record without limit is false.
  - A unit-run service is read as live from its unit state, with no lock: `UnitStarts.PeerService` returns `Running` on `state.Active` (`lymnet/farmserve/unitstarts.go:107-114`).
  - Only a service running outside its unit needs `filelock.TryAcquire` (`unitstarts.go:122`).
  - D4's own first step, `lym peer join`, reaches that same `TryAcquire` through `UnitStarts.PeerService` (`internal/peercli/join.go:66`). That is the disturbance D1 says it avoids.

- **F2, MEDIUM, design, D4 way forward, first step.** `lym peer join` does not show whether this machine's peer service runs.
  - On a machine where units cannot be used it starts a service and reports `started`, never `running` (`unitstarts.go:110-111`, `join.go:70-73`).
  - With `record.PeerService` false it reports `not started` without checking, even if a service runs outside it (`join.go:60-75`).
  - It refuses inside a tent, and its way forward there is "have the orch run it" (`join.go:30-32`). That loops back when the orch is the tented sender.

- **F3, LOW, design, D4 ("so the first check comes before the other two").**
  - Counterexample: this machine's service is killed while linked, and the peer then stays off.
  - Step 1 (`join`) restarts the service, but nothing rewrites the record. `link` and `dropLink` are its only writers, and `Discovery.Run` resets nothing (`link.go:153-191`, `link.go:221-234`, `discovery.go:156`).
  - Step 2 (`lym peer list`) then reads the same stale `linked`/`mail` and passes. Running step 1 first does not clear the stale state the ordering is meant to catch.

- **F4, MEDIUM, design, D2 bullet 2 ("such as a peer that is off").**
  - Counterexample: both sides approve, and this machine's peer service stops cleanly.
  - The cancelled ctx closes the conn, `serveLink` returns, and `dropLink` records `Approves: true`, `Linked: false` (`link.go:194-234`).
  - D2 then sends the operator to "have that machine on and its peer service started with `lym peer start` there". The cause is here, and no step names this machine's own service.

- **F5, MEDIUM, design, D2 bullet 1 ("with no meeting").**
  - Counterexample: both machines approved through the token flow, but this machine runs no discovery (WSL, or no tailnet). Its service has never met the peer, so the record holds no meeting.
  - The named step, "`lym peer approve` on both machines", is already taken. `joinLacks` separates the no-discovery and not-started causes (`join.go:100-110`, `join.go:75`); D2 does not.

- **F6, MEDIUM, design, D2 bullet 2 ("run `lym peer approve &lt;machine&gt;` here").**
  - The step is given to the orch that received the refusal, but the shellguard peer-grant row denies `lym peer approve` to every agent, the orch included (`internal/shellguard/rows.go:396-414`, `rows.go:825-832`).
  - The way forward has to name the operator at a terminal, as `joinApprovals` words it (`join.go:122`).

- **F7, LOW, consistency, Constraints ("a meeting is linked only when both sides approve").**
  - When an exchange shows one side not approving while a link is held, `link` records `Linked: held != nil` and `Mail` from the held link next to `Approves: false` (`link.go:157-160`).
  - The gate's reader keys on `Linked &amp;&amp; Mail` alone (`bridgeout.go:83`).
  - It lasts only until the writer's `stillApproves` check closes the link (`link.go:304-306`). The claim is still inexact, and the reader does not check `Approves`.

- **F8, MEDIUM, design, the D1 `TestCreelCLI` and `TestSlackBridge` criteria.**
  - Counterexample: an implementation that passes the gate when any meeting is linked and mail-taking, ignoring the receiving machine.
  - The positive rows have only the receiving machine linked. The negative rows are "no such meeting" and "no meeting for the machine", which is satisfiable by an empty record.
  - Both pass under that bug, so nothing tests D1's bound, "only for a machine the record shows linked".
  - The fix is a negative row whose record shows another machine linked and mail-taking.

**Tool calls**
- `lymnet/internal/records/records.go` `ReadJSON`, and `link.go` 236-300 `takeFrame`: to check how the gate's read locks, and whether a link frame ends or re-records a link. Neither was in the manifest.
- `link.go` 252-262, and `writeLink`'s `stillApproves`/`Close` lines: to check whether a revoked approval closes a held link. That was not in the manifest.

I created no throwaway repository.

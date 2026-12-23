```yaml
lens: board-scope
outcome: reported
```

Task: check, read-only, the decision record's fit with the board.

**Findings**

1. **MEDIUM, Constraints (last bullet): the entry's ban is moved from the design run to the build run.**
   - The entry's section "For the design run" says "it starts no gate on another machine", because that run was released while the farm is away. The record says "The run that builds this starts no gate on another machine".
   - Read literally, the building run could never gate on the farm. `farm-faults-are-infra-faults` states the operator rule "Gate runs stay on the farm (operator rule): never fall back to `--host local`".
   - Fix: limit the no-gate clause to this design run. Keep only the ban on changing real peer, serve or farm settings for the build run.

2. **MEDIUM, D15: the skew behavior contradicts an entry that lands first.**
   - D15 says that while builds differ, "runs stay on the sender or wait, as with any build skew".
   - `farm-faults-are-infra-faults` section 4 changes this: on a skew, wait for the release to reach the peer and run there, or name that wait. The record's own Scope gives skew handling to that entry.
   - Fix: have D15 defer to that entry's skew rule and drop "stay on the sender".

3. **LOW, D5: one direction of the SSH goal takes two commands.**
   - The entry wants the link "set up in that one step", working "whichever of the two machines can log in to the other".
   - When only the group member can log in, D5 needs a join on the new machine and then `lym peer join --ssh <new machine>` on the member. The new machine still has one opt-in, but the member runs an extra command.
   - Fix: state this openly as a bound for the operator reading the Sketch.

4. **LOW, D4: the WSL goal is met only in part.**
   - The entry lists "Two WSL distributions never find each other" as a fault. D4's rationale says two distributions now find each other.
   - That holds only with the logon-task feed or with `tailscale` inside the distribution. An own-user WSL machine gets no Windows script today (`docs/gate-farm.md`), so it falls back to `--ssh`.
   - Fix: qualify the rationale.

5. **LOW, live trial: a real-machine case is missing.**
   - The trial covers only OSL46 logging in to the group. The reverse login, where a member logs in to the new machine, is proved only by the `tier1` flow over a local sshd.
   - Fix: add the reverse case, or say the local flow is enough proof.

**Question for the parent (class `decision`)**
- The record already raises it under Open risks: `machine-start-fa-followup-a9db22` is overtaken by D2, D7 and D14. Should it still run, or be dropped? The conflict is real and the phrasing is adequate, so nothing needs changing.

**Goal points of the entry**

| Goal point | Result |
| --- | --- |
| Exchange only where the operator opted in | met: D1, D2 |
| A machine on the tailnet finds the others at once | met: D3; the trial allows two minutes |
| SSH on the LAN supported | met: D5, D6 |
| SSH works whichever side can log in | met, with finding 3 |
| Roles of Septim, OSL46 and Neve | met: D2's table |
| Role records sends, farms and for whom | met: D1 |
| Both kinds of link behave alike | met: D6, D7 |
| Hub switch, no naming of machines | met: D12 |
| Swap does not shut a machine out | met: D13 |
| New flow replaces approval and tokens | met: D14 |
| Two WSL distributions find each other | partly: finding 4 |
| Open question left to the operator, with what a yes adds | met: Open risks |
| Real-machine proof as a later live trial | met, with finding 5 |
| This run designs only | met; finding 1 concerns wording |

**Entries, peers and commits checked**
- `farm-faults-are-infra-faults`: conflict, findings 1 and 2.
- `machine-start-fa-followup-a9db22`: conflict, already recorded as a question.
- `landing-solo-paths-and-outage`: none. It holds the landing lock through a farm outage and depends on no verb the record removes.
- `gate-outputs-agents-guess-at`: none.
- `tent-out-5-rest`: none. The record relies on no tent check. I searched its decision record for farm, peer, approval, glossary and strand terms rather than reading it whole.
- `dobby-pass-wave-c21aa2-decisions`, `dobby-pass-wave-followup-a0c69b`, `heddle-launch-la-followup-a3d1c9`, `landing-fabric-cut-redo`, `no-llm-line-in-commits`: no conflict seen from titles and changed paths; records not read.
- Projects `peer-machines` and `unattended-nights`: none. D15 keeps the Neve–Septim mail trust that the second relies on.
- Parent commits: `lym loom peers` listed none.

**Decision notes**: the board list shows no `Decision for peer-one-opt-in:` note, and the record has no `Added after Discussion` entries.

**Tool calls** (3; the board list, this task's entry and `lym loom peers` were already in context)
- `landing-solo-paths-and-outage` body: only its title and brief were in context, and it concerns farm outages.
- `gate-outputs-agents-guess-at` body: only its title and brief were in context, and it changes gate output.
- `tent-out-5-rest` decision record, searched: only its board body was in context, and it is landing in the same packages.

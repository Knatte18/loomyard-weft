```yaml
lens: board-scope
outcome: reported
```

Lens: board-scope. I checked the record against the board entry, its peer runs and one decision record for a worktree not on the board.

**Findings**

1. **BLOCKING (design), D6 and Open risks: own-user mode cannot work on OSL46, the machine it is designed for.**
   - The `tenting-na-without-landlock` record says plainly that OSL46's kernel lacks Landlock ABI 9, so tenter's file grants are "not enforced" there. That record's Goal is a fenced block, so its words are its own.
   - D6 says the server refuses own-user mode "when tenter cannot confine on this kernel". So OSL46 would never serve.
   - That contradicts the entry's ruling that "OSL46 can serve peers".
   - The Open risks line treats this as a timing question about the `area-trial-lyt` trial. It is a known fact about OSL46's kernel.
   - The fix is for the writer to settle how a peer's run is isolated without Landlock. One option is masking the serving user's home, `~/.ssh` and repositories in the runner's mount namespace, which `farmserve` already builds.

2. **MEDIUM (decision), D5: the runner dials out, which may go against the operator's link ruling.**
   - The entry says: "The machine that sends work dials the machine that runs it; a machine that takes no inbound connection reaches its peers through its own outbound SSH session's reverse forward, as `gate.farm.transport: ssh` does."
   - D5 makes a runner that takes no inbound connection dial the sender, through a forced-command stdio relay and a key in the sender operator's `authorized_keys`. That reverses the dial direction and is not the reverse forward the ruling names.
   - The record logs this as auto-pick Q2. It is not in Open risks.
   - Question for the parent: does the ruling cover the runner role too, or only the sender role (OSL46 sending, as `transport: ssh` does today)? Is OSL46 serving through its own outbound session to the sender acceptable?

3. **LOW (design), D6 and auto-pick Q3: "a farm user of its own" may mean one user per peer.**
   - The entry says "a peer's gate runs under a farm user of its own on the serving machine, as in Septim's distribution now". Read with "as in Septim's … now", this most likely means a farm user separate from the serving user, as on Septim today, which is what D6 does.
   - No change needed beyond keeping the Q3 rationale.

**The entry's goal points**

- One `lym` binary does everything: met, since every decision builds on the one binary.
- A machine that joins offers its hardware, and can opt out of serving: met (D4).
- Any machine runs another's gates, with Septim first: met (D3's order, D7).
- A machine can keep every gate off itself: met (D7 `all`), for hubs whose peer list is not empty.
- A farm-only machine keeps a window showing which machine and hub runs which gate, and how far each has come: met (D8).
- Every machine can be a farm, a hub's machine too: met (D6 farm user, D4).
- Every linked machine runs the same `lym`, deployed from Neve over the links: met (D9).
- Machines work together only after mutual approval, each stating which hubs and what load it accepts: met (D1, D4).
- The hub view's gate-runs rows for tier runs other machines send here: met (D8).

**The operator's rulings**

- Links: met for the sender role. The runner role is finding 2.
- Gate tiers only: met (Scope Out).
- Remote runs off by default per hub, turned on by the operator: met (D3). Carrying over an existing paired farm is the operator's earlier choice, not lym turning a hub on.
- Slack for first contact only: met (D2).
- Builds on the farm's SSH pairing, with a separate farm user: met (D5, D6).
- OSL46 serves under the operator's user only: attempted in D6, broken by finding 1.

**The entry's open questions**

- Isolating a peer's run on OSL46: answered by D6, but finding 1 breaks the answer.
- Routing by language: answered (D7 keep-off by language row).

**Entries, peers and parent commits checked**

- `area-trial-lyt`: no conflict. Its record runs one trial whose gate uses the farm.
- `tent-drop-bolt-git-grants`: no conflict.
- `farm-pair-finds-machine-dest`: no conflict. It adds the SSH destination to the farm-machine record, which D3's carry-over reads, and Open risks already names it.
- `tent-login-outside-session`, `closed-area`, `codex-engine-parity`, `loomyard-tenter-grants-lyt`: no conflict.
- `tenting-na-without-landlock` (its worktree record; not on the board list): conflicts with D6 (finding 1).
- Parent commits: `lym loom peers` listed none.

**Decision notes**

- The board list shows no `Decision for lym-peer-mesh:` note, and the record has no `Added after Discussion` entries.

**Tool calls**

- Listed the hub directory and tried to read the `farm-pair-finds-machine-dest` record, to find peer records. The run's earlier output did not hold them; that worktree was absent.
- Grepped `area-trial-lyt`'s decision record for farm and gate-tier overlap. The run's earlier output did not hold that record.
- Read the head of `tenting-na-without-landlock`'s decision record, a worktree the directory listing showed that touches D6's tenter assumption. The run's earlier output did not hold it.

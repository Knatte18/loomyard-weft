```yaml
lens: board-scope
outcome: reported
```

Lens board-scope: checking the record against the entry's goal points, the board entries, the run peers and parent decision notes.

**Findings**

1. **MEDIUM, design. D8 and the D6 bound: the module never promotes or releases, but the entry's operator decisions name both as module verbs.**
   - Evidence: the entry's "Decided by the operator" says the module "works only through `lym` verbs, such as reading the board, intake, starting the triage agent, promote and release."
   - D8's bound says the module "promotes nothing, files no task and releases nothing itself". It sends every draft the triage agent did not make to the orch as an offer, and `release-draft` stays `orch` at `full` in D4.
   - The record departs from an operator decision without naming the departure as such. The support log's rejected alternative ("Release needs a judgement…") gives a reason, but the record has no Open risk or Decision line that says it narrows the operator's list.
   - Fix: let the module release the drafts that pass a mechanical test, or state the departure in D8's rationale and in Open risks for the parent.

2. **MEDIUM, decision. D9 leaves out a goal point of the entry: "The full module decides only what follows a stall that stands: a piecer, or a creel post to the orch."**
   - Evidence: the entry's Idea says this. D9 makes the whole stall chain core and gives the module no part.
   - The record raises the conflict in Open risks, and the parent should answer it explicitly.
   - Question for the parent: with the piecer core at every level, should the module still choose between a piecer and a post to the orch at `full`, or should the stall chain be wholly core as D9 has it?

3. **MEDIUM, consistency. Constraints and D2: a design conflict with the running task `stall-watch-fixes`, now at Darn-Write.**
   - Evidence: that task's body says "Where the knock-off row gives lym the step, a stall that stands after its second chase goes on as a knock-off". So that row stays `full`-only for idle and overrun stalls too.
   - D2 removes the `knock-off` row and makes the post core wherever the orch's slack button is on. A `halts` hub would then post idle and overrun stalls to Slack after the second chase.
   - The record's Constraint only says that whichever lands second "carries the other's change". It does not say that the combined result changes `stall-watch-fixes`' stated `full`-only scope at `halts`.
   - Fix: state that combined result in D2 or Open risks.

4. **LOW, consistency. D12: the glossary term "relay" collides with the existing "Slack relay".**
   - Evidence: the note `creel-machine-mail-peer-links` ("Move creel machine mail from the Slack relay onto peer links") and `lym creel post --help` ("the Slack relay, ly:SLACK … The relay takes a post only from an orch whose slack button is on") already use "relay" for `ly:SLACK`.
   - A bare **relay** term with sender `RELAY` makes "the relay" ambiguous in orch and board text.
   - Fix: name it apart, such as "run relay", or say in D12 how it is told apart from the Slack relay.

**Goal points of the entry**

| Goal point | Met | Where |
| --- | --- | --- |
| The table stops mixing who takes a step with whether a mechanism runs | yes | D4 |
| Run machinery is core, outside any module, at every level, with no autonomy branch | yes | D2, D5 |
| Only `full` is a module: plain Go, wired in at `full`, works through `lym` verbs, mails the orch by creel | yes | D6 |
| The module's verbs include promote and release | no | finding 1 |
| The orch settles a run's stops as one rule | yes | D3 |
| The module owns the board path from note to released task, intake and board tidying, end to end | partly | D8; the release part goes to the orch (finding 1) |
| With the module off, those steps wait for the operator | yes | D4's `halts` column, D8 |
| The stall watch and the nudge are core at every level | yes | D2, D9 |
| The module decides what follows a stall that stands | no | finding 2 |
| Discussion reads `stall-watch-holes` and its finding notes | yes | parent mail #8767 settles that the causes go to other tasks |
| Settle whether `off` stays | yes | D1 |
| Settle which rows remain and which become core settings | yes | D2, D4 |
| Settle how the module learns when to act | yes | D7 |
| Settle how hubs at `off` or `halts` are carried across | yes | D10 |
| The change description shows the table before and after | yes | Review criterion |

**Entries, peers and parent commits checked**

| Entry or peer | Conflict |
| --- | --- |
| `stall-watch-fixes` (running) | yes, finding 3 |
| `piecer-hold-own-run` (running) | none; D2's piecer bound defers to tender's reach, which that task widens |
| `step-loop-idle-stalled-unbounded` | none; out of scope as the record says |
| `farm-own-boundary` | none |
| `area-trial-sandboxes-round-3` | none |
| `sandbox-verb-host` | none |
| `creel-machine-mail-peer-links` | term clash only, finding 4 |
| Parent commits | `lym loom peers` lists none |
| Landed commit `dffdb7a51` (triage agent at `full` releases its tasks) | none; D8 is consistent with it |

**Decision notes**

- No board note titled `Decision for autonomy-full-module:` exists.
- The note `stall-watch-holes-decisions` is gone from the board, folded into the stall tasks as parent mail #8767 says. The record agrees.

**Tool calls**

- `lym board list` plus `lym loom peers`, in one call: needed the current statuses, since the stall tasks moved to running after the writer's last read, and needed to check for Decision notes and parent commits.

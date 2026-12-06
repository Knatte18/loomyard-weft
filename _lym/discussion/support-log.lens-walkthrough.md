```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision of the autonomy-module decision record end to end on one concrete case.

**Findings**

1. **BLOCKING — D3 (and D1, D5): the reroute misses most level-dependent items.**
   D3 reroutes only through `orchroute.Asker`, but the driver's halt notices do not use it.
   Case: a run at `halts` halts. `orchcli.NotifyParentHalt` resolves the orch through `orchroute.FromPair`, and the notice walk uses `orchroute.Destination`, not `Asker` (`internal/orchcli/notify.go`).
   The notice reaches the orch bare, signed by the driver's program. Under D5 the orch then behaves as at `off` and relays to the operator, where today it resumes the run.
   The same holds for the dobby's own lines, which post straight to the orch through the dobby's seams:
   - `[dobby notice]` run notices;
   - `[dobby piecer]` and `[dobby triage-agent]` hand-ons;
   - the motif landing line, which needs promote-sketch at `halts` and `full`;
   - `[beam drained]`.

   D1 says the module mails the orch "when a cold agent hands an item on". But the piecer and triage executors stay in `dobbyengine` and post themselves, and the record never redirects those posts.
   So D5's purpose, the same orch prompt with no lost behaviour, is missed at `halts` and `full`.
   The fix is to name every path that sends a level-dependent line to the orch (`FromPair`, `Destination`, the dobby's Post seams) and route each through the module.

2. **BLOCKING — D4: the forward breaks creel's line limit.**
   A message between strands or programs must fit one hook delivery (`validateLine` and `LineFits` in `internal/creelengine/verbs.go`). A longer one is refused: "write it to a file and mail the file's path".
   Case: a halt at `full`. The forward carries the instruction stencil, including the knock-off class list, plus the fenced original. That is far over one hook delivery, so the post is refused and the item never reaches the orch.
   The fix is to render the instruction and the quote to a file under the module's directory and mail one line naming the file.

3. **MEDIUM — D2, D3 and D1 pick the module differently.**
   D3 picks the module "of the worktree whose orch it would reach". D1 scopes each module to "the runs … under its own worktree".
   Case: a beam whose orch never started. Per `orchroute`'s doc, the walk passes to the nearest live orch above, else the prime's.
   The post then lands in `&lt;shortname&gt;:AUTONOMY`, the prime's module. That module does not list the beam's run, so it cannot start the answerer, hold the run or take a piecer seam for it.
   The fix is to pick the module by the posting run's own dobby (its parent worktree), and pick the orch only for the module's forward.

4. **MEDIUM — D4, D12: the reply relay keeps no durable state.**
   The orch's reply goes to the forward's sender, the module, so the module must map forward id → original id.
   `ReplyWith` needs the module to hold the original, which it does once it reads it, so the relay itself works.
   But the dobby re-execs on a binary change and restarts. The record names no record holding the mapping, so a restart between forward and reply leaves the asker waiting forever.
   The fix is to state that the mapping lives in a tolerant record under the module's `.lym` state, written through `internal/state`.
   Separately, `GoClient` has no reply method today. That is plan-level and not a finding.

5. **MEDIUM — D3, D4: rerouted posts with no row get no instruction.**
   D3 reroutes every `--parent` post, including plain reports without `--expect-reply`. D4 renders an instruction only "by verdict" of a row, and a report has no row.
   Case: a writer at `full` posts a status report to its parent. The record does not say whether the module forwards it plain, drops it, or applies some verdict.
   The fix is to say a post that maps to no row is forwarded with a "for your information" instruction.

6. **LOW — D8: "the hub's type labels" has no source.**
   D8 defines a module label as "any label outside the hub's type labels". No list or key is cited (`beam.triage_types` names types, but not every type label such as `research`).
   That is a fact the mechanical `depends_on` rests on, left to Plan.

**Decisions walked**

| Decision | Case | Purpose |
|---|---|---|
| D1 | dead-driver notice at `full` | not met: it never reaches the module (finding 1) |
| D2 | beam run whose beam orch never started | broken (finding 3) |
| D3 | `--parent` question at `halts` | met; halt notice at `halts` not met (finding 1) |
| D4 | question at `halts`, forward and relay | blocked by the line limit (finding 2); restart gap (finding 4) |
| D5 | orch at `full` gets a bare `[dobby notice]` | not met (finding 1) |
| D6 | arbiter note `Decision for python-gate-plans:` after its task is pruned from the board | met; duplicates by equal title met |
| D7 | tidy agent at `full` removes a note whose work landed | met |
| D8 | tidy upkeep `bug` note → triage at `full` → draft → module release | met, apart from the label source (finding 6) |
| D9 | dead-code note filed as `enhancement` → no red-first gate | met for tidy-filed notes |
| D10 | budget hand-on at `full`, accept none and continue spent | met if the hand-on reaches the module; it rides a halt-notice path (finding 1) |
| D11 | research writer at `full` asks for measurement calls → answerer → relayed reply | met, apart from findings 2 and 4 |
| D12 | level drops from `full` to `off` with an item queued | met for forwarding; replies to earlier forwards rely on finding 4 |
| D13 | glossary lines | met |

**Further tool calls**

- Grepped `internal/orchcli/notify.go` functions and creel's reply fields: context lacked how halt notices resolve their receiver and how a reply is addressed.
- Grepped the `PostTags` struct and the reply functions in `internal/creelengine/verbs.go`: context lacked whether a program can reply and what it may carry.
- Read `internal/creelengine/verbs.go` lines 320–440 (`ReplyWith`): context lacked the holder rule for replies, which the D4 relay depends on.
- Grepped the creel validators and size caps: context lacked whether a long multi-line forward passes creel's line limit.

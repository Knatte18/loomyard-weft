```yaml
lens: guard-reach
outcome: reported
```

Guard-reach review of the plan: per card, whether each added guard, refusal or branch can be reached, and whether a guarded site recurs unguarded.

**Findings**

1. **BLOCKING** — card 9, `Module.Tick` step 1 (D3, D4): a mailbox message with no `Fallback` has no branch, and it does occur.
   - Step 1 relays a reply to a forward the relay record holds. Every other message is dispatched "to the orch strand its `Fallback` names".
   - At least two reachable states reach the module's mailbox with no `Fallback`:
     - Creel's `CREEL` sender notice. Creel posts it once it settles one of the module's forwards unanswered, because the module's program has read and so is in `state.readers`. That path is `Store.settleUnansweredLocked`, then `noticeUnansweredLocked`, in `internal/creelengine/chase.go`. Card 9's own test case "a forward the orch never answers" drives exactly this path.
     - The orch's reply to a forward whose entry is already gone, for example after a settle. It is no longer "a reply to a forward in the relay record".
     - A plain `lym creel post ly:AUTONOMY` by name could also arrive this way. Card 3 stores a `Fallback` only from a reroute.
   - Each of these is dispatched to an empty receiver. That fails the post, and possibly the `ReadAll` handler, on every tick.
   - The card needs an explicit branch: take a `CREEL` notice as the prompt to run `settleForwards` sooner, and log and drop a message with no `Fallback` that is not a known reply.

2. **MEDIUM** — card 9 `Module.relay` and card 4's sweep: once creel has moved an original, its later reply is refused, and the card handles no such refusal.
   - The state is reachable. The module forwards a question and marks the original. It then stops ticking for `StaleAfter`, for example because a tick keeps failing before the hook: `deps.Tick` runs only at the end of `tick` (`internal/dobbyengine/loop.go:908`), after steps that return early on error.
   - Card 4's `fallBackLocked` then moves the original to the orch strand. The orch now holds both the moved original and the module's forward.
   - When the module resumes, the orch's reply to the forward reaches `relay`. `Reply` is refused: `Store.ReplyWith` requires `original.Holder == sender.Name`, and the holder is now the orch strand.
   - Card 9 names only "settled or asker gone" refusals. This refusal leaves the relay entry in place with no rule that removes it, and the asker gets no answer through the module.
   - `settleForwards` should also drop an entry whose original the module no longer holds.

3. **MEDIUM** — card 4's fallback candidate, against card 9 step 1: a rerouted run post that the module has read but not forwarded is never moved.
   - A candidate is a `Fallback` post that is "unread, or an open question".
   - Card 9 reads its mailbox with `ReadAll`, which acknowledges the read once the handler returns nil. It then says "each step's failure logged once per episode and the rest still run".
   - So a plain run post whose dispatch fails is read but not forwarded. Causes include no orch strand recorded, a stencil read error, or a write failure.
   - That post is no candidate and is never forwarded, so it is lost. D3 says the move covers every post the module "has neither relayed a reply to nor settled".
   - Either the handler must return an error for a failed dispatch so the post stays unread, or the candidate must include a read `Fallback` post that has no relay entry or mark.

4. **MEDIUM** — card 10 wrapping `Triage.Post`: the live-orch guard of the triage line is bypassed at `halts` and `full`.
   - `hubTriageDeps`'s `Post` sends only to the dobby worktree's own orch, through `NotifyOrchAt`. It refuses while that orch is not live (`internal/beamcli/dobbytriage.go`, `hubTriageDeps`), so the notes stay fresh for a later tick.
   - At `lym`, card 9's `Hand` dispatches to `Deps.Orch` instead. Card 10 wires that as `orchroute.From(worktree, orchcli.OrchLive)`, which walks up to an ancestor orch, or takes a recorded but down orch.
   - So a triage line now reaches an ancestor orch, or a stopped one, and its notes count as delivered.
   - The guarded site recurs unguarded on the module's path. The triage item's orch resolution and live check need to stay as they are today.

5. **LOW** — card 5's rule, condition 2 ("`signer` is not `autonomyengine.ProgramName`"): the state it guards cannot arise through any caller the plan gives.
   - Card 9's module posts only through its own `Creel` client, to an explicit receiver.
   - Card 6 applies the rule only in `orchcli.postNotice`, `orchcli.PostAsProgram` and `creelcli#parentReceiver`. None of these is ever called with the module's program as signer; `parentReceiver` passes no signer.
   - D3's "a post signed as an autonomy module" exclusion is therefore held by construction. The branch, and its planned test row ("signed as `AUTONOMY`"), only exercise a direct call. This is no defect in behaviour, but the guard reaches no real entry point.

6. **LOW** — card 5 condition 7 and card 2's `StaleAfter` (5 minutes): a healthy dobby can read as stale.
   - The dobby's wait is `max(wait, d.probe, wakeFloor)` (`internal/dobbyengine/loop.go`, the `Run` loop).
   - Idle backoff stops at `idleCeiling = time.Minute`, but `d.probe` is batten's `notice_probe_s`, which a hub can set.
   - A probe of 5 minutes or more makes every live, healthy module read as stale. All reroutes then fall back, and the module's own originals move.
   - Card 2 states `StaleAfter` as "several dobby ticks" but bounds it against no tick length. It should be derived from the probe interval, or the card should state the bound.

**Guards that are reachable, with no finding**
- Card 5, conditions 1, 3, 4, 5, 6 and 7 (the parent `c`, the beam `b`, the prime, `off`, the dobby lock, the tick record).
- Card 3, `SettleUnanswered`'s refusals (a strand caller, a holder mismatch, a message that is no open question) and the condition that `Fallback` is stored only for a program receiver.
- Card 4, `MarkHeld`'s refusal of a strand and its skip of an id the sender no longer holds, which is reachable after a fallback.
- Card 9, `Hand`'s `none` path, its `ErrNoOrchStrand` path and its chase-as-no-item path.
- Card 6, the refusal of `--parent` with no orch strand recorded.

**Further tool calls**
- `grep` in `internal/dobbyengine/loop.go` for the `deps.Tick` call and the backoff names: to learn whether the hook runs on every tick and how long a tick wait can be. My context did not hold the loop's tail.
- `sed` of `internal/dobbyengine/loop.go:740-800,896-930` and a `grep` for `idleCeiling`: to read the wait computation and where the hook sits, for findings 2 and 6. My context did not hold them.

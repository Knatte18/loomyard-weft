```yaml
lens: bound-breaker
outcome: reported
```

Lens: bound-breaker. I attacked the record's bounds, guarantees and claims about existing code.

**Claims attacked**
- D2: "a program stays a receiver after it reads once, and the readers are journaled" (`fold.go` `applyRead`, `applyCarried`). **Held.**
- Constraint: the creel line limit and its way forward (`verbs.go:60-62`). **Held.**
- D3: "creel's chase starts once its holder reads it, so the chase of a rerouted question reaches the module". **Broken** (F1).
- D3: "the knock-off reads open questions by the asker's slug, so it still sees the question". **Broken** (F1).
- D3 bound: "a dead or faulty module never widens what is settled without the operator". It covers a dead dobby only, not a live but stuck one. **Broken** (F2).
- D3: "posts in a dead dobby's mailbox wait until `EnsureLive` starts the dobby again". There is no restart on death, so the wait has no bound. **Broken** (F8).
- D3 condition: "the post carries the run's task slug". Several notice paths carry none. **Broken** (F5).
- D3: the `autonomy-route` unread column is `full`, against stopclass's "most restrictive" rule. **Partly broken** (F6).
- D3 bound: "`lym loom decision add --by parent` still takes only an orch on the run's chain" (`loomcli/decision.go:839-859` resolves the parent itself). **Held.**
- D4 bound: "an agent's text never gains the module's authority". The answerer's relay breaks it. **Broken** (F3).
- D4 relay survives a restart, but a reply to an asker that ended or moved is not covered. **Broken** (F7).
- D10: "its hold notice is signed as the module, so D3 sends it to the orch". **Broken** (F4).
- D10: "a hold is refused when another machine owns the run" (`tendercli/doc.go:29`). **Held.**
- D10/Constraint: `budget-accept` reads `none` and `accept-held` reads `held` at `full` (`actions.go:181-188`). **Held.**
- D11 bound: the answerer is read-only and writes no file but its verdict. Only its stencil enforces this. **Broken** (F3).
- D8: "it drops a candidate that already waits on the task, since the board refuses a cycle". It misses an indirect cycle. **Broken** (F9).
- D4: the module can reply to the original id. `ReplyWith` needs the module to hold the message, and the module read it, so it does (`verbs.go:340-342`). **Held.**

**Findings**

F1 — BLOCKING, design, decision-record.md D3 and Constraints ("Fact, from `internal/creelengine/chase.go`").
- **Claim:** the chase and the knock-off still reach a rerouted question.
- **Code:** both need a strand to hold the message.
  - `isChaseable` and `isOpenQuestion` both require `isStrandName(msg.Holder)`, and the code says "a message a program holds is never chased" (`chase.go:46-57`).
  - `OpenQuestions` keeps only `isOpenQuestionOfThisHub`, which also needs a strand sender (`sweep.go:196-198`, `verbs.go:1089-1094`).
  - `agentQuestions` reads only those (`beamcli/dobbydeps.go:1056-1118`).
- **Counterexample:** at `full`, a run agent posts `--parent --expect-reply`.
  1. D3 routes the question to `<shortname>:AUTONOMY`, a program, so nothing chases it.
  2. The module forwards a new message to the orch. Its sender is a program, so it is no open question.
  3. The orch never answers. Its chases run out, the message settles unanswered, and the knock-off never fires.
- **Effect:** the stated fact is misquoted, and every rerouted question loses its path to Slack.

F2 — BLOCKING, design, decision-record.md D3 "Bound".
- **Claim:** the fallback covers a faulty module.
- **Code:** the fallback is gated only on the dobby's lock.
  - Mail a program holds is never chased.
  - The sweep counts only strand holders (`sweep.go:208-212`), so nothing returns that mail.
- **Counterexample 1:** a live dobby whose module fails every tick, for example on a stencil or board read error, or whose tick hangs. Every routed post sits read or unread in the program mailbox for good, and no operator hears of it.
- **Counterexample 2:** the module reads a post, then the dobby re-execs before it forwards. The message is already read under the program, and only the forward-to-reply mapping survives the restart.
- **Effect:** no bound covers a module that is live but stuck.

F3 — BLOCKING, design, decision-record.md D11 "Bound" against D4 "Bound".
- **Relay:** D11 relays the answerer's answer "as D4's relay does", signed as the module.
- **Authority:** every agent's parent directive acts on lym's programs' mail as lym's own (`shuttle/.../prompt.md:15`).
- **Limit:** the answerer's limits exist only in its stencil.
  - The model for its start, `PiecerSpec`, carries no deny list or guard, only a `ConfigRole` (`dobbyengine/piecer.go:211-222`).
  - `agentconfig` has the role id only (`agentconfig/config.go:42`).
- **Counterexample:** the answerer reads too much into a measurement grant, or follows text in the run's records. The module relays its answer, and the asker acts on it as lym's own.
- **Effect:**
  - D4's "an agent's text never gains the module's authority" is false here.
  - Nothing bounds what an answer may grant beyond "answers only within them".
  - "Read-only" has no stated enforcement.

F4 — MEDIUM, design, decision-record.md D10 "Its hold notice is signed as the module, so D3 sends it to the orch".
- **Code:** the notice that follows a hold is posted by the run's runner notifier through `orchcli.NotifyAsker`. It is signed as the loom program (`loomcli/wiring.go:718-720`), and in other runs as burler, webster or reed (`burlercli/wiring.go:150`, `webstercli/wiring.go:207`, `reedcli/oomnotice.go:60`).
- **Effect:** it is no module post. D3's exclusion for a module sender does not apply, so the notice comes back to the module.
- **Defect:** the claim is unpinned and wrong.

F5 — MEDIUM, design, decision-record.md D3 condition "the post carries the run's task slug".
- **Code:** some notice paths tag the run's slug and some carry none.
  - `NotifyParent` and `NotifyParentHalt` tag `Run: pair.WorktreeName`.
  - `NotifyAsker` (hold notices) and `NotifyFrom` (a run whose pair is absent) post with empty `PostTags` and no slug (`orchcli/notify.go:54-64,117-118`).
- **Effect:** the record never says where the slug is read. Under the tag reading, a run's hold notices and absent-pair notices still reach the orch bare, which defeats D3's purpose.

F6 — LOW, consistency, decision-record.md D3 `autonomy-route` row.
- **Record:** the unread column is `full`.
- **Code:** stopclass defines the unread column as "its most restrictive column, so an unread level never grants more than a read one" (`stopclass/actions.go:147,352-353`, `doc.go:28`).
- **Defect:** D3 gives no reason why routing to the module meets that rule.

F7 — MEDIUM, design, decision-record.md D4 relay.
- **Code:** the relay is `ReplyWith` to `original.From` (`creelengine/verbs.go:384-393`). The asker's question may already be settled `asker-gone` (`chase.go:43`).
- **Counterexample:** the asker's run is torn down, or taken over by another machine, between the forward and the orch's reply.
- **Effect:** the relay goes to a strand that no longer exists here. D4 states no rule for that case, and none for pruning the forward-to-original record.

F8 — LOW, design, decision-record.md D3 "Posts already in a dead dobby's mailbox wait until `dobbyengine.EnsureLive` starts the dobby again".
- **Code:** `EnsureLive`'s production caller is the orch's start (`orchcli/start.go:401`). Nothing restarts a dobby that died.
- **Effect:** those posts wait an unbounded time, with no chase, until someone starts it.

F9 — LOW, design, decision-record.md D8 "It drops a candidate that already waits on the task, since the board refuses a cycle".
- **Code:** the board's cycle check is transitive (`boardengine/layer.go:34,72`; `store.go:446`).
- **Effect:** a direct-wait check misses an indirect cycle. The board then refuses the whole release write, and D8 gives no rule for that refusal.

**Tool calls**
1. `internal/dobbyengine/piecer.go` `PiecerSpec` and `internal/loomcli/decision.go`'s parent check: the context lacked the spawn spec's guard fields and the `--by parent` caller check.
2. agentconfig and contracts yaml for the piecer role: the context lacked whether a cold role carries any restriction.
3. `internal/orchcli/notify.go` lines 40-100: the context lacked which notice entry points tag a run slug.

I created no throwaway repositories.

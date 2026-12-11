```yaml
lens: bound-breaker
outcome: reported
```

Task: the bound-breaker lens. I attacked every bound, guarantee and claim about existing code in the decision record.

Claims attacked:
1. D8 "Guard closes it to the local override layer": **held** (`configengine/layers.go:410-413`). The machine layer also refuses it, since it is not `CategoryMachine` (`layers.go:510-513`).
2. D8 "declared as a per-name map … an empty map" carries `beam.autonomy_cells.<action>.<level>`: **broken**.
3. D8 "A run's agents cannot set one, since task worktree files are never read": **broken** for beam worktrees. It holds for the prime.
4. D8 "Bound: an override can move a cell only between the verdicts its row allows": holds at `--set` and the config check. A hand-edited file also falls under it, through the lookup's refused-reads-as-unset rule. **Held.**
5. D9 "a broken override file or an unread level never grants more than the shipped unread verdict": **broken**. A level that reads plus an override place that does not read or is absent loses a narrowing override.
6. D2 "`blocking-escalate` … so the Bouncer escalates at `full` as it does today": **broken**. The same hook drives the operator-alone mark at the hard cap.
7. D2 "`held` … Its four readers keep their meaning": **broken**. A fifth reader of the same decision exists: the Bouncer's `awaitsOperator` mark and `arbiterstop.AwaitsOperator`.
8. D5 "A knock-off reaches Slack only as an explicit post to the relay's program" and "the relay posts two kinds": **broken**. Any explicit post reaches Slack whatever it opens with, and the D4 reminders are such posts.
9. D5 "Bound: a reply reaches Slack only from a turn that ends after an operator message was delivered and before the next turn end": weak, with the holder unstated.
10. D5 "read through a reminder by id" counts as delivery: unpinned.
11. D6 "strips the relay's sender envelope wherever the posted text carries one": **broken premise**.
12. D6 and Constraints "the knock-off header keeps one parser": **broken**.
13. D6 "Bound: the relay quotes only the header line of a lym-posted parent": not enforceable as stated.
14. D7 "Bound: a reference is not proof the site asks `Decide`; review holds that": held as a stated bound. The row-level classification is ambiguous, which is the walkthrough lens's area, not this one.
15. D11 "a `lym config beam` write in the prime re-renders the page": held.
16. Constraints "Commit 4b3bfd58d already files raddle's tasks released": held, since the commit is in the log.
17. Open risks and Scope Out "task `escalation-forward-settled`, at Describe": **broken**. It landed on main as `b9333ae2c`.

Findings:

- **BLOCKING · design · decision-record.md D8 ("an empty map, declared as a per-name map").** A two-level key under an empty per-name map template is an unknown key to `SetSparse`, so `lym config beam --set autonomy_cells.accept-held.full=held` is refused.
  - Counterexample: `yamlengine/set.go:561-567`. `splitPerNameKey` takes only a dot-free rest (`P.<name>`).
  - `set.go:612-626`: `splitPerNameEntryKey` knows `P.<name>.<rest>` only when a template entry is a mapping that holds `rest`. `perNameEntryKinds` (`set.go:573-582`) finds no entry in an empty map.
  - `configengine/layers.go:543-555`: `templateValueAt` returns nil for `P.<name>.<rest>` under an empty map, so the local and machine judgment has no node either.
  - Adding a template entry to give the map a shape would itself be a named override.
  - The record states the mechanism with no evidence, so it rests on an unpinned tool fact.

- **BLOCKING · design · decision-record.md D8 Bound ("A run's agents cannot set one").** A task session can write a beam's override.
  - Counterexample: `env -C <beam worktree> lym config beam --set autonomy_cells.cancel.halts=orch`, run from a task strand.
  - `configcli/configcli.go:270-290`: only `LayerDefault` and `LayerMachine` writes run `refuseHubWrite`. A beam's tracked file is `LayerWorktree` and has no strand check.
  - `configcli/hubwide.go:67-70`: the task-session refusal sits only inside `hubWriteRefusal`.
  - The prime's Bolt file is protected, but the beam's file is read by the lookup (D8, second paragraph).
  - The bound also omits that it rests on agents not reaching the beam's file. Nothing in the record states or bounds that.

- **BLOCKING · design · decision-record.md D9 Bound.** Decide's answer is undefined when the level reads but an override place does not read or parse, or a beam on the chain is absent from this machine. The natural reading, unset, drops a narrowing override.
  - Counterexample: the operator sets `accept-held.full: held` in beam B's tracked beam.yaml. The task's owner machine lacks B's worktree.
  - `dobbyengine/tasksetting.go:54-56`: `Absent` marks such a beam, and the lookup passes it over.
  - So `accept-held` resolves to the shipped `orch` at `full`, and the accept passes over BLOCKING against the operator's override.
  - The same happens when B's file fails to parse. D8 covers only a cell outside the allowed set, read as unset; a broken place is not covered.
  - The stated bound covers only the unread level, while the record's own wording ("a broken override file") claims more than any decision delivers.

- **BLOCKING · design · decision-record.md D2 (`blocking-escalate` wiring).** The one `FullAutonomy` hook D2 reroutes also drives the Bouncer's operator-alone mark at the hard cap.
  - Asking `blocking-escalate` (`lym` at `full`) keeps that mark at `full`, while D2 hands the accept to the orch.
  - Counterexample: a round at the hard cap with an open BLOCKING finding at `full`.
  - `shedadapters/bouncer.go:1778-1781`: `awaitsOperator` answers true while `FullAutonomy()` does.
  - `shedadapters/doc.go:186-189`: the round is recorded as the operator's alone, and its Reason, notice and brief name operator ways forward.
  - `arbiterstop/extraround.go:41-47`: `AwaitsOperator` reads the mark with no accept-held check, and `arbiterstop.go:233` routes the stop to the operator alone.
  - D2's list of four `held` readers misses this path. D2's claim that the wiring "keeps every behaviour" is false here: the record neither keeps nor drops the behaviour explicitly.

- **BLOCKING · design · decision-record.md D5 (knock-off bound) against D4 (reminders).** The relay posts every routed mail and filters on no opener, so the claim that Slack gets only two kinds is either unenforced or breaks D4.
  - `slackengine/outbound.go:205-226`: `postMessages` posts every message `outboundRoute` accepts. Any orch strand or hub program qualifies.
  - Counterexample 1: an orch at `full` runs `lym creel post <shortname>:SLACK "status: 3 runs landed"`, and it reaches Slack.
  - Counterexample 2: the dobby's reminders open with no opener: `"%s: knock-off %s open for %d minutes"` (`dobbyengine/waitreminder.go:247`) and `"%s: waiting at %s for %d minutes"` (`waitreminder.go:222`).
  - If the relay is made to filter on the four openers, these reminders, which D4 relies on, are dropped.
  - D5 names a change only to the hook (`slackcli/hook.go:175`) and none to the relay. It gives no bound on who may post a non-opener line.

- **MEDIUM · design · decision-record.md D6 ("strips the relay's sender envelope").** The posted text of a knock-off carries no sender envelope.
  - The sender goes in Slack's username field (`outbound.go:262-265`, `Sender{Username: …}`).
  - The text is escaped and, when a mention is due, prefixed with `<@U…> ` (`outbound.go:212-216`, `knockoffmention.go:117-119`).
  - The envelope D6 names belongs only to bridge messages (`slackengine/bridgein.go:276`). A parser built to strip it would miss the mention prefix, and the header of a mentioned parent would not parse.
  - The record also leaves unstated how inbound gets the parent's text. `Replies` includes the thread's first message (`inbound.go:89-90`), but `readThread` skips it (`inbound.go:632-634`) and `handle` drops bot messages (`inbound.go:682`).
  - A `thread_broadcast` reply is skipped in the thread read (`inbound.go:635`) and reaches the orch through the top-level read with no parent header.
  - These are unpinned tool facts.

- **MEDIUM · consistency · decision-record.md Constraints (PATTERN-sole-parsers) and D6 ("the one parser").** Three parsers of the `[operator] <kind> <slug>` opener exist today, not one.
  - They are `creelengine.openingSlug` (`creelengine/slackpost.go:110-122`, all four phrases plus the legacy phrase), `slackengine.knockOffHeader` (`knockoffmention.go:43-61`) and the `reportengine` digest (`reportengine/digest.go:21,307-312`).
  - Widening `knockOffHeader` to all four openers duplicates `openingSlug`. The premise of "keeps one parser" is false.
  - D5 and D6 also drop the legacy `severe halt` opener, which both existing parsers still read (`slackpost.go:31-32`), with no word on its fate under the narrowing.

- **MEDIUM · design · decision-record.md D5 ("An answer is pending once creel has delivered…"; "Every turn end clears").** The record does not say where the pending state lives, which process writes it, or how a separate `lym slack hook` process reads it.
  - The hook is its own process (`slackcli/hook.go:93-116`) and today reads only creel's log (`hook.go:143`).
  - Counterexample: the operator interrupts the orch's turn mid-way, and the Stop hook does not fire on an interrupt. The pending answer then survives into the next turn. Say that turn is woken by a dobby line: its final status text posts to Slack as the "reply".
  - That falls within the literal bound but defeats the D5 rationale, and the record does not name it.
  - "Read through a reminder by id" counts as delivery only if that read is journaled. Creel has a `read` event (`creelengine/journal.go:24`, written from `verbs.go`), but the record does not pin which verb path journals it, nor that a `log --id` read of a delivered message counts.

- **LOW · consistency · decision-record.md Open risks and Scope Out (`escalation-forward-settled`).** The task is no longer on the board.
  - Its commit `b9333ae2c` ("Drop review escalation and halt forwards the run has already left") is on `main` and `origin/main` but not in this worktree's HEAD.
  - It edits `internal/loomcli/circling.go` and `contracts/orchrole/role-run-calls.md`, both of which D1 and D2 change.
  - The line "at Describe … A late landing of it can conflict" is outdated. The fix cites the commit and drops the risk line.

Tool calls:
- `grep` for creel's `eventRead` in `creelengine`: to check whether a read by id is journaled, which the manifest did not cover.

No throwaway repositories created.

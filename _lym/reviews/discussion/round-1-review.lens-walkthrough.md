```yaml
lens: walkthrough
outcome: reported
```

I walked one concrete case through each decision's mechanism, end to end.

**Each decision, the case I used, and whether its purpose is met**

- **D1**, purpose met if D2 holds. Case: the orch accepts a round with an open BLOCKING finding while the run is at `full`. The step in `role-run-calls.md:71-73` that drops the task to `halts` goes. `circling.go:99` asks `accept-held`, which now reads `orch`, so the accept passes with no change of level.
- **D2**, purpose not met. Case: a run at `full` reaches the hard cap with an open BLOCKING finding.
  - The one `FullAutonomy` hook now asks `blocking-escalate`, which reads `lym` at `full`, so it still answers true.
  - `bouncer.go:1779` `awaitsOperator` therefore still marks the round as the operator's alone.
  - `arbiterstop/extraround.go` `AwaitsOperator` reads that mark without asking `accept-held`, so the stop is routed to the operator, not settled by the orch.
- **D3**, purpose met. Case: the orch files a scope note at `halts`. The cell renders `orch, reports` and the orch writes one pane line. It is text only, with no mechanism to break.
- **D4**, purpose met only if D5 does not filter the relay. Case: a knock-off at `full` stays open past `slack.remind_after_min`.
  - The dobby posts `<slug>: knock-off <key> open for N minutes` to `<shortname>:SLACK` (`waitreminder.go:247`).
  - That line opens with none of D5's four openers. If the relay keeps only knock-offs and replies, as D5 says, the reminder D4 relies on is dropped.
- **D5**, purpose not met. Case 1: an operator message is delivered mid-turn and the turn then ends.
  - The hook (`hook.go:164`) is a short-lived process run at turn end. It needs to know that an answer is pending.
  - The record never says what process records "pending" when creel delivers the mail, where that state is kept, or how the hook reads and clears it. The step's input has no producer.
  - Case 2: a dobby reminder or an orch status post to `<shortname>:SLACK`. Today `outbound.go` `postMessages` posts every routed mail with no opener check, and D5 names no change to the relay. So "the relay posts two kinds" is not enforced for explicit posts.
- **D6**, purpose not met. Case: the dobby posts `[operator] knock-off s1 k1: …` and the operator replies in its thread.
  - On the way out, `outbound.go` escapes the body and, when a mention is due, prefixes it with `<@U…> `. The Slack text then opens `<@U…> [operator] knock-off …`.
  - `knockOffHeader` uses `strings.CutPrefix` on the first line (`knockoffmention.go:45`), so the mention prefix makes it fail.
  - The record has the parser strip a "sender envelope". The sender is Slack's username field (`outbound.go` `outboundRoute`), not part of the posted text, so the record names the wrong thing to strip.
  - The parent's text does arrive: `Replies` returns the thread's first message (`inbound.go:89-91`). But `readThread` skips that message (`inbound.go:632`), and `handle` skips bot messages (`inbound.go:682`). The record says neither how the parent is kept nor that the mention must be stripped.
- **D7**, purpose partly met. Case: rows `resume` and `darn-from-triage`.
  - `resume` is referenced in Go (`autonomyengine/item.go:75` `rowOf` picks the forward-file instruction from its verdict). That fits D7's `code` definition. The orch also takes the row on judgment, which fits `text`.
  - `darn-from-triage` reads `operator, operator, lym`. Its `lym` cell is enforced in code (`dobbyengine/triage.go:86`), but its `operator` cells only by the role text.
  - One field per row cannot say which cell is enforced how, and the board entry asks this per cell.
- **D8**, purpose not met. Case: from the prime, `lym config beam --set autonomy_cells.accept-held.full=held`.
  - The template is an empty per-name map, so there is no template entry.
  - `splitPerNameKey` rejects the key because `accept-held.full` contains a dot (`yamlengine/set.go:563`).
  - `splitPerNameEntryKey` finds no entry leaves, because `perNameEntryKinds` and `perNameEntryLeaves` read only template entries (`set.go:573-606`).
  - `unknownKeys` then flags the key. `SetSparse` returns it as `Unknown` and writes nothing (`yamlengine/layers.go:214-215`).
  - `templateValueAt` likewise returns nil for `P.<name>.<rest>` under an empty map (`configengine/layers.go:530-555`). The override as designed cannot be written.
- **D9**, purpose unclear for a broken file. Case: the level reads, but the prime's Bolt beam.yaml holding `accept-held.full: held` fails to parse.
  - D8 defines only a refused cell, which reads as unset. A place that does not parse matches neither D8's refused cell nor D9's unread level.
  - If it reads as unset, `Decide` answers the shipped `orch` and the narrowing override is lost. That breaks D9's bound that a broken override file never grants more than the shipped unread verdict, which is `held`.
- **D10**, purpose met. Case: a role rule for `queue-move` names the row id, and the orch reads the resolved cell from `lym beam autonomy`.
- **D11**, purpose met. Case: a prime write of `autonomy_cells`. `BoardSettingKeys` takes top-level keys of the beam module, so adding `autonomy_cells` re-renders `AUTONOMY.md`. A beam's own write shows only in `lym beam autonomy`, as D11 says.
- **D12**, purpose met. It is text only.

**Findings**

1. BLOCKING, design. D8 (`decision-record.md`, D8): a two-level key under an empty per-name map is unknown to `SetSparse` and to the local and machine rules, so `lym config beam --set autonomy_cells.<action>.<level>=…` writes nothing. A template entry would give the shape, but it would itself be an override. Evidence: `internal/yamlengine/set.go:561-626`, `internal/yamlengine/layers.go:214-215`, `internal/configengine/layers.go:530-555`.
2. BLOCKING, design. D2 (`decision-record.md`, D2, the `blocking-escalate` paragraph): rewiring the single `FullAutonomy` hook to `blocking-escalate` keeps `awaitsOperator` true at `full`. A hard-cap round with an open BLOCKING finding is then still marked as the operator's alone and routed past the orch, against D2's own aim that the orch settles it. Evidence: `internal/shedadapters/bouncer.go:1778-1793`, `internal/arbiterstop/extraround.go:37-47`, `internal/arbiterstop/arbiterstop.go:233`.
3. BLOCKING, design. D5 and D4 (`decision-record.md`, D5 and D4): D5 names no change to the relay, which today posts every routed mail. If D5's two-kind rule is enforced, D4's reminder lines, which carry no opener, are dropped; if it is not, any explicit post still reaches Slack. Evidence: `internal/slackengine/outbound.go` `postMessages` (about lines 197-230), `internal/dobbyengine/waitreminder.go:222,247`.
4. MEDIUM, design. D5 (`decision-record.md`, D5, the Reply bullet): the record does not say which process records "answer pending" on delivery, where that state lives, or how the separate turn-end hook process reads and clears it. Evidence: `internal/slackcli/hook.go:160-202`, whose only creel read is `promptHook`'s `Log` query at `hook.go:143`.
5. MEDIUM, design. D6 (`decision-record.md`, D6): the parent's posted text opens with the mention `<@U…> ` (and is escaped), not with a sender envelope, so the prefix-matching parser misses the header. The record also does not say how the parent, which `readThread` and `handle` skip, reaches the forwarder. Evidence: `internal/slackengine/outbound.go` (`mentionText`, `slackEscape`), `internal/slackengine/knockoffmention.go:43-61`, `internal/slackengine/inbound.go:89-91,632,682`.
6. MEDIUM, design. D7 (`decision-record.md`, D7): one enforcement value per row cannot express rows whose cells are enforced differently (`darn-from-triage`, `tidy-remove-note`, `motif-from-note`). `resume` and `design-question` meet both the `code` and the `text` definitions, so their class is a coin toss and the board entry's per-cell ask is not met. Evidence: `internal/autonomyengine/item.go:70-84`, `internal/dobbyengine/triage.go:86`, `internal/stopclass/actions.go:250-253,445-448`.
7. MEDIUM, design. D9 and D8 (`decision-record.md`, D9 Bound): the record does not say what `Decide` answers when the level reads but an override place does not parse. Read as unset, a narrowing override such as `accept-held.full: held` is lost and `orch` is granted, against D9's bound. Evidence: `decision-record.md` D8 ("reads a refused cell as unset") and D9 Bound, and `internal/stopclass/actions.go:463-480`.

Tool calls: one. I read `internal/yamlengine/layers.go:210-222` to confirm whether `SetSparse` refuses unknown keys or writes them. My context showed only the line that calls `unknownKeys`, not what it returns.

I created no throwaway repositories.

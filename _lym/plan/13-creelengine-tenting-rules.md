# Card 13 — creelengine-tenting-rules

**Create:**
- `plan:internal/creelengine#tentedSendFacts` -> `type tentedSendFacts struct`
- `plan:internal/creelengine#judgeTentedSend` -> `func judgeTentedSend(facts tentedSendFacts, sender, receiver string, wayForward func(receiver string) string) (readReceiver bool, err error)`
- `plan:internal/creelengine#judgeSlackBudget` -> `func judgeSlackBudget(budget slackBudget, day string, size, limit int64, key string) (slackBudget, error)`
- `plan:internal/creelengine#senderTentFacts` -> `type senderTentFacts struct`
- `plan:internal/creelengine#senderTentRead` -> `type senderTentRead int`
- `plan:internal/creelengine#judgeSenderTented` -> `func judgeSenderTented(facts senderTentFacts) (next senderTentRead, tented bool)`
- `plan:internal/creelengine#TestTentingRules` -> `func TestTentingRules(t *testing.T)`

**Edit:**
- `internal/creelengine#Store.refuseTentedReceiver`
- `internal/creelengine#Store.spendSlackBudget`
- `internal/creelengine#daemon.senderTented`

**Uses:**
- `internal/creelengine/doc.go`

**After:**
- `1-boardengine-hold-judgement`

**Intent:** Move the tented send judgement of `internal/creelengine/tenting.go` into pure functions, per D1 to D3; the reads stay where they are, under the store lock where they are today.

- `judgeTentedSend` is `refuseTentedReceiver`'s rule over `tentedSendFacts`: the sender's tented flag, whether the receiver was read, and the receiver's strand and tented answers from `judgeReceiver`.
  An untented sender passes with no read; a tented one asks for the receiver read; after it, a receiver that is no strand or is tented passes,
  and an untented strand refuses with `creel: %s runs inside a tent and %s does not, and creel carries no mail from a tented sender to an untented strand; nothing was posted; way forward: %s`.
  The judge calls `wayForward(receiver)` only to word a refusal, and `refuseTentedReceiver` reads the strands only when the judge asks, both as today (D2).
- `judgeSlackBudget` is the body of `spendSlackBudget`'s `state.UpdateJSON` callback: a count of another day starts afresh; a post that fits is counted;
  one that does not is refused with the `codedRefusal` whose message names the size, the limit, the key, the day and the bytes spent, its sentinel `ErrTentedSlackBudget` on a day's first refusal and `ErrTentedSlackBudgetRepeat` after, and the day marked refused.
  `spendSlackBudget` keeps its reads, its lock and its error words.
- `judgeSenderTented` is `daemon.senderTented`'s order over `senderTentFacts`: off Linux untented; an unreadable namespace or another namespace tented; no pane, tented when `paneOfPeer` returned a non-empty `unreadable`, which `senderTentFacts` carries and which is set both for a strand listing that failed and for a live strand with no pane pid;
  no tenting seam untented; an unreadable launch record tented; else the record's answer.
  `senderTentRead` names the read due next, the namespace, the pane or the launch record, so `senderTented` reads in the same order and logs the same warnings.

`TestTentingRules` is a tier0 table test in the new internal test file `internal/creelengine/tentingrules_test.go`, three sub-tables with literal facts, asserting each refusal's whole text and sentinel with `errors.Is`.
The send rows pass a literal way-forward stub; the sender rows with no pane found hold each cause of `unreadable`, a failed listing and a live strand with no pane pid, both reading tented.
Since `ErrTentedSlackBudgetRepeat` wraps `ErrTentedSlackBudget`, the row of a day's first refusal also asserts that `errors.Is(err, ErrTentedSlackBudgetRepeat)` is false.
It adds about 0.1 seconds to one tier0 run.
The tests `pattern/PATTERN-agent-addressing.md` and `pattern/PATTERN-tent-exits.md` name keep their names (D9): `TestDaemon_TentedSenderMail`, `TestStore_TentedSenderMail`, `TestDaemon_CrossHubTentedMail`, `TestStore_TentedMachineMail` and `TestStore_TentedSlackBudget`.

**ImpactSummary:** Three unexported methods of `tenting.go` call new pure rules; the store's exported verbs, the daemon protocol and every refusal's words and sentinels stay as they are.

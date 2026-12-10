# Hold an agent's held-turn notice while an answerer takes its question

A run agent that asks a marked question ends its turn and waits for the answer,
and its shuttle then mails the autonomy module a notice that the agent ended a turn without its output files and is held.
When the module had started an answerer on that question, it still forwarded the notice to the orch as a run post,
so the orch got a stop to settle that the answerer was already settling, often seconds before the answer arrived.

## What changes

- `batchHeldNotice` in `internal/autonomyengine/wait.go` now batches a held-turn notice of an agent whose question an answerer works on.
  The notice is kept on the answerer's entry in the relay record, in a new `held` field.
  It is batched only where the autonomy-route row routes the item to the module at the run's level, as for the existing wait after a relayed answer.
- `handOnQuestion` in `internal/autonomyengine/answerer.go` mails the batched notice to the orch as a run post, ahead of the question, when the answerer hands the question on:
  an escalate, a timeout, an unreadable verdict, a refused reply or a level changed meanwhile.
  It clears the notice from the entry before the question goes out, so a retried hand-on mails it once.
- A relayed answer drops the notice with the answerer's entry, since the answer reaches the agent and the notice is stale.
  An answerer ended with no hand-on, because its question was settled, moved or gone or its run left the dobby, drops it the same way.
- `endWait` now also clears every notice batched on the agent's answerers,
  so a newer post of the agent's own, or a newer held-turn notice that is not batched, supersedes the batched one.
- `mailBatched` takes the run and the notice instead of a wait, so both the wait release and the hand-on use it.
- `docs/overview.md` and the package doc in `internal/autonomyengine/doc.go` describe the hold.

## Design decisions

- The notice rides on the answerer's entry rather than on a separate wait, so it shares the entry's lifecycle:
  every path that ends the answerer either hands the question on, and the notice with it, or drops both.
- No time bound applies to the notice batched on an answerer: the answerer's own deadline, moved by its usage-limit waits, already ends it with a hand-on.
- A question whose hand-on has begun counts as no longer answered,
  so a held-turn notice arriving during a retried hand-on goes to the orch directly and drops any older batched one.

## Tests

`TestModule_AnswersAQuestionAtFull` now posts a held-turn notice while the answerer works in two of its steps.
In the answer step the orch gets nothing, during the answerer's work or after the answer is relayed.
In the escalate step the orch gets nothing while the answerer works, and then both the question and a run post quoting the agent's last message.
On the code before this change the notice reached the orch at once, so the answer step's assertion fails there.
One helper, `postHeldNotice`, builds the held-turn notice the tests post;
`TestModule_MailsTheOrchNothingForAReleasedDraftOrAnAgentWaitingOnItsAnswer` now uses it too.

## To check by hand

- The new paragraph in `docs/overview.md`, after the one on the wait after a relayed answer, should state the hold as the code implements it:
  batching while the answerer works, the notice going to the orch ahead of the question only on a hand-on,
  and its drop on a relayed answer, an answerer ended with no hand-on, or a post or question of the agent's own.

## Merge danger

**Door:** two-way
**Blast radius:** autonomy

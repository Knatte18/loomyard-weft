# Send no notices after a wake that ask for nothing

After the machine wakes from hibernation, the orch no longer gets mail about things that settle by themselves.

- **Push summary.** The threshold `fabric.push_notice_after_min` starts again when the machine wakes.
  Before, a night asleep counted as waiting time, so the summary went out before any pusher had run, and an all-clear followed.
- **Handed-on question.** When an answerer hands an agent's question on, the orch gets the question alone.
  The held-turn notice batched while the answerer worked is no longer mailed ahead of it.
  It is still recorded for the batched report.
- **Landing gate that judged no code.** Its outage notice waits until the same threshold has passed since the last wake.
  The landing keeps the parent lock and gates again meanwhile, as before.

A question, a halt and a refused push still reach the orch at once.

## Design decisions

- The push threshold restarts at the wake instead of only leaving the sleep out.
  A push owed for most of the threshold before the sleep would otherwise be reported moments after the wake.
  The minutes a summary shows are still wall time since the push became owed.
- The outage notice now goes out after the first pause, two minutes after the first failed call, also when there was no sleep.
  The landing reads the wake from the sleeps the prime's dobby records, and a sleep that broke the gate call is recorded only at the dobby's next tick.
  When that record cannot be read, the notice goes out with no further wait.
- The relay no longer stores a held-turn notice on the answerer's entry, since nothing mails it.
  A notice stored there by an older build is ignored.

The sleep case is covered with recorded sleep intervals; no real hibernation was run.

## Merge danger

**Door:** two-way
**Blast radius:** notices

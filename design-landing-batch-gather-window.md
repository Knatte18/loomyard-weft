# Finalize waits briefly to gather a landing batch

`landing-batch-gather-window` · Note · enhancement, landing, gate

## Seen

Batched landing (`landing.batch_max: 3`) worked live on 2026-11-29: three batches landed at 13:07, 13:23 and 15:28, with no failure notice.
After 15:28 runs reached Finalize one at a time, so none batched.
From 2026-11-28 to 2026-11-30, `lym gate report` gave Finalize 91 landings, about 72,900 s of the 209,300 s of all gate wall time,
about 13 minutes of slot time per landing.
Gate slots are the hub's bottleneck.

## Idea

A run reaching Finalize while another run of the same parent is close behind waits a bounded time for it,
so they land as one batch and share one Finalize gate.
A new key, such as `landing.batch_wait_min`, bounds the wait; 0 keeps today's behaviour.
"Close behind" needs a definition the Discussion settles, such as a sibling at Describe or past its last Code-Review round.

## Trade-offs to weigh

- Each landing waits up to the window, and so do the tasks that depend on it.
- A batch whose gate fails bisects, which costs more gate runs than landing alone.
- The wait must not hold the parent lock.

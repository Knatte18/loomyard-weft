# Finalize runs the whole landing gate again on a head it already passed

`finalize-gate-reruns-same-head` · Task · bug, landing, gate · running · Code-Burler-Review

## Seen

Run git-lookups-in-process, Finalize, 2026-12-18, holding the parent lock on `main` from 09:57:
the head stayed at d135580de from 09:57:40 on.

- 09:57–10:10: `lym gate test --wait --gate finalize` failed in its test runs.
- 10:10–10:11: the failed tests ran once more on the same head and passed.
- 10:11–10:16: the whole finalize gate ran again and passed; the trace logs "post-merge landing gate passed".
- 10:16: `TestCLIForm_EveryCommand` ran alone, then the whole finalize gate started a third time on the same head.

Five other runs waited at Finalize for the same parent lock meanwhile,
so each landing gate run under the lock adds its wall time to every queued landing.

## Idea

Once a landing gate passed on a head, Finalize runs no other whole gate on that head while it holds the parent lock.
A rerun of failed tests that passes settles those tests; the gate goes on from there rather than starting over.

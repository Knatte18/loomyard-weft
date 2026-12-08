# Dobby reports runs a live batten driver handles as failing or stuck

`dobby-live-driver-noise` · Task · bug, dobby, batten, orch · running · Code-Burler-Review

Bundles issues [#407](https://github.com/Knatte18/loomyard/issues/407) and [#425](https://github.com/Knatte18/loomyard/issues/425).
Both are the dobby reporting a run as stuck or failing while a live batten driver handles it.

## Case 1 (#407): the prime dobby drives a beam's members

In a hub with a beam created from the prime, the beam's dobby drives its released member tasks,
and the prime's dobby lists the same member slugs in its own runs and attempts a batten pass on each.
Each attempt fails with: `battencli: a batten driver already drives this run; way forward: lym batten status <slug> shows the run, and the live batten driver settles it.`
The prime dobby counts it as a failing pass (`failing_pass_count` rises every pass)
and mails the prime orch "batten pass keeps failing" repeatedly, although the run progresses under the beam's dobby.
`lym beam status` shows both dobbies listing the member slug; the prime line reads `failing 3x in a row: battencli: a batten driver already drives this run`.

Expected: a parent dobby leaves a nested beam's member runs to that beam's dobby,
and never counts the live-driver refusal as a failure or mails the orch about it.

## Case 2 (#425): a transient stop the driver retries

A released task's batten run failed at Worktree-Create because origin was briefly unreachable
when the start wrote the task's owner to the board.
The orch got a run-watch forward for that failure, then a second one 19 s later reading "paused; batten paused at Worktree-Create; child none".
The driver retried on its own and the run was in Run-Shed moments later.
A hand pass from the orch (`lym batten run <slug>`) was refused with "a batten driver already drives this run".

Expected: no run-watch line and no autonomy forward for a stop the live batten driver retries itself,
such as a transient origin failure at Worktree-Create; a line only once the retries give up, or the stop needs the orch.

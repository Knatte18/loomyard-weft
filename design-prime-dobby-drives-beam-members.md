# Prime dobby also drives a beam's member runs and reports 'a batten driver already drives this run' every pass

`prime-dobby-drives-beam-members` · Note · bug, dobby, batten

Imported from [issue #407](https://github.com/Knatte18/loomyard/issues/407).

Seen in a hub with a beam created from the prime: the beam's dobby drives its released member tasks, and the prime's dobby lists the same member slugs in its own runs and attempts a batten pass on each.

Each attempt fails with: battencli: a batten driver already drives this run; way forward: lym batten status <slug> shows the run, and the live batten driver settles it.

The prime dobby counts it as a failing pass (failing_pass_count rises every pass) and mails the prime orch 'batten pass keeps failing' repeatedly, although the run progresses normally under the beam's dobby.

Expected: a parent dobby leaves a nested beam's member runs to that beam's dobby, or at least does not count the live-driver refusal as a failure or mail the orch about it.

Evidence: lym beam status shows both the prime and the beam dobby listing the member slug; the prime line reads 'failing 3x in a row: battencli: a batten driver already drives this run'.
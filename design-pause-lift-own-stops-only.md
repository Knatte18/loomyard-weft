# Pause lift resumes only stops the pause caused

`pause-lift-own-stops-only` · Note · bug, dobby, tender, batten

Depends on: [`dobby-pause-lift-resume`](design-dobby-pause-lift-resume.md)

Seen in the Code-Review of dobby-pause-lift-resume (finding F4, round 1):
the dobby counts any stop a run made while a `lym tender pause` covered it as that pause's hand-back.
That includes an awaiting hand-off, or a block or failure the pause did not cause.
When the pause lifts, the dobby resumes such a run silently through batten's run-status check.

Idea: narrow the hand-back.
In `nextPauseEpisode`, skip stops whose state is awaiting (`shedengine.StateAwaiting`),
and count a failed or blocked stop only when batten raised it as a pause refusal.
Batten marks that refusal with a named kind on the run status, never by matching message text;
the status carries no such kind today.

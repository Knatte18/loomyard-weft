# Take up a run the hub restart cut

`restart-cut-run-not-resumed` · Task · bug, dobby, batten · draft

Depends on: [`review-branch-ow-followup-9b92b1`](design-review-branch-ow-followup-9b92b1.md)

After `lym beam stop --all` and `lym beam start` on a tenting hub, the run the stop cut (daily-greet) stood without a driver for over five minutes while the orch was down. The dobby did not take it up again.

Idea: the dobby resumes a cut run at start without the orch, and a test pins it.

Found in the lyt trial, docs/research/area-trial-lyt-steps-4-7.md.
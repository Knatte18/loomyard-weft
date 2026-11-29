# Drive the Record-Seed Stuck recoveries through loom resume in a tier-2 test

`record-seed-stuck-resume-test` · Task · enhancement, loom · running · Code-Burler-Review

Seen in jacquard-start-refusal, Code-Review round 1, finding F3, accepted as a gap.
Its Delivers clause and D4 ask that a tapestry run, and a jacquard run re-seeded as tapestry, each run Discussion on resume.
The landed tests stop at Discussion-Write before `lym loom resume`, and none reaches the Stuck reason's batten-pair case.

Idea: a tier-2 test using the loomcli tmux smoke fixtures and the providerless shuttle config.
For each case it follows `lym loom goto --to Discussion-Write`, `lym loom start` where needed and `lym loom resume`,
then asserts the status file shows Discussion-Write running.
First check that the providerless config lets Discussion-Write start without an LLM.

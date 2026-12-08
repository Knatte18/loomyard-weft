# Record the hub stores' figures after the first compaction

`git-repo-compact-followup-06e775` · Note · enhancement, fabric

The change description gives weft's and warp's object counts, pack counts and sizes before the first
compaction only. After the installed build's first daily compaction of each store, record the same
figures again beside the before figures, as the task asked; running it before landing would delete
live local tags, so it waits for the installed build.

The arbiter of run git-repo-compaction left this work outside the run when it ruled finding F4 of round 1 at Code-Bouncer: Accept the gap: the board entry places the first compaction after landing, so the after figures cannot be in the description before landing; they are recorded after the first daily compaction by the installed build.

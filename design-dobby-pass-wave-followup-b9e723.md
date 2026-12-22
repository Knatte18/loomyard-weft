# Driver liveness record kept fresh during a long tool call

`dobby-pass-wave-followup-b9e723` · Task · enhancement, dobby, batten

Depends on: [`dobby-pass-wave-followup-a0c69b`](design-dobby-pass-wave-followup-a0c69b.md), [`heddle-launch-la-followup-a3d1c9`](design-heddle-launch-la-followup-a3d1c9.md), [`lym-long-lived-heap-cut`](design-lym-long-lived-heap-cut.md), [`merge-in-landing-old-commit`](design-merge-in-landing-old-commit.md), [`beam-ready-own-squash-merge`](design-beam-ready-own-squash-merge.md), [`dobby-pass-wave-followup-ac39a7`](design-dobby-pass-wave-followup-ac39a7.md)

The llm driver's liveness reading uses the --until-stop waiter's beat and the driver session's hook writes (events file and activity stamp). No hook on claude or codex fires while one tool call runs, so a driver handling a yield or loop error stop that runs a tool call longer than shedverbs.DriverBeatStale (for example a gate run) reads as not driving, and the dobby gives a probe pass at each probe tick until the call ends. Closing this needs a record that a running tool call keeps fresh, which is a design outside the engine hook files. The arbiter of run dobby-pass-wave-followup-a0c69b accepted this gap when it ruled finding F3 of round 1 at Code-Bouncer.

The arbiter of run dobby-pass-wave-followup-a0c69b left this work outside the run when it ruled finding F3 of round 1 at Code-Bouncer: Option (a): accept the gap for a single tool call longer than shedverbs.DriverBeatStale. The change description's Design decisions already state it. The fixer adds one sentence to the DriverRecords.Session doc in internal/battenshed/innerrun_haltquiet.go saying that no hook writes while one tool call runs, so a call longer than shedverbs.DriverBeatStale lets the records go stale until it ends.

---
round: 2
focus:
  - "internal/gitexec/hostgate.go and internal/hostwait/hostwait.go: does the host wait that every synchronous git network call takes have a bounded duration for processes an agent blocks on, taken from the keep-warm resolver as pattern/PATTERN-daemon-wakeups.md requires, and does a refusal to wait leave the host's wait unlengthened?"
  - "internal/gitexec/gitexec.go runCoreWithin: where does the host wait sit relative to pauserecord.Network's in-flight marker, and can the orch's pause watcher or the tender's pause reports read a sleeping call as a network operation in flight?"
  - "internal/hostwait/hostwait.go NoteNetworkFailure and NoteSuccess: when a host's record file fails to decode, does a later failure or success rewrite it so the wait works again, and is a test holding that?"
  - "internal/runpusher/run.go awaitDue and nextDue: does an attempt woken by a push-now mark, as a landing's push or the board's push sets, mark a milestone as runpusher/doc.go, pattern/PATTERN-pair-remote.md and the change description say?"
  - "internal/runpusher/start.go StartMilestone and the commit seams that call it: if the milestone mark fails, is a pusher still started, and does a test drive a row's end through StartMilestone to a moved milestone?"
  - "internal/gitexec/hostgate.go remoteHost, repositoryArg and configuredURL: is the host read from the argument shapes of push, fetch, clone and ls-remote, including flags that take no value, and from a remote's push URL and rewrites?"
  - "_lym/landing/summary.md Merge danger section: does the one-word blast radius cover every git network call the diff gates?"
---

Round 1 left the host wait's cap, its placement against the pause gate and its recovery from a corrupt record as the gating questions.
The entries above name where the fixes land, so a fresh reviewer settles each against the code as it now stands.

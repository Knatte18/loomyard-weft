# Bound the ls-remote a run step makes under the remote-refs lock

`ls-remote-hang-holds-refs-lock` · Note · bug, fabric, batten

A `lym batten step` for a run hung 18 minutes in `fabricengine.lsRemoteOnce`, waiting on a WaitGroup with no git child left, under `battencli.reconcileRun` → `fabricengine.ReconcileOrigin` → `readOriginHeads`. It held the common `.git/lym-remote-refs.lock` the whole time, so every other run step, every pusher and the dobby's Bolt pull (`dobbyengine` loop → `pullBolt` → `Bolt.Fetch` → `HoldRemoteRefs`) waited behind it: the dobby's loop stood for about 50 minutes and read no triage report. Seen on 2026-12-16 after a network drop.

Idea: give the ls-remote a deadline that kills the git child and returns an error, and never wait on the WaitGroup past it; pin it with a test whose remote never answers.
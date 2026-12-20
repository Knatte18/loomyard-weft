# Name the Bolt checkout lock's holder

`heddle-launch-la-followup-a3d1c9` · Task · enhancement, fsutil, heddle · draft

Depends on: [`heddle-launch-lacks-file-entries`](design-heddle-launch-lacks-file-entries.md)

Issue #526 asks to find what holds the Bolt checkout lock for 30s. internal/lock records no holder pid or command in its lock file, so a bounded wait that runs out cannot name the holder. Record the holder (pid, command, start time) when the lock is taken, and name it in the `stayed locked` refusal of heddleengine's Renderer.read and in other bounded lock waits. The heddle run left this out because it needs a change to internal/lock, beyond the files that run touches.

The arbiter of run heddle-launch-lacks-file-entries left this work outside the run when it ruled finding F2 of round 2 at Code-Bouncer: Accept the gap: the Bolt checkout lock's holder is not named. The lock-free read and the post-wait read keep a long-held lock from failing the launch, and naming the holder needs internal/lock to record one, outside this entry's touches.

```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposal carried out for F1 (the only finding fixed as proposed).

**LOW.** Changed text: `docs/gate-farm.md`, "Disk or RAM", the new paragraph "A machine that drops its farm role … keeps its farm server running until its runs have ended and the server has removed the peers' files from its disk root, and then stops it".

The proposal disables the own-user unit without stopping it, and the docs state the result without a condition. It does not hold if the server dies or the machine reboots before the files are gone:
- `keepAndStart` has now disabled the unit (`internal/peercli/start.go:267`), so it is not started at boot.
- The peer service never starts a server without a farm role: `decideServerStep` returns `stepLeave` for `!farms && !serving`.
- Nothing else prunes the disk root, so the peers' files stay without limit.

The same holds when no server is running at the moment the role is dropped, such as after a failed release. The advice "Before leaving, run `lym peer join --farm-for none` and wait until the farm server has stopped" then reads as success while the files are still there.

The arbiter's ruling covers only a machine whose peer service runs, so this is a gap in the wording more than in the code. Qualifying the sentence, so that it applies while the server keeps running, would be enough.

I found no other case where the proposal is wrong. I checked these:
- A farm role covering all senders with no linked peer.
- The farm-user stop through the login.
- A status record from an earlier build.
- `block` of the last peer.
- Other code that stops the farm server.

Tool calls: one. I searched for other callers that stop or disable the farm server unit and read `ServerSteps.ready`, neither of which was in my context. I created no throwaway repositories.

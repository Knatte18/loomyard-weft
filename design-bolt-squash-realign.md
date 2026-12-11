# Realign every Bolt onto a squashed board branch from its last-held tip

`bolt-squash-realign` · Task · feature, fabric, git · running · Code-Burler-Review

Decision record: [Sketch](decision-bolt-squash-realign.md)

Filed from the Sketch `weft-history-squash`.

Takes: Nothing from another part. It hooks the three judges that meet the board branch's origin today: the Bolt pull rule (`internal/fabriccore/boltpull.go`, run from `fabricengine.Bolt.Pull`), `fabriccore.JudgeBranch` in the origin reconcile (`internal/fabricengine/originreconcile.go`), and the rejected-push retry `retryBoltPush` in `internal/fabricengine/pushclassified.go`. `cmd/lym/filelength_test.go` caps `pushclassified.go` at its current length, so the retry's new consult and the mover live in a new file of `internal/fabricengine`.
Delivers: D6 in every step but the reflog expiry after a realign: one fabriccore verdict for an origin tip that does not descend from the last-held tip, consulted by the three judges; the engine reads every value of the tracking ref's reflog through `gitrepo.Repo.Reflog` (not through `fabriccore.TrackingValues`), takes the newest value the local head descends from as the last-held tip, fills the snapshot with that tip's effective day and whether origin's chain holds its twin or has folded its day, and moves or replays under the board write lock and the push lock, judging again under them; every other case keeps today's `BoltSkipDiverged` path. Because D6 reads the last-held tip's effective day and origin's folded days by D2's rule, this part builds D2's effective-day step (a commit's UTC committer day, raised to its predecessor's effective day and capped at today, the chain read oldest first) and the read of the `Lym-Bolt-Squash: <yyyy-mm-dd>` and `Lym-Bolt-Squash: baseline` trailers, as pure fabriccore functions with their own tier0 rows; bolt-squash-daily builds the rest of D2 on them. D6's step that expires the reflog entries once a realign succeeds is built by bolt-squash-daily with D7.
Exports: The fabriccore realign verdict and its snapshot fields (all reflog values, the last-held tip, its effective day, twin and folded-day facts), called by the Bolt pull rule, `JudgeBranch` and the push retry in this part; the fabriccore effective-day and squash-trailer functions, called by this part's snapshot fill and later also by bolt-squash-daily's fold rule; a gitrepo first-parent read that returns each commit's committer date and message, called by this part's snapshot fill; the realign mover in `internal/fabricengine`, called by the three judges' paths in this part.

The part changes these packages:

- internal/fabriccore (about 750 changed lines)
- internal/fabricengine (about 450 changed lines)
- internal/gitrepo (about 150 changed lines)

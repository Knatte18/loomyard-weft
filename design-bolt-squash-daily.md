# Fold the board branch's history daily from the prime dobby, verified and pushed leased

`bolt-squash-daily` · Task · feature, fabric, git, dobby, pattern, docs · running · Plan-Burler-Review · plans ahead of autonomy-cells-overrides, strand-broker-daemon

Decision record: [Sketch](decision-bolt-squash-daily.md)

Depends on: [`autonomy-cells-overrides`](design-autonomy-cells-overrides.md), [`strand-broker-daemon`](design-strand-broker-daemon.md)

Filed from the Sketch `weft-history-squash`.

Takes: From bolt-squash-realign: the realign verdict and mover (D6), which D5 step 5 runs on the squashing machine and the flow test's second clone meets through the origin reconcile, and the fabriccore effective-day and `Lym-Bolt-Squash` trailer functions, which D2's fold rule builds on. The chat decision added after Discussion: the daily squash runs at the dobby's first action on a new day, with D4's retries later that day.
Delivers: D1: only Bolt's board branch is rewritten, through the layout's namespace. D2's remaining steps in `fabriccore`: the cutoff at 00:00 UTC seven days back, the fold of commits whose effective day lies before it, one baseline when no folded commit exists, one commit per missed day otherwise, each group's commit taking its last commit's tree, author and committer with dates and a message naming the group and its count, and nothing to do inside the window. D3: one `git fast-import` stream through `gitrepo` reusing trees, then the tip, group and post-cutoff checks, aborting on any mismatch. D5 steps 1 to 5 in a new `internal/fabricengine/boltsquash.go`, holding no board lock across the network, pushing through `gitrepo.Repo.UpdateRemoteBranchLeased` on the read tip, with `boltsquash.go` added to `cmd/lym/destructiveguard_test.go`'s allowlist since it holds that banned token. D7 and D6's last step: after a realign succeeds, `housekeeping.go` expires the reflog entries of the board branch, its tracking ref, the Bolt worktree's HEAD and, in the two-repository layout, `refs/remotes/origin/HEAD`, with `--expire=never --expire-unreachable=now`, and runs no prune. D4: the hub-wide `fabric.bolt_squash` key, default false, in `internal/fabricengine/config.go` and its `template.yaml` comment; the prime dobby's daily job beside the cache trim in `internal/dobbyengine`, with its stamp, last outcome and day in `dobbyengine.State`, run at the first action of a new UTC day and retried at most hourly that day, only where `boardengine.OwnedElsewhere` does not read the root as owned elsewhere (wired in `internal/beamcli/dobbydeps.go`), not while the hub is paused. D8: one event record line through `Deps.RecordEvents` per change of outcome on a day, with a new kind in `internal/hubevents`. D9: the run files one board note on the archive tags. The PATTERN changes in `PATTERN.md` and `pattern/`, and the stale lines of `docs/overview.md` and the packages' doc.go files on dobby daily work and housekeeping.
Exports: The fabriccore fold rule and its group answer, called by the squash verb in this part; gitrepo's fast-import stream writer, reflog expiry and full commit identity read, called by `boltsquash.go` and `housekeeping.go` in this part; the fabricengine squash verb and its result facts (outcome, folded groups with commit counts, old and new tips), called by the dobby's job through a new `dobbyengine.Deps` field that `internal/beamcli/dobbydeps.go` wires in this part; the `fabric.bolt_squash` key, read by the beamcli wiring in this part; the new hubevents kind, written by the dobby's job in this part.

The part changes these packages:

- internal/fabriccore (about 380 changed lines)
- internal/gitrepo (about 260 changed lines)
- internal/fabricengine (about 900 changed lines)
- cmd/lym (about 5 changed lines)
- internal/dobbyengine (about 400 changed lines)
- internal/beamcli (about 50 changed lines)
- internal/hubevents (about 10 changed lines)
- pattern (about 40 changed lines)
- . (about 4 changed lines)
- docs (about 10 changed lines)

# Copy and approve the host-git tenter policy for this hub

`hostgit-policy-approve` · Note · user, fabric · done

Since 8b174ba86, a tented merge step (`lym fabric merge-in`, `merge-stage`, `merge --continue`, `merge --abort`)
and Master's `lym webster reset --to report-head` run on the host under the host-git tenter policy.
Since 9f75b6735, so do a tented session's `git add`, `git commit` and `git reset` (one given no paths) on its own code store,
which lym's git shim sends to the strand broker.
Until that policy is in place for this hub, each of them refuses with nothing changed, naming the copy and the approval.

The operator's step, from a host shell on each machine that runs this hub's tented sessions:

1. Copy `internal/tenting/hostgitpolicy/grants.yaml` from lym's repository into the hub's config directory
   under `tenter-git` in lym's per-user state directory, named by the hash of the hub's path
   (`tenting.HostGitConfigDir`); the refusal names the exact path.
2. Approve it with `lym tenter approve`, run with `TENTER_CONFIG_DIR` naming that directory.

Close this note done once a tented merge step, Master reset or brokered commit on this hub passes.

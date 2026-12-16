# Own-user farm server: subordinate ids, a home mask and per-peer directories

`peer-own-user-runner` · Task · feature, farm, cwd · starting · Worktree-Create

Decision record: [Sketch](decision-peer-own-user-runner.md)

Depends on: [`peer-link-core`](design-peer-link-core.md)

Filed from the Sketch `lym-peer-mesh`.

Takes: The decision record's D6 whole, and the `--own-user` serving mode peer-link-core records in the peer record. The server's outbound SSH sessions to its senders are peer-ssh-entry-link's.
Delivers: Per-peer pairings, run trees and stores under the install directory and the RAM root in both modes, a runner mounting only its own run's tree and its own peer's stores, and removal at start of the directory of each peer the D1 record no longer approves. Own-user mode: the server started by `lym machine start` while serving is on in own-user mode, in its own user namespace mapped through `newuidmap` and `newgidmap`, a tmpfs over `/srv` holding the RAM root, the install directory and toolchain parent under the user state dir bind-mounted at `lymdirs` paths, runners as subordinate ids with the serving user's home masked; the own-user start probe refusing with D6's named checks; releases installed through `lymrelease.Install` under `lymdirs.ReleaseInstallLockName`, a restart once runs drain, a Hello that takes releases and a refused Update frame.
Exports: the `lymdirs` own-user names, read by `internal/farmserve` here; the own-user start mode of `lym farm serve`, called by `lym machine start` in `internal/machinecli` here.

The part changes these packages:

- internal/farmserve (about 1650 changed lines)
- internal/lymdirs (about 60 changed lines)
- internal/machinecli (about 120 changed lines)
- cmd/lym (about 50 changed lines)

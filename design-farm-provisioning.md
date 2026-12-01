# The caller provisions the farm: its Go distribution and the OS packages a tier run needs

`farm-provisioning` · Task · feature, gate · starting · Worktree-Create

Decision record: [Sketch](decision-farm-provisioning.md)

Depends on: [`farm-pair-bootstrap`](design-farm-pair-bootstrap.md)

Filed from the Sketch `remote-gate-farm`.

Takes: farm-core-connect's hello and connection, farm-tier-run's grant path, farm-start-probes' readers and recordings. D8 whole: the hello's Go version, git and tmux lines and packages; the caller's GOROOT sent once with every link resolved and kept in the Go directory by version; the caller naming gcc, git, tmux and jq for loomyard; the install through the installer seam before any grant, with apt-get update and the install argv and environment D8 gives, the 300 s lock bound as a named constant and the update retried every 5 s while a lock is held; the package-name rule; a failed install marking the farm down for that caller. The apt-get stand-in and its tier1 contract test as the Constraints give them. The root apt-get recordings must be committed under internal/farmserve/testdata/apt-get/ before this part's run writes the D8 tests; a run that finds them missing asks its parent for them, as the Auto-mode assumptions say.
Delivers: A farm on a fresh base distro brought to the caller's exact Go version and the tier run's OS packages with no hand install.
Exports: the installer seam and the provisioning state in the hello.

The part changes these packages:

- internal/farmserve (about 800 changed lines)
- internal/farmlisten (about 400 changed lines)
- internal/farmwire (about 100 changed lines)

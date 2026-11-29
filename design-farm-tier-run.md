# A tier run on the farm: farm lease and queue, the tree into a RAM root, the runner, fallback and the host in records

`farm-tier-run` · Task · feature, gate, git, reconcile · draft

Decision record: [Sketch](decision-farm-tier-run.md)

Depends on: [`farm-core-connect`](design-farm-core-connect.md)

Filed from the Sketch `remote-gate-farm`.

Takes: farm-core-connect's farmwire mux and frozen handshake, its listener and server connection, the executor seam and internal/gaterun's attempt API. Of D3 it builds the 8 MiB per-run buffer and the cancel of a run whose client does not drain it. D4 whole but the runproc registration: the unix socket under the hub's gate directory carrying the farmwire protocol version, one authenticated farm at a time, the single-instance start by a gate call, the drain on a replaced binary or a key turned off, and the bind failure shown in lym gate status. Of D6: a tier run goes to the farm only when both keys are set and the listener reports a farm up. Of D10 every clause but D13's trim before the free-space answer: the RAM root tmpfs at /srv/lf with size=16g, its reuse with a remount, the run directory with tree and its siblings, the lymtemp root in tmp, the internal/gitrepo tar stream of tracked and untracked unignored files with both exclude sets, git init with no commit, deletion after the run, the sweep once the lock is held, and the 4096 MB check answering busy. D12 whole but the PID-namespace kill, which farm-runner-namespaces builds; until then the runner ends its process tree through gaterun's process group. The test-only non-root mode and its user and mount namespace helper of the Constraints start here, since the server now mounts the RAM root. The runner sets HOME and TMPDIR from the run's siblings per D10; D11's full environment is farm-runner-seccomp-env's. D14 whole but the end of a runner through its PID namespace. D16, D17 and D18 whole. A tier shell's systemd scope from gate-runs-low-cpuweight-scope finds no scope starter inside the runner and keeps its nice fallback.
Delivers: A go-json tier run of an opted-in hub goes to the farm when a farm is up, runs its rendered commands there under gaterun's guards on a RAM copy of the worktree, and streams output and one result message back to the caller's counter; any pre-run failure runs it locally, a no-verdict or retried attempt reruns once locally under a local lease; the record carries Host and transfer seconds, lym gate status shows the farm and each holder's host, and lym gate report splits by host.
Exports: the farm lease in internal/gateslot and its request over the listener socket; the farm queue report (holders' starts, expected run times, holds) that farm-chooser reads; gateslot.RunRecord.Host; the run request and result frames; the runner mode of lymfarm; the gaterun runner entry that farm-runner-seccomp-env gives its override set.

The part changes these packages:

- internal/gatecli (about 1300 changed lines)
- internal/gateslot (about 400 changed lines)
- internal/farmlisten (about 900 changed lines)
- internal/farmserve (about 1200 changed lines)
- internal/farmwire (about 250 changed lines)
- cmd/lymfarm (about 150 changed lines)
- internal/gaterun (about 200 changed lines)
- internal/gitrepo (about 200 changed lines)
- internal/buildvcs (about 60 changed lines)

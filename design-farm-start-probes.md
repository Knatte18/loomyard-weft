# The farm server's start probes and lymfarm --probe

`farm-start-probes` · Task · feature, gate · starting · Worktree-Create

Decision record: [Sketch](decision-farm-start-probes.md)

Depends on: [`farm-runner-seccomp-env`](design-farm-runner-seccomp-env.md)

Filed from the Sketch `remote-gate-farm`.

Takes: farm-runner-namespaces' namespace and mount steps and farm-runner-seccomp-env's filter step, which the namespace probe runs. D9 whole: the closed-port probe within 1 s, the namespace probe, the swap, wsl.conf interop and Windows-drive mount refusals read through one injected set, the cause lines, the wsl --update way forward on a failed seccomp step, and the down reason in lym gate status. Of D7 it builds the --probe flag: every start probe and the handshake's local self-check over a fixed test token, the handshake version printed on success, and one exit code for a machine probe failure and another for the binary's own failure. The recordings of /proc/swaps, /proc/mounts and wsl.conf the Constraints name, each with its source, date and version, go under internal/farmserve/testdata.
Delivers: A server that refuses to start on a machine set up wrongly, naming the cause; lymfarm --probe telling a bad machine from a bad binary.
Exports: lymfarm --probe and its two failure exit codes, which the start script of farm-pair-bootstrap and the update of farm-self-update read; the production readers of swaps, mounts and wsl.conf, which farm-provisioning's stand-in tests run over every recording.

The part changes these packages:

- internal/farmserve (about 950 changed lines)
- cmd/lymfarm (about 80 changed lines)

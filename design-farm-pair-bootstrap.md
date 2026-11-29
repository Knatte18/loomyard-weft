# Pairing end to end: the start script fetches and probes lymfarm, and a running server joins new pairings

`farm-pair-bootstrap` · Task · feature, gate · draft

Decision record: [Sketch](decision-farm-pair-bootstrap.md)

Depends on: [`farm-start-probes`](design-farm-start-probes.md), [`farm-chooser`](design-farm-chooser.md)

Filed from the Sketch `remote-gate-farm`.

Takes: farm-core-connect's pair command, start script and server lock; farm-start-probes' --probe exit codes; farm-tier-run's run directories. Of D2 it builds the start script's run logic: CR stripping, the installed server's --probe and exec, the kept previous binary tried the same way, the stop with the cause and a key press on a machine failure, and the fetch over /dev/tcp from the first candidate that answers through the listener's bootstrap request, written to a temporary name, checked with sha256sum and --probe before the rename and exec, and deleted on a failed check; the bootstrap request serving only binaries a pairing of this hub named; the pairing handed on stdin; the root-only handoff socket through which a start finding the lock held hands its pairing to the running server and exits; and the drain of a running server handed a pairing of another handshake version, with the handing start waiting for the lock.
Delivers: One pasted command pairs a fresh distro: the start script fetches, checks and starts lymfarm, later starts reuse it, and a new pairing or a second start joins the running server without sweeping its live runs.
Exports: the listener's bootstrap request and the server's handoff socket.

The part changes these packages:

- internal/farmserve (about 500 changed lines)
- internal/farmlisten (about 200 changed lines)
- internal/gatecli (about 450 changed lines)
- cmd/lymfarm (about 50 changed lines)

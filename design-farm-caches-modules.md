# The farm's build and module caches stay in RAM under one bound, and the caller sends the modules a run needs

`farm-caches-modules` · Task · feature, gate · starting · Worktree-Create

Decision record: [Sketch](decision-farm-caches-modules.md)

Depends on: [`farm-provisioning`](design-farm-provisioning.md)

Filed from the Sketch `remote-gate-farm`.

Takes: farm-tier-run's grant, RAM root and queue report, farm-runner-seccomp-env's GOPROXY and GOSUMDB settings. D13 whole: one GOCACHE in the RAM root shared by every run; the 8192 MB bound over the cache, the prebuilt binaries and the logs; a grant over the bound, or under the free-space floor, holding new grants until active runs end and trimming least recently used files, never a binary in use, to three quarters of the bound; the hold in the farm's queue report; the caller sending the cache/download entries of go.sum modules the farm lacks, after go mod download of those its own cache lacks, and running the tier locally when one still cannot be sent. Of D10 it builds the trim before the free-space answer: when short the server trims, and answers busy while still short.
Delivers: Warm, bounded caches on the farm and module-complete runs with no module source on Septim.
Exports: the trim and the module request in the farm protocol.

The part changes these packages:

- internal/farmserve (about 700 changed lines)
- internal/farmlisten (about 250 changed lines)
- internal/gatecli (about 350 changed lines)

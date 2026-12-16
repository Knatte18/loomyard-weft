# The serving machine's peer runs in lym farm watch and the hub view, releases over every peer link, and the docs

`peer-watch-release-docs` · Task · feature, farm, cwd, docs, heddle · starting · Worktree-Create

Decision record: [Sketch](decision-peer-watch-release-docs.md)

Depends on: [`peer-placement-keep-off`](design-peer-placement-keep-off.md)

Filed from the Sketch `lym-peer-mesh`.

Takes: The decision record's D8, D9 and D10 whole, D5's step of the peer setup script that makes D8's status directory, and the work of every earlier part of this project, which `docs/gate-farm.md` describes.
Delivers: The server's status record of peer runs in a `lymdirs` directory per mode, masked from every runner; `lym farm watch` rendering it at most once a second; the peer setup script making the status directory and, on a farm-only machine, keeping a `lym farm watch` window beside the `lymfarm SSH` window; the hub view's `gate-runs` panel grouping peer runs by sending machine and hub and its farm panel listing the D1 record's peers. Release frames over every peer link in both directions, a peer of another build taking no runs. `docs/gate-farm.md` on peers as D10 lists, and the **peer** and new **farm** lines in `internal/heddleengine/glossary.md` and a **peer** line in `glossary-core.md`.
Exports: the status record writer, called by `internal/farmserve` at every peer-run change here; its reader, called by `lym farm watch` and `internal/hubview` here; the `lymdirs` status directory names, read by the writer and the peer setup script here.

The part changes these packages:

- internal/farmserve (about 600 changed lines)
- cmd/lym (about 60 changed lines)
- internal/hubview (about 350 changed lines)
- internal/peerengine (about 70 changed lines)
- internal/lymdirs (about 30 changed lines)
- internal/farmlisten (about 450 changed lines)
- docs (about 350 changed lines)
- internal/heddleengine (about 15 changed lines)

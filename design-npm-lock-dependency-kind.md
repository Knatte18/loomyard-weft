# The npm-lock dependency kind, hub and farm side, with the run-preparation seam

`npm-lock-dependency-kind` · Task · feature, farm, gate, pattern

Decision record: [Sketch](decision-npm-lock-dependency-kind.md)

Depends on: [`typescript-scope-row`](design-typescript-scope-row.md), [`counter-kind-registry`](design-counter-kind-registry.md), [`glyph-alphabet-neutral`](design-glyph-alphabet-neutral.md), [`import-closure-node-dist`](design-import-closure-node-dist.md)

Filed from the Sketch `typescript-support`.

Takes: lymdirs' per-kind dependency roots from counter-kind-registry; the typescript row and its run_settings from typescript-scope-row. Node 20 or later and npm on this machine for the recorded lock and the real-npm test (first Open risk). If a pinned npm fact proves false, the record's added F1 decision states the fallback: npm-lock's farm side keeps runs local with a cause naming the missing metadata, or D13 sends foreign-platform optional tarballs too.
Delivers: D13 whole: npm-lock's hub side in farmlisten reading package-lock.json version 2 or 3 through its packages map at any node_modules/ depth, skipping the root, workspace, link and inBundle entries and entries whose os, cpu or libc exclude the farm, requiring an https resolved URL and a sha512 integrity, local causes for an absent or version 1 lock, a non-registry source, no sha512, and a 401 or 403 fetch; the farmwire function folding version and hex digest into Version; fetching into npm-lock's fetch directory with its sha512 check; recorded lock cuts named in a sources file. D14 whole: npm-lock's server side in farmserve laying each tarball at _cacache/content-v2/sha512/<hex 0-2>/<hex 2-4>/<rest>, the content file as held marker for markUsed and trim, the run-preparation method on server dependency kinds creating <temp>/npm-cache/_cacache with its content-v2 link and returning npm_config_cache, empty settings, the usageMarker marking; the kind declared in langtable and the typescript row's farm dependencies set to npm-lock. PATTERN-sole-parsers' background lists the package-lock.json parser.
Exports: npm-lock's hub and server kinds, called through farmlisten's hubDependencyKinds and farmserve's serverDependencyKinds registries in this part; the run-preparation method, called by farmserve's run setup in runsession.go in this part; the farmwire npm version fold, called by farmlisten's npm-lock fetch and farmserve's npm-lock layout in this part.

The part changes these packages:

- internal/farmlisten (about 820 changed lines)
- internal/farmwire (about 45 changed lines)
- internal/langtable (about 35 changed lines)
- internal/farmserve (about 870 changed lines)
- internal/gatecli (about 30 changed lines)
- pattern (about 5 changed lines)

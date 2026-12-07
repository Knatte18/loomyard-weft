# Make node-dist's bin/npm and bin/npx run on the farm

`import-closure-n-followup-2745ef` · Task · enhancement, farm · running · Code-Burler-Review

The node-dist toolchain kind (internal/farmlisten/node.go, keptNodeDistEntries) sends bin/npm and bin/npx as resolved copies of lib/node_modules/npm/bin/npm-cli.js and npx-cli.js, as D12 asks. Node resolves their require('../lib/cli.js') from the copy's own path, so on the farm both fail with "Cannot find module '../lib/cli.js'". Review round 1 of import-closure-node-dist confirmed this against an official Node tarball. The npm-lock-dependency-kind part runs npm ci on the farm, so it must make them work there. Two ways: the kind sends bin/npm and bin/npx as small scripts that exec node on lib/node_modules/npm/bin/npm-cli.js (and npx-cli.js), or the toolchain stream carries links that stay inside the root, which changes writeToolchainRoot's regular-files-and-directories contract and needs farmserve's extract to accept a link entry. That part's D14 real-npm acceptance test proves the fix.

The arbiter of run import-closure-node-dist left this work outside the run when it ruled finding F1 of round 1 at Code-Bouncer: Accept the gap. bin/npm and bin/npx travel resolved as D12 asks, and they are made to run on the farm in npm-lock-dependency-kind, the first part that runs npm there.

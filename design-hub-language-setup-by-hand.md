# A new TypeScript hub needs its gate, lens and farm config typed by hand

`hub-language-setup-by-hand` · Task · enhancement, config, gate · draft

Depends on: [`ts-worktree-no-node-modules`](design-ts-worktree-no-node-modules.md), [`fresh-hub-reconcile-notice`](design-fresh-hub-reconcile-notice.md), [`tenter-config-di-followup-606710`](design-tenter-config-di-followup-606710.md)

Seen in the TypeScript sandbox hub trial (docs/research/typescript-hub-trial.md), 2026-12-11.

`lym fabric clone` of a repository holding package.json, package-lock.json and vitest tests leaves gate.scoper none and no tiers. The operator then sets, from docs/typescript-hub.md, the scoper, the build command, a whole tier0 block, inert paths, refuse_raw, the farm keys and lenses.lens_set. A preset per language row, applied on request, would replace the copying.
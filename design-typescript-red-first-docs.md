# The typescript-checkout red-first kind on a shared helper, row-neutral stencils, and the TypeScript docs

`typescript-red-first-docs` · Task · feature, gate, loom, stencil, darn, docs

Decision record: [Sketch](decision-typescript-red-first-docs.md)

Depends on: [`npm-lock-dependency-kind`](design-npm-lock-dependency-kind.md), [`autonomy-draft-release-orch`](design-autonomy-draft-release-orch.md), [`trial-profile-sonnet-driver`](design-trial-profile-sonnet-driver.md), [`counter-kind-registry`](design-counter-kind-registry.md), [`import-closure-node-dist`](design-import-closure-node-dist.md), [`typescript-scope-row`](design-typescript-scope-row.md)

Filed from the Sketch `typescript-support`.

Takes: The typescript row, the test-side rule of each import reader, the vitest counter and its recordings, node-dist and npm-lock from the parts before it.
Delivers: D10 whole: the typescript-checkout red-first kind in langtable and gatecli's red-first registry; one neutral helper in internal/gatecli for the checkout, the worktree build when the linked directory is missing, the link, the per-tier run and the JUnit judgement, called by python-checkout and typescript-checkout; buildsFirst reading the row's red_first_shared_build so python-checkout runs no build in the checkout; python-checkout running gate.build in the worktree when the root holds no .venv; classnames joined to the tier's dir; the four-step judgement and the unjudged causes. D1 and D2 completed: the row's red_first set to typescript-checkout, and their criterion. D7 whole: the plan overview block, darn-template-write.md's red-first prose, the darn recipe's red-first comment, loomshed.NewRedFirstGate's comment and internal/gateslot/template.yaml name the hub's row and D3's counter kinds, not a fixed language list. D17 whole: docs/typescript-hub.md (new), docs/languages.md's row, kinds, counter concern and Adding a language steps, docs/python-hub.md's Red-first section, and docs/gate-farm.md's node-dist, npm-lock, per-kind dependency directories, run-preparation seam and install through the hub's build.
Exports: the neutral red-first helper, called by gatecli's python-checkout and typescript-checkout runners in this part; typescript-checkout, called through gatecli's redFirstKinds registry for a row naming it in this part.

The part changes these packages:

- internal/gatecli (about 820 changed lines)
- internal/langtable (about 25 changed lines)
- internal/gateslot (about 10 changed lines)
- contracts/stencils/loom (about 10 changed lines)
- contracts/stencils/darn (about 6 changed lines)
- contracts/recipes (about 5 changed lines)
- internal/loomshed (about 5 changed lines)
- docs (about 400 changed lines)

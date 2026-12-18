# Card 6 — package-lines-name-peer-start

**Edit:**
- `lymnet/farmserve#machine.provision`
- `lymnet/farmserve/doc.go`
- `internal/gatecli#runFarmPair`
- `internal/gatecli#farmLackingWarning`
- `internal/gatecli#TestFarmLackingWarning`
- `internal/gatecli#TestFarmPair`
- `internal/gatecli/doc.go`
- `internal/gateslot#FarmConfig`
- `internal/gateslot/doc.go`
- `internal/gateslot/template.yaml`

**After:**
- `5-approve-from-pending`

**Intent:** D9 and D13: an approval now carries each hub's OS packages into the peer setup script, so no line sends the operator to install a hub's lacking packages by hand.

peer-start-root-steps worded the lacking-package lines as the farm machine's root step `sudo apt-get install --no-install-recommends <packages>` in its distribution, because no root step of the farm machine's `lym` installed a hub's packages until D13 carried them.
Card 5 carries them: the peer setup script installs the approved hubs' packages, and `LackingRootSteps` names it when one lacks.
Each such line now names `lym peer start` on the farm machine, which prints the peer setup script that installs them, and, for a package a hub added after the farm machine approved it, the new approval of that hub there (`lym peer approve <hub machine>`), which records the package.
The lines are found by `grep -rn "apt-get install" --include=*.go --include=*.yaml internal lymnet` over the tree once peer-start-root-steps landed, keeping the hits that name a hub's packages and leaving `internal/machinesetup`'s own installer, the root-step scripts `peerengine` renders and comments on a language's own system packages:
`machine.provision`'s lacking-package refusal and its doc comment's package sentence, `farmserve`'s `doc.go` sentence on the named packages, `runFarmPair`'s lacking line, `farmLackingWarning`, `gatecli`'s package doc, `FarmConfig.Packages`' comment, `gateslot`'s doc line on the packages key, and the template's comment on `packages`.
Each keeps its other wording and its shape.

Tests asserting the old text want `lym peer start`: `TestFarmLackingWarning` (tier0) and `TestFarmPair`'s lacking line (tier1), found by `grep -rn "apt-get install" --include=*_test.go internal lymnet`.
They add no time to a tier0 run.

**ImpactSummary:** Wording of the lacking-package refusal, pair line, warning and their doc and template comments, and the two tests that assert it; no behaviour changes.

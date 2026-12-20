# Folding beamcli's tick and landing tests into two flows

The card 30 gate's cold fixer edited the flow test and left `if err :=primeDeps...`, which `gofmt` rejects, while the gate still passed.
A later call's fixer reply said the card gate "did not run" (farm build mismatch), although the same output listed passing tier runs, so the reply described an earlier state.

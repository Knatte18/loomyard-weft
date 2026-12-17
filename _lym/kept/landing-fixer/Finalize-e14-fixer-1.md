verdict: fixed

## Parent changes

## Fixes

- `bcbe88016` fixes `TestDriverStencil_IsRecipeBlind` in `cmd/lym`: line 166 of `contracts/stencils/shed/shed-template-driver.md` named the literal `lym loom`, which the recipe-blind driver stencil forbids. The line now refers to the edit directive's `output-paths` verb and keeps its meaning, since the edit directive filled into the driver names the full command. The test passes in tier 2.

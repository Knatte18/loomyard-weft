The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/rename-jacquard-to-arras/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/boardengine.TestLoad_ReadsTheArrasRecipesFormerNameAsArras:
internal/boardengine/store_test.go:323: GetTask(work).Recipe = "jacquard"; want "arras"
internal/boardengine/store_test.go:333: saved recipe = "jacquard"; want "\"arras\""

github.com/Knatte18/loomyard/internal/shedcli.TestRecipes_KeySet/exactly_batten,_darn,_hardener,_arras,_motif,_pawl,_raddle,_sampler_and_tapestry:
internal/shedcli/table_test.go:51: sorted recipes keys = [arras batten darn hardener motif pawl raddle sampler tapestry]; want [batten darn hardener arras motif pawl raddle sampler tapestry]

gate test: failed runs: tier1 (exit 1); the exit code is tier1's

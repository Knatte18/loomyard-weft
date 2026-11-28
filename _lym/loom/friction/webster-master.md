# Webster Master: forking the board viewer batches

Batch 01 stopped as `waiting` on `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain`:
the plan lands exported `boardengine` functions in cards whose `main` caller only arrives in a later batch.
The parent allowed temporary `testOnlyCodeAllowed` entries, and the batch had to be begun and forked a second time.
A plan that splits a function from its `main` caller across cards needs that allowance stated up front.

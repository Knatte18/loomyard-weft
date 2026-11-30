# Pinning the status bytes of a code-tip settle in shed's tests

Card 1 told the test to spell the code-tip trailer as `fabriclayout.WarpSHATrailerKey`, which the fabric-vocabulary guard rejects outside fabric's owner set.
The card gate runs tier0 over the card's packages only, so the break surfaced at the batch gate's guard step.
The fix adds `hubforge.CodeTipTrailerKey`, a side-free name for the same key; later cards that read or plant that trailer outside the owner set need it too.

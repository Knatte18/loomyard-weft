# Name the sampler land key once

`sampler-land-key-constant` · Note · enhancement, loom

Depends on: [`review-branch-own-session`](design-review-branch-own-session.md)

The `sampler.land` key is the literal "land" in `samplerSettingLookup` (internal/loomcli/samplerwiring.go) and in samplerengine's `ConfigSpec` Categories map, against PATTERN-code-conventions' one named constant. A rename that misses the loomcli copy would let a review's Finalize land the author's branch.

Idea: declare `LandKey = "land"` with a doc comment beside `configModule` in internal/samplerengine/config.go, use it as the Categories key, and compare `key == samplerengine.LandKey` in `samplerSettingLookup`. The struct tag stays a literal.
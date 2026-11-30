# Turn tier0 test cache on and watch the build cache grow

`tier0-cache-on-and-measure` · Note · enhancement, gate

Depends on: [`tier-result-cache-back`](design-tier-result-cache-back.md)

## Seen

`tier-result-cache-back` adds `gate.tiers.<tier>.test_cache`, default false: a caching tier runs without `-count=1` and keeps its own cache entry per tier.
It leaves the hub steps to after its landing.

## Idea

Once it lands, the orch sets `lym config gate --set tiers.tier0.test_cache=true` from the prime.
Then record the size of the Go build cache daily for a few days, and keep the setting only if its growth stays bounded.

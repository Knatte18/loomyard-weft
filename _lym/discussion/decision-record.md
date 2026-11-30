## Goal

```markdown
## Seen

`docs/research/gate-cpu-study.md` (2026-11-30): from 11-26 to 11-30, 218 000 packages were launched, 24 % of them repeats of a package another tier of the same call had launched.
A test binary is never cached, so each tier run links it again, at 0.2 to 1.2 CPU-seconds a link: about 3 to 18 CPU-hours in five days, an estimate.

## Idea

Run a call's tiers in one `go test`, since `LYM_TEST_TIER` accepts a range, or build each binary once per call and run it per tier.
It changes how tiers are timed, capped and reported, so it is large; weigh it after `tier-result-cache-back`, which also saves links.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-11-30): Tier0 now keeps its test result cache

Decision: tier-result-cache-back landed (c8da29a65) and the hub's gate.yaml sets tiers.tier0.test_cache: true. The entry's premise that a test binary is never cached no longer holds for tier0: go test reuses a cached result and skips the link for an unchanged package. Measure and cut the link cost for the packages a gate call still runs, and do not count links the cache already skips.

Rationale: The landing changed the cost the entry was written against.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

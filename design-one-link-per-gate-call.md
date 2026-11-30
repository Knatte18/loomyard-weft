# Link each test binary once per gate call

`one-link-per-gate-call` · Task · enhancement, gate · starting · Worktree-Create

Depends on: [`tier-result-cache-back`](design-tier-result-cache-back.md)

## Seen

`docs/research/gate-cpu-study.md` (2026-11-30): from 11-26 to 11-30, 218 000 packages were launched, 24 % of them repeats of a package another tier of the same call had launched.
A test binary is never cached, so each tier run links it again, at 0.2 to 1.2 CPU-seconds a link: about 3 to 18 CPU-hours in five days, an estimate.

## Idea

Run a call's tiers in one `go test`, since `LYM_TEST_TIER` accepts a range, or build each binary once per call and run it per tier.
It changes how tiers are timed, capped and reported, so it is large; weigh it after `tier-result-cache-back`, which also saves links.

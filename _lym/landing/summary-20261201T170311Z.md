# Card gate runs its tiers' repository-wide guards; fslink guard moves

A card could pass `lym gate test --gate card` while breaking a repository-wide `//lym:guard` test.
The card key planned no guard step, so the break surfaced at the batch gate, or at landing,
in front of a session without the card's context and sometimes charged to a later card.
Three cases showed it: a test name a vocabulary guard rejects, a write that broke the uncontained-write guard,
and a raw `os.Symlink` that only the landing-only fslink guard would catch.

## What changes

- **`--gate card` plans the guard step again, limited to its own tiers.**
  The step takes the `//lym:guard` tests of the tiers the `card` key lists, and of the tiers those cover:
  tier0 under the template's key.
  Watched guards still run only when a change since the parent merge base concerns them,
  and a `//lym:only` guard still runs only at the keys its marker names.
  A higher tier's guard tests, whose run builds and vets the whole module, still wait for `--gate batch`.
  `--guards` on a card call takes every guard test, as before.
  The call's stderr line names the guard tiers it runs and says the batch key runs every guard test.
- **The raw link-call guard moves from `cmd/lym` to `internal/fslink`.**
  `TestFslinkOnly_NoRawLinkCalls` and its fixture test now live in `internal/fslink/linkcalls_enforcement_test.go`.
  They drop `//lym:only parent-align finalize`.
  The scan was landing-only because `cmd/lym`'s test binary is too heavy to build at every task gate.
  In `internal/fslink`'s own binary it runs in every task gate's guard step, the card gate's included.
- The `gatecli` package doc and help text, the `gate.yaml` template comment, the plan spec's per-card and per-batch bullets,
  the Webster implementer and Weaver batch stencils, `PATTERN-test-speed` and `PATTERN-lym-files` state the new behaviour.
  The implementer stencil now sanctions the guard-test fix at a card gate as well as at the batch gate.

## Design decisions

- **The card gate's guard step stops at its own tiers.**
  An earlier change dropped the card gate's guard step because it cost 8.1 of 28.7 card gate minutes per implementer row
  (`docs/research/webster/gate-time-2026-11-28.md`).
  That step then included a tier1 run of `go build ./...`, `go vet` and the tier1 guard tests.
  The tier0 guard tests are the cheap part:
  the same study put their return to a card gate over the cards' own packages at about 4.4 minutes per row.
  The tier1 part stays at the batch gate.
  These are estimates from earlier runs; no row has run under the new split.
- **The fslink scan moves rather than becoming a lint step.**
  A lint step needs a production package of its own and a hub opt-in on the `card` key.
  Moving the test needs neither, and the test's last measured time was 0.3 s.
  The other landing-only `cmd/lym` guards keep their marker: each scans for several packages' rules,
  so no one small package owns it.
- **Plan writing and plan review do not check prescribed names against the guards.**
  With the card gate running the tier0 guards, the card's own gate reports such a name before its commit.
  That is the same signal a plan-time check would give, without a second copy of each guard's rule in prompt text.

## To check by hand

- A card whose change breaks a tier0 guard test outside its packages now fails its own card gate.
  The card gate's cold fixer gets the failure first.
  It leaves a fix that would change a card's scope, so the implementer may then fix the guard under the sanctioned guard-test deviation.
- Card gate time per row rises by the tier0 guard tests the card's listed run does not cover.

## Merge danger

**Door:** two-way
**Blast radius:** gate

The hub setting `gate.gates.card` keeps its form, but its call now runs a tier0 guard step.
A mistake here makes card gates fail or run longer in every implementer row.
No config value or record format changes, and a revert restores the previous split.

# Support log — test-cut-gate-report

## Interview

### Turn 1 — exploration (autonomous, no operator)

Read the board entry, the board, `lym loom peers`, the peer record of `test-cut-shuttle` for the shape the project's records take,
the `farm-keep-runs-on-septim` record, `pattern/PATTERN-test-speed.md` and the discussion spec.
Three explore subagents mapped the farm tests of `internal/gatecli`, its other tests, and `internal/reportengine`'s tests.

Findings that settled the design:

- `internal/gatecore/` already holds `gatecli`'s scope, green, marked, tier-run and detached-call rules as pure functions with tables, and `lymnet/farmcore/` holds the farm route rules.
  The cut in `gatecli` is mostly deleting re-checks and moving a few leftover decisions, chiefly the farm fallback outcome.
- `internal/reportengine`'s tests are all `tier0` over a fake of its own `Reader` seam; no rule needs moving.
- Neither package has a `tier1` cost baseline, so D7 measures before and after with a `--no-carry` tier1 call, as the shuttle record does.
- No `pattern/*.md` background names a test of either package; `PATTERN-gate-farm` names `gatecli`'s tests as holding the SSH-user refusal.
- `farm-keep-runs-on-septim` edits `internal/gatecli/farmchoice.go` and adds tests there: an open risk for the parent.

### Turn 2 — lens review

Every lens returned a report; each is saved beside this log.
Duplicates merged across lenses are listed once with every lens that raised them.

- existing-paths, bound-breaker (BLOCKING): farm decisions moved into `gatecore` break `PATTERN-leaf-packages`, whose `gatecore` section holds decisions outside the farm. Fixed: D2 keeps farm rules in `gatecli` as unexported pure helpers; Constraints name the pattern.
- existing-paths (MEDIUM): a `gatecore` fact struct would re-spell `farmcore` values. Fixed by the same change; no farm fact reaches `gatecore`.
- interactions (BLOCKING), bound-breaker (MEDIUM): new `gatecore` tests raise its test count against the Constraint. Fixed: rows of existing `gatecore` tests; a new top-level test only with a stated baseline raise, named in the change description; Constraint narrowed.
- interactions (MEDIUM): `choosePeerFarm` reads the peer record, and the stay-here reasons are `farmcore`'s answer. Fixed: those subtests go under D5; the switch-off case stays a flow step; a missing `farmcore` case becomes a board note.
- walkthrough (LOW): the `farmcore` bar-to-cause translation was left untabled. Fixed: it joins the farm fallback rows in `gatecli`.
- bound-breaker, walkthrough (MEDIUM): D3's reason for deleting `strandrig_test.go` confused the production `newStrandRig` with the test rig. Fixed: D5 judges that test like any other.
- existing-paths (LOW): `tier0` tests could call spawning rig helpers unseen by the purity scan. Fixed: D3's bound and a review criterion.
- interactions, walkthrough, bound-breaker (LOW): the kept SSH-user refusal test was unnamed and asserted by wording. Fixed: D5 names `TestFarmPair`, asserted on the refusal and the Go-filled users.
- bound-breaker (LOW): the `//lym:only` bound held one way only. Fixed: a step keeps exactly its marker keys.
- walkthrough (MEDIUM), against board-scope and bound-breaker: D6's `tier2` premise is false. Fixed after a check: the only `tiergate.Require(t, 2)` in `internal/gatecli/scope_test.go` is in a fixture string; tags are `tier0,tier1`.
- walkthrough (MEDIUM): D7 named no proof the measuring call reached the package. Fixed: `tier_runs` entry and matching `measured` time, in D7 and its criterion.
- board-scope (LOW): the entry's subagent-per-package instruction was missing. Fixed in the plan-writer notes.
- leanness (LOW): D3's helper list and D4's file list are call-site enumeration. Fixed: reduced to the rule with examples.
- leanness (LOW): Constraints repeated D2's and D3's bounds; tallies in D3 and the notes. Fixed: cut.
- leanness (LOW): D7's rationale repeated the snapshot table. Fixed: it points at the table.
- leanness (LOW): D2's criterion said exported with no source. Fixed: D2 states it.
- leanness (LOW): D6 restates the entry. Rejected: noted as emphasis only; Plan reads the record.

## Rejected alternatives

- A new core package for `gatecli` beside `gatecore`: `gatecore` already is that package, and a second one would split the rules.
- Moving farm rules into `lymnet/farmcore/`: out of the touch path, and `PATTERN-network-module` keeps the network module apart.
- Moving farm rules into `internal/gatecore/`: `PATTERN-leaf-packages` keeps `gatecore` to decisions outside the farm; changing that entry buys nothing a pure helper in `gatecli` does not.
- A rule move in `internal/reportengine`: its builders are already pure over its seam, so a move would add code and no coverage.
- One card per deleted test: the entry rules it out (operator, 2026-12-19).

## Review rounds

### Round 1

- F1 (BLOCKING): the scripted fallback rows assert effect order, so no `tier0` table holds them. D2 drops the new farm helper file; the scripted table keeps a row on each local-attempt path, and pure farm cases go to `TestFarmRerunCause`, `TestFailOnCarriedToolSkips` and `TestFarmBar`.
  This reverses Turn 2's fixes that put farm rules in new pure helpers and tabled the bar-to-cause translation, which `TestFarmBar` already holds.
- F2, F5: D7 reads lines and counts at the landing's merge base, names merged-in and skipped tests, and runs both calls on one host.
- F3: a `gatecli` step whose `farmcore` case has no row stays until the row lands.
- F4: `TestFarmPair` gains a non-root, non-farm-user refusal assertion.
- F5, F8, F9: D4 settles the peer-link merge as one test of two subtests with a rig each, bounds step moves by skip prerequisites, keeps the live lease flow's fallback rows, and leaves the unmarked attempt test unmarked.
- F6, F7: D6 has fold cards delete what they fold and hand-checks every D5 deletion the report does not list as removable.

## Question ledger

- Q1 (auto-pick): does `internal/reportengine` need a rule move? No; fold only (D1). Its tests run at `tier0` over its own seam already.
- Q2 (auto-pick): where does a `gatecli` rule with no table go? A non-farm rule into `internal/gatecore/`, a farm rule into an unexported pure helper in `internal/gatecli/` (D2), after the lens review found `PATTERN-leaf-packages` bars farm decisions from `gatecore`.
  Round 1 dropped the farm helper: the pure farm decisions already have `tier0` tables in `gatecli`, and the scripted rows assert effect order.
- Q3 (auto-pick): merge the peer-link and own-user runner flows? Yes, as one test of two subtests that keep a rig each, since both carry `//lym:only finalize` and both write the sender's record; the own-user skips gate only its own subtest (D4, settled in round 1).
- Q4 (auto-pick): measure `tier1` figures without a baseline? A passing `--no-carry --host local` tier1 call before and after, read from `lym gate report --slug` (D7).
- Q5 (open, for the parent): order against `farm-keep-runs-on-septim`? See the decision record's open risks.

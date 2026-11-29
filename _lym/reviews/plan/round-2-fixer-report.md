---
dispositions:
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
---

# Round 2 fixer-report

Every finding's premise held against the code at HEAD, and each was fixed as proposed.
`lym loom validate-plan` answers ok after the last edit.

## Changes

- **F15**, `_lym/plan/01-takeover-status-bytes-test.md`:
  - added an **Edit:** group holding `internal/shedengine#TestMain`;
  - replaced "the package's existing `TestMain` covers it" with a sentence saying the package now spawns git through `internal/hubforge`, so its `TestMain` calls `gitkit.HermeticGitEnv()` before `tmuxkit.Main` (PATTERN-test-isolation);
  - added the ImpactSummary "One test binary's entry point also makes git hermetic."
  - Read: `internal/shedengine/testmain_test.go` holds only `os.Exit(tmuxkit.Main(m))`, and the guard at `cmd/lym/hermeticenv_test.go:79` carries `//lym:only parent-align finalize`.
- **F16**, `_lym/plan/05-takeover-write-rule.md`:
  - after a replay the rule rereads the base and the status file as `commitEntry` does today: the wired names, the tree anchor at the new HEAD and the record's presence;
  - the path, relative path and lock come from that reread, and the namespace is not read again;
  - a replayed tip holding no record of the run stops with today's `holds no status record` text and lists no entry drop (`takeoverwrite.go:287`);
  - the `TestTakeOverFlows` land rows gain that stop, and the row "the reread base" now names the reread status file.
- **F17**, `_lym/plan/06-handover-rule.md`:
  - the own-merge rule now states today's false arms (no local tip, no upstream, a tip equal to the upstream, no commit beyond the upstream) before the holding arms (`handover.go:432-469`);
  - the `FieldParentAhead` bullet says the read runs only when the request names both a pair and a parent (`handover.go:90`, `101`);
  - the `TestHandOverFlows` own-merge rows replace "none" with "nothing beyond the upstream" (no tag, no reset) and "only the pair's own commits beyond it" (tag, then reset), and add rows for no local tip, no upstream, a tip equal to the upstream, and a parent named without a pair.
- **F18**, `_lym/plan/06-handover-rule.md`:
  - the first `TestHandOverTips` row gains a parent built as `internal/pairteardown`'s `mergeIntoPrime` builds it, with its request setting `Parent: d.hub.Location`;
  - it asserts a third owner tag at the merge commit on the code origin, a tag-push count and tag list of three, and the prime's code branch reset level with its upstream.
  - The review left one fact unverified: whether the prime's code branch of `newPairFixture`'s hub has an upstream.
    `mergeIntoPrime` (`internal/pairteardown/handover_integration_test.go:517`) has to run `push --set-upstream` before it merges, so the row pushes the prime's code branch with `--set-upstream` first.
    That step holds whether or not the fixture already set an upstream.

## Self-check

- fix-consistency, MEDIUM: card 5's reread after a replay named no field or phase, and line 82 defined `FieldTakeoverBranch` as including the namespace. Fixed: line 82 now says the namespace is read on the land's first read alone. The reread is `FieldTakeoverBranch` read again in `PhaseOrigin`, and it replaces the base and the status file's facts in `TakeoverLandFacts`.
- fix-consistency, LOW: card 1's **Uses:** lacked `internal/gitkit#HermeticGitEnv` and `internal/testkit/tmuxkit#Main`. Fixed: both added.
- fix-proposal, LOW: the same reread gap in card 5 as the fix-consistency MEDIUM finding, merged with it and fixed by the same change.
- fix-claims: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.

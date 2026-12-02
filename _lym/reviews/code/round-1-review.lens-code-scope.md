```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the board entry's goal points and report what does not trace.

**Decisions** (the record holds the board entry alone; its `Added after Discussion` section has no entries):
- **G1.** Let a covering tier reuse the test result cache for the covered tiers' tests, or run the covered tiers with their own cache settings inside the covering tier's call. The aim is that Finalize, which runs only tier2, gets the cache hits tier0 already has.

**Per change:**
1. **`tiers.go`: `tierRun.coveredTiers` and how `planTierRuns` fills it.** Traces to G1, because the split needs the covered tiers' declarations.
2. **`tierrun.go`: `numberedTierEnv`, `mustStartTests`, `cachedCoveredTiers`, `coveredShare`, `splitCachedCovered`, `soleCachedTier`, `commandStep` and `narrowedSteps`.** These traced edits run each covered tier's packages under that tier's own command and env, with its cache flag. Traces to G1. This is the second option the Idea names.
3. **`tierrun.go`: `runInvocations` split into a loop over steps plus `runCommandStep`, and `runTierCommands` now passing the raw `env`.** Forced by change 2: each step needs its own env and command.
4. **`mustStartTests` now also checks `tier.NoCarry`.** Forced by change 2: a covered tier needs the same "must start" test the covering tier gets. The env this produces is unchanged, because `gateslot.TierEnv` already treats `NoCarry` as uncached.
5. **In `narrowedSteps`, the covering command is skipped when every package goes to covered shares (`default:` case, `tierrun.go:371-372`).** It is skipped along with everything else it runs, such as `go vet {targets}`, and a new stderr line says so. Traces to nothing in G1: the entry asks for cache reuse and never for dropping the covering tier's other work. This is the finding below.
6. **`doc.go` paragraph at lines 693-701 and the `test_cache` text in `gateslot/template.yaml`.** Forced: these document change 2. Commits 27e2ce2b1 and e20a22b96 only reformat that doc.
7. **`testtargets_test.go`: `TestRunInvocationsCoveredTierShares`.** Forced: it tests change 2. Its fourth row also pins change 5.

**Per decision:**
- G1 is built by changes 1 and 2, with 3, 4, 6 and 7 forced by them. Nothing in G1 is left unbuilt.

**Findings**

1. **BLOCKING, class `scope`**, at `internal/gatecli/tierrun.go:371-372` (`narrowedSteps`, `default:` case), with its doc at `internal/gatecli/doc.go:699-700`.
   - **Summary:** when every package of an invocation goes to covered shares, the diff drops the covering tier's whole command, including the `go vet {targets}` it ran before. The board entry asks only for cache reuse, and no `Pattern-Departure:` trailer explains this.
   - **Evidence:** in the hub's `gate.yaml`, tier1 is `go vet {targets} && go test -json {test_targets} {args}` with `covers: [0]`, and tier0 sets `test_cache: true`. The keys `batch`, `webster-fix`, `webster`, `darn-write`, `code-burler-fix` and `harden-burler-fix` list tiers [0, 1] over a `card`, `diff` or `own` scope, so tier1 runs alone there.
   - **Effect:** on any of those keys, a scope whose packages hold only tier0 tests now runs no `go vet` at all. Before the change, tier1 vetted them. The new test's row "a covered tier that takes every package leaves the tier's own command out and says so" (`testtargets_test.go:97-101`) pins this unrequested behaviour.
   - **Fix:** when `rest` is empty and shares exist, return the unsplit covering step (the invocation's targets with the tier's `commandEnv`) instead of skipping it. That keeps `{targets}` work such as vet, at the cost of no cache reuse in that narrow scope. Update the doc lines and the test row to match.

Tool calls: none. Throwaway repositories created: none.

```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix agrees with its surroundings and covers each finding's full set.

**Findings whose set I left unchecked:** none. F2, F6 and F7 name no set. I did not rerun F5's grep for runner-extension literals, because the widened scan passed in the guard run.

**Findings**

1. **LOW: `docs/overview.md:1408-1410`, the F4 twin left stale.**
   - The paragraph still says "a tier with `carry: false` runs whole under every scope form but explicit targets and never carries".
   - It comes right after "A repository that holds no code … gives a tier nothing to run".
   - The fix added the no-code exception to the same claim in `internal/gatecli/doc.go` and `docs/dotnet-hub.md`, but not here.

2. **LOW: `_lym/landing/summary.md`, the F1 twin left stale.**
   - Under "The tiers still run … in these cases", the list still reads "The call names explicit targets, or its key has scope `marked`."
   - Since F1, a `--card` call that names packages also runs (`internal/gatecli/nocode.go`, `namesTests`). `doc.go` now lists that case.

3. **LOW: `internal/gatecli/doc.go:68`, an F4 twin in the same file.**
   - It says "Under `--no-carry` or a tier's `carry: false`, a key of scope `card`, `diff` or `own` runs it whole on any change."
   - In a repository with no code, a `diff` or `own` key runs nothing for such a tier, and so does a `card` key whose cards name no package.
   - The sentence is about `watch_paths` tiers, so this one is minor.

**Tool calls**
- Grep for "no code" wording: my context lacked the other docs that state the rule.
- Grep for `carry: false` and "the scope is empty": my context lacked the repository-wide sites of F3 and F4.
- Read `docs/overview.md` and `docs/languages.md` spans and grepped for literal-rule wording: my context lacked those passages and any twins of F5.
- Read `internal/gatecli/doc.go` around lines 68 and 391: my context lacked line 68, and I re-read line 391 to judge it in place.

I created no throwaway repository.

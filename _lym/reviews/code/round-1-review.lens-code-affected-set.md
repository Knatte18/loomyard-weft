```yaml
lens: code-affected-set
outcome: reported
```

The code-affected-set lens found one BLOCKING and one LOW finding: the diff leaves a viewcli test asserting the old error text, and viewcli's way-forward text now gives stale advice.

**Affected set, per change**
- **`PrimeOfHub` now requires a records sibling (`primeofhub.go:36-38`).**
  - The callers are `machinecli/cli.go:138` hubStart, `setup.go:74` hubSetupNeeds, `forget.go:175` hubReferences, `peercli/link.go:70` liveHubs, `cmd/lym/hubfacts.go:41` Hubs and `viewcli/hubs.go:62,100` readHub and resolveHandedHub. All of them pass a registered hub path. Covered.
  - Their tests (`machinecli/sweep_integration_test.go`, `cmd/lym/hubfacts_integration_test.go`, `viewcli/hubs_test.go`, `viewcli/runpanels_test.go`) build their hubs with hubforge, and those hubs have records siblings. Covered.
- **The no-prime error text changed (`primeofhub.go:48`).** It gained "with a records sibling".
  - `viewcli/hubs_test.go:170-172` (`TestListHubs`) still asserts the old text. Not covered (finding 1).
  - `viewcli/hubs.go:118-122` `refuseWithoutPrime` wraps this error. Its way forward is now stale (finding 2).
- **New two-prime error (`primeofhub.go:52-54`).**
  - It reaches viewcli through `refuseWithoutPrime`, which appends a second "way forward:" clause after the error's own (finding 2).
  - machinecli, peercli and hubfacts log or return it unchanged. Covered.
- **Doc changes (`doc.go:34-35`, the `PrimeOfHub` doc comment, the test file header).** They match the new behaviour. Covered.
- **PATTERN rule documents.** No `pattern/` file or PATTERN.md entry names `PrimeOfHub` or its first-match behaviour. The round declares no PATTERN changes, and no `Pattern-Departure:` trailer is present. Covered.
- **Commit message.** The `Root-Cause:` trailer names the defect the diff removes, which is that the first checkout in name order was accepted. Covered.
- **Change description.** It says none of the callers change. That is true of production code, but it does not mention the viewcli test assertion the diff breaks (covered by finding 1).

**Findings**
1. **BLOCKING, design, `internal/viewcli/hubs_test.go:170`.**
   - `TestListHubs` asserts the cause text "no worktree of the hub &lt;noPrime&gt; resolves, so its prime is unknown; way forward: …".
   - `PrimeOfHub` now returns "no worktree of the hub %s with a records sibling resolves, so its prime is unknown", so the `strings.Contains` check fails.
   - The diff leaves the test that asserts its changed message wrong. The verify gate may also report this if it ran `viewcli`.
   - Evidence: `internal/viewcli/hubs_test.go:170-173` and `internal/hubgeom/primeofhub.go:48`.
2. **LOW, consistency, `internal/viewcli/hubs.go:118-122`.**
   - `refuseWithoutPrime`'s way forward still says "or remove the extra clone if it is not used".
   - After the change, a lone foreign clone no longer causes this refusal: the zero-prime case means no worktree has a records sibling, so the advice points at the wrong cause.
   - In the two-prime case the text now carries two "way forward:" clauses, because the error already names its own way forward.
   - Evidence: `internal/viewcli/hubs.go:118-122` and `internal/hubgeom/primeofhub.go:47-54`.

**Tool calls**
1. Grepped the repository for `PrimeOfHub` and its old error text. My context had the callers but not their tests or docs.
2. Read `internal/viewcli/hubs_test.go:140-200`, which the grep showed asserts the old text.
3. Read `internal/viewcli/hubs_test.go:37-126`, the `TestListHubs` hub fixtures, to check whether those hubs have records siblings.
4. Grepped the callers' test files for hand-made hubs, to check whether any caller test relies on a hub with no records sibling.

I created no throwaway repositories.

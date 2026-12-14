```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I found what reads, calls or describes it, and checked whether the diff leaves any of that wrong.

**Per change, the set found:**

1. **`seedHaltedRun` now returns two values, and the new `seedRun` exists** (`internal/viewcli/hubs_test.go`).
   - The only caller is `hubs_test.go:72`, and the diff updates it. Covered.
   - The other `seedRun` in the repository is a different symbol in `internal/shuttleengine`, a separate package. No clash.
2. **New `prkit.SeedRecord` and `RecordSeed`, and the extended package doc of `prkit`.**
   - Its one caller is `hubs_test.go`, which the diff adds. Covered.
   - The import guard's allowlist reason for `prkit` (`cmd/lym/ghguard_test.go:118`) is updated. Covered.
   - The inventory at `docs/research/no-fake-other-modules.md:68` and `docs/research/no-fake-other-modules/loom-landing.md:183-187` still says `prkit` `goes` and is deleted. It does not say the new record seed stays. Not covered: finding F2.
3. **New rule sentence and bullet in `pattern/PATTERN-github-auth.md`.**
   - The summary line in `PATTERN.md:37` already leaves out the test fakes, so the new bullet forces no change there. Covered.
   - The guard `TestPullRequestGuard_OnlyLandingAndTeardown` scans production files only, and an existing test kit's tests import `internal/pullrequest` outside the allowlist. Both contradict the new sentence. Not covered: finding F1.
   - The guard's failure message does not mention tests, and the new sentence does not require it to. Covered.
4. **Inbox count in `TestListHubs` changes from 1 to 2.** Only `hubs_test.go` asserts it. Covered.
5. **Commit message and departures.** The one commit, 0026d0f, has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and nothing in the diff needs one. My directive declares no PATTERN changes, so there are none to check for landing.

**Findings:**

- **F1 — MEDIUM — consistency — `pattern/PATTERN-github-auth.md:21-22`**
  - **Summary:** The new sentence "the rule holds for tests too" is not what the guard enforces or what the repository does.
    - The guard checks only non-test files. Its doc comment says "It walks every non-test *.go file", and it calls `scankit.Walk` with `scankit.Options{}`, which selects production files only (`cmd/lym/ghguard_test.go`, the doc comment about 8 lines below the allowlist and the `Walk` call in the test body).
    - The tests of `internal/testkit/ghrec` import `internal/pullrequest`, and `ghrec` has no allowlist entry (`internal/testkit/ghrec/recordings_test.go:18`, `scenarios_test.go:10`, `recordings_realgithub_test.go:16`).
  - **Fix:** Either extend the guard to scan test files, with allowlist entries for `ghrec` and for `pullrequest`'s own tests, or reword the sentence so it states only what the guard enforces.
- **F2 — LOW — consistency — `docs/research/no-fake-other-modules.md:68` and `docs/research/no-fake-other-modules/loom-landing.md:183-187`**
  - **Summary:** The stand-in inventory marks the whole of `prkit` as `goes` ("Deleted"). The new pattern bullet makes `prkit`'s record seed the standing way for `viewcli` tests to seed a pull-request record. A sweep that follows the inventory would delete that route.
  - **Fix:** Add to the inventory that `SeedRecord` and `RecordSeed` stay, the way the `shedfake` row says "`CallOK` and `RequireOutcome` stay". If that counts as acting on the study, update its preamble and index entry too, as PATTERN-research-preamble requires.

**Tool calls:**
1. A grep for callers of `seedHaltedRun` and `seedRun`, for `.md` files naming `prkit`, and for the new rule text. My context had no search for callers, and the manifest's earlier grep covered only the inventory files.
2. A read of the `prkit` rows and the kits table in the inventory, and a grep for the import lines in `ghrec`'s tests. My context had only the grep hits, not the table rows or which lines are real imports.

I created no throwaway repositories.

```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. I traced everything the diff's changes reach outside the lines it touches.

**Per change: the affected set, and whether the diff covers it**

1. **New tier key `gate.tiers.<tier>.diff_only`** (`gateslot.Tier.DiffOnly`, `tierFile`, `decodeTier`, `template.yaml`, `gateslot/doc.go`, `gatecli/keynames.go`).
   - Covered:
     - the template comment;
     - the gateslot doc;
     - the `tierDiffOnlyLeaf` constant;
     - the refusal and stderr messages, rendered through `tierKeyName`.
   - Covered: no strict tier-key list or decoder exists to update.
     I searched `internal/gateslot` for a known-keys list or `KnownFields` and found none.
     The `test_cache` key appears only in gateslot and gatecli code and docs, so no spec or doc lists the tier keys.
   - Not covered: doc comments that name the key by its leaf alone.
     PATTERN-config-key-names wants the full name (finding 1).
2. **`computeScope` / `narrowDiffOnlyTiers` behaviour.**
   - Covered: the doc comments on `computeScope` and `narrowDiffOnlyTiers`, and `internal/gatecli/doc.go`.
   - Covered: the consumers of `sc.whole` and `forTier` (`planTierRuns`, `scopeInvocations`, `ranWhole`).
     They read per tier through `forTier`, so the narrowed share reaches them.
     Whether run records and carry are correct is the correctness lens's question.
   - Covered: `TestGateTest_Scopes` gains a row.
3. **A fifth tier, `tier4`** (PATTERN-test-speed).
   - Covered: `pattern/PATTERN-test-speed.md`'s heading, numbering and table.
   - Not covered: `docs/benchmarks/running-tests.md` (finding 3).
   - Not covered: the guard refusal in `internal/gatecli/cli.go:314` (finding 4).
   - Not affected: the `tier0,tier1,tier2,tier3` tag list in `impactset/guards.go:136`.
     PATTERN-test-speed forbids tier build tags in test files, so a `tier4` test needs no tag.
   - Not affected: `tiergate` accepts any tier number.
4. **Test-only reader `prreview.GitHubHeads` in `export_test.go`.**
   - Covered: its one caller is `review_realgithub_test.go`, and it lives in a `_test.go` file, as PATTERN-test-only-code asks.
   - Not covered: the unauthenticated client it receives is built outside `internal/githubclient` (finding 2).
5. **Commit messages and departures.**
   - Covered: no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer is needed, and none is present.
   - Covered: the directive declares no PATTERN changes, so there is nothing to check as landed.

**Findings**

1. **BLOCKING · consistency** — `internal/gatecli/doc.go:51` (new line), with more sites in `internal/gatecli/scope.go`.
   New doc text names the key by its leaf alone; PATTERN-config-key-names wants every name in full.
   - `doc.go`: "a tier with `diff_only: true`"
   - `computeScope` doc, scope.go:166: "the tiers that set diff_only"
   - `narrowDiffOnlyTiers` doc, scope.go:650: "each kept tier that sets diff_only"
   - The same leaf spelling is in `pattern/PATTERN-test-speed.md:76` ("declares `tier4` `manual` and `diff_only`").

   The rule asks for `gate.tiers.<tier>.diff_only`, the form the new `internal/gateslot/doc.go:146` line and the stderr messages already use.
   Nearby older text also uses leaf names, such as gateslot doc's "`manual: true`", but the written rule outranks that convention.
   Evidence: diff piece 001 lines 9 and 69; scope.go:166; PATTERN.md's `PATTERN-config-key-names` line.
2. **BLOCKING · design** — `internal/prreview/review_realgithub_test.go:65`.
   The unauthenticated path builds `github.NewClient(nil)` directly.
   PATTERN-github-auth says a read-only pull request call outside `internal/pullrequest` "reads GitHub through `githubclient` directly".
   This read builds its own go-github client, which also has no timeout bound, since `githubclient` bounds a call at 30s.
   This collides with the record's added entry, which asks for an unauthenticated read.
   The constraint wins: `githubclient` would need a constructor without a token for the fix.
   The handler should weigh whether the rule's wording ("Auth and gh") covers a client built without auth.
   Evidence: `pattern/PATTERN-github-auth.md` Pull requests section; `internal/githubclient/githubclient.go:26-46`; `githubclient/doc.go:38`.
3. **MEDIUM · consistency** — `pattern/PATTERN-test-speed.md:75`.
   "Its stand-in recordings stay in the lower tiers" is wrong.
   The lower tiers' GitHub stand-in is hand-written: `scriptedHeads` in `internal/prreview/review_test.go:22-27`, and the file header says "GitHub and the agent open are faked".
   The board entry itself says "The hand-written answers stay".
   The new rule text calls these hand-written answers recordings, and PATTERN-test-stand-ins forbids hand-written stand-ins, so the text describes them as compliant when they are not.
   Fix: say the lower tiers keep their hand-written answers.
   Evidence: `review_test.go:22-27`; the decision record's Goal.
4. **LOW · consistency** — `docs/benchmarks/running-tests.md:3,7,9,14`.
   It still reads "the four tiers" and "numbered `tier0` through `tier3`", and has no `tier4` entry.
   The diff moved PATTERN-test-speed to "Five tiers … `tier0` through `tier4`", so this doc on the tier set is now stale.
   Evidence: `running-tests.md` lines 3–14.
5. **LOW · consistency** — `internal/gatecli/cli.go:314`.
   The `GuardWrongTier` refusal says the marker is "in a tier2 or tier3 file".
   The check at `internal/impactset/guards.go:214` refuses any tier above 1, so a `//lym:guard` in a `tier4` file now gets a message naming the wrong tiers.
   Fix: say "a file above tier1", or name the tier the scan error carries.
   Evidence: `cli.go:314`; `guards.go:214-215`.

Tool calls:
1. Searched for tier-key lists, tier0–tier3 enumerations and strict tier decoding across docs, specs and Go. My context held no repo-wide search for these.
2. Searched for tier build tags, `impactset`'s tag list, docs naming tier keys, `docs/benchmarks/running-tests.md` and PATTERN.md's tier lines, to see which tier enumerations the new tier affects.
3. Read `gatecli/cli.go`'s guard refusal, tier comparisons in `impactset` and `gatecli`, and PATTERN-test-speed's tier lines. These are the tier-bounded rules a `tier4` reaches, which the manifest did not cover.
4. Read PATTERN-test-speed's gate key table and the guard-tier check in `impactset/guards.go`, to confirm the bound behind the refusal wording.

I created no throwaway repository.

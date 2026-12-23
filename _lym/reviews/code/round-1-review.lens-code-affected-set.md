```yaml
lens: code-affected-set
outcome: reported
```

Task restated: as the `code-affected-set` fork, I checked what the Webster removal (`50dcbeaf6..HEAD`) forces outside the lines it touches. I read and grepped only, ran no build or test, and changed nothing.

**Lens list: per change, set found, covered or not**

1. **Gate key `webster` → `weave`:** covered.
   - Set: gateslot template, tiers and config, weaverengine config, envkit, gatecli and landingshed tests, hub docs, plan spec, `PATTERN-gate-slot`, `PATTERN-test-speed`.
   - The remaining old names are move tables and their tests.
2. **`arras.implementer` and `implementer_setting` removed:** not covered.
   - Covered: loomengine retired and dropped keys, configreg and configcli tests, README, overview, recipe.
   - Missed: `shed-recipe-spec.md` (finding 1), and comments still speaking of two implementers (finding 4).
3. **`webster.yaml` module retired:** covered (cross-move drop, retired module, stub removal, run settings).
4. **Agent role and segment colour rename:** covered (agentconfig, reedengine, segment colour, tests, move tables).
5. **`webster_record` → `run_record`:** covered (rubric stencil, shedadapters, marker tests, bouncer).
6. **Run-state API and `ParseVerifyFailures` callers:** covered (loomcli, failuretrace, loomshed, landing deps).
7. **`lym webster` verbs removed (`begin-batch`, `record-batch`):** not covered (findings 2, 4 and 5).
8. **Master and fork session model removed:** not covered (findings 3 and 4).
9. **`AgentGateCallWithMainPackages` removed:** not covered; its flag stays with no production caller found (finding 6).
10. **Orchestrator directive stencils deleted:** not covered; one test helper still names both (finding 7).
11. **Secret file check moved to Weaver:** covered (engine doc, implementer spec, fabric template comment, wiring, conformance tests and fakes).
12. **Webster sandbox suites, `tools/forkaudit`, tokencount calibrate and profile removed:** no live reference to `tools/forkaudit` or the calibrate tool found.
13. **PATTERN files:** the 13 affected topic files are edited. The round rendered no declared PATTERN changes, so there was nothing to check as landed.
14. **Commit messages:** Loosened-Check lines are present, there is no Pattern-Departure trailer, and I saw no wrong entry.
15. **Remaining `webster` hits:**
    - Legitimate: move tables, their tests, and recorded fixtures.
    - `docs/logging-inventory.md:25,73,91,104` is a dated measurement outside the two exempt directories. I do not file it.

**Findings**

1. **MEDIUM, consistency, `contracts/specs/shed-recipe-spec.md:45-48`**
   - The spec still says the `Implementer` engine builds the row with the implementer its `implementer_setting` key names "from a closed table", and that "Every choice builds the same row". The key and the choice are gone.
   - Evidence: `contracts/specs/shed-recipe-spec.md:47`. Outside `docs/research`, the only other `implementer_setting` hits are `internal/loomrecipe/recipe_test.go:626,670` and the recording `internal/loomrecipe/testdata/tapestry-rows-before-motif.yaml:439`.

2. **MEDIUM, consistency, `contracts/stencils/shed/shed-template-driver-guide.md:36`**
   - The shipped driver guide says a conflicted merge-in "is refused by record-batch until HEAD returns to the batch report's `head_sha`". `record-batch` was a `lym webster` verb and no longer exists, so a repairing agent is given a gate it cannot find.
   - I did not check whether Weaver's own record step refuses the same state. The sentence needs rewriting to what Weaver does.
   - Evidence: that line.

3. **MEDIUM, consistency, `internal/loomshed/interruptpolicy.go:22-26`**
   - The comment justifies Weave's handback policy by an "entry-time reclaim" that "kills the in-flight Master". Weaver has no Master, and its resume probes in-flight attempts, records the result of a run it finds, and attaches live fixers.
   - The stated reason for the exception is therefore false. The policy needs a true reason, or a decision on whether it still holds.
   - Evidence: `internal/weaverengine/resume.go:55-63`.

4. **LOW, design, repository-wide sweep method**
   - The sweep for leftovers followed the names `webster` and `merriam`, not Webster's vocabulary: `begin-batch`, `record-batch`, Master, fork, "both implementers". Comments that describe removed behaviour survive at:
     - `internal/preflightshed/doc.go:21`
     - `internal/lymdirs/dirs.go:328`
     - `internal/fabriccli/doc.go:179`
     - `internal/shuttleengine/claudeengine/doc.go:441`
     - `internal/planglyph/doc.go:71`, `drift.go:23,103`, `handle.go:458,528`, `scope.go:2`
     - `internal/planparser/redundancy.go:2`, `validate.go:648,872`
     - `internal/batcher/batcher.go:14`, `dag.go:25`, `estimate.go:104-112,271,276`
   - Evidence: each line listed.

5. **LOW, consistency, `internal/runplan/conflict.go:152` and `internal/planglyph/handle.go:618`**
   - Two runtime texts name removed verbs: the conflict record's heading `# Plan conflict at begin-batch %02d`, and the finding detail "the record-batch delta matched only %d".
   - `internal/shedadapters/weaver_test.go:110` repeats the old heading in its fixture and must change with it.
   - Evidence: those lines.

6. **LOW, scope, `internal/gatecli/cli.go:150`**
   - `lym gate test --main-packages` stays as a flag, with scope code, docs and tests, although its only prompt renderer was removed. Weaver's tests assert that its prompt does not carry the flag.
   - Either remove it or record why it stays.
   - Evidence: `internal/gateslot/tiers.go:652-653`, `internal/gatecli/scope.go:365`, `internal/weaverengine/render_test.go:91`, `internal/weaverengine/run_test.go:164`.

7. **NIT, consistency, `internal/loomengine/prompt_test.go:27,30`**
   - The helper still removes `pattern-directive-orchestrator` and `friction-directive-orchestrator`, which the diff deleted. It passes silently because `stencilkit.Remove` ignores a missing file.
   - Evidence: `internal/testkit/stencilkit/stencilkit.go:93`.

8. **NIT, consistency, `pattern/PATTERN-shed-recipe-registry.md`**
   - The edit deleted the blank line before `### Setting lookup`, so the heading follows the paragraph directly.
   - Evidence: the diff of that file.

9. **NIT, consistency, `internal/weaverengine/template.yaml:5`**
   - The `verify_gate: weave` comment lost its two-space alignment.
   - Evidence: that line.

**Coverage limit:** I did not read every diff piece in full. The unread parts are mostly removed Webster bodies and some test tails. The greps covered the whole tree for the names listed above.

**Tool calls (6)**

1. Read `shed-recipe-spec.md:38-56` and grepped for removed identifiers and phrases; my context held only one grep line of the spec.
2. Read the weaver reset verb, attempt-outcome readers and batcher comments; these callers sit one hop beyond the diff.
3. Grepped moved-key readers, fork wording and gate-key mentions in the rule documents; my context lacked the unchanged documents.
4. Read call 1's saved output and `overviewweave.go:150-215`; the first result was cut to a preview.
5. Read `prompt_test.go`, the stencil listings, the test cited in `PATTERN-run-fsm`, the Weaver docs and the tools listing; none were in the diff context.
6. Read `stencilkit.Remove`, the `--main-packages` users, `interruptpolicy.go`, `resumeStrands`, `conflict.go` and the driver guide; the candidates needed confirming against current code.

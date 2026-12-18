```yaml
lens: code-affected-set
outcome: reported
```

Task: review the diff through the code-affected-set lens, covering what its changes force outside the lines it touches.

**Per change, the set found:**

1. **New constant `brokerCallerRole`, now passed to `addPairStrand` in `newBrokerHub`.**
   - Its readers are `newBrokerHub` and `callerCap`. Covered.
   - The strand name maps to the role `caller` through the keep-warm resolver's role rule (`internal/shuttleengines/keepwarm_test.go:38`). Covered.

2. **New helper `callerCap`, setting the config key `keep_warm_cap_roles.caller`.**
   - It writes the same key family as `loadedCapFor` (`smoke_broker_hostruns_test.go:171-178`). `loadedCapFor`'s doc still holds, because it describes only the roles it is given. Covered.
   - The key is read by `KeepWarmCaps`, `keepWarmCapFor` and `ValidateKeepWarm` (`claudeengine/command.go:257-334`). Both caps used are within the floor and long-cap bounds, since the floor is stamped at 3 s and the loaded cap is 30 s. Covered.
   - PATTERN-config-key-names covers a key named in a message, comment or doc. The key appears only as a `Set` argument, like `loadedCapFor` does. Covered.
   - PATTERN-test-only-code: the helper lives in a `_test.go` file. Covered.

3. **The caller's calls after step 3 move to the 30 s cap; step 3's join is reordered; step 10's start is wrapped in a 3 s cap.**
   - Constant docs in `smoke_broker_test.go`: `brokerKeepWarmCap` (55-59), `brokerLoadedCap` (60-63) and `brokerCallWindow` (64-65). All still hold, since 3×30 s + 30 s exceeds any caller call. Covered.
   - Step 3 and step 10 comments (727, 898, 906-907): still accurate. Covered.
   - The test's doc comment (657-667): describes no cap. Covered.
   - Subtests in the hostruns, gitshim and sandbox files drive their own strands' panes, not the caller's. They are unaffected. Covered.
   - `pattern/PATTERN-strand-broker.md:145` and `pattern/PATTERN-tent-git-writes.md:239-242` describe the flow without its caps. Covered.
   - `docs/research/finalize-webster-gate-time.md:121` quotes this test's 56 s. That is a dated measurement report pinned to its own commit. Covered.
   - `docs/research/neve-gate-parallelism-bench.md` and its index entry `docs/research/README.md:295-296` record this failure as an open finding, with "Widen the 3 s answer window that failed" as one way forward. The diff leaves both unchanged. **Not covered** (finding 1).

4. **Commit message of a2c465632.**
   - `Root-Cause:` trailer: present, and it names the defect the diff removes (every caller call under the 3 s cap). Covered.
   - `Pattern-Departure:` trailer: none, and none is needed. Covered.
   - `Loosened-Check:` trailer: none, although the diff widens a limit the test held at the review base. **Not covered** (finding 2).
   - Declared PATTERN changes: the directive declares none. Nothing to land.

**Findings:**

1. **BLOCKING, consistency.**
   - Location: `docs/research/neve-gate-parallelism-bench.md:1-10` and `docs/research/README.md:295-296`.
   - Summary: the diff acts on the study's finding 4 by widening the 3 s answer window that failed, but leaves the report's preamble (`status: open`, `outcome: open; nothing has yet acted on the study.`) and its index entry as they were. PATTERN-research-preamble says "A change that acts on a study … updates the report's preamble and its index entry in the same change".
   - Evidence: the report's lines 5-9 and 91-94 and its Recommendation bullet "Widen the 3 s answer window that failed, then raise Neve's fallback to `-p=8`"; `docs/research/README.md:296`; `pattern/PATTERN-research-preamble.md` Rule.
   - Fix: update the outcome in both places to say the broker smoke test's caller window was widened in this change, with `-p=8` still undecided. The status can stay `open`, since the `-p` question is unsettled. The handler should judge whether widening one of the study's two ways forward counts as "acting on" the study.

2. **MEDIUM, consistency.**
   - Location: commit a2c465632 and `internal/creelcli/smoke_broker_test.go:733,902`.
   - Summary: the diff widens the caller's answer and join limit from 3 s to 30 s for every call other than the cap-asserting starts, and no commit in the range carries a `Loosened-Check:` trailer naming the limit and a measured cause.
   - Evidence: the diff hunks at `smoke_broker_test.go:733` and `:902`; `git log` over the range shows only a `Root-Cause:` trailer.
   - Fix: add a new commit carrying `Loosened-Check:`. It should name the caller role's cap moving from 3 s to 30 s, with the measured cause already in the repository: `docs/research/neve-gate-parallelism-bench.md:91-94`, a `reed remove` that got no answer within 3 s at load average 83.1.

No throwaway repositories were created.

Tool calls:
1. Grepped `.md` files for the test name, `brokerKeepWarmCap` and `smoke_broker`, and read the study's preamble. The context held no docs or pattern files citing the test.
2. Read `pattern/PATTERN-research-preamble.md` and grepped the study's index entry. The context lacked that background file and the index.
3. Read the study's finding 4 and Recommendation, its index outcome line, and the `PATTERN-strand-broker` passage on this test. I needed the exact text to judge whether the diff acts on the study.

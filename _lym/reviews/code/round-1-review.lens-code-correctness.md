```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes by hand over concrete inputs.

**Per function or branch: the case I ran, and whether the result is correct**

- **`watchTenterPolicy`, nil `LagLine`.** Lag stays `""`, so the behaviour is the same as before the diff. Correct.
- **`watchTenterPolicy`, first read.** Seen is zero, read is `a`, lag is `lags x`. No change line; the lag line is posted; `{a, lags x}` is recorded. Correct.
- **`watchTenterPolicy`, lag post fails on the first read.** `{a, ""}` is recorded and the error returned. The next read posts the lag line once. Correct.
- **`watchTenterPolicy`, changed policy, both posts succeed.** Seen `{a, ""}`, read `b`, lag `x`. The change line and then the lag line are posted; `{b, x}` is recorded. Correct.
- **`watchTenterPolicy`, change line posts, lag post fails.** `{b, ""}` is recorded and `postErr` returned. The next read sees the same fingerprint, so no second change line, and the lag line is posted again. Correct.
- **`watchTenterPolicy`, change line post fails.** It returns before anything is recorded, and the next read posts both lines. Correct.
- **`watchTenterPolicy`, lag made good, then lagging again.** Seen `{a, x}`, lag `""`. Nothing is posted and `{a, ""}` is recorded. A later lag `x` posts again. Correct.
- **`watchTenterPolicy`, tenting switched off and back on.** While off, the fingerprint is `""`, so the watch returns early and leaves the state untouched. Turned back on with the same lag, nothing is posted. A dobby restart reads the persisted state and posts nothing either. Correct.
- **`watchTenterPolicy`, lag read fails while the policy changed.** Seen `{a, ""}`, read `b`, `LagLine` errors (for example a YAML slip in `grants.yaml`). The watch returns at `tenterpolicy.go:54-55`, before the change line. Before the diff, this case posted the approval notice. **Wrong: finding 1.**
- **`watchTenterPolicy`, same key set under a reworded line.** Seen `{a, "&lt;old wording&gt;: network.local_tcp"}`, and a new binary renders a different wording or path for the same keys. The lines are compared whole, so the line is posted again. This does not hold to the documented "once for each set of keys". **Finding 2.**
- **`watchTenterPolicy`, `UpdateState` fails after a successful post.** The next read posts the line again, a duplicate. The change line already behaved this way before the diff. **Finding 3 (NIT).**
- **`hubTenterPolicy` `LagLine` closure.** Keys are nil, so it returns `""` and nil. An error from `AgentPolicyLag` returns `""` and the error. Keys present render one line. Correct.
- **`AgentPolicyLag`, missing directory or missing file.** `ErrNotExist` leads to nil, nil. Correct.
- **`AgentPolicyLag`, unreadable file.** It returns an error with a way forward. Correct.
- **`AgentPolicyLag`, empty file or comments only.** `approved` is nil, so every top-level shipped key is named. Tenter refuses such a file anyway, so this is acceptable.
- **`AgentPolicyLag`, top-level sequence.** Unmarshal into a map fails and the function returns an error. Correct, but that error feeds finding 1.
- **`AgentPolicyLag`, `grants: [\n`.** Parse error. Correct.
- **`differingKeys`, null value against a scalar.** `local_tcp:` (nil) against `"allow"` fails `DeepEqual`, so the key is named. Correct.
- **`differingKeys`, null against a mapping.** `grants: null` against a mapping: the two are not both mappings, so `grants` is named. Correct.
- **`differingKeys`, key on one side only.** It is named at its own depth. Correct.
- **`differingKeys`, list changed.** `ports [443]` against `[443, 80]` names `...ports`. Correct.
- **`differingKeys`, mappings with non-string keys.** yaml.v3 decodes these as `map[any]any`, which fails the `map[string]any` assertion, so `DeepEqual` decides and the parent key is named. Acceptable.
- **`differingKeys`, aliases and merge keys.** The decoder resolves them before the compare. Correct.
- **`differingKeys`, a dotted key name.** It renders ambiguously but is still named. Cosmetic.
- **`skippedReadOnlyFilter.Write`, a lone skipped line.** It returns `len(p)` and nil and writes nothing. Correct.
- **`skippedReadOnlyFilter.Write`, mixed lines in one Write.** The other lines are kept in order. Correct.
- **`skippedReadOnlyFilter.Write`, last fragment without a newline.** It still matches, because of `\n?$`. Correct.
- **`skippedReadOnlyFilter.Write`, inner writer fails.** It returns 0 and the error, which `io.Writer` allows. Correct.
- **`skippedReadOnlyFilter.Write`, a path with spaces.** `/h/my task/.claude` matches through `.*`. Correct.
- **`skippedReadOnlyFilter.Write`, an entry name with a space.** It fails `\S+`, so the line passes through. That is harmless.
- **Tenter's `printLine`.** It issues one `Fprintf`, so one Write per line. `at.stderr` is used only in `printLine` and `namespace_linux.go:64`, which is also a single `Fprintln`. The child's stdio is `os.Stderr` directly (`supervise_linux.go:816`, `freeze_linux.go:351`), so the filter does not reach it. Correct.
- **`runTenter`.** A failure line written after `Execute` goes to the unfiltered `stderr`. Role re-execs pass through `main` and then `runTenter`, so they are filtered too. Correct.

**Findings**

1. **MEDIUM, design.** `internal/dobbyengine/tenterpolicy.go:52-57`.
   A failed lag read (an unparsable or non-mapping `grants.yaml`) returns before the change-line branch. A policy change made while the file does not parse therefore no longer posts the approval line it posted before the diff. Only the dobby log's step-failure episode records it, every minute.
   Evidence: `tenterpolicy.go:53-56` returns `err` ahead of `:66-70`. The test row `AFailedLagReadPostsNothing` (`tenterpolicy_test.go`, seen `a`, read `b`, `lagErr`) pins `wantPosts` as empty.
   Fix: on a lag-read error, still run the change-line post and record the fingerprint, keep `Lag` as `seen.Lag`, then return the lag error. Change that test row so it expects the change line.
2. **LOW, design.** `internal/dobbyengine/tenterpolicy.go:63,73` together with `internal/beamcli/dobbyprime.go:212`.
   The lag memory is the whole rendered line: grants path, shipped file name and approve line. The key set is only part of it. When a deploy rewords the line, or the approve line or path changes, an unchanged key set is posted again. This does not hold to the doc's "once for each set of keys" (`doc.go:726`, `tenterpolicy.go:3`).
   Fix: record the joined keys, not the line, or reword the docs to "once for each line".
3. **NIT, design.** `internal/dobbyengine/tenterpolicy.go:78-83`.
   When `UpdateState` fails after a successful post, the line goes out again at the next read. The change line already did this before the diff, and the lag line now inherits it.

Tool calls: none. Everything above came from context already gathered. I created no throwaway repositories.

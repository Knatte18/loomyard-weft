```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the F1–F3 change set.

**LOW**: the `tellRefusal` failed-post branch (`internal/beamcli/dobbydeps.go`) and its new doc line, "A post that keeps failing warns once, until a post or a read of the run succeeds".

A successful read that lands while a post is in flight does not end the failure episode that post then opens.

Interleaving:
1. Call A reads a refusal, sets `told["task1"]`, unlocks and enters `s.post`.
2. Call B reads successfully. It deletes `told["task1"]`, and `failedPosts.Recover("task1")` does nothing because no episode is open yet.
3. A's post fails. `told[slug] != &line`, so nothing is deleted, but `s.failedPosts.Fail(slug, …)` runs unconditionally and opens an episode after the successful read.
4. The next refusal's failed post logs at Debug instead of Warn.

This needs concurrent calls for one run. The type declares itself safe for that, but I did not check whether the engine ever makes such calls. The effect is one missing Warn line; the retry and the posted mails are unaffected. A change would be to call `Fail` under `s.mu`, only while `s.told[slug] == &line`.

No other findings:
- **Failed post:** the `told` entry is deleted, one failure is counted and the function returns before `Recover`, so the next refused read posts again.
- **Successful post:** `Recover` does nothing unless an episode is open.
- **Successful read:** both episodes end. Calling `Recover` under `s.mu` cannot deadlock, since `EpisodeSet` never takes `s.mu`.
- **Read that fails with no refusal:** both episodes are left as they were.
- **Callers:** the `tellRefusal` signature is unchanged, and the zero-value `EpisodeSet` works for both the struct literal in `hubDobbyDepsStarting` and the one in the unit test.
- **F2 assertion:** with the listing read wired to a separate stamps instance, or to no episode, a second refusal mail would appear and the `slices.Equal` check would fail. I reasoned this from the code and did not run it with the defect in place.
- **`doc.go` wording:** it matches the code, where both `drivePasses` and `heartbeat` go through `deps.Runs`.

Tool calls: none; the context held everything this lens needed.

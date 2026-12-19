```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens on the diff. The diff has no code, so I checked the new report's factual claims against the run records the manifest lists.

**List (each claim or branch, the case I ran, correct or not):**
- **Functions and branches:** the diff adds or changes none. Only three Markdown files change (`docs/research/README.md`, `trial-step3-rer-1b9c97-decisions.md` and `trial-step3-rer-c9a015-decisions.md`), so nothing could be run step by step.
- **"The installed `lym` was built from `0bcba8d75`…" (Setup):** I checked it against the binary's build info and mtime. It is **wrong for most of the run.**
- **"34 tenter starts, and each one ended":** I checked it against the trace messages and the `runCheck` code. The count is right, but **they are checks, not every start.**
- **The test table** (90/90 in 5.8 s, 90/90 in 7.5 s, 147/147 in 2.3 s, 3/3 in 2.5 s): matches `verify-1.log:130`, `verify-2.log:127`, `verify-3.log:90` and `verify-3.log:133`. Correct.
- **"Every test tier the run called" / "every .NET test":** tier0 (`Category!=Slow`) and tier1 (`Category=Slow`) together cover every test. tier2 is `manual: true` and only reruns the fast tests with their own build. Correct.
- **No `SocketException` in any verify log:** grep found none. Correct.
- **14 `session_bytes` events, 16396 to 17021 bytes, 09:47:27 to 09:53:15, each `enforced`:** matches the event log. Correct.
- **No refusal in the window:** the event types in the window are start, end, connect, close, request and budget, with no refusal. Correct.
- **Board entry removed between 09:46:42 and 09:47:04:** `_bolt` commit `911978f` at 09:46:44 removes `cs-quantity-isnegative`. Correct.
- **`tenting=true` at 09:46:42:** `d139e56` at 09:46:42 sets `tenting: false` to `true`. Correct.
- **Grants set to `allow` before any step:** `cd9d7f1` at 09:44:27 is earlier than every step. Correct for `cs`; I did not check `lyt` or `sbone`.
- **Landed `a751c9b` at 09:53:20:** the commit time is 10:53:20+01:00, which is 09:53:20 UTC. Correct.
- **The `.claude` notice text:** matches `verify-1.log:2` word for word. Correct.
- **The step table and load table:** the step boundaries agree with the hub's board writes, but I could not check them independently. The load figures have no record I could read.

**Findings:**

1. **MEDIUM**, class `design`, at `docs/research/trial-step3-rer-c9a015-decisions.md` Setup ("The installed `lym` was built from `0bcba8d75`"), and the preamble's `commit: 0bcba8d75`.
   - **Summary:** `lym` was reinstalled in the middle of the run, and the report does not say so.
   - **Evidence:** `go version -m /home/knatte/go/bin/lym` shows `vcs.revision=ede59689a073…`, and the binary's mtime is 2026-12-19 10:49:35+01:00 (09:49:35 UTC). The `cs` `_bolt` commit `3b29bc3` at 09:49:36 reads "seed specs (ede59689a073 production …)".
   - **Consequence:** drift verify, code review, the fix round, describe and finalize all ran under `ede59689a`, not `0bcba8d75`. The claim is true only up to 09:49:35.
2. **LOW**, class `design`, at `docs/research/trial-step3-rer-c9a015-decisions.md` §cs ("The run's archived traces hold 34 tenter starts, and each one ended").
   - **Summary:** the 34 trace entries are checks of a tenter start, not all of the run's tented starts.
   - **Evidence:** the 34 lines are `msg="tenting: spawning a check of a tenter start"` paired with "the check of a tenter start ended". `internal/tenting/tenting.go:817-821` logs them from `runCheck`, the check path only.
   - **Consequence:** the tented gate starts shown in `verify-1..3.log` ("lym tenter:" notices) are not among them. The shared event log holds 56 starts in the window, so "34 tenter starts" mislabels what was counted.

**Tool calls:** none; my context already held all the evidence above.

**Throwaway repositories:** none created.

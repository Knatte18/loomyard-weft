```yaml
lens: code-affected-set
outcome: reported
```

Task: the affected-set lens, covering what the diff forces outside the lines it touches.

## Affected set, per change

**1. `checkTimeout` raised from 30 s to 2 min**
- `Check`, `CheckLine` and `CheckSockets` take the limit through `runCheck`: covered.
- The probe-lock wait takes the same limit: covered in code. The wait rule in `pattern/PATTERN-daemon-wakeups.md` is **not covered** (finding 4).
- `docs/research/README.md:396` and `docs/research/llm-code-run-unconfined.md:31` state the limit as 30 s: **not covered** (finding 6).
- `docs/research/area-trial-lyt-steps-4-7.md` and its index entry hold the finding this change acts on: **not covered** (finding 1).
- `docs/overview.md` (tenter section) and `internal/shuttleengine/doc.go` name no limit: nothing to change.
- Revival runs the check inside reed's locked launch: **longer hold, noted nowhere** (finding 7).
- `creelengine.Client.Broker` bounds its exchange with the caller's `retryCap`. I did not trace that value.

**2. New error `ErrCheckTimedOut` and its message**
- `checkStart`, first check: covered. It carries through launch, code run, revival and `TentingChanged`.
- `checkStart`, prime branch: the prime's way forward still wins, as its doc says. Covered.
- `checkStart`, socket check: **not covered** (finding 5).
- `checkoutReachRefusal` in `internal/gatecli`, called from `redfirstcheckout.go` and `redfirstdotnet.go`: **not covered** (finding 2).
- `openHostGitAt`, reached by `webster reset` and the host merges: **not covered** (finding 3).
- `tenterAcceptsRestart` logs any error and tries again later: covered.
- No Go, doc, stencil or spec text outside the two changed packages matched the old way forward, "make the lym binary", in my search. The quote in the trial study records what was seen, so it stays.

**3. New unexported `Confinement.checkLimit`**
- Every `Confinement{...}` literal my search showed is zero or keyed, so each still takes the default: covered.

**4. Rubric items**
- Stencil wording: the diff changes no stencil.
- Declared PATTERN changes: none declared.
- Commit message: `Root-Cause:` names the defect the diff fixes. There is no `Pattern-Departure:` trailer.

## Findings

**1. BLOCKING, design: `docs/research/area-trial-lyt-steps-4-7.md:8`**
- **Summary:** The diff acts on this study's finding but updates neither its preamble nor its index entry, which `PATTERN-research-preamble` requires in the same change.
- **Evidence:** The study's findings list says "The tenter start check's 30 s limit is too short on a loaded machine", filed as `tenter-check-timeout`, which is this task. Its preamble still reads "open; nothing has yet acted on the study."
- **Evidence:** The index entry at `docs/research/README.md:377-378` does not mention the fix either. The rule is in `pattern/PATTERN-research-preamble.md`: "A change that acts on a study, declines it or replaces it updates the report's preamble and its index entry in the same change".
- **Fix:** Keep `status: open`, since other findings stand. State in both outcomes that the check limit and its error are fixed.

**2. MEDIUM, design: `internal/gatecli/redfirstcheckout.go:245-254`**
- **Summary:** A timed-out check here still gets a wrong way forward.
- **Evidence:** `checkoutReachRefusal` treats every `CheckLine` error as a missing grant. On a timeout it says to "grant that root in the hub's _tenter policy and approve it", or to turn tenting off.
- **Why it matters:** This is the board entry's second fault at another caller, and it steers the reader towards widening the policy.
- **Fix:** Branch on `tenting.ErrCheckTimedOut` and name a re-run once the machine is less busy.

**3. MEDIUM, design: `internal/fabricengine/hostgit.go:136-142`**
- **Summary:** A timed-out host-git check reaches `lym webster reset` with no way forward.
- **Evidence:** `openHostGitAt` adds one only for `ErrRefused`. `internal/webstercli/reset.go:129` prints `err.Error()` unchanged.
- **Evidence:** `PATTERN-refusal-way-forward` asks for a trailing `way forward:` clause on every refusal reachable through a webster verb.
- **Severity note:** The gap predates the diff, since the old `signal: killed` error had none either. The diff creates the distinct transient error and leaves it bare. Read to the letter, the constraint makes this BLOCKING, which is the handler's call.
- **Fix:** Add the way forward for `ErrCheckTimedOut` in `openHostGitAt`, which also covers the host merges.

**4. MEDIUM, design: `internal/tenting/tenting.go:856`**
- **Summary:** The probe-lock wait is now a two-minute constant, which takes it past the one-minute exemption in `PATTERN-daemon-wakeups`.
- **Evidence:** The pattern says "A bounded wait that ends within a minute is outside the rule", and that a wait an agent blocks on takes its cap from the keep-warm resolver, "never a constant bar its fallback".
- **Evidence:** At 30 s the wait was exempt. It now polls every 10 ms (`internal/lock/lock.go:17`) for up to two minutes, and a tented launch can spend the limit three times: lock, probe, socket check.
- **Severity note:** The exemption sits under the pattern's "Unbounded waits" heading, so whether it binds a wait with its own deadline is arguable. I file it MEDIUM for that reason.
- **Fix:** Give the lock wait its own bound of at most a minute, or take its cap from the resolver.

**5. MEDIUM, design: `internal/shuttleengine/tenter.go`, the `reachSockets` error branch in `checkStart`**
- **Summary:** A timed-out socket check gets the generic way forward, which contradicts the doc comment the diff adds.
- **Evidence:** The new comment (lines 191-192) says a check its time limit ended has as its way forward "a start once the machine is less busy". The socket check also runs through `runCheck` (`internal/tenting/sockets.go:104`), but its timeout yields "fix what the error names, then start it again".
- **Evidence:** The doc of `CheckSockets` also omits the new error, while the docs of `Check` and `CheckLine` gained it.
- **Fix:** Handle `ErrCheckTimedOut` in that branch too, and add the sentence to `CheckSockets`' doc.

**6. LOW, consistency: `docs/research/README.md:396`**
- **Summary:** "the check's 30 s timeout" is now false, here and in the preamble at `docs/research/llm-code-run-unconfined.md:31`.
- **Evidence:** Both compare a measured walk of 0.14 to 0.17 s with that limit. The measurement stands; only the limit is stale.
- **Fix:** Drop the figure or name `checkTimeout` in both outcome texts.

**7. LOW, design: `internal/reedengine/lock.go`, `launchRevivedLocked`**
- **Summary:** A revival's check runs inside reed's locked launch, so a busy machine can now hold that lock for several minutes.
- **Evidence:** `launchRevivedLocked` calls `revivalCmd`, whose rewrite is `RevivalWrap`, which runs `checkStart`. The worst case per strand rises from about 90 s to about 6 minutes.
- **Severity note:** The answer key licenses the larger limit, so this is a consequence to state in the change description, not a reason to revert.

## Tool calls (5 of 6)
1. Grep for the host-git and red-first openers and for time bounds: the manifest held those functions but not their callers.
2. Grep for text describing or matching the check start: the manifest's doc search missed `internal/shuttleengine/doc.go`.
3. Read `shuttleengine/doc.go`, `tentingrestart.go`, `webstercli/reset.go`, `hostmerge.go` and `redfirstcheckout.go` spans: callers one hop out.
4. Grep for host-reset users, socket deadlines, the revival hook and other studies naming the limit: none were in context.
5. Read `creelengine/brokercall.go` and the revival part of `reedengine/lock.go`: the deadline and the lock around a check.

I created no throwaway repository.

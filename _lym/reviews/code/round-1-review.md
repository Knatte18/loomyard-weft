---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/beamcli/dobbydeps.go#runAutonomyStamps.tellRefusal
    summary: With the listing now reading every listed run on each scheduling tick, a refused value whose post fails (no orch strand recorded, creel down) logs an unthrottled logger.Warn on every tick, indefinitely, where the dobby's other per-tick failures warn once per episode.
    fix: "In internal/beamcli/dobbydeps.go, add a field `failedPosts logger.EpisodeSet` to runAutonomyStamps (logger.EpisodeSet is safe for concurrent use and its zero value works, as `var relayEpisodes logger.EpisodeSet` shows). In tellRefusal, replace the `logger.Warn(...)` in the failed-post branch with `s.failedPosts.Fail(slug, \"beamcli: a refused \"+autonomyName()+\" value was not posted to the orch\", \"run\", slug, \"error\", err)`, and after a post that succeeds call `s.failedPosts.Recover(slug, \"beamcli: a refused \"+autonomyName()+\" value posts to the orch again\", \"run\", slug)`. Keep the retry itself: the told entry is still deleted on failure, so the refusal posts once an orch strand is recorded. Add one line to tellRefusal's doc comment saying a post that keeps failing warns once per episode of failures."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/beamcli/dobbynoticestamp_integration_test.go#TestHubDobbyDeps_RunListingPostsARefusedAutonomy
    summary: The listing test calls deps.Runs() once, so nothing pins that repeated listings and a later stamped mail share the stamps' one refusal episode; a wiring that read the level outside the shared runAutonomyStamps would post the refusal on every tick and still pass.
    fix: "In TestHubDobbyDeps_RunListingPostsARefusedAutonomy, after the first deps.Runs() check, call deps.Runs() a second time (same Fatalf check), then post one watch line with `deps.RunWatch.Post(t.Context(), \"task1\", \"the run halted\")`, failing on `!posted || err != nil`. Change want to `[]postedMail{{shortname + \":DOBBY\", refusalPrefix}, {shortname + \":DOBBY\", \"the run halted; autonomy: false\"}}`. Update the test's doc comment to say a second listing and a stamped mail post no second refusal."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md:10
    summary: "The change description says the scheduling step calls the Runs seam on every tick, but tick calls drivePasses only while it schedules (no adopt hold, catch-up or anchor change), and heartbeat also calls Runs at start and every heartbeat interval."
    fix: "In _lym/landing/summary.md, replace the sentence \"The dobby's scheduling step calls that seam on every tick, so each listed run's value is checked whether or not a mail about it goes out.\" with \"The dobby calls that seam whenever it lists its runs, on each tick that schedules and on each heartbeat, so each listed run's value is checked whether or not a mail about it goes out.\""
---

### [MEDIUM] A failing refusal post warns on every tick

**Location:** `internal/beamcli/dobbydeps.go#runAutonomyStamps.tellRefusal`, reached from the `Runs` seam at `internal/beamcli/dobbydeps.go:432`.

**Issue:** `requirePosted` turns "no orch strand is recorded" into an error, and `tellRefusal` then deletes `told[slug]` and calls `logger.Warn` directly.
Before the diff, that retry ran only when the dobby built one of its own stamped mails.
Now `drivePasses` (`internal/dobbyengine/passes.go:203`) lists the runs on every scheduling tick, so a refused run with no reachable orch logs one Warn per tick for as long as both last.
The dobby keeps its other per-tick failures to one warning per episode (`settleEpisodes`, `pruneEpisodes` in the same file, `autonomyFailures` in `internal/hubgeom/autonomy.go`).
The retry itself is right, since it lets the refusal reach an orch that starts later; only the warning needs the episode.

### [LOW] The listing test does not pin the shared episode across listings

**Location:** `internal/beamcli/dobbynoticestamp_integration_test.go#TestHubDobbyDeps_RunListingPostsARefusedAutonomy`

**Issue:** The test lists the run once and asserts one refusal mail.
The once-per-episode rules are pinned by `TestRunAutonomyStamps_PostsARefusalOncePerEpisode` on the type alone, but nothing pins that the listing seam and the stamped mails read through the one `autonomy` instance of `hubDobbyDepsStarting`.
That sharing is what keeps a tick-by-tick read from posting the refusal on every tick, as the change description claims.

### [LOW] The change description overstates when the listing runs

**Location:** `_lym/landing/summary.md:10`

**Issue:** `tick` reaches `drivePasses` only under `scheduling := moving == "" && !d.adoptHolds && !catchingUp` (`internal/dobbyengine/loop.go`), and `heartbeat` (`internal/dobbyengine/passes.go:315`) also calls `Runs` at start and every `heartbeatInterval`.
"On every tick" is not what the code does.

## Focus verdicts

- The `Runs` seam: its only engine callers are `drivePasses`, on scheduling ticks, and `heartbeat`, at start and every heartbeat interval. Both are the dobby's own reads, so the board entry's "on its own tick" holds. A dobby whose ticks do not schedule, under an adopt hold, a catch-up or an anchor change, still reads through the heartbeat. No caller that should post nothing gains a post: the other tests that list runs seed no `beam.yaml`, so their reads succeed.
- A failing post at tick frequency is F1. The post is synchronous inside the listing. When no orch strand is recorded it returns at once with `posted` false, so the tick delay is one creel lookup per refused run.
- The `told` map: a successful read ends an episode, and a failed read with no refusal leaves it as it is. A cleared done run keeps its entry, but it is no longer listed, so no mail follows. A dobby re-exec starts with an empty map and tells an open refusal once more. That is one repeat per process, which is acceptable. No path suppresses a refusal for good.
- Runs that `battencli.DobbyRuns` leaves out, those with unreadable records or an unsettled code tip, are not listed. They fall outside "each listed run" and are not a defect of this diff.
- The test refactor keeps every row and assertion of the base stamp test. The new test fails without the fix. Its single listing is F2.
- The docs, the commit's `Root-Cause:` trailer and the Merge danger lines (`two-way`, `dobby`) match the diff. The diff changes no record format, config meaning or outward push. No other repository document describes when a refused value is told. The one claim the code does not bear out is F3.

## Rejected

- Code-scope lens: it reported no findings. Every change traces to the board entry's Idea, or is forced by a change that does.

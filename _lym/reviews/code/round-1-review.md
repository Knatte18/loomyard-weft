---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/claudecli/cli.go#statuslineCmd
    summary: "The long help of `claude statusline` says it records the usage windows it reports, and does not name the session whose reading is now left out."
    fix: "In the `Long` text of `statuslineCmd` in internal/claudecli/cli.go, after the first sentence (ending \"or from outside every hub.\"), add a sentence saying that a session with no answer since the account's last reading from the usage endpoint records no window. Rewrap that raw string to its current width and change nothing else in it."
  - id: F2
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/accountkeeper.go#AccountUsage
    summary: "Two provider-neutral comments still describe the stored usage as only what sessions report: `AccountUsage` says \"the usage its sessions last reported\", and `RecordStatusLine` says the payload's usage is recorded without exception."
    fix: "In internal/shuttleengine/accountkeeper.go, change the `AccountUsage` comment to \"AccountUsage is one account, its latest stored usage and the forecast of each window.\" In the comment of the interface method `RecordStatusLine`, after its first sentence, add the line \"A reading older than the engine's own reading of the account is left out.\" Name no provider in either."
  - id: F3
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/activity.go#answeredSince
    summary: "With an empty transcript path, which `writeSessionUsage` documents as allowed, `answeredSince` lists the relative directory `subagents` of the working directory and could take an unrelated transcript there for the session's answer."
    fix: "In `answeredSince` in internal/shuttleengine/claudeengine/activity.go, return false first when `transcriptPath` is empty, as `launchActivity` in sessionledger.go returns early for one. Extend the doc comment's last sentence to say that an empty path holds no answer. Add no test."
---

The diff makes the change the board entry asks for, and nothing in it blocks.
I ran `lym gate test ./internal/shuttleengine/claudeengine`: at tier0, 1201 tests passed, none failed and 4 were skipped.

### [LOW] The help of `claude statusline` leaves out the reading that is not recorded

**Location:** internal/claudecli/cli.go#statuslineCmd
**Issue:** The help says the verb "records the usage windows it reports for a registered account number".
It names `default` and an unregistered account as the calls that record nothing.
`writeSessionUsage` now also leaves the record as it is for a session with no answer since the endpoint's last reading.

### [NIT] The account keeper's comments describe only what sessions report

**Location:** internal/shuttleengine/accountkeeper.go#AccountUsage
**Issue:** `AccountUsage` is documented as "the usage its sessions last reported".
The endpoint's figure now replaces the sessions' figure while they run, so that is wrong in the ordinary case.
The `RecordStatusLine` comment states the recording with no exception.

### [NIT] An empty transcript path reads the working directory

**Location:** internal/shuttleengine/claudeengine/activity.go#answeredSince
**Issue:** `filepath.Join("", "subagents")` is the relative path `subagents`.
A `.jsonl` file there with a recent answer would count as this session's answer, and its old figure could then raise the stored one.
A payload with no transcript path is needed for this, so it is unlikely.

## Focus questions

- **Dropping the whole status line reading:** not a defect.
  A session with no answer since the endpoint's reading has nothing newer to report, so its reset and percentage add nothing.
  When later endpoint tries fail, a session that gets an answer still raises the figure.
  The skipped `ReadAt` makes the shown reading age more accurate, and `recordLaunch` samples the stored record.
- **Same reset across the two sources:** not a defect on the evidence read.
  The recorded answer's 12:59:59.747 rounds to 13:00:00.
  Every seven-day reset in this machine's sample logs, 699 samples for one account and 469 for the other, is one whole-hour value per account.
  I had no paired status line and endpoint reading of a five-hour window.
- **Whether a later answer proves a newer figure:** it does, except for an answer in flight across an early reset, covered under Rejected.
  The subagent transcripts sampled on this machine open with their own entries, not ones copied from the parent.
  The modification-time check skips every transcript not written since the reading, which bounds the work under the lock.
- **Read order in `mergeUsage`:** not a defect.
  A status line that lands during a request can be lowered by the answer, and that session's next status line restores it.
  `takeHubReading` passes no `EndpointReadAt`, so it keeps the higher-only rule.
  The try is marked under the record's lock before the request, so one request per account in ten minutes holds across hubs.
- **Tests:** the changed cases test what their names say, and the three cases the entry names are covered.
  The no-lowering rule is held by `TheSameResetWithALowerPercentageKeepsTheStoredWindow`.
  A fallback after an earlier success has no row of its own, and it is not a critical case.
- **Documented rules:** `doc.go`, the package's doc comments and `docs/reference/claude-accounts.md` match the code.
  F1 and F2 are the passages outside the diff that do not.

## Rejected

- A stored five-hour window survives an endpoint answer that holds it as `null` (lens code-correctness, LOW): the entry asks for replacement only when the reset time is the same, the behaviour predates the diff, and nothing read shows that an early reset gives `null`.
- An answer that began before an early reset and ended after the endpoint's reading can raise the figure to the old one (handler): it needs a reset during one request, the session did have an answer since the reading as the entry words it, and the next endpoint reading corrects it.
- The replaced row `AFreshReadingSendsNoRequest` as a loosened check (handler): the entry reverses that behaviour, and the new row asserts the request and the exact stored record.

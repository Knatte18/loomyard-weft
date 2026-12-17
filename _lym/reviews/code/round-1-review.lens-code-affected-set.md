```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens on `e5fc0e183..HEAD`, meaning what the diff forces outside its own lines.

**Affected set, per change**

1. **Tender now posts mail signed `<shortname>:TENDER` to an orch** (`tendercli/stopped.go:54-57`, through `NotifyRunFromHalt`).
   - `revivePending` with the `RevivePending` seam (`tendercli/deps.go`), which reads tender's creel log to that orch: **not covered, finding 1**.
   - `TestRevivePending` (`deps_test.go:112`) holds no mail entry: **not covered, part of finding 1**.
   - `orchroute.RunPostReceiver` and the autonomy module's `forwardPost`, `batchHeldNotice`, `settledStop` and `dispatch`: covered. The notice is taken as an ordinary run post and keeps its topic and run tag.
   - Creel topic supersession and run drop: covered. `tender-stopped/` is a new topic prefix, unlike the others I found.
2. **New `[tender notice]` line prefix.**
   - The notice opener list and the "Only these reach you" list in `orch-role.md`: covered.
   - I found no Go code in the searched trees that has to parse the new prefix: covered.
3. **`ReviveReport.Stopped` / JSON key `stopped`.**
   - Callers are the `revive` verb and `ReviveStalled`. `reviveError` reads only `sent`, `sent_no_turn_start`, `refused` and `not_landed`, whose content is unchanged: covered.
   - `TestRevive`, `TestReviveError`, the verb's help, both `doc.go` files and `docs/overview.md:1206`: covered.
4. **`ReviveStalled` now mails the orch.**
   - Its one caller is `battencli/dobbynotice.go:73`, into `dobbyengine/runnotice.go`. Behaviour still fits, but the comment there is **stale, finding 2**.
   - The piecer's `respawn` wording (`dobbyengine/piecer.go:84`) and the `piecer-respawn` row stay true: covered.
   - The usage-limit wake stencil (`orch-template-usage-limit-wake.md:5`) tells the orch to revive and then wait for notices, which still fits: covered.
5. **Study outcome.** The report preamble and the index entry carry the same line, and the status stays `open`: covered.
6. **Rule documents.**
   - PATTERN-agent-addressing, PATTERN-autonomy-module, PATTERN-research-preamble and PATTERN-cli-cobra need no edit.
   - No PATTERN change is declared, no stencil changed, and the range has no `Pattern-Departure:` trailer.
   - The `Root-Cause:` trailer is present and names the code the diff changes.

**Findings**

1. **BLOCKING, design: `internal/tendercli/stopped.go:57`, breaking `revivePending` in `internal/tendercli/deps.go`.**
   - **Summary:** once tender has mailed an orch a stopped notice, a later hub revive reads that mail as an unfinished revive inject. It reports the orch as `pending` and never injects the carry-on line.
   - **Evidence:**
     - `RevivePending` fetches `client.Log(LogFilter{From: <shortname>:TENDER, To: orch})`, and `revivePending` marks every `posted` entry pending. Only an `injected`, `unconfirmed` or `expired` event clears it.
     - `Store.Log` filters by sender, receiver, id and time, not by kind (`creelengine/log.go:74-87`).
     - Mail is journaled with the same `posted` event as an inject (`creelengine/verbs.go:84` for mail, `:1073` for an inject). The three clearing outcomes are "the three ends of an inject" (`creelengine/pool.go:309-312`), so mail never gets one, even once read or superseded.
     - The diff's own test shows the match: it finds the notice as a `posted` entry from `<shortname>:TENDER` to the orch (`stopped_integration_test.go:112-115`).
     - `reviveOneOrch` returns `pending` without injecting when the seam answers true (`tenderengine/resume.go`).
     - Before this diff, the sends to an orch I found under this name were injects.
   - **Case:** the dobby's automatic revive, or an orch's or operator's `lym tender revive`, leaves one writer stopped and mails `ly:orch`. The orch later stalls on an API error. `lym tender revive` then reports `pending` and leaves it stalled for as long as the journal keeps the entry; `creelengine/doc.go:144` gives seven days.
   - **Not affected:** a notice posted under an agent's strand name, or rerouted to the autonomy module, because sender or receiver then differs.
   - **Fix:** have `revivePending` count only entries whose `LogEntry.Kind` is the inject kind (`creelengine/log.go:25-26`). Creel's `kindInject` is unexported, so it needs an exported name or predicate. Add a row to `TestRevivePending` with a posted mail entry that must not read as pending, and set the inject kind on the existing rows.
   - I established this by reading the code. I did not run it.

2. **LOW, consistency: `internal/dobbyengine/runnotice.go:136-137` and `:440-443`.**
   - **Summary:** the comments on the dobby's automatic revive are now incomplete. They say the first sight of an API-error episode "revives and notices nothing", and that `ReviveAPIError` only sends the revive line. The revive itself now mails the orch at that first sight about each session it leaves stopped.
   - **Evidence:** `battencli/dobbynotice.go:73` wires `ReviveAPIError` to `tendercli.ReviveStalled`, which now calls `reviveAndTell` (`tendercli/deps.go`, diff hunk at 265).
   - **Fix:** say in the `ReviveAPIError` field comment that the revive may itself tell the orch of a session it leaves stopped, and word the `apiErrorNoticeDue` comment as the dobby sending no notice of its own at first sight.

**Tool calls (4)**
- Search for notice prefixes and program names: my context held only a truncated hit list for these.
- Listing and search of `internal/autonomyengine`: its handling of a rerouted post was not in the manifest.
- `autonomyengine` `mailbox.go`, `settled.go` and `wait.go`, plus searches for `tendercli` mentions, the cost-baseline rule and topic users: one hop beyond the notifier, none of it in context.
- `TestRevivePending`, creel's `LogEntry`, `Log` and journal events, the module's `dispatch`, and prose on the dobby's revive: needed to confirm finding 1. These were five commands sent as two calls, so the total is five calls, not four.

I created no throwaway repository.

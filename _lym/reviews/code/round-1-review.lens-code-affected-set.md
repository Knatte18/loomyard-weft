```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, meaning everything the diff's changes force outside the lines it touches.

**List: per change, the set found**

| Change | Set found | Covered |
|---|---|---|
| `stopclass`: a third halt goes to the orch | `landingrerun.go`, `driverules.go`, sheddriver doc, hubview inbox and runs, stopclass doc and tests, role and stencil texts, overview | yes |
| A stall is posted only on the orch's silence | `knockoff.go`, `chaseline.go`, `doc.go`, `chasewait.go`, `role-chases.md`, overview, glossary, tests (`piecer_test.go` still holds because the rig's default orch is down) | **no**: F1, F3 |
| An `operator-step` halt is no longer posted | `held.go`, `usernote.go`, `doc.go`, `PATTERN-run-relay.md`, orch role, overview | **no**: F2 |
| An operator-release action gets a user note, not a Slack line | `actionreports.go` and its tests, `dobbyactions.go`, `autonomy-action-operator-release.md`, `PATTERN-action-scripts.md`, overview:612, `PATTERN.md` index line 49 (still true) | yes |
| `Sampler-Session` moved from the reminder rows to `AwaitRows` | `declaredWait` (reads both lists), `waitreminder_test.go`, overview:1308, `loomshed.OperatorWaitRows` (a separate list for live waits, still true) | yes |
| `raddle` split-ready header and post dropped | `slackpost.go`, `knockoffmention.go`, `knockoffthread.go`, tests, role text | yes |
| Creel verb `unread-since` | protocol, server, `goclient.go`, doc, test, `dobbycreel.go` | yes |
| Remote Control and the undecided prompt | engine seam, claudeengine doc, `hook.go`, slackcli doc and help, `away.go`, overview, orch role | yes |
| `OrchSilence` state key | additive and `omitzero`, read through `internal/state` | yes |
| `autonomy-chase-posted` stencil deleted | registry entry and its use in `item.go` | yes |
| The Slack reach at `full` holds only what a text reply can settle | reach stencil, overview:2726 | **no**: F4 |
| Commit trailers | `Loosened-Check` on the two commits that drop assertions; no PATTERN departure found | yes |

**Findings**

**F1. MEDIUM, consistency, `internal/dobbyengine/template.yaml:20`**
- Summary: the operator-facing comment of `halt_chase_min` still promises a post the dobby no longer makes.
- Evidence: the line says "a stall of any kind still standing this many minutes after its second chase is posted to Slack as a knock-off". `internal/dobbyengine/doc.go:361-366` and `orchsilence.go` post only when the orch is down or leaves its mail unread, once per silence. The key is now also the length of a silence, which the comment does not say.
- Fix: replace that clause. Say that a stall this many minutes past its second chase is posted only when the orch has been down or left its mail unread for this many awake minutes, once per silence.

**F2. MEDIUM, consistency, `internal/dobbyengine/autonomyfold.go:166`**
- Summary: the notice to the operator says an operator's step reaches them on Slack, which this diff removes.
- Evidence: `operatorStepLine` reads "the step reaches the operator on Slack, and the run relay files one user note on the board". It is appended to the notice at line 212. `internal/dobbyengine/knockoff.go:374` now leaves `operator-step` halts out of the posts.
- Fix: drop the Slack clause, so the line says the run relay files one user note naming the step and the commands, and nothing goes to Slack. I did not check whether a test asserts the old words.

**F3. LOW, consistency, `internal/dobbyengine/config.go:156`**
- Summary: three code comments still describe the unconditional post after the second chase.
- Evidence:
  - `config.go:156`: "the minutes the second chase stands before the stall is posted to Slack as a knock-off".
  - `keynames.go:23`: "and the second chase from the knock-off post".
  - `config.go:304`: "A hand-back or a chase batched would reach the operator through its chase's knock-off post before the orch saw it".
- Fix: reword the first two to the silence rule. In the third, give the reason that still holds: a batched hand-back or chase would leave the stall standing until the report.

**F4. NIT, consistency, `internal/stopclass/stopclass.go:83`**
- Summary: the comment on `ReachBoardAndSlack` gives every instruction a Slack line, without the new limit.
- Evidence: it says "Slack one keyless knock-off line per instruction". `docs/overview.md:2726-2727` and the reach stencil limit the line to what a text reply can settle.
- Fix: add that limit to the comment.

**Tool calls**
1. `git diff --stat` and a search for descriptions of the changed posts: my context lacked the full changed-file list and any untouched text with the old rule.
2. A search for `Sampler-Session`, the away rule, the creel verb and the action telling: the readers of these were not in context.
3. The rest of search 2's saved output, which had been cut to a preview.
4. `operatorwait.go`, the `PATTERN.md` index lines, `piecer_test.go`, the rig's orch reading and the `operator_release` docs: none were in context.

I created no throwaway repository.

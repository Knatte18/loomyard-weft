```yaml
lens: fix-claims
outcome: reported
```

Task: check that the claims the fix added to D3 and D6 hold against the code at HEAD.

**1 finding.**

**[MEDIUM] D6 overstates which landings the clear waits for, and which ones are left unlisted**
- **Changed text (D6):** "`clearDoneRuns` clears a landed run only once its landing is counted, so the listed slug outlives the run's status." Also the next sentence, which names only baselined runs and runs cleared before the change as never listed.
- **Summary:** The clear waits only for a landing the dobby can read as this machine's. A Land history entry with no machine, or with another machine's name, is never counted or listed. Its run is cleared without waiting, so its ruling notes stay. D6 does not name this case.
- **Evidence:**
  - `internal/dobbyengine/donerun.go:56`: the clear waits only when `slices.Contains(d.landed, run.Slug) && !current.CountedLandings[run.Slug]`.
  - `d.landed` comes from `battencli.DobbyLandings`. Its doc at `internal/battencli/dobbyreads.go:601-605` says: "An entry with no machine, and an entry naming another machine, are never counted". The check is `slices.Contains(machines, entry.Machine)` at `dobbyreads.go:634`.
  - So a run whose Land entry has no machine, or names another machine, is not in `d.landed`. `clearDoneRuns` then clears it with no count, and it never reaches the new prune list.
- **Way forward:** Narrow the claim to "a landing the dobby counts as this machine's". Add "a Land with no machine or another machine's name" to the sentence on notes that stay.

**Claims that hold:**
- **No program settle verb today.** Creel's only program settle is the Slack relay's `machine-settle` (`internal/creelengine/machinemail.go`, `internal/creelcli/goclient.go:250-257`).
- **The module gets a `CREEL` notice.** A program that has read is told when its message is settled unanswered (`internal/creelengine/doc.go:330`).
- **A creel settle releases the hold today.** `AwaitsReply` stops counting a question settled unanswered (`doc.go:134`), and `isOpenQuestion` needs `Unanswered == ""` (`chase.go:50`).
- **The question stall lists the original.** It reads `client.OpenQuestions()` filtered by run (`internal/beamcli/dobbydeps.go:1051-1060`), so the original is listed once D3's change counts program-held questions.
- **The chase line goes through the Orch seam.** It is sent by `sendOrch` (`knockoff.go:604`, `640`).
- **`LandedSinceDescribe` is the right model.** It exists and is filled at count time (`tidy.go:205-206`).
- **The landing is counted before the clear.** `countLandings` runs before `clearDoneRuns`, and a failed count returns before the clear (`loop.go:883-888`).
- **Runs cleared before the change are never listed.** Their history is gone, so `DobbyLandings` cannot read them.

No throwaway repository was created.

Tool calls:
1. grep of `dobbydeps.go`, `chase.go`/`sweep.go` and the creel settle verbs: to see how the question seam and landings are wired and the open-question rule, which my context lacked.
2. `dobbydeps.go:600-615` and `1048-1075`, and `machineLandings`: to see what the Landings and Questions seams read.
3. `DobbyLandings` and `landedSlugs` (`dobbyreads.go`), and grep of `loop.go`: to see what counts as a landing and where the count and the clear run.
4. `loop.go:878-892`: to check that the count comes before the clear and that a failed count skips the clear.

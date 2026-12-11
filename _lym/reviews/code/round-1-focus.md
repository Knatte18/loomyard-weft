---
round: 1
focus:
  - "internal/tenderengine/resume.go Resume: the slug refusal can now fire inside the locked liftEntries update, after req.Clear has already run. Settle whether that contradicts the function's own doc line that a refused slug has \"nothing lifted or cleared\" (and doc.go's matching text), and whether clearing the run's pause intent and then refusing leaves a state the caller or retry path mishandles."
  - "internal/tenderengine/resume.go readResumeHold under the lock: settle whether reading the local Bolt with no pull under the pause record lock sees the hold the dobby judged when it wrote the bolt-hold entries (same checkout, pull ordering), so the race the decision record names is actually closed, and whether any path still acts on a hold snapshot taken outside the lock."
  - "internal/tendercli/runintents.go and deps.go: boltHoldState no longer pulls and the pull moved to Deps.PullBolt. Settle whether every Deps builder that sets BoltHold also sets PullBolt, and whether any other caller of boltHoldState lost a pull it relied on."
  - "Scope against the decision record's one-line fix (read the hold inside the update): settle whether the new PullBolt seam, the double hold read for slug resumes, and the doc changes are needed by that fix or go beyond it."
  - "internal/tenderengine/resume_test.go two new cases: settle whether each fails on the pre-fix code (the race is simulated through Clear), whether the slug case should also assert what Clear did given the refusal now follows it, and whether the hub case's no-push assertion checks what its name claims."
  - "Commit messages: settle whether the second commit's `fix:` prefix and bodiless message match the repository's commit conventions and the first commit's `tender:` form, and whether its subject describes the change it makes."
---

The diff is small (6 files, one engine fix plus a seam split). The main open question is the ordering of
Clear against the new in-lock refusal, followed by whether the unpulled in-lock read closes the race.

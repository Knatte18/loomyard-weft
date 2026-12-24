---
round: 1
focus:
  - "Every writer of a draft status (callers of Board.SetStatus, SetStatusReleasingProject, upsert, batch and merge, over CLI and internal paths): settle which are lym's own write under ownStatusWrite and which are made for a user or agent, and whether each lands on the right side of checkRunDrafts."
  - "Every path that starts or resumes a run and writes a run status (seedFreshStatus from both pre-run hooks, a resume over a found status, claimBoardEntry, SetRunStatus callers in other packages): settle whether any can still write over a draft set in between, so that set-status answers ok while the run goes on."
  - "internal/battencli/seedstatus.go and owner.go ClaimStart: the claim writes on the local board alone and before the owner claim. Settle what is left on the entry when the entry belongs to another machine, when the later owner write or pull fails or meets the unpushed local write, and when the status write fails after the claim."
  - "internal/boardengine checkRunDrafts and RunDraftError: the refusal covers every entry with a run status, whether its run is live, paused, failed or gone. Settle whether the pause and the cancel it names are a way forward that works for each such entry, including entries no batten run holds, projects and actions."
  - "The refusals on the start path (claimFreshStart's gave-way and error messages, the preDriveRefusal kind mapping in arm.go): settle whether each named way forward works from the state the refusal leaves behind, and whether the driver or dobby then retries, parks or drops the slug."
  - "Comments, doc.go, docs/overview.md and the set-status Long help changed or left near this change: settle whether each claim about when a draft is refused or a start gives way matches what the code does."
---

Seed focus from the decision record, whose Goal section is the only one filled, and the diff of the single commit under review.
The record's two expectations (refuse a draft once a run has started or is being started, and never answer ok while the run goes on) are what the first two entries test.

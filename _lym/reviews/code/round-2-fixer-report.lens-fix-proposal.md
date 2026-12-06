```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge each reviewer proposal the fixer carried out (F12–F16) and name any breakage.

Proposals fixed as proposed: F12 (use `tmuxTempDirEnv`), F13(b), F14(a), F15(b) and F16(b). I found nothing wrong with F12, F13(b), F14(a) or F16(b). F12's `TMUX_TMPDIR` is the area root inside an area, as the review's evidence says. The F13, F14 and F16 doc statements match the code shown in context.

1. **MEDIUM** — F15(b) gives one blanket reason, not one per prime role.
   - Changed text: `NarrowsToPair` doc ("keeps the hub's domain, since it has no task pair to narrow to"), `internal/areaengine/doc.go`, and `docs/overview.md` ("Every session of the prime keeps the area's whole domain, since it has no task pair to narrow to").
   - Choice (b) asked for the reason for each prime role. The new reason is only a restatement of `name.Slug == ""`.
   - It does not answer the Decision's "each session gets only the folders its role needs". The prime has a worktree, a records sibling and a Bolt checkout, so a prime role such as triage could narrow to those.
   - Whether triage starts a strand is still unverified. Its stencil was not read, so the tmux-server claim could not be removed or kept per role.
   - A reader can still ask why triage keeps the whole hub.

2. **LOW** — `_lym/landing/summary.md` still contradicts the code in places the fixer left alone.
   - The fixer edited this file and added bullets for F13, F14 and F16. The round-2 review's Rejected section had already flagged that the summary is out of date.
   - Line 14 lists only "the orch, a run's driver, tackler and piecer" as hub-wide. `hubWideRoles` in `internal/areacli/session.go` now also lists webster's Merriam and recovery sessions, the weaver batch session and both gate fixers.
   - Line 16 says `SessionRuleset` "keeps every rule but the hub-wide write grant on the hub root". It now also drops the area-root rule and fails without it.
   - Lines 66, 70 and 71 say a creel daemon started from a narrowed session "would inherit the narrow domain" and name tests that are now subtests. `RefuseSpawnOutsideArea` now refuses that case.
   - The new bullet "though not the hub's tmux socket" sits beside these stale lines.

Throwaway repositories created: none.

Tool calls beyond context: none.

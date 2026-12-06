---
dispositions:
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: deferred
    reason: "Choice (b) was taken and the prime's blanket reason (no task pair to narrow to) is documented, but a per-role reason for triage is unverified, since its stencil was not read. The parent decides whether to narrow the prime sessions that start no strand (choice (a)), or accepts the blanket reason."
  - id: F16
    disposition: fixed
---

## Changes

- F12: deleted `areaRootEnv` in `internal/areacli/session.go` and read `tmuxTempDirEnv` (`geometry.go`) in `sessionPlaces`, wording of the refusal kept.
- F13 (choice b): the temp directory is now called the area's, shared by every session, in `SessionPlaces.TempDir`, `SessionRuleset`, both `doc.go` files, the verb's Long text, `docs/overview.md` and the change description.
- F14 (choice a): `docs/overview.md`, the areacli `doc.go` and the change description say that a strand stored without the wrap resumes with the area's whole domain until launched afresh.
- F15 (choice b): `NarrowsToPair`, the areaengine `doc.go`, the `hubWideRoles` comment and `docs/overview.md` give the prime's reason and no longer claim that every prime session starts strands.
- F16 (choice b): `SessionPlaces.Bolt`, the areaengine `doc.go`, `docs/overview.md` and the change description say the Bolt checkout is granted whole with write.
- Self-check follow-ups: the change description's role list, `SessionRuleset` bullet, creel-daemon sentence and test names now match the code.
- No test added or changed, so no red-check applies. `go build` of both packages, `lym loom lint-comments` and `lym loom validate-description` pass.
- Commits: the grouped commit for F12–F16 (all five share files), plus two follow-ups for the comment lint and the self-check.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, stale change-description role list and `SessionRuleset` bullet: fixed.
- fix-consistency, LOW, stale creel-daemon sentence and test names in the change description: fixed.
- fix-consistency, LOW, `hubWideRoles` comment missing the prime's reason: fixed.
- fix-proposal, MEDIUM, F15 gives a blanket reason, not one per prime role: deferred, see below.
- fix-proposal, LOW, stale change description: fixed, same as the fix-consistency entries.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

- F15: see the frontmatter reason. Whether triage's session starts a strand is unverified; the parent decides between narrowing the strand-less prime roles and accepting the blanket reason.

## Rulings

None.

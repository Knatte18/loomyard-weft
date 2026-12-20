---
verdict: APPROVED
findings:
  - id: F8
    carries: F5
    severity: LOW
    class: decision
    location: internal/dobbyengine/tenterbudget.go#foreign
    summary: Goal step 3 says a prime dobby alerts only on its own hub's starts, but a budget event with no label is still alerted on by every hub's prime with the old wording that the start may be another hub's
    fix: "Leave the code in place and defer to the run's parent. The arbiter's ruling arbiter-r1-f0148e reads: \"Keep the code: a budget event that carries no label is still sent to every hub's prime with the \"may be another hub's\" wording. Its hub cannot be told, and dropping it would hide a spent budget. Step 3's own-hub filter covers labelled starts only, and every start lym makes now carries a label.\" That ruling picks the first of the two choices, accept that unlabelled starts are alerted on by every hub, over the second, drop unlabelled budget events in foreign. The finding was held by the parent and no added entry settles it, so it stays open under the held rule. One premise of the ruling is not fully borne out: the change description states that host git children (tenting.ForHostGit, called from internal/fabricengine/hostgit.go) are not labelled, so not every start lym makes carries a label. Unverified: whether a host git child's policy names the shared proxy events file, so whether those starts ever reach a prime's alerts; I did not read the host git policy lym ships."
prior:
  - id: F1
    status: resolved
    answer: Every fixture Bolt in TestRunner_StartsSessionsInTenter, TestRevivalLine and TestTentAccount now comes from boltDirInNewHub, under a directory named h-LYMHUB, and paneLabel and the code-run label write the literal hub h, so a StartLabel that kept the suffix would form h-LYMHUB and fail them.
  - id: F2
    status: resolved
    answer: The Merge danger section now calls the door one-way and states that an older lym's Unwrap does not read past --label in a stored resumeCmd line; the base cutTenterStart fails its cut of " -- " after the --set words, so Unwrap answers the line unchanged and revival rewraps it, as the section says.
  - id: F3
    status: resolved
    answer: labelWords writes the plain Label when len(hub)+len(startLabelSeparator) passes maxStartLabelBytes/2, and the PaneStrand doc comment states that bound; a strand name is formed from a slug capped at boardengine.MaxSlugLength, so the pane form stays within tenter's limit for any hub that takes the expanded form.
  - id: F4
    status: resolved
    answer: StartLabel applies LabelText to the whole label and foreign compares against LabelText(s.hub); both hub names are the hub directory's base name without fabriclayout.HubSuffix (hubgeom's HubName and StartLabel's TrimSuffix), and LabelText maps each rune alone, so a control character or invalid byte in the hub name gives the same text on both sides. The fixer's reason for not trimming the suffix twice holds.
  - id: F5
    status: open
  - id: F6
    status: resolved
    answer: docs/overview.md now says the prime's dobby sends each budget event of its own hub's starts, and of starts with no label, which agrees with docs/tenter-network.md, the dobbyengine package doc, the TenterBudget field comment, PATTERN-tent-exits and foreign.
  - id: F7
    status: resolved
    answer: Commit ad5830fe carries a Loosened-Check trailer naming TestToldGeometryInvariant_AllowlistOnly and internal/tenting, with the cause that internal/shuttleengine, already on the allowlist, imports internal/tenting, and that tenterbudget.go uses only ParseStartLabel and LabelText and derives no path; the diff bears out both.
---

### [LOW] Unlabelled budget events still reach every hub's prime

**Location:** `internal/dobbyengine/tenterbudget.go#foreign`

**Issue:** `foreign` passes over only a labelled event whose hub differs from the reading hub, so an event of a start with no label is alerted on by every hub's prime, as round 1's F5 said.
The arbiter's ruling keeps that code, but the finding was held by the parent and no added entry in the decision record settles it, so it is carried open.
The ruling's premise that every start lym makes now carries a label is not fully true: the change description says host git children are not labelled.

## Focus departures

- "internal/shuttleengine/tenter_test.go (paneLabel and the code-run label in TestTentAccount): do the expected labels stand independently of the formula in tenting.StartLabel, and would a test fail if StartLabel stopped trimming fabriclayout.HubSuffix from the hub directory name?"
  I settled this by reading the fixtures and the literals, not by a run.
  `lym gate test ./internal/tenting ./internal/shuttleengine ./internal/dobbyengine` was refused because no farm peer could take tier0, so I ran neither the changed tests nor a mutated StartLabel.
  The rubric's changed-tests section reads none, so the writer's last passing verify call covered the changed tests.

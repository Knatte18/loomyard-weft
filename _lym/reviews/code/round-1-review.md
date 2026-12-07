---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/autonomyengine/release.go#offerDrafts
    summary: A draft that drops out of the plan for a reason other than an entry change, such as a failed level read, loses its Offered entry and is mailed to the orch again although no entry changed.
    fix: "In offerDrafts, after the loop over planOffers and before the maps.Equal check, carry over every record.Offered entry whose slug is absent from standing but still names, in bySlug, a draft task or a project with at least one draft member task (use isDraftTask for a task, and for a project check any task whose Project is that slug and isDraftTask): set standing[slug] = record.Offered[slug]. Drop only a slug the board no longer holds as such. The fingerprint comparison alone then decides a re-offer, so a level read that fails for one tick, a level that drops and returns, or a park on an ancestor brings no new mail while the entries stay the same. Update the offerDrafts doc comment's 'an entry no longer offered leaves the record' to say an entry leaves the record once the board no longer holds it as a draft task or a project with draft members."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/autonomyengine/release.go:81
    summary: A project unit qualifies on its member tasks' levels, but dispatch picks the verdict from the project slug's level, so the offer can carry the operator frame or a different verdict than the one that qualified it.
    fix: "In planOffers, make the project branch also require that offered answers true for the project itself: change the guard at release.go:81 to `if !boardengine.IsEmptyStatus(project.Status) || !unparked(project.Slug) || !offered(project.Slug) {`, and add to the planOffers doc comment that a project is offered only when its own level, as well as each draft member's, gives the orch the release. dispatch then reads the same slug's level that qualified the unit. Unverified: that Level answers a project slug through the task setting chain without a refusal; hubgeom.AutonomyWithRefusal resolves any slug through TaskSettingChain, which this review did not read for a project entry."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: contracts/stencils/autonomy/autonomy-kind-draft-offer.md:11
    summary: The stencil tells the orch to set depends_on with lym board set-deps, which replaces the whole list, and never says to keep the entries the draft already depends on, so a literal reading drops them.
    fix: "Replace stencil lines 11-12 with: 'Otherwise set its `depends_on` with `lym board set-deps` before the release. set-deps replaces the whole list, so pass every entry the line says it depends on, and add each task the line names as sharing a module label with it and each entry its body says must land first, that is still open.'"
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: contracts/stencils/autonomy/autonomy-kind-draft-offer.md:12
    summary: Drafts offered together that share a module label get no wait between them, since the line names only tasks that already run or stand released, so an orch that releases both lets them run on one module at once.
    fix: "Add to the stencil's depends_on rule, after the module-label sentence: 'Before you release it, read with `lym board get` each task the line names as sharing a module label, and each draft you released from another offer that shares one of its module labels; add each such task you released that is still open to its `depends_on`, so two drafts on one module run one after the other.' This restores the ordering the removed releasedAhead set gave, and makes the change description's claim that the orch orders the drafts it releases together true."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:50
    summary: The merge-danger door is called two-way, but the diff changes what beam.autonomy full means, which no longer releases draft tasks.
    fix: "In `_lym/landing/summary.md`, change the line `**Door:** two-way` to `**Door:** one-way`."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/autonomyengine/release_test.go#TestModule_OffersTheReleasableDraftTasksToTheOrchAtFull
    summary: The base test asserted that a draft a running task waits on gains no wait on it; the rewrite keeps the blocker/blocked fixture and its comment but no longer asserts the cycle exclusion in the offer line.
    fix: "In TestModule_OffersTheReleasableDraftTasksToTheOrchAtFull, after the proj forward assertion, add: `if blocked := forwards[\"blocked\"]; blocked == \"\" || strings.Contains(blocked, \"shares a module label\") { t.Errorf(\"the offer of blocked reads:\\n%s\\nwant it offered with no module-label wait, since blocker already waits on it\", blocked) }`. Unverified: that the test fails once the reaches check in planOffers is removed; the fixer confirms it by removing that check once."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/role-slack.md:22
    summary: The role still gives a released line as its example of a status line, though the diff removes the module's released line and nothing produces one.
    fix: "In contracts/orchrole/role-slack.md line 22, change `A status line, such as a released line, is not meant for the operator:` to `A status line, such as a landing line, is not meant for the operator:`."
---

### [MEDIUM] An offer is mailed again when it leaves the plan for a reason other than an entry change

**Location:** `internal/autonomyengine/release.go#offerDrafts`

**Issue:** `standing` holds only the units planned this tick, and `record.Offered = standing` replaces the map.
A draft drops out of the plan when its level read fails (`Decide` answers the unread column, off, not orch), when its level drops and returns, when an ancestor project is parked, or when a sibling member stops qualifying.
Its entry is then pruned, and once it qualifies again it is mailed again although no entry changed.
A transient level-read failure across the board re-mails every standing offer.
The board entry asks that a draft the orch leaves is not offered again until the entry changes.

### [MEDIUM] A project offer's verdict reads the project's level, not the members' levels that qualified it

**Location:** `internal/autonomyengine/release.go:81`

**Issue:** `qualifies` asks `offered(member)` for each draft member, but `offer` dispatches an item whose `Slug` is the project slug.
`dispatch` reads `Level(item.Slug)`, so the verdict, and with it the instruction frame, come from the project's level.
A member that sets its own level to full under a project that resolves halts, or a project slug whose level read fails, gives an operator frame over the draft-offer rules.
The slug is then recorded as offered.

### [MEDIUM] The stencil's set-deps instruction drops the depends_on the draft already has

**Location:** `contracts/stencils/autonomy/autonomy-kind-draft-offer.md:11`

**Issue:** `lym board set-deps` replaces the depends_on list (`internal/boardcli/cli.go:1283`).
The stencil names only the module-label tasks and the entries the body says must land first.
It does not name the entries the draft already depends on, which the offer line lists as `<slug> depends on ...`.

### [MEDIUM] Drafts offered together on one module get no order between them

**Location:** `contracts/stencils/autonomy/autonomy-kind-draft-offer.md:12`

**Issue:** The removed `releasedAhead` made a draft released later in one tick wait on an earlier one that shared a module label.
`planOffers` now lists only tasks that run or stand released, so two drafts offered in one tick that share a module label name no wait on each other.
The stencil's rule adds only "each task the line names as sharing a module label".
An orch that releases both lets them run on one module at once.
The change description says "The orch orders the drafts it releases together", but no instruction the orch receives says so.

### [MEDIUM] The merge-danger door is two-way while the meaning of a config setting changes

**Location:** `_lym/landing/summary.md:50`

**Issue:** The rubric makes a two-way call a finding when the diff changes what a config setting means.
At `beam.autonomy: full` the module used to release draft tasks itself; after this diff it releases none and the `release-draft` row gives the orch the release.
The relay record's new `offered` key is additive and read tolerantly, so the blast radius `autonomy` covers what the diff can break.

### [LOW] The rewritten release test no longer asserts the cycle exclusion

**Location:** `internal/autonomyengine/release_test.go#TestModule_OffersTheReleasableDraftTasksToTheOrchAtFull`

**Issue:** The fixture keeps `blocker`, which runs and waits on `blocked`, with the comment "so blocked is not told to wait on it".
No assertion reads `blocked`'s forward file, so a regression in `reaches` that names `blocker` as a wait passes.
The base test held this case by asserting `blocked` released with an empty depends_on.
The commit carries no `Loosened-Check:` trailer for it.

### [LOW] role-slack.md still names the removed released line

**Location:** `contracts/orchrole/role-slack.md:22`

**Issue:** "A status line, such as a released line" names a line the module no longer posts.

## Rejected

- code-correctness F3, an offer to an orch strand that goes away: creel keeps unread program mail under a hub orch's name (`internal/creelengine/doc.go:297`), and a beam orch's unread mail goes back along its path; the draft stays a draft, which is the conservative outcome, not a lost release.
- code-correctness F4, duplicate offers while the relay record write fails: mailing before recording is the at-least-once order `forwardPost` already uses for `Sent`, and a relay record that does not write fails every other module step too.
- code-tests NIT, the triage-line substring updated in `intake_test.go` and `triageagent_test.go`: an existing assertion follows the new wording with no new coverage claim; no fix to make.
- The untracked rendered `.claude/skills/board-policy/SKILL.md` still saying lym releases drafts: it is excluded from git and re-rendered from `internal/heddleengine/board-policy.md`, which the diff changes.

## Focus notes

- Recording only on reach: `offerDrafts` adds a slug to `standing` only after `offer` returns nil, and `offer` returns `dispatch`'s error for a forward-file write or a failed post and `ErrNoOrchStrand` with no orch, so an offer that did not post is retried; a draft-offer is no held kind in `holdHeldRound` and never goes to an answerer.
- A level that drops between the plan and the take gives the operator frame over the draft-offer rules, a sound fallback; F2 covers the project case where the two reads differ by slug.
- The `lym board set-status` command with `"status":null` on a project releases its draft members in one write (`internal/boardengine/projectrelease.go`), as the stencil says.
- A repository-wide search found no remaining text saying lym or the module releases a draft or sets its depends_on, beyond F7 and the rejected untracked copy.

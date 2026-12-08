---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/autonomy/autonomy-kind-draft-offer.md:18
    summary: Batching narrowed the ordering rule, so two drafts in one batched offer that share a module label get no order from the orch
    fix: "In contracts/stencils/autonomy/autonomy-kind-draft-offer.md line 18, replace \"add each still open draft you released from another offer that shares a module label with it,\" with \"add each still open draft you released, from this offer or another, that shares a module label with it,\" so drafts listed in the same batched offer are ordered too. Leave the project-member clause on line 19 as it is."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/autonomyengine/release_test.go:142
    summary: The level-flap step reads the mail before a window passes, so a regression that re-offers lone after a fresh wait goes unseen
    fix: "In TestModule_OffersTheReleasableDraftTasksToTheOrchAtFull, after the line tickAt(now.Add(time.Minute)) that follows delete(levels, \"lone\"), add tickAt(now.Add(window)) so a re-offer of lone after a fresh wait would show in the mail; keep want unchanged. Unverified: that the test then fails when offerDrafts drops lone's Offered entry while it is unplanned."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/autonomyengine/module_quiet_test.go:54
    summary: "The released-draft guard matches only \"[autonomy] draft-offer \" with a space, so a batched offer line \"[autonomy] draft-offer: ...\" slips past it"
    fix: "In TestModule_MailsTheOrchNothingForAReleasedDraftOrAnAgentWaitingOnItsAnswer, change the prefix in strings.HasPrefix(message.Body, \"[autonomy] draft-offer \") to \"[autonomy] draft-offer\", so an offer naming several drafts, and no slug, is caught too. Unverified: that the test then fails when offer's mail-time recheck at release.go:298-303 is removed."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/autonomyengine/release.go:241
    summary: Only drafts that cross the window at the same tick share an offer, so drafts written a minute or two apart still go out as separate offers
    fix: "Choose one. (a) Accept the per-tick batch: the board entry's letter asks only that drafts due at the same time share one forward. (b) Widen the batch: in offerDrafts, once any pending offer is due, also mail every pending offer whose Since lies within offerQuietWindow of the oldest due one's, or hold the due ones until no pending offer has changed for the window, with a cap so a draft edited without end cannot starve the rest. Update the offerDrafts doc, doc.go and docs/overview.md to match, and add the case to TestModule_OffersTheReleasableDraftTasksToTheOrchAtFull."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/autonomyengine/module.go:150
    summary: send's doc says every forward carries a run or a slug, but a batched draft offer carries neither
    fix: "In internal/autonomyengine/module.go, change send's doc line \"Every forward carries the item's run, or its slug when the item's tags name none.\" to \"A forward carries the item's run, or its slug when the item's tags name none; an item about no entry, such as an offer of several drafts, carries neither.\""
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/autonomyengine/release.go:316
    summary: A batched offer's hub event is recorded under an empty slug and names none of the drafts it offered
    fix: "In offer, after send returns nil and when len(kept) > 1, call m.record(unit.Slug, fmt.Sprintf(\"offered the draft offer of %s in one batched draft-offer item\", unit.Slug), \"its entries stood unchanged for the quiet window\") for each unit of kept, so the event record names each draft offered, as it did when each offer had its own event."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/autonomyengine/release.go:258
    summary: A parked draft keeps its pending entry, so an unpark that restores its fingerprint makes it due at once with no quiet window
    fix: "In offerDrafts, build parks := boardengine.NewParks(tasks) and, in the loop over record.Pending, keep a pending entry of an unplanned slug only when its slug is not parked (parks.Of(slug) answers an empty parkedBy). A parked draft then drops its entry, so the unpark starts a fresh wait. Update the offerDrafts doc to say a park drops the wait."
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/autonomyengine/item.go:35
    summary: KindDraftOffer's doc and the stencil var's doc still describe the offer of one draft, while an offer now lists one line per draft
    fix: "In internal/autonomyengine/item.go:35, reword KindDraftOffer's doc to \"KindDraftOffer is the module's offer of releasable drafts, each a draft task or a project with its draft member tasks, one line each.\" In contracts/stencils/stencils.go:1094, reword AutonomyKindDraftOffer's doc to \"AutonomyKindDraftOffer is the rules fragment for the module's offer of releasable drafts.\""
---

The diff makes the change the board entry asks for.
A draft offer now waits for its entries to stand unchanged for a quiet window, a write within the window restarts the wait, and every offer due at one tick goes out as one item.
The change description's look at the other kinds holds against the code.
The run watch owes lines only per change of a run's watched state.
Intake records and posts once per conclusion.
The report is already one mail per `beam.report_batch_min`.
No finding blocks.

### [MEDIUM] The ordering rule no longer covers two drafts in one batched offer

**Location:** `contracts/stencils/autonomy/autonomy-kind-draft-offer.md:18`

**Issue:** Line 17 says drafts offered together need an order from the orch.
Line 18 then orders only against drafts released "from another offer", and line 19 covers only the members of one project.
When each offer named one draft, "another offer" reached every other draft.
Batching now puts two lone drafts that share a module label in the same offer, and no clause orders them, so the orch can release both with no wait between them.
The board entry asked for no change to this rule (rubric: Stencil wording).

### [MEDIUM] The level-flap step of the offer test no longer checks what it says

**Location:** `internal/autonomyengine/release_test.go:142`

**Issue:** The comment says an unchanged draft that stops qualifying for a tick is not offered again when it returns.
`lone` returns at the last tick, and the mail is read with no later tick.
If a regression dropped `lone`'s `Offered` entry while it was unplanned, the draft would start a fresh wait and only be offered ten minutes later.
The test would pass under the very failure it names.
At the base, the re-offer was immediate, so the same step caught it.

### [MEDIUM] The released-draft guard misses an offer naming several drafts

**Location:** `internal/autonomyengine/module_quiet_test.go:54`

**Issue:** The quiet test now starts its offers' wait one window back, so `lone` and `proj` fall due at the same tick.
If `offer`'s mail-time recheck broke, both would go out as one item whose line reads `[autonomy] draft-offer: <path>`.
The guard's prefix carries a trailing space and does not match that line, so the test passes.

### [MEDIUM] Drafts written minutes apart still go out as separate offers

**Location:** `internal/autonomyengine/release.go:241`

**Issue:** Each pending offer's `Since` is the tick that last saw its entries change, and the dobby loop ticks between once a second and once a minute (`internal/dobbyengine/loop.go:26-28`).
In the triage the board entry records, the orch wrote eight drafts over about two minutes.
Had it left them as drafts, their last writes would fall on different ticks, so they would come due at different ticks, each as its own offer.
The board entry's letter, "every draft due at the same time", is met.
The operator's words, "one shared offer would do", are not.
Widening the batch trades delay for fewer mails, and that choice is the parent's.

### [LOW] send's doc promises a run or slug that a batched offer lacks

**Location:** `internal/autonomyengine/module.go:150`

**Issue:** A batched offer has an empty `Slug` and zero tags, so `send` posts it with an empty `Run` tag.
Creel accepts that (`internal/creelengine/verbs.go:252`), and `DropRun` never matches it.
The drop needs no fix: a draft slug names no run while it is a draft.
The doc line still states the opposite.

### [LOW] A batched offer's hub event names no draft

**Location:** `internal/autonomyengine/release.go:316`

**Issue:** `send` records one event under `item.Slug`, which is empty for a batched offer.
Its `what` reads "mailed … the draft-offer item", which names none of the drafts.
`hubevents.Entry` allows an empty entry, so nothing fails.
But the event record no longer says which drafts were offered, while each left-out unit's drop event still names its slug.

### [LOW] An unpark can make a draft due with no quiet window

**Location:** `internal/autonomyengine/release.go:258`

**Issue:** `planOffers` skips a parked draft, and the trailing loop keeps its pending entry with the old `Since` and fingerprint.
The fingerprint marshals the task, its park field included.
An unpark that restores the fingerprint the entry holds therefore makes the draft due on the next tick, against the doc's "a write within the window starts it again".

### [NIT] Kind and stencil docs still describe one draft per offer

**Location:** `internal/autonomyengine/item.go:35`

**Issue:** `KindDraftOffer`'s doc, and `AutonomyKindDraftOffer`'s doc at `contracts/stencils/stencils.go:1094`, describe the offer of a single draft.
The stencil they name now lists one line per draft.

## Rejected

- The orch role's line format `[autonomy] <kind> <slug>: <path>` at `contracts/orchrole/orch-role.md:67` predates the diff.
  It is already inexact for the report and intake lines, which carry no slug, and the diff does not touch that file.
- The fixed orch instruction in `offer` matches what `dispatch` would give: `holdHeldRound` skips the draft-offer kind, `closingStencilOf` answers none for it, and the plan already required the release-draft row to answer orch for every unit at its own level.
  Only a level change inside one tick, between plan and mail, differs, and that gap is negligible.
- The relay record's new `pending_offers` key is read and written only by `autonomyengine` through `internal/state`, which keeps unknown keys.
  No other binary parses the draft-offer line.
  The two-way door and the `autonomy` blast radius hold.

# Card 10 — a run another machine owns shows its pushed records, with its actions disabled

**Create:**
- `plan:internal/pairteardown#RunListing.ReadPushed` -> `func (l *RunListing) ReadPushed(slug string) (runfsm.Records, runfsm.Inputs, error)`

**Edit:**
- `internal/hubview#HubRun`
- `internal/hubview#InboxItem`
- `internal/hubview#InboxItems`
- `internal/hubview#checkAction`
- `internal/hubview#inboxLine`
- `internal/hubview#inboxPanel.Render`
- `internal/hubview#TestInboxPanel`
- `internal/hubview/templates/inbox.html`
- `internal/viewcli#readRuns`
- `internal/viewcli#TestListHubs`
- `docs/hub-view.md`

**Extends:**
- `internal/pairteardown/doc.go`

**Uses:**
- `plan:internal/fabricengine#OriginRecordsPushedAt`
- `internal/pairteardown#RunListing.Read`
- `internal/viewcli#seedHaltedRun`

**After:**
- `5-fabricengine-origin-push-age`
- `7-hubview-action-runner`

**Intent:**
D3's last step: a run another machine owns is rendered from its pushed records only, with the age of its last push, and its actions are disabled with a tooltip naming the owner machine (PATTERN-owner-machine).

- `HubRun` gains `Owner string`, the machine the board names as the run's effective owner, `AdoptSubject string`, the subject `lym adopt` takes to bring the run here, and `PushedAt time.Time`, when its records were last pushed, zero when unknown.
- `readRuns` copies `inputs.Owner` and `inputs.AdoptSubject` beside `inputs.OwnedElsewhere`.
- `pairteardown`'s run listing reads the child status from the local task worktree whenever one stands here (`internal/pairteardown/runread.go:283-287`), whoever owns the run.
  So the listing gains `ReadPushed(slug)`, which reads as `Read` does with no task worktree standing here: the child status and the park mark come from the fetched tip of the run's records branch, and `ChildLanding` is derived from that child.
  For a run owned elsewhere `readRuns` judges the records `ReadPushed` returns, with the inputs of `Read`, whether or not a task worktree stands here.
  `Judge` reads the run's state from those records; owning elsewhere changes only the act answer (`internal/runfsm/act.go:124`), so a pushed halt still reads `Halted` and gives its item.
  The row, its time and the halt come from that pushed child.
  The parent asks, the pull request, the asking sessions and the recipe's rows, which only a local task worktree holds, are not read for such a run, and neither are its dobby notices, which this machine's notice file holds.
  A pushed read that fails or finds no child leaves the run as the listing read it, with a warning.
- It reads `PushedAt` through `fabricengine.OriginRecordsPushedAt`, with one `fabricengine.NewRepoHandles()` per read of the hub's runs; a failed read leaves it zero with a warning.
- `InboxItem` gains `Owner`, `AdoptSubject` and `PushedAt`, which `InboxItems` copies onto every item of such a run.
  Its line shows `owned by <owner>, pushed <age> ago`, and each of its forms is rendered disabled with the title `<owner> owns this run; act on it there, or run lym adopt <subject> here to take it over`.
- `checkAction` refuses an action on an item of a run owned elsewhere with 422 and the same text, ahead of the row and task worktree checks, so every action of the run's halt item meets the owner's refusal and a form posted by hand starts no child.
  The input that reaches it is a post naming such a run's slug and an action its halt item's kind offers.
  An ask or pull-request action of such a run meets card 7's no-item refusal, since the view reads neither for it.

Docs: `docs/hub-view.md` replaces "A run another machine owns shows what this machine's copy of its records holds" with the pushed records, the push age, the disabled actions and `lym adopt`.

Tests:
- `TestInboxPanel` (tier0) gains a subtest: a halted run of `Owner: "oslo"`, `AdoptSubject: "root"`, `OwnedElsewhere: true` and a `PushedAt` an hour before now renders its A1 line with `owned by oslo, pushed 1h0m0s ago` and its forms disabled with the title naming oslo and `lym adopt root`.
  It adds well under 0.1 seconds to one tier0 run.
- `TestListHubs` (tier1) gains a hub whose root owner is set to the machine `oslo` through `boardengine.SetOwners`, with a run seeded by `seedHaltedRun` whose pair's records, halted at Code-Review, are pushed (`fabricengine.CoalescePushBothAt`) and fetched.
  The test then drives one more row of the local child with a `Yield` verdict and pushes nothing, so the local copy reads running at another row while the pushed one reads halted.
  - The inbox panel shows that run's A1 halt at Code-Review, from the pushed records, with its actions disabled, the title naming `oslo` and a push age; reading the local copy would show no halt (D3).
  - A `cancel` posted for that run answers 422 whose body is the owner's refusal naming `oslo` and `lym adopt` (the guard PATTERN-owner-machine asks for).

**ImpactSummary:** One new read of pairteardown's run listing, and three HubRun fields and three InboxItem fields filled by viewcli's run read, which reads a run owned elsewhere from its pushed records; the inbox renders and the action check refuses such a run first; other runs are unchanged.

**Commit:** 10: hub view: show a run another machine owns from its pushed records

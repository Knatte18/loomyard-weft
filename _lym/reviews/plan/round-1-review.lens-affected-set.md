```yaml
lens: affected-set
outcome: reported
```

Task: affected-set lens. For each change a card makes, find everything that reads or asserts it and check that some card covers it.

## Per-change affected sets and covering cards

- **`NotifyAsker` / `NotifyFrom` re-signed (card 6).**
  - Production callers: `burlercli/wiring.go:150`, `loomcli/wiring.go:719`, `webstercli/wiring.go:207`, `reedcli/oomnotice.go:60`, `adoptcli/check.go:452` and `adoptcli/holdcheck.go:349`.
  - Tests: only the source scan `orchcli/notifierwiring_test.go:61`.
  - Card 6 covers all of them.
- **`creelcli.parentReceiver` re-signed (card 6).** Its one caller is `postCmd` in `creelcli/cli.go`, which card 6 covers.
- **`isOpenQuestion` widened (card 3).**
  - Readers: `AwaitsReply`, `OpenQuestions` and `isOpenQuestionOfThisHub`, which feeds `sweepSubjects` and the asker-gone path.
  - Through `AwaitsReplyProbe`: `burlercli/wiring.go:153`, `loomcli/wiring.go:722`, `battencli/drive.go:573`, `webstercli/wiring.go:210` and `gatecli/cardfixer.go:146`.
  - Through `OpenQuestions`: the knock-off's `Questions`, at `beamcli/dobbydeps.go:1056`.
  - Card 3 covers the behaviour. It leaves two doc comments that state the old behaviour (finding 2).
- **`PostTags.Fallback`, `Request.Fallback`/`IDs`, `Message.Marked` (cards 3, 4).**
  - Readers: `orchcli/creelseam_test.go` (`DeepEqual` over the tags it records; the new field is additive and zero there), `storePost`, the fold and carry functions, and `dispatch`.
  - Cards 3 and 4 cover them.
- **A beam's `Deps.Tick` becomes non-nil (card 10).** It is asserted nil at `beamcli/dobbydeps_integration_test.go:136`, `:343` and `:416`. Card 10 covers all three (`:343` sits in the test card 10 deletes).
- **The question chase line built from a named format (card 8).**
  - Readers: the literal at `dobbyengine/knockoff_test.go:297` and the stall kind at `stopstall.go:168`.
  - The output does not change, so nothing more is needed.
- **The `autonomy-route` row (card 1).** Readers: `docs/overview.md` through `TestOverviewAutonomyTable_MatchesTheRenderer`, and `TestDecide_ActionRows`. `RenderActionsAt` leaves the row out. Card 1 covers it.
- **`StampAutonomy` text moves to `autonomyengine.StampSeparator` (card 7).** The output is byte-identical, so callers are unchanged.
- **`serveDaemon` builds its options through `daemonOptions` (card 4).** Only `creelcli/daemon.go` reads it. Covered.
- **`hubTriageDeps` / `hubIntakeDeps` wrapped after they return (card 10).** `beamcli/dobbyintake_integration_test.go` calls these builders directly and sees no change. Covered.
- **The seam wrapping of `Deps.Notice` (card 10).** This set is only partly covered (finding 1).
- **Doc comments of the dobby seams (card 10).** Partly covered (finding 3).
- **Tagging the run-watch and knock-off lines with their run (card 10).** Partly covered (finding 4).
- **The rule in `postNotice` for every post that carries a run tag (card 6).** Its reach includes the dobby's own Direct posts (finding 5).

## Findings

1. **MEDIUM, consistency, card 10 (`hubDobbyDepsStarting`, `Notice` wrapped as kind `landing`).**
   Card 10 treats every `Deps.Notice` line as a landing line, but the seam carries many other lines:
   - orphan-pair notices: `dobbyengine/orphan.go:136`, `:140`;
   - push summaries: `pushsummary.go:124`, `:161`;
   - the Slack reach warning: `knockoff.go:787`;
   - the owned line: `owned.go:71`;
   - pass lines: `passes.go:638`;
   - the describe line: `describe.go:203`;
   - landing lines proper: `land.go:88`, `landnotice.go:190`.

   Every one of them would reach the orch as `[autonomy] landing` and carry the `autonomy-kind-landing` stencil's rules.
   Card 7's kind list has no kind for them.
   Fix: give the `Notice` seam a general information kind, or have card 10 name the kind per line.
2. **LOW, consistency, card 3 (`internal/creelengine#Store.AwaitsReply`, `#Store.OpenQuestions`).**
   Card 3 widens `isOpenQuestion`, which makes two doc comments false:
   - `AwaitsReply` says "A question a program holds is never chased, so it is not counted";
   - `OpenQuestions` says "A question a program holds is not listed".

   Card 3's Edit list names neither symbol (evidence: `creelengine/verbs.go`, the `AwaitsReply` and `OpenQuestions` doc comments read above).
   Fix: add both members to card 3's `**Edit:**` list to reword their comments.
3. **LOW, consistency, card 10 (`internal/dobbyengine#GateHoldDeps`).**
   Card 10 wraps `GateHolds.Post`, but its list of seam comments to rewrite leaves out `GateHoldDeps.Post`.
   That comment still says "Post posts one line about the run slug to the nearest live orch" (`dobbyengine/gatehold.go:58`).
   Fix: add `internal/dobbyengine#GateHoldDeps` under `**Edit:**` and to the comment list.
4. **LOW, consistency, card 10 (`internal/beamcli#knockOffDeps`, `hubDobbyDepsStarting`'s `RunWatch.Post`).**
   Two comments say these posts are untagged so that a run's teardown drops none of them:
   - `beamcli/dobbydeps.go:352` (the `RunWatch.Post` comment, which ends "a run's teardown drops none");
   - `beamcli/dobbydeps.go:453` (the knock-off `Orch` comment).

   Card 10 adds `Run: slug`, so teardown now drops these lines unread and both comments become false.
   The card does not say to rewrite them.
   Fix: name the two comment rewrites in card 10's Intent.
5. **LOW, design, cards 6 and 10 (`internal/orchcli#postNotice`).**
   The dobby's own Direct posts carry a run tag:
   - `runNoticePost` (`beamcli/dobbyevents.go:31`, `runNoticeTags`);
   - the gate-hold post (`dobbydeps.go:602`, `gateHoldTags`);
   - with card 10, the run-watch and chase posts too.

   At `none`, `Hand` sends a line Direct, and card 6's rule then reads the level again through `hubgeom.AutonomyQuietly`.
   `Hand` read the level from the tick's board reading (`runAutonomyStamps.readLevel`, `dobbydeps.go:186`).
   When the two reads disagree, the dobby's own line is rerouted into its module's mailbox and comes back as a `run-post` item, not a `run-notice`.
   Neither card names this path or says it is accepted.
   Fix: have card 10's Direct posts bypass the rule, for example by an untagged post or a flag on the post, or state in card 6 that the double route is accepted.

Tool calls:
1. Grep for test callers of `NotifyAsker`/`NotifyFrom`/`parentReceiver`, production readers of `OpenQuestions`/`AwaitsReply`, nil-`Tick` asserts in beamcli, and reflective creel seam tests: the manifest held the production `Notify` callers only.
2. `reflect.` uses in the creel and orchcli test files: to check whether any reflective seam test covers the struct fields cards 3 and 4 add.
3. Default autonomy and beamcli tests that set a level: to find tests whose orch-mail asserts would change under card 10's wrapping.
4. Readers of the chase-line format outside `knockoff.go`: card 8's named-format change.
5. What `TestHubDobbyDeps_RunSettingsReadTheBoardOncePerTick` asserts at `full`: whether it checks mails card 10 would reroute (it does not).

I created no throwaway repository.

# Card 8 — beam-triage

**Create:**
- `plan:internal/dobbyengine#TriageDeps` -> `type TriageDeps struct`
- `plan:internal/dobbyengine#NoteView.covered` -> `func (note NoteView) covered() bool`
- `plan:internal/dobbyengine#daemon.triageStep` -> `func (d *daemon) triageStep(ctx context.Context, now time.Time) (TriageTick, error)`
- `plan:internal/dobbyengine#daemon.runTriage` -> `func (d *daemon) runTriage(ctx context.Context, now time.Time)`
- `plan:internal/dobbyengine#triageLineGoes` -> `func triageLineGoes(fresh []NoteView, owed bool, now time.Time) bool`
- `plan:internal/dobbyengine#TestTriageStep_ListsCoveredNotesByCadenceAndLevel` -> `func TestTriageStep_ListsCoveredNotesByCadenceAndLevel(t *testing.T)`
- `plan:internal/beamcli#hubTriageDeps` -> `func hubTriageDeps(prime, worktree *lymcwd.Location, beam, boardDir string) dobbyengine.TriageDeps`
- `plan:internal/beamcli#triageNotes` -> `func triageNotes(prime *lymcwd.Location, boardDir string, chainReads *logger.EpisodeSet) ([]dobbyengine.NoteView, error)`
- `plan:contracts/orchrole#triage` -> `var triage []byte`
- `contracts/orchrole/role-triage.md`

**Delete:**
- `internal/dobbyengine#NoteView.bugNote`
- `internal/dobbyengine#bugNoteSlugs`
- `internal/dobbyengine#recordedBugNotes`
- `internal/beamcli#bugNotes`
- `internal/dobbyengine#TestIntakeStep_HoldsWhatFullCannotVouchFor`

**Edit:**
- `internal/dobbyengine#NoteView`
- `internal/dobbyengine#TriageState`
- `internal/dobbyengine#TriageTick`
- `internal/dobbyengine#triageReading`
- `internal/dobbyengine#advanceTriage`
- `internal/dobbyengine#daemon.postTriage` -> `func (d *daemon) postTriage(ctx context.Context, now time.Time, wait time.Duration, notes []NoteView)`
- `internal/dobbyengine#triageLine` -> `func triageLine(level AutonomyLevel, listed []NoteView, fresh, due []string, now time.Time) string`
- `internal/dobbyengine#IntakeDeps`
- `internal/dobbyengine#daemon.intakeStep` -> `func (d *daemon) intakeStep(ctx context.Context, now time.Time, scheduling bool) error`
- `internal/dobbyengine#daemon.recordTriageTick`
- `internal/dobbyengine#Deps`
- `internal/dobbyengine#daemon`
- `internal/dobbyengine#daemon.tick`
- `internal/dobbyengine/doc.go`
- `internal/dobbyengine#intakeHarness`
- `internal/dobbyengine#intakeHarness.daemonOver`
- `internal/dobbyengine#intakeHarness.tick`
- `internal/dobbyengine#bugNoteAt`
- `internal/dobbyengine#TestIntakeStep_UnderFull`
- `internal/dobbyengine#TestIntakeStep_BelowFullConcludesOnly`
- `internal/dobbyengine#TestRecordEvents_DobbyActs`
- `internal/beamcli#hubIntakeDeps`
- `internal/beamcli#hubDobbyDepsStarting`
- `internal/beamcli/doc.go`
- `internal/beamcli#TestHubIntakeDeps_ReadsTheBoard`
- `cmd/lym#fileLengthRatchet`
- `contracts/orchrole#OnDemand`
- `contracts/orchrole/role-autonomy.md`
- `contracts/orchrole/orch-role.md`
- `docs/overview.md`
- `README.md`
- `internal/heddleengine/glossary.md`
- `internal/heddleengine/board-policy.md`

**Uses:**
- `internal/dobbyengine#LookupTriage`
- `internal/dobbyengine#triageGapBound`
- `internal/stopclass#Decide`
- `internal/stopclass#ActionDarnFromTriage`
- `internal/stopclass#ReadStampedLevel`
- `internal/orchcli#NotifyOrchAt`
- `internal/orchcli#StampAutonomy`
- `internal/beamcli#requirePosted`
- `internal/boardengine#ParentBeam`
- `internal/orchcli#OrchLive`
- `internal/hubforge#TemplatePairSlug`
- `internal/orchengine#SaveState`
- `internal/dobbyengine#intakeHarness.postsWith`
- `internal/dobbyengine#intakeHarness.state`
- `internal/dobbyengine#intakeHarness.restart`

**Intent:**
Give triage seams of its own and run it in every dobby over the covered notes under its own beam (D7), on the cadence's rule of when a line goes (D8), with one line per level whose ask the table decides (D9).

Seams and wiring (D7):
- `plan:internal/dobbyengine#TriageDeps` holds `Notes`, reading every open board note with its board chain's triage reading, `Level`, reading the dobby's own worktree's beam.autonomy, and `Post`, sending one line to the dobby's own worktree's orch stamped with a level.
  `Deps` gains the field `Triage TriageDeps`; a nil `Triage.Notes` runs no triage.
  `IntakeDeps` loses `Notes`; its `Post` stays for the `[dobby intake]` line, still to the nearest live orch, and the intake stays with the prime's dobby.
- `plan:internal/beamcli#hubTriageDeps` fills them for the dobby of worktree, `beam` its slug, "" for the prime: `Notes` through `plan:internal/beamcli#triageNotes`, `Level` through `hubgeom.AutonomyWithRefusal(prime, beam)`,
  and `Post` through `orchcli.NotifyOrchAt(worktree, dobbyProgram, orchcli.StampAutonomy(line, level))` and `requirePosted`, so it never walks to an ancestor orch.
  `Post` first asks `orchcli.OrchLive(worktree)` and fails while the worktree's own orch is not live, since `NotifyOrchAt` checks only that a strand is recorded:
  so a stopped orch whose state still records its strand never takes a line, and the notes stay fresh for a later tick, as D7 asks.
  `hubDobbyDepsStarting` wires it for every dobby, the prime's and each beam's; `hubIntakeDeps` drops `Notes`.
- `plan:internal/beamcli#triageNotes` replaces `bugNotes`: every open note on the board, whatever its labels, with `ParentBeam` from `boardengine.ParentBeam` (`""` for the prime), all its labels, Sketch, `outsider_text` and park as today,
  and its level and `LookupTriage` setting read over `hubgeom.TaskSettingChainFromBoard`; a chain that does not read marks the note unread, logged once per episode in chainReads.
- `NoteView` (fields) gains `ParentBeam`, `Labels` in place of `ModuleLabels`, the triage setting and `ChainUnread` in place of `LevelUnread`.
  `plan:internal/dobbyengine#NoteView.covered` is D6's covered note: chain read, no Sketch, no `outsider_text`, no park (kept from today's rule), a label its types name, and a cadence other than `off`.
  The dobby takes only notes whose `ParentBeam` is its own `geom.Slug`.

Memory and when a line goes (D8):
- `TriageState` (fields) drops `FullSince` and `FullLeft`; its first-triage stamp moves to a new JSON key, `since`, so a record written before this change counts as no triage yet: the first tick after the upgrade stamps it and holds every covered note.
  The old keys are passed over, as `internal/state` reads tolerantly.
- `TriageTick` (fields) keeps `Start`, `End` and `Level`, the dobby's own level at the tick, which `ReadState` reads through `stopclass.ReadStampedLevel` since card 1, and replaces `BugNotes` with `Covered`, the notes covered at the tick, and `Read`, every open note under the beam whose chain read, whatever its labels.
  A note whose chain did not read at the tick is recorded in each set as the last recorded tick recorded it and is not listed; the held set neither gains nor loses it then.
- `advanceTriage` drops the board's gone notes from every set as today, and puts a covered note outside the seen set in the held set when:
  it was filed since the last recorded tick ended and the tick starts past `triageGapBound` after it; at the first triage, every one; or the last recorded tick read it and did not cover it.
  A note the last recorded tick did not read at all is fresh unless the gap rule or the first triage holds it.
- `plan:internal/dobbyengine#triageLineGoes` decides whether a tick sends lines, over the fresh notes (covered, outside the held and seen sets):
  a fresh note's cadence is `immediate`; a fresh `batch` note has waited its batch minutes since creation; the fresh notes number at least the smallest nonzero batch count among the fresh `batch` notes; or an intake conclusion owes a line and a fresh note stands.
  `daemon.postTriage` also sends on a probe tick when a listed note outside the held set has waited the dobby's own beam.triage_wait_h and no line listed it due.
  A note enters the seen set, or is recorded as listed due, only once its line posts; a failed post is retried on a later tick.
  A tick that finds the owed flag set and no fresh covered note clears it, whatever due line that tick posts, so the flag outlives a tick only while a fresh covered note stands and its line failed to post.
  On a tick with lines for more than one level, the flag clears only once every level's line holding a fresh note has posted; one level's failed post keeps it beside another level's posted line.
- `plan:internal/dobbyengine#daemon.triageStep` reads the notes and the level, advances the memory, and calls `postTriage` with the dobby's own beam.triage_wait_h.
  `plan:internal/dobbyengine#daemon.runTriage`, in `triage.go` beside it, runs nothing while `Triage.Notes` is nil or an adopt hold stands, and otherwise runs `triageStep` and records the tick with `recordTriageTick`, each failure logged through the `triageFailures` episode.
  `daemon.tick` runs it at every dobby after the intake step as one deferred call, so the tick is recorded at the tick's end.
  `daemon.intakeStep` keeps the intake alone and returns only its error.
  It sets `LineOwed` on every intake conclusion, at every level, since D7 and D8 owe the prime's dobby a line whenever a conclusion leaves a fresh covered note;
  it sets it on a listing that started no agent where the intake row reads `lym`, the one level at which a listing runs.
  No wait loop is added: triage rides the existing tick.

File length:
- `internal/dobbyengine/loop.go` is at 992 lines and not on the ratchet, so it stays at or under 1000.
  `daemon.tick`'s intake block loses its deferred triage record and gains the one deferred `runTriage` call, and the triage code lives in `triage.go`.
  `Deps.Intake`'s doc is shortened as `Deps.Triage` joins it, since `IntakeDeps` loses `Notes`, and the `daemon` struct's comment on its intake episodes says `intakeReads` covers the intake step's reads of the level and beam.yaml and its state writes, and `triageFailures` the triage step's reads, state writes and line, so the struct gains no field.
- `internal/beamcli/dobbydeps.go` is on the file-length ratchet at exactly its line count, so it does not grow.
  When it shrinks, its `fileLengthRatchet` entry drops to the file's new count in the same commit.

Lines (D9):
- `daemon.postTriage` sends one line per level among the listed notes, each through `TriageDeps.Post` stamped with that level, and records each as today's hub event.
  `triageLine` lists every covered note of that level outside the held set, oldest first, each with handle, slug, its labels less the types its triage_types names, and age, marked new or due.
  Where `Decide(ActionDarnFromTriage, level, true)` is `orch` the line asks the orch to bundle the notes into darn tasks and release them itself, then report; where it is `operator`, to propose the bundles to the operator.

Role text and docs:
- `contracts/orchrole/role-triage.md` (new) holds the triage how-to moved from role-autonomy.md, for every type triage_types covers: the sender check, reading each note, grouping by package, bundling and releasing at `full`, proposing bundles below it, and what stays a note.
  `plan:contracts/orchrole#triage` embeds it and `OnDemand` lists it, so `RenderRoleFile` writes it.
- role-autonomy.md's Releasing every other note takes the covered notes the dobby holds too: a covered note still a note past the orch's own worktree's beam.triage_wait_h.
- orch-role.md's on-demand list reads role-triage.md on any `[dobby triage]` line, at every level.
- `docs/overview.md`'s dobby paragraph says every dobby sends its own orch `[dobby triage]` lines on its beam's cadence; `internal/heddleengine/glossary.md` gains D10's `triage cadence` line; board-policy.md speaks of covered notes and triage lines below `full` asking for proposals.
- `README.md`, `docs/overview.md` and `contracts/orchrole/orch-role.md` name the four triage keys, beam.triage_cadence, beam.triage_types, beam.triage_batch_min and beam.triage_batch_count, with what each decides.
- `doc.go` of both packages describes the triage seams, covered notes, the held set, when a line goes and the line per level, in place of the bug-note text.

Tests, all tier0:
- `plan:internal/dobbyengine#TestTriageStep_ListsCoveredNotesByCadenceAndLevel` is the one broad test of D7 to D9, over `intakeHarness`, whose `daemonOver` wires the triage seams, whose fake `Post` records each line with its level and can be told the orch is down or to fail one level's post, and whose `tick` runs the intake step, then the triage step, then records the tick.
  `bugNoteAt` builds a covered note of the dobby's own beam at `full`, `batch` and type `bug`, which a case then varies.
  The test walks one hub through ticks and asserts:
  a note of another beam, a note whose type triage_types omits and one whose cadence is `off` are never listed;
  with the orch down the post fails, nothing is recorded posted, and a later tick with the orch live lists the notes once;
  under `immediate` one note posts a line on the next tick; under `batch` a note posts none before its minutes and one after; the count posts a line before any note's minutes;
  a listed note reaching beam.triage_wait_h posts a due line on a probe tick with no fresh note; a held note triggers no line;
  a note filed while its cadence stood at `off`, one filed across a gap past the bound, and one filed before the upgrade's first tick are held and never listed;
  the upgrade step seeds the state file, before the first tick, with a record as an older build wrote it: the old `stamp`, `full_since` and `full_left` keys and a `last_tick` holding `bug_notes` and the level `"true"`.
  It asserts the first tick reads that record as no triage yet, holding every covered note, and that `ReadState` reads the stamped level as `halts`, which pins the alias reader's production caller;
  an intake conclusion below `full` with a fresh covered note owes a line, which the tick posts;
  an intake conclusion with no fresh covered note leaves no line owed, so a `batch` note filed after it posts none before its minutes;
  a tick with fresh notes at `full` and at `halts` whose `halts` post fails keeps the owed flag and those notes fresh, and the next tick posts the `halts` line and clears the flag;
  a covered note whose chain fails at one tick is neither listed nor held then and is not held after;
  a note first read after a tick dated later than its creation is fresh;
  and a tick with notes at `full` and at `halts` posts two lines, the `full` one asking for release and the `halts` one for proposals, each stamped with its level.
  It adds about 2 seconds to a tier0 run.
- `TestIntakeStep_HoldsWhatFullCannotVouchFor` is deleted, each subtest landing as follows:
  `PrimeDip` is dropped with the full-since and full-left times D8 drops;
  `OutageBelowFull` and `OutageAtFull` become the walk's rows of a note filed across a gap past the bound, across a restart;
  `UnreadLevelHoldsNothing` becomes the walk's case of a covered note whose chain fails at one tick and is not held after.
  `TestIntakeStep_UnderFull` keeps its intake assertions and moves its triage-line assertions into the broad test; `TestIntakeStep_BelowFullConcludesOnly` drops its triage assertions.
  `TestRecordEvents_DobbyActs` keeps its triage event, posted through the triage seam.
- `TestHubIntakeDeps_ReadsTheBoard` (tier1) builds its hub with the pair `hubforge.TemplatePairSlug` and lists that pair on the board as an open beam project, as `hubgeom`'s `TestBeamModes` does.
  It asserts `triageNotes` reads every open note with its `ParentBeam`, labels and triage setting.
  It then records the prime's orch strand with `orchengine.SaveState` and leaves the beam's orch unrecorded, and asserts that `hubTriageDeps`' `Post` for the beam fails and that the prime's orch receives no mail: D7's "no other orch receives it".

**ImpactSummary:** The prime-only bug-note triage becomes every dobby's covered-note triage with its own seams; the intake keeps its prime-only seams, and the state record's triage keys change with old keys passed over.

**Commit:** 8: Triage each beam's notes in its own dobby on the beam's cadence

The commit message's body says that a hub below `full` now receives `[dobby triage]` lines asking for proposals, and that beam.triage_cadence `off` stops them, so Finalize's change description, written from the branch's commits, carries it.

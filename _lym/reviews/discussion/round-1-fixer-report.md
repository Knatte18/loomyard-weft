---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The proposed test for a task strand, agentname.TaskSlug non-empty, would also refuse a beam's orch, whose strand name carries the beam's slug (internal/slackengine/outbound.go:243-245), and with it the operator's own commands in that pane. D8 refuses a strand whose name carries a slug and is no orch strand (creelengine.IsOrchStrand)."
  - id: F6
    disposition: fixed-differently
    reason: "The proposed answer, the narrower of the shipped and the unread verdict, gives accept-held held at halts, since its unread verdict is held. F3's fix allows held at full only, because at halts blocking-escalate and held-round-hold read none, so that answer would recreate F3's run with no pass and no hold. D9 instead answers each overridable cell's narrowest allowed verdict at that column: held at full, operator elsewhere."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
---

# Fixer report: discussion, round 1

Every finding's premise held against the code.
Changes are to `_lym/discussion/decision-record.md`, with a round entry and four rejected alternatives added to `_lym/discussion/support-log.md`.

## Changes

- F1 (option b): D5 states the narrowing as a rule of what is sent, not a relay filter.
  An opener filter in the relay would also drop the turn-end hook's replies, which `replyHook` posts to `<shortname>:SLACK` from the orch strand.
  D5 says what happens to each kind of post: hook replies, dobby knock-offs and reminder lines, and the orch's knock-offs.
  Its Bound says that nothing in code stops any sender `outboundRoute` accepts from posting any line.
  D4's reminder sentence now matches, and a review criterion holds the role text to knock-offs.
  Option (a)'s tier0 relay test does not apply.
- F2: D2 splits the `FullAutonomy` hook.
  `blockingEscalates` asks `blocking-escalate`, and the hard-cap mark `awaitsOperator` asks `accept-held`.
  The mark's readers (`arbiterstop.AwaitsOperator`, `sheddriver` `drive.go:822`) are named, and the Bouncer criterion is extended.
  The self-check added that `ExtraRoundOpen` stops reading the mark, so `hard-cap-extend` still acts at `full`.
- F3 (option 1): D8 allows `held` on `accept-held` at `full` only, and the Bound and the table-test criterion carry the `halts` refusal.
- F4 (option a): the key is `beam.autonomy_cells.<action>@<level>`.
  D8 cites the evidence (`set.go:560-568`, `layers.go:543-545`), says why the two-level key fails, and names the unverified end-to-end check for Plan.
  Scope In is updated to match.
- F5 (fixed differently, see frontmatter): D8's Bound now states the true bound for the Bolt and beam files.
  It adds a refusal in `internal/configcli` of a task strand's worktree-layer write and says what that refusal does not cover.
  The configcli criterion covers it.
- F6 (fixed differently, see frontmatter): D8 defines an unread place, a file that does not parse or an absent beam.
  D9 answers each overridable cell's narrowest allowed verdict while a place is unread, and names the way forward.
  The Bound and the table-test and lookup criteria cover it.
- F7: D6 pins the Slack facts by file and line.
  The posted parent carries no envelope; its mention prefix and escaping are named; `readThread` keeps the parent from `Replies`.
  A `thread_broadcast` reply reaches the orch without the header.
  The D6 criterion adds a mentioned parent.
- F8: D5's Reply bullet names the source of the pending state: creel's `read` event through `journalReadLocked` on each delivery path (`deliver.go:821-833`, `verbs.go:854`).
  It also names the hook's per-strand turn-end record beside the relay's outbox and says that a missing record reads as now.
  It marks `LogFilter`'s selection of `read` events as unverified for Plan.
  The Bound adds the interrupted turn.
- F9 (second choice): D7 makes a row `code` only when Go acts on every one of its cells.
  It names the mixed rows and `rowOf`'s rows as `text`, keeps their `lym` cells asked of `Decide`, and limits the reference scan to `code` rows.
- F10: D8 adds the `beamsetting` key constant and its entry in `unnamedBeamKeys`, and the Notes drop the `finalize.go` bullet.
- F11: the PATTERN-sole-parsers line and D6 name the three readers and make them one exported parser in `internal/creelengine`, and D5 names the legacy `severe halt` opener.
- F12: circling's refusal gives a separate way forward for a read level and for an unread level.
  The self-check added a third, for an unread override place.
  The circling criterion expects each.
- F13: the D8 criteria cover both allowed-verdict refusals and the task-strand refusal at the tier of the configcli refusal tests.
  The lookup criterion moves to tier0 beside `tasksetting_test.go`, and the D11 render criterion adds the re-render on a prime write.
- F14: D3 says a report line reaches Slack only inside a reply's final text.
- F15: D2's list of kinds adds `tidy-remove-note`.
- F16: Scope Out names commit b9333ae2c, and Open risks names the files it edits and the merge that meets it.

No test was added or changed, so the red-check does not apply.

## Self-check

- fix-proposal, BLOCKING, and fix-way-forward, BLOCKING (merged): once the mark is off at `full`, `ExtraRoundOpen` closes and `hard-cap-extend`'s `lym` cell goes dead. Fixed: D2 has `ExtraRoundOpen` read an at-hard-cap record in place of the mark, and the Bouncer criterion expects the extra round.
- fix-consistency, MEDIUM: D2 named the spent-budget escalation as a reader of `held` after taking it off `accept-held`. Fixed: four readers.
- fix-consistency, MEDIUM, and fix-way-forward, MEDIUM (merged): an unread override place gives `held` with no matching circling way forward. Fixed: D2 names the third source and way forward, with a matching circling criterion.
- fix-way-forward, MEDIUM: an unread place had no way forward. Fixed: D9 names fixing the file or making the beam's worktree.
- fix-consistency, MEDIUM, and fix-proposal, LOW (merged): the D12 glossary line, Scope In and the row text left out the reminders. Fixed in all three.
- fix-claims, MEDIUM: D7 cited one site for three rows. Fixed: `tidy.go:343` is cited for `tidy-remove-note`, and `motif-from-note`'s `lym` cell is attributed to the triage agent's prompt (`triageagent.go:77`).
- fix-proposal, LOW, and fix-way-forward, LOW (merged): no turn-end record would post a stale reply. Fixed: a missing record reads as now and posts nothing.
- fix-consistency, LOW: D9's `Decide` input did not include unread places. Fixed.
- fix-consistency, LOW: D11's JSON fields did not include the unread place. Fixed.

Every fork returned a report, and none created a throwaway repository.

## Disputed

None.

## Deferred

None.

## Rulings

None.

---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "Run loop item 1 (orch-role.md:87-89) again says a new task is `draft` until released and that released tasks start in queue order, moved with `lym board queue` only on the operator's word; the park bullet (orch-role.md:270-272) again ends with: Never set or lift `parked` without the operator's word. Each line reads as at the review base, so the range no longer touches them, and summary.md's Rules cut table no longer lists them."
  - id: F2
    status: resolved
    answer: "The `role-stop-forks.md` list line (orch-role.md:39-40) now adds: when you write or resume from an orch note that names an open fork. That is the fix text's first option, so a resumed session is led to the file that holds the open-fork rule (role-stop-forks.md:509-510 of the diff)."
  - id: F3
    status: resolved
    answer: "summary.md's Rules cut table now has a row for the After landing bullets' clause sent whatever `beam.land_notice` reads, whose reason holds against orch-role.md:225-226. The recipe-list row now says the list was descriptive, that `ly:board` states motif, the Sketch and raddle and `board-policy` arras, and that sampler and hardener appear in no file the orch loads at start. That is the fix's first option, and the skills bear it out (plugins/ly/skills/board/SKILL.md:72-77 and 137-139, .claude/skills/board-policy/SKILL.md:50)."
  - id: F4
    status: resolved
    answer: "orch-role.md:353-354 restores the base bullet: durable rules go in git, and this repository's durable orch-only rules go in the orch rules. The Rules cut table no longer lists it."
  - id: F5
    status: resolved
    answer: "The report's After landing row is now labelled `mail naming a landing`, and the line under the table says the count takes every mail whose first line names a landing and so overlaps the notice rows. That matches count_sections.py, where MAIL's `(.*)` captures only the first line and the trigger is `(?i)landed|landing`."
---

# Code review, round 2

This round is incremental, and every prior finding is resolved.
The changed hunks hold no new BLOCKING defect.

## Focus entries settled

1. **Go-ahead, release, autonomy and knock-off rules.**
   The main file states all three rules the focus names:
   a new task is draft until released (orch-role.md:88);
   released tasks start in queue order and move with `lym board queue` only on the operator's word (orch-role.md:89);
   and `parked` is never set or lifted without the operator's word (orch-role.md:272).
   The diff leaves The autonomy module's mail section and Knock-offs untouched.
   The go-ahead bullet in Working rules (orch-role.md:288-291) and the autonomy exception for promoting a Sketch (orch-role.md:240) also stand.
   Against the review base, the range removes no line from any of these.
   So summary.md's claim that no go-ahead, release, autonomy-mail or knock-off rule was cut or moved is true.
2. **Open forks after a context cycle.**
   The list line (orch-role.md:39-40) names writing or resuming from an orch note that names an open fork.
   role-stop-forks.md holds the rule that a slug named there whose report has not arrived after the cycle is read again as a new stop.
   A resumed session that finds an open fork in its note is led there.
3. **Orch-only durable rules.**
   Notes and orch rules (orch-role.md:353-354) again tells every orch that this repository's durable orch-only rules go in the orch rules,
   so it no longer depends on reading role-findings.md first.
4. **The Rules cut table.**
   I checked every line the range removes from orch-role.md against the moved and cut tables.
   Each cut has a row, the `beam.land_notice` clause included.
   Each reason holds against what the orch loads:
   - `ly:board` names the project field (board/SKILL.md:22-23) and the default-on landing notice with its per-task opt-out (board/SKILL.md:291-292).
   - `board-policy` says to write a decision on an entry no run holds into its body (board-policy/SKILL.md:28).
   - role-run-calls.md states the ruling once a held task's scope closes (lines 29-35).
   - Run loop item 1 says dobby starts the run.
   - The recipe-list row's reason is now accurate as written; see the observation below.
5. **The research report's After landing row.**
   The label and the note under the table describe what the script counts: the first line of each distinct mail, matched on `landed` or `landing`.

## Observations not raised

This incremental round raises new findings only at BLOCKING.
These two are below that bar and are recorded here only:

- The recipe-list cut drops the one start-time mention of `sampler` and `hardener` as inner-run recipes.
  The table's reason now says so openly instead of claiming the skills cover them.
  An orch's behaviour does not branch on either recipe in the main file.
- The Messaging rewording (orch-role.md:320-322) drops "under a tool result",
  and attaches the idle-wake header `[creel] Mail that arrived while you were idle:` to mail that arrives as a turn ends too.
  So summary.md's "same content" overstates the rewording slightly.

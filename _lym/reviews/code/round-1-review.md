---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: lens:code-scope
    location: contracts/orchrole/orch-role.md:86
    summary: The diff cuts three rules on how a release and the operator's go-ahead work, which the board entry forbids cutting even where a board skill states them.
    fix: "In contracts/orchrole/orch-role.md, run loop item 1 (line 86), restore after the release command the two cut lines, as they read at the review base: a new task is `draft` until then, and: Released tasks start in queue order; move one with `lym board queue` only on the operator's word. In The board section, at the park bullet (line 267-268), restore as its last line: Never set or lift `parked` without the operator's word. Then in _lym/landing/summary.md remove the three matching rows of the Rules cut table (draft, queue order, parked) and keep line 57's claim, which is then true."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: contracts/orchrole/orch-role.md:39
    summary: The open-fork rule for a context cycle moved to role-stop-forks.md, whose list line names no event a resumed session meets, so a slug the orch note names with an open fork is no longer read again as a new stop.
    fix: "Extend the `role-stop-forks.md` line at contracts/orchrole/orch-role.md:39 to read: `before you send a stop to a fork, when a fork's report arrives, and when you write or resume from an orch note that names an open fork.` Alternatively keep the sentence `Name each slug with an open fork in the orch note; a slug named there whose report has not arrived after the cycle is read again as a new stop.` in the main file's Investigating a stop and drop it from role-stop-forks.md."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:41
    summary: The change description's Rules cut table omits two cuts and gives a reason the loaded skills do not bear out for a third.
    fix: "In _lym/landing/summary.md's Rules cut table, add a row for the two After landing bullets' cut clause, sent whatever `beam.land_notice` reads (motif Sketch line and empty landing line), with why: the section's opening lines (orch-role.md:222-223) already say both lines are sent whatever it reads. In the row for the list of inner-run recipes, change the why to say that the list was descriptive, that motif, Sketch and raddle are stated in `ly:board` and arras in `board-policy`, and that sampler and hardener are named in no file the orch loads at start, or restore the recipe list to run loop item 1."
  - id: F4
    severity: LOW
    class: design
    origin: handler
    location: contracts/orchrole/orch-role.md:349
    summary: Cutting the orch-rules placement rule leaves the main file saying durable rules go in git, while the rule it relied on sits in role-findings.md, which is read only once the orch already chose to change the orch rules.
    fix: "Restore at contracts/orchrole/orch-role.md:349 the bullet as it read at the review base, its first line ending in: durable rules go in git; and its second line: this repository's durable orch-only rules go in the orch rules. Then drop the matching row from _lym/landing/summary.md's Rules cut table. Alternatively widen the `role-findings.md` list line at orch-role.md:46-47 to `before you write down a durable rule` and keep the cut."
  - id: F5
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: docs/research/tokens/orch-role-section-use-2026-12-10/count_sections.py:79
    summary: The landing-line trigger matches any mail whose first line mentions landing, so the report's After landing count of 238 also counts notices of other sections.
    fix: "In docs/research/tokens/orch-role-section-use-2026-12-10/report.md, relabel the After landing row `landing lines` as `mail naming a landing` and add one line under the table saying it overlaps the notice rows. Keep the script as run, since its output is the report's record."
---

### [BLOCKING] Release and go-ahead rules cut from the main file

**Location:** `contracts/orchrole/orch-role.md:86` and `:267`

**Issue:** The board entry says: cut a rule only when it is obsolete or stated elsewhere the orch loads, and "never cut a rule on how the operator's go-ahead, a release, autonomy mail or a knock-off works".
The "never" is a bar of its own, beside the stated-elsewhere exception.
The diff cuts three such rules:
"a new task is `draft` until then", "Released tasks start in queue order; move one with `lym board queue` only on the operator's word", and "Never set or lift `parked` without the operator's word".
`plugins/ly/skills/board/SKILL.md:34,56,204,213` does state each, which is the change description's reason, but the bar holds whether or not it does.
`_lym/landing/summary.md:57` claims no go-ahead or release rule was cut, which these cuts contradict.

### [MEDIUM] Open-fork rule unreachable after a context cycle

**Location:** `contracts/orchrole/orch-role.md:39`

**Issue:** "A slug named there whose report has not arrived after the cycle is read again as a new stop" now lives only in `role-stop-forks.md:19-20`.
Its list line fires "before you send a stop to a fork, and when a fork's report arrives".
A resumed session sends no fork and gets no report, because the fork ended with the old session, so nothing leads it to the rule.
`contracts/stencils/orch/orch-template-note.md` names half-done forks but not how to treat them on resume.

### [LOW] Change description's cut list incomplete

**Location:** `_lym/landing/summary.md:41`

**Issue:** The board entry asks the change description to list each rule cut, with why.
The two After landing bullets lose "sent whatever `beam.land_notice` reads" (diff 001, hunk at old line 278), and no row lists that cut.
The recipe-list row says `ly:board` and `board-policy` state the list, but they name tapestry, darn, motif, raddle and arras only; sampler and hardener appear in no skill the orch loads.

### [LOW] Orch-only rules placement now reachable only after the choice it guides

**Location:** `contracts/orchrole/orch-role.md:349`

**Issue:** The main file now says only "durable rules go in git".
The orch rules live in heddle, not git, and the rule that sends an orch-only rule there sits in `role-findings.md:34-35`.
That file is listed "before you change the orch rules", so an orch that has not yet thought of the orch rules is never sent there.

### [NIT] Landing-line count overlaps other notices

**Location:** `docs/research/tokens/orch-role-section-use-2026-12-10/count_sections.py:79`

**Issue:** `(?i)landed|landing` matches any first line naming a landing, `[dobby notice]` landings into a beam and Land failures included, and the trigger loop counts one mail under every key it matches.
The report presents 238 as "landing lines".
The finding that After landing is used in most sessions still holds.

## Rejected

- Python script under `docs/research`: the repository already keeps `setup.py`, `spend.py`, `forkcache.py` and `tally.py` beside their reports, and no PATTERN entry forbids it.
- Ruling rule cut from The board ("once scope is closed, a call is a ruling"): `role-run-calls.md:35-38` states it, and the main file now points there for decisions on a held task.
- "Dobby starts each task that became ready", the `land_notice` default and the project field: run loop item 1 (`orch-role.md:87-88`), `ly:board` `SKILL.md:291-292` and `:23` state them.
- Moved passages' fidelity: the stop fork, pull request, raddle split, benches and Codex, Remote Control and IDE, decision verb refusals and beam project scope match their removed originals; `role-raddle-split.md` changes only "this section" to "this file".
- Report's stated method against the script: the report says the refused `decision add` calls were counted apart and the transcripts chosen by their opening pointer, neither of which it claims the script does.

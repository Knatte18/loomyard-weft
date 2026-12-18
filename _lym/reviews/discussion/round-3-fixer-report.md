---
dispositions:
  - id: F4
    disposition: fixed-differently
    reason: "The proposed rule that every part keeps every item another change wrote, with no rewording, leaves the `502e78fd4` item's clause 'the template and per-package restructures are still open' standing after part 4, beside part 4's own item that the template recommendation was acted on, and would make part 1 keep the placeholder 'nothing has yet acted on the study'. D9 now lets a part edit the items of this task's parts, keep every item another change wrote but reword its clause that states the template recommendation still open, and drop the placeholder; the D9 Review criterion carries the same exception."
  - id: F5
    disposition: fixed-differently
    reason: "The proposed D2 Review criterion covered only the two-origin copy path, but D2 also changes the template build's board check, which every two-origin registration runs. The criterion and D2's bound now name both the build and the copy path. The D7 sleep bar is as proposed, with SleepSlack worded as 3 times the square root of one more than the before figure, matching `internal/gateslot/baseline.go:85`, since 'the square root of the before figure plus 1' reads two ways."
  - id: F3
    disposition: fixed
---

# Round 3 fixer-report

## Changes

All changes are in `_lym/discussion/decision-record.md` unless named otherwise.

- F4 (fixed differently):
  - D9: part 4 records the template recommendation as acted on in all seven packages, with second clones still built per test.
    Every part, part 1 included, edits only the outcome items of this task's parts, names each with the landing part's slug, keeps every item another change wrote, rewords only a clause of such an item that states the template recommendation still open, and drops the placeholder that nothing has yet acted on the study.
    The outcome names the `internal/battencli` and `internal/fabriccli` restructure as left to `batten-fabric-test-restructure`.
    It keeps the `git-lookups-in-process` item and names the lookup recommendation as left to that task only while no such item stands.
  - The second D9 Review criterion names the part slugs, `batten-fabric-test-restructure` and the kept `git-lookups-in-process` item, and allows no removal or rewording of another change's item except the template-open clause.
  - `support-log.md` Q7 and the new Round 3 entry record the change.
- F5 (fixed differently):
  - The D2 `internal/battencli` measurement criterion is replaced by a D2 Review criterion: the build and copy paths of a two-origin template in `internal/hubforge/template.go` start the same git commands as before the change, and one-repository commands sit on a branch only a one-repository template takes.
  - D2's bound now names a build or a copy of a two-origin template.
  - D7's sleep bar: `sleep_seconds` rises by no more than `gateslot.SleepSlack` of the before figure.
  - `support-log.md` Q6 and the Round 3 entry record the change.
- F3 (fixed): D7's missed-target census counts only fixture git whose root process starts git by an absolute path or with `-c core.hooksPath=…`, the study's per-test builds through production verbs.
  The D7 criterion names the production-verb fixture git count.

No test was added or changed, so nothing was red-checked.

## Self-check

- fix-consistency: no findings.
- fix-claims: no findings.
- fix-proposal, BLOCKING (F4's keep-every-item rule leaves the `502e78fd4` item's "template … still open" clause false after part 4, and keeps the "nothing has yet acted" placeholder): fixed differently, as the F4 entry above describes.
- fix-proposal, LOW (the new D2 Review criterion covers only the copy path, not the build's board check): fixed; the criterion and D2's bound name the build and copy paths.
- fix-way-forward: no findings.

Every fork returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.

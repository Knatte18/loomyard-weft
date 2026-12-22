---
verdict: BLOCKING
findings:
  - id: F18
    severity: BLOCKING
    class: scope
    location: "_lym/plan/25-landingshed-second-cut.md:1"
    summary: "Card 25 and its Card Index line are still in the plan, against the amending entry 'Cards 25 to 29 leave this plan: the second cut is a task of its own', which removes them."
    fix: "Remove card 25 with `lym loom remove-card 25`, which deletes the card file and its Card Index line. Run the removals of cards 29, 28, 27, 26 and 25 in that descending order, so that no card changes position. Do not hand-edit the overview or cards 1 to 24: a grep found no other mention of cards 25 to 29 in them."
  - id: F19
    severity: BLOCKING
    class: scope
    location: "_lym/plan/26-pairteardown-second-cut.md:1"
    summary: "Card 26 and its Card Index line are still in the plan, against the amending entry 'Cards 25 to 29 leave this plan: the second cut is a task of its own', which removes them."
    fix: "Remove card 26 with `lym loom remove-card 26`, after cards 29, 28 and 27 and before card 25."
  - id: F20
    severity: BLOCKING
    class: scope
    location: "_lym/plan/27-fabriccli-second-cut.md:1"
    summary: "Card 27 and its Card Index line are still in the plan, against the amending entry 'Cards 25 to 29 leave this plan: the second cut is a task of its own', which removes them."
    fix: "Remove card 27 with `lym loom remove-card 27`, after cards 29 and 28 and before cards 26 and 25."
  - id: F21
    severity: BLOCKING
    class: scope
    location: "_lym/plan/28-gitrepo-second-cut.md:1"
    summary: "Card 28 and its Card Index line are still in the plan, against the amending entry 'Cards 25 to 29 leave this plan: the second cut is a task of its own', which removes them."
    fix: "Remove card 28 with `lym loom remove-card 28`, after card 29 and before cards 27, 26 and 25."
  - id: F22
    severity: BLOCKING
    class: scope
    location: "_lym/plan/29-measure-after-second-cut.md:1"
    summary: "Card 29 and its Card Index line are still in the plan, against the amending entry 'Cards 25 to 29 leave this plan: the second cut is a task of its own', which removes them."
    fix: "Remove card 29 with `lym loom remove-card 29`, the first of the five removals."
prior:
  - id: F17
    status: outdated
    answer: "The entry F17 rested on is withdrawn by 'Cards 25 to 29 leave this plan: the second cut is a task of its own'."
---

## Findings

### [BLOCKING] Card 25 remains after the entry that removes it

**Location:** `_lym/plan/25-landingshed-second-cut.md:1`
**Issue:** The decision record's newest entry says the plan "holds exactly cards 1 to 24 again".
The card file and its line in the overview's Card Index are both present.
Its Intent cites the withdrawn entry and replaces the keep rule of D4, D7 and the card 21 entry, which the new entry restores for this run.
No batch holds the card, so `lym loom remove-card` accepts it.

### [BLOCKING] Card 26 remains after the entry that removes it

**Location:** `_lym/plan/26-pairteardown-second-cut.md:1`
**Issue:** The card file and its Card Index line are present.
Its work is the second cut of `internal/pairteardown`, which the new entry moves to a board task of its own.

### [BLOCKING] Card 27 remains after the entry that removes it

**Location:** `_lym/plan/27-fabriccli-second-cut.md:1`
**Issue:** The card file and its Card Index line are present.
Its work is the second cut of `internal/fabriccli`, which the new entry moves to a board task of its own.

### [BLOCKING] Card 28 remains after the entry that removes it

**Location:** `_lym/plan/28-gitrepo-second-cut.md:1`
**Issue:** The card file and its Card Index line are present.
Its work is the second cut of `internal/gitrepo`, which the new entry moves to a board task of its own.

### [BLOCKING] Card 29 remains after the entry that removes it

**Location:** `_lym/plan/29-measure-after-second-cut.md:1`
**Issue:** The card file and its Card Index line are present.
It measures the second cut and stops the run when the touched packages' test lines are not below the Before total,
which the new entry no longer asks of this run.

## Focus departures

The focus directive predates the entry "Cards 25 to 29 leave this plan: the second cut is a task of its own",
which withdraws the entry the directive names as answer key.
The decision record binds over the directive, so none of the five focus entries was judged on its merits.

- "`_lym/plan/00-overview.md` Card Index and the cards after card `24-measure-after`":
  the coverage asked for is withdrawn, and the cards' presence is F18 to F22.
- "Line arithmetic of the cut cards after card 24":
  the cards leave the plan, so no line total was checked.
- "Every test or row a cut card after card 24 deletes":
  no such deletion remains in this run, so the named tests were not read.
- "Gitrepo cut card after card 24":
  only the ancestry was checked (`7fb00112a` is not an ancestor of HEAD);
  the card's compatibility with the overview decision was not judged.
- "Cut cards after card 24: find by repository search every doc":
  no card deletes those tests any more, so no target list was checked.

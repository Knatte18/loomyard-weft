---
verdict: BLOCKING
findings:
  - id: F13
    severity: BLOCKING
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md#D1
    summary: "D1's table contradicts the added entries that settle the task order: it gives A `depends_on` \"none\" and names neither autonomy task for D, E and F, and Open risks still asks the parent both settled questions. The parent files the tasks from this table, so A would start beside autonomy-two-levels, and both change wiringfamily_autonomy_test.go and wiringfamily_pairhub_test.go"
    fix: "In _lym/discussion/decision-record.md: (1) in D1's table, replace A's `depends_on` \"none\" with \"`autonomy-two-levels`\"; set D's to \"A, `run-machinery-core`, `autonomy-two-levels`\", E's to \"A, D, `run-machinery-core`, `autonomy-two-levels`\" and F's to \"A, `run-machinery-core`, `autonomy-two-levels`\"; leave B, C and G as they are. (2) Add to D1's Rationale the sentence \"A waits for `autonomy-two-levels`, and through it `run-machinery-core`, since both change files of `internal/loomcli` that A and D change.\", and after it \"D, E and F name both tasks too, as the parent's added entry asks; the edge on A already orders them.\" (3) In the D1 bullet of Acceptance criteria, replace \"whose `depends_on` put A first\" with \"whose `depends_on` put A after `autonomy-two-levels` and first of the seven, D, E and F after `run-machinery-core` and `autonomy-two-levels`\". (4) Delete both bullets of `## Open risks`, the second with its continuation lines; keep the heading, which the format requires, and write \"None.\" under it. Do not edit any `### Added after Discussion` entry. In _lym/discussion/support-log.md's Question ledger: mark Q7 as answered by the added entries \"Task A depends on autonomy-two-levels, so the whole split runs after both autonomy tasks (F11)\" and \"D, E and F wait on run-machinery-core and autonomy-two-levels\"; and in Q1 replace \"raised to the parent as an open risk since the entry names it as an aim\" with a statement that the added entry \"Aim 2 answered by D8; engine reads stay out\" answers it."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
    answer: "Settled by the added entry \"D8 answers aim 2: no read moves in process, and the engines reads stay out of scope (F10)\". The parent's later entry \"Aim 2 answered by D8; engine reads stay out\" says the same. The Open risks line it orders removed still stands and is part of F13."
  - id: F11
    status: resolved
    answer: "Settled by the added entry \"Task A depends on autonomy-two-levels, so the whole split runs after both autonomy tasks (F11)\". The parent's later entry \"D, E and F wait on run-machinery-core and autonomy-two-levels\" adds both tasks to the D, E and F rows. The edits the entries order are not made yet and are F13."
  - id: F12
    status: resolved
---

# Round 2 review — discussion

One finding stands: the record's body does not yet say what its added entries decide.
Every prior finding is resolved in the text or settled by an added entry.

### [BLOCKING] D1's dependency table contradicts the entries that settle it

**Location:** `_lym/discussion/decision-record.md#D1`

**Issue:** The table gives A `depends_on` "none".
The arbiter's entry for F11 makes A depend on `autonomy-two-levels` and orders the table edit, a Rationale sentence and the removal of the second Open risks bullet.
The parent's later entry says D, E and F depend on `run-machinery-core` and `autonomy-two-levels`, and that "D1's depends_on column says so".
None of those edits is made, and both Open risks bullets still ask the parent what the entries answer.

The two entries differ on whether D, E and F get an edge of their own.
The later one is the parent's, so its rows are written out, and the edge on A stays, since only it keeps A from running beside `autonomy-two-levels`.

This blocks because the table is what the record delivers:
D1 says the filing of the tasks "is the parent's, from this Sketch", and the board entry asks for `depends_on` set "so no two parallel tasks change the same files".
Filed as it stands, A edits the copy calls at `internal/loomcli/wiringfamily_autonomy_test.go:70` and `internal/loomcli/wiringfamily_pairhub_test.go:51`,
two files the arbiter's entry says the autonomy work changes.

All four lenses' material was judged; interactions, walkthrough and bound-breaker each reported this defect, at MEDIUM.

## Focus directives, answered

- **D1 task split.** No two tasks that may run in parallel were found to need the same file.
  The ratchet map is edited by D and E alone, and E follows D.
  Every file a bar's `-run` pattern selects is in its task's Files, but for the exception D1 states.
  The Files of D5 and D7 leave out tier0 tests and callers of functions they move; see Rejected.
- **D3 and the goto guards.** They stay in `internal/loomcli`, so nothing moves that needs I/O or a non-standard import.
- **D2 cleanup.** It is registered in the copy helper, on the copy's own test.
  It runs before the hub's removal and, at tier2, after the later-registered tmux, driver and watchdog kills.
  The tier1 sleep bar holds once the poll is a timer in a select, as `internal/testkit/costkit/costkit.go:13-14` documents.
- **D2 and the await Constraint.** No decision rests on a guessed cause; the Constraint states it as unknown.
- **D9 entries.** The wiring members and deps constructors admit the steps D5 keeps.
  The bound for the pusher deps holds; the wording for the other three constructors is too narrow, see Rejected.

## Rejected

This round is incremental, so a new finding is raised only at BLOCKING and on a changed hunk.
The items below marked "below BLOCKING" are real observations that this rule keeps out of `findings`; the others do not hold.

- D1's "changes only the files D3 to D7 name for it" against the moves of D5 and D7 (interactions 1, existing-paths 2, WT1, bound-breaker 4): below BLOCKING.
  `internal/loomcli/prepush_test.go:472` calls `skipsCheck`, and `tented.go` and `brokerrun.go` call choices D7 moves, but no file was found that two parallel tasks would share.
  D6's clause on users of a moved function shows the intent, and the compiler names the rest.
- D6's "approve and seed row tables" sit in no file E lists (interactions 1, WT3, bound-breaker 3): below BLOCKING.
  The code is in files such as `internal/loomcli/discussionrecord.go:38`, and E runs beside no other task of B to F but the unfinished B, C and F, none of which names that file.
- The copy helper hides hub copies from the builder cap (existing-paths 1): below BLOCKING.
  `internal/testkit/scankit/buildercalls.go` counts call sites, so the observation is right, but the cost baselines of D10 still count the git calls of every new copy.
- The D2 criterion's three repeated runs may be carried from a green record (bound-breaker 1): below BLOCKING.
  The lens left unchecked whether a fresh start can be forced, and Constraints already shows how a fresh cost line tells a run from a carried one.
- D9's Bound names only `lym loom drive` (bound-breaker 2, WT4): below BLOCKING.
  `lym loom step` and `lym loom run` build the landing deps too, but the part the exemption rests on, that no tier1 verb reaches the seams, was not disproved.
- D4 drops the only test of the hand-over wiring in `pusherDeps` (bound-breaker 5): below BLOCKING.
  The test-economy rule says a finding on a missing test of a single case is never BLOCKING.
- D7's skip verdict could lose its lazy reads (bound-breaker 6): below BLOCKING.
  Scope requires every verb's behaviour to stay, which already binds how the facts are read.
- A shared registration edited by two parallel families (interactions 3): not a defect of the plan's order.
  D1 bars B to F from A's helper files, so the permission in D2 is A's and G's to use.
- The backend-anchored hub fits none of D2's five shapes (bound-breaker 8): below BLOCKING.
  `wiringBackendPairShape` is a plain `hubforge.Shape` copied with `CopyHub`, not a family-named registration, so D2's fold does not reach it.

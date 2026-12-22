---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: contracts/specs/board-entry-types-spec.md:58
    summary: "The moved chaining rule became an unconditional one (of two tasks that overlap, one waits on the other), which the skill never said and which contradicts the raddle stencil and the triage spec."
    fix: "Replace the third bullet of `## Paths and waits` with the rule the skill held: when two overlapping tasks wait on the same entry, chain one after the other through `depends_on`; whenever you set a `depends_on`, check every other task waiting on the same entry for overlap, not only running ones. Add one sentence saying that a role's own instructions decide where they say which waits to set or leave out. That keeps the exceptions in contracts/stencils/raddle/raddle-template-agent.md Step 3 and in contracts/specs/beam-triage-spec.md `## Releasing a task` valid without naming either. Leave the `touches` and overlap-definition bullets as they are."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: handler
    location: plugins/ly/skills/board/SKILL.md:13
    summary: "The skill's pointer does not lead a session without board-policy to the operator's go-ahead rule or to the path and wait rules, though the skill's own examples promote, merge, release and set waits."
    fix: "In plugins/ly/skills/board/SKILL.md lines 13-16, widen the lead sentence to cover filing, changing, promoting, merging, removing and releasing an entry. Under the `lym board policy` bullet add that `lym board policy operator-word` prints which steps wait for the operator's go-ahead, to be read before a promote, merge, remove or release. Extend the `lym board entry-types` bullet with: and when one task waits on another over the paths both change. Keep these as pointers and restate no rule."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: plugins/ly/skills/board/SKILL.md:32
    summary: "The skill says a verb that takes a slug takes a handle in its place, but upsert, the skill's most used write, refuses a handle key, and merge's remove_slugs and upsert take slugs only."
    fix: "Replace line 32 with a statement true of the verbs: get, promote, set-status, set-deps, rename, remove and queue take a `handle` in place of the `slug`, and get, promote and remove also take either one bare as the whole argument; upsert and merge name entries by slug only. The refusal of the key is in internal/boardengine/store.go (`k == \"handle\"`), and merge's help documents remove_slugs as slug strings."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/boardcli/cli.go:1212
    summary: "The new set-deps help says a wait on a note ends only when the note becomes a task and lands or is removed, which is false for a note of type user: closing it done meets the wait."
    fix: "In the set-deps Long, extend the new sentence so it reads that an entry waiting on a note waits until the note becomes a task and lands, or is removed, and that a note of type `user` also meets the wait once its status is done. The behaviour is in internal/boardengine/dependency.go `metBelow`. Keep it on the same source line, so cli.go stays at the 1442 lines of its ratchet entry in cmd/lym/filelength_test.go, and keep the Long within the 2000 bytes of cmd/lym/clitree_test.go."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:70
    summary: "The change description says only that the tests were not run and does not name TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet, which the diff changes and the latest passing verify call did not run."
    fix: "Under `## To check by hand` in _lym/landing/summary.md, name the test TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet in cmd/lym as not run, with its call: lym gate test --tier 0 ./cmd/lym -- -run '^(TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet)$'. If the fixer runs that call and it passes, state that instead. Correct the blanket sentence that no tests were run to what holds for the diff as it stands."
  - id: F6
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/boardcli/cli.go:1061
    summary: "The meaning of the P0 root row that list --text prints was dropped from both the skill and list --help, and now stands only in the Go package doc, which no caller of the command reads."
    fix: "Extend the usage string of list's --text flag at internal/boardcli/cli.go:1061 with a short clause saying that its P0 row is the root project, the prime, and is absent from the JSON. A flag's usage string is not part of the Long text whose size is capped. Unverified: whether another check in cmd/lym/clitree_test.go bounds a flag's usage string. Edit the existing line, so the file's line count stays at its ratchet entry."
  - id: F7
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md:31
    summary: "The change description's list of removed rules misses some: a task's builder documents the result in the repository, a recipe name never goes in a label, a profile never goes in run_settings, and the P0 row text moved out of list --help."
    fix: "Add each to `## Where each rule went` in _lym/landing/summary.md. The builder documenting the result: deleted, since the darn writer's docs-and-commits fragment asks for the docs. A recipe name in a label: deleted, since the board refuses a label in neither configured map and `upsert --help` gives the `recipe` key. A profile in run_settings: deleted, since board-entry-types-spec.md says when run_settings bounds are written by hand and `upsert --help` gives the `profile` key. The P0 row: where it stands after F6 is fixed."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/specs/beam-triage-spec.md:115
    summary: "The orch section counts tasks that overlap by the rule above, but this diff removed the overlap definition from above it and moved it to the entry-type rule set."
    fix: "At contracts/specs/beam-triage-spec.md:115 replace `by the rule above` with `by the rule of lym board entry-types`, with the command in backticks, keeping the rest of the sentence."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardcli/picklists.go#pickListCommands
    summary: "Four descriptions of the two widened specs still give their old coverage: the entry-types verb's Short, docs/overview.md line 643, and the comments on BoardEntryTypesSpec and BoardPolicyNotesSpec."
    fix: "Add the path and wait rules to the Short of entryTypesCmd in internal/boardcli/picklists.go, to the `lym board entry-types` sentence at docs/overview.md:643, and to the BoardEntryTypesSpec comment in contracts/specs/specs.go. Extend the BoardPolicyNotesSpec comment in the same file with what any entry's labels, waits and body hold."
  - id: F10
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/boardcli/picklists.go:30
    summary: "The new labels help names sketch as the type every board also has, but the config load adds the user type the same way."
    fix: "Reword the sentence at internal/boardcli/picklists.go:30 to say that every board also has the types `user`, for a step only the operator can take, and `sketch`, which only lym writes. The load that adds both is in internal/boardengine/config.go (`withUserType(withSketchType(...))`)."
---

The change does what the entry asks: the policy is out of the skill, only texts and `--help` changed, and the rules checked against their new homes are there, bar the gaps below.
No finding blocks it.
The review read the code behind each `--help` claim and ran no test or built binary.

### [MEDIUM] The moved chaining rule is wider than the one it replaces

**Location:** `contracts/specs/board-entry-types-spec.md:58`
**Issue:** The base skill said to chain the tasks the `notice` names, and to check other tasks waiting on the same entry when setting `depends_on`.
The notice covers only pairs that wait on a shared dependency (`addedSiblings` in `internal/boardengine/siblings.go`).
The spec now says "Of two tasks that overlap, one waits on the other through `depends_on`", for every session that makes or changes a task.
The raddle stencil, which sends its agent to this rule set, tells it to leave an edge out when "the overlap is a few lines that merge by hand".
The triage spec tells its agent to set no `depends_on` on a task it leaves a draft.
Raised by two lenses, as a widened rule and as a conflict.

### [MEDIUM] The skill's pointer misses the rules its own examples need

**Location:** `plugins/ly/skills/board/SKILL.md:13`
**Issue:** The default `agent` role loads `ly:board` without `board-policy`, so this pointer is its only route to the moved rules.
The skill lost "A note stays as written until the operator decides to build it", which now stands only in `board-policy-operator-word-spec.md`.
The pointer names filing, changing, promoting and releasing, not merging or removing, and never says that a go-ahead rule exists.
A session that prints `lym board policy tasks` before a promote is not sent on to it.
The `entry-types` bullet mentions recipe and profile only, so nothing leads from the `set-deps` example to the path and wait rules.

### [MEDIUM] The handle rule is false for `upsert` and `merge`

**Location:** `plugins/ly/skills/board/SKILL.md:32`
**Issue:** `upsert` refuses the key with "the board assigns an entry's handle; drop it from the payload" (`internal/boardengine/store.go`).
`merge` takes slugs in `remove_slugs` and an upsert payload.
The operator names entries by handle, so a session following this line sends a payload the board refuses.
The base skill had a looser form of the same claim, but this text is rewritten here.

### [MEDIUM] `set-deps --help` is wrong for a `user` note

**Location:** `internal/boardcli/cli.go:1212`
**Issue:** `metBelow` in `internal/boardengine/dependency.go` counts a wait on a note met when `isUserStep(entry) && isDone(entry)`.
The notes spec tells sessions to wait on such notes and close them done, which the new help contradicts.
A caller could remove the note, or read the wait as stuck.
Both lenses that found this rated it LOW; it is raised to MEDIUM because the diff newly states a false rule in `--help`.

### [MEDIUM] A changed test left unrun is not named

**Location:** `_lym/landing/summary.md:70`
**Issue:** The diff lowers an entry in `cmd/lym/filelength_test.go`, and the latest passing verify call did not run the test that reads it.
The description says in general that tests were not run, and names neither this test nor its call.

### [LOW] No caller can learn what the `P0` row is

**Location:** `internal/boardcli/cli.go:1061`
**Issue:** `list --text` still prints the prime as a `P0` row, and the skill's first example is that command.
The base skill and the base help both explained the row.
Now only `internal/boardcli/doc.go` does.

### [LOW] The list of removed rules has gaps

**Location:** `_lym/landing/summary.md:31`
**Issue:** The entry requires the description to list each rule taken out of the skill.
The rules named in the summary above are absent, though each is covered elsewhere or by a refusal, so no rule is lost.

### [LOW] "By the rule above" points at a removed definition

**Location:** `contracts/specs/beam-triage-spec.md:115`
**Issue:** The definition of overlap left `## Releasing a task`, where only the case of missing `touches` remains.

### [LOW] Descriptions of the widened specs are stale

**Location:** `internal/boardcli/picklists.go#pickListCommands`
**Issue:** The verb's Long was updated, while its Short, `docs/overview.md:643` and two comments in `contracts/specs/specs.go` still give the old coverage.

### [NIT] `labels --help` names one of two built-in types

**Location:** `internal/boardcli/picklists.go:30`
**Issue:** `user` is added at load just as `sketch` is, so a reader takes `sketch` for the only built-in type.

## Focus

- **Rules lost:** none found lost; the gaps are F2, F6 and F7.
  `Act on the notice` and the shared-label-alone case stand in the notice text (`siblingNotice`), link dropping in `deps audit --help`, and the own-entry rule in `loom-fragment-run-limits`.
  The park, queue, `motif_reason` and run-session task rules stand in the refusals and the orch role.
- **Agents without `board-policy`:** the intake prompt names `lym board policy notes` and `lym board intake rules`, so it is covered; the default `agent` role is F2.
  `board-tidy`, `raddle` and `triage` load `board-policy`, whose index routes to every moved rule.
- **Detail said to be in the command:** rename repair, promote's raddle rules and the intake verbs' behaviour are in `--help`.
  The `--record-file`, claimed-entry, owner and priority cases are in the refusals.
- **Description and commits:** the list is in the change description; the gaps are F5 and F7.
- **Agreement between rules:** F1 and F8.
  The claim that each intake verb's `--help` keeps its payload holds.
- **`--help` truth:** the fast-lane, merge, tent and prune statements hold; F4, F6 and F10 do not.
- **Examples:** the payloads and the forms `get T4` and `promote B2` are accepted; the handle rule is F3.

## Rejected

- The intake stencil states the module-label rule itself (`lens:code-affected-set` F4): the line predates the diff, says what that role's own import carries, and the entry accepts a role meeting a rule through its own stencil.

One lens fork reported that it built `cmd/lym` into `.scratch`, against its read-only rule and the ban on builds there, and then removed the binary.
A later listing of `.scratch` was empty and `git status` was clean.

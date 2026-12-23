---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/languageconfig/reinterpret.go:71
    summary: "RenameScribeSkills writes invalid YAML when it empties a block-style skills list whose key line carries a comment, and the marker then stops any later walk from repairing the file"
    fix: "In internal/languageconfig/reinterpret.go, make skillsNode return the key node beside the list node (nil for both when there is none). In RenameScribeSkills, right after `skills.Content = kept`, add for the case len(kept) == 0: set skills.Style = yaml.FlowStyle, and when the key node's LineComment is non-empty and skills.LineComment is empty, move it, so skills.LineComment = key.LineComment and key.LineComment = \"\". The file then reads `skills: [] # the hub's skills`. The unexported liftEmptyValueComments in internal/yamlengine/reconcile.go does the same for reconcile and is not visible from this package. Update skillsNode's doc comment to name both results."
  - id: F2
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: contracts/stencils/loom/loom-fragment-test-economy.md:15
    summary: "The cut turns the closed definition of a critical case into one example of scribe's open term costly, so a writer may give a case a row of its own for any cost they judge high while the review side still accepts only a critical one"
    fix: "In contracts/stencils/loom/loom-fragment-test-economy.md, replace the sentence `Such a break is a costly mistake in the skill's sense.` with `Only such a break is a costly mistake in the skill's sense.` Leave the sentence before it as it is."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/loom/loom-rubric-code-review.md:81
    summary: "The code-review rubric still names the comment skill of the diff's language, a kind of skill this change replaces with the language's code skill"
    fix: "In contracts/stencils/loom/loom-rubric-code-review.md line 81, replace `the comment skill of the diff's language define` with `the code skill of the diff's language define`."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:24
    summary: "The change description warns only a hub with its own list for the discussion role, but every role whose brief or rubric uses the test-economy text now depends on scribe:testing, so a hub that left the skill out of its own list for any of them loses the general test rules"
    fix: "In _lym/landing/summary.md, under `## Design decisions`, replace the sentence `A hub that sets its own list for that role has to add the skill itself.` with `A hub that sets its own skill list for any role that writes, plans or reviews tests has to name scribe:testing in it, since the test-economy text no longer holds the general rules.` Keep it on lines of its own in the same list item."
  - id: F5
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/languageconfig/reinterpret.go:68
    summary: "The notice mailed to each hub's orch says scribe no longer has build skills, while scribe still ships them until every machine runs this change"
    fix: "In internal/languageconfig/reinterpret.go, in the format string that opens `dropped scribe:<language>-build from %s`, replace `as scribe no longer has build skills` with `as scribe is retiring its build skills`. TestEnsure_StaleWalk asserts only the text before `from`, so it needs no change."
---

The change does what the board entry asks.
The presets, the four docs, the template comment and the test fixtures name the new skills.
A search of the tree finds the old full names only where the entry allows them.

I ran `RenameScribeSkills` over eight shapes of `language.yaml`, through a throwaway `main` package laid over the tree with `go run -overlay`.
They covered block and flow lists, quoted entries, comments, a duplicate, a header-only file, a file without the key and an empty file.
Seven came out right, and a second run changed nothing in them.
The eighth is F1.
I did not run `TestEnsure_StaleWalk`.

Unlike `RenameBoardPolicySkill`, which edits text only, this rewrite re-encodes the file when it drops an entry.
Re-encoding removes blank lines between keys, as the other re-encoding reinterpretations do.
A file that needs only the rename keeps its text.

Reconcile does not refresh the comment of a list the hub has set, so an old template comment keeps its sentence about build skills.
The entry asks for that refresh only if reconcile does it for other keys, and the change description states the gap.

### [MEDIUM] Emptying a commented block list writes invalid YAML

**Location:** `internal/languageconfig/reinterpret.go:71`

**Issue:** Reproduced with this file:

```yaml
skills: # the hub's skills
  - scribe:golang-build
```

The rewrite returns:

```yaml
skills: # the hub's skills
[]
```

Parsing that fails with `yaml: line 2: could not find expected ':'`.
`applyReinterpretations` writes the bytes without parsing them and then writes the marker, so no later walk runs the rewrite again.
`languageconfig.Load` refuses such a file.
The case needs a hand-written block list that holds build skills only, and no hub on this machine has one, so it is not BLOCKING.
The fix needs no new test function.

### [LOW] The critical case is no longer the only costly one

**Location:** `contracts/stencils/loom/loom-fragment-test-economy.md:15`

**Issue:** The old text let a case have its own test or row only when it "broke before or guards something critical", with critical defined as three kinds of break.
Scribe's `testing` skill says "when a mistake there is costly, such as lost data", which is open.
The new text says a critical break is costly, but not that nothing else is.
The entry says that a rule the skill lacks stays in the fragment.

### [LOW] The code-review rubric names a retired kind of skill

**Location:** `contracts/stencils/loom/loom-rubric-code-review.md:81`

**Issue:** The rubric says comments follow scribe, "which `scribe:code-quality` and the comment skill of the diff's language define".
Those rules now stand in the language's `-code` skill, and the new template comment calls the pair "code and testing skills".

### [LOW] The warning about own skill lists covers one role of many

**Location:** `_lym/landing/summary.md:24`

**Issue:** The shipped `agents.yaml` template gives `scribe:testing` to every role that includes the test-economy text or is pointed at it to write, plan or review tests.
A hub that sets its own list for one of them, such as `darn`, `webster`, `plan` or `burler`, may have left the skill out while the brief itself carried the rules.
After this change such a role gets only the additions.
No hub on this machine sets its own lists.

### [NIT] The notice says the build skills are already gone

**Location:** `internal/languageconfig/reinterpret.go:68`

**Issue:** The board entry says scribe leaves the old skills in place until every machine runs this change, and the installed plugin still holds them.
The message of commit 9fa77c0f2 makes the same claim, but a pushed message is not amended.

## Rejected

- **The split of the test rule breaches `PATTERN-one-job-text` (lens code-affected-set, MEDIUM).** That entry governs the texts lym ships, and its scans read only those. Scribe is an outside plugin that already held the general rules, and the fragment is still the one shipped text for what lym adds. The board entry asks for this cut.
- **A comment on a dropped list entry is lost (lens code-correctness, LOW).** The entry asks for the build skill and the repeated name to go, and a comment on such an entry goes with it. Moving it to another entry could attach it to the wrong skill.

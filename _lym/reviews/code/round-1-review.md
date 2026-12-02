---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/gateslot/reinterpret.go#MoveWriterKeysToOwnScope
    summary: The diff changes what a hub's gate.risk.high_profile and gate.risk.low_profile mean, from budget only to every loom.code key, and ships no configreg.Reinterpretation, against PATTERN-config-layers
    fix: "In internal/gateslot/reinterpret.go add a reinterpretation ID constant, such as RiskProfileSettingsReinterpretationID = \"gate-risk-profile-lays-code-settings\", and a Rewrite func of the same signature as MoveWriterKeysToOwnScope. It parses the gate.yaml document, and when its risk mapping holds a non-empty high_profile or low_profile it returns the file unchanged with one flagged line per such key: the named run profile's every loom.code key for the run's recipe, such as loom.code.reviewer_model and loom.code.reviewer_fan, now replaces the run's own, not only loom.code.max_bounces and loom.code.hard_max_bounces; way forward: drop the keys the risk level should not change from that profile's block with `lym config profiles` from the prime, or point the key at another profile. Render each key name through gateslot's and loomengine's key-name helpers. A file with no such value returns unchanged with nothing flagged. Register it in internal/configreg/configreg.go on the gate module's Reinterpretations list after the OwnScope entry, and add rows to the gate reinterpretation test that covers MoveWriterKeysToOwnScope (unverified: which test file holds it; find it by grepping MoveWriterKeysToOwnScope in *_test.go)."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/loomengine/codeprofile.go#codeKeyPath
    summary: codeKeyPath renders the key name loom.code.<leaf> with fmt.Sprintf instead of the key-name helper, against PATTERN-config-key-names
    fix: "Replace the body of codeKeyPath with `return FullKeyName(segmentKey(areaCode, leaf))`. FullKeyName (internal/loomengine/keys.go:35) wraps configengine.KeyName and maps the code area to the loom module, so the rendered name stays loom.code.<leaf> and the caller's `config key profiles.<name>.<recipe>.loom.code.<leaf>` prefix that riskbudget_integration_test.go asserts is unchanged."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/gateslot/template.yaml:59
    summary: The rewritten risk comment names loom keys by bare leaf (max_bounces, hard_max_bounces, reviewer_model, reviewer_fan) instead of in full, against PATTERN-config-key-names
    fix: "In the high_profile and low_profile comment line, replace `such as max_bounces, hard_max_bounces, reviewer_model and reviewer_fan` with `such as loom.code.max_bounces, loom.code.hard_max_bounces, loom.code.reviewer_model and loom.code.reviewer_fan`."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/loomengine/codeprofile.go#checkLaidCodeModels
    summary: ApplyCodeProfile re-implements the load's checks and drifts from them, accepting values LoadConfig refuses, a reviewer_model or fixer_model list with an empty entry and a review_parent_timeout_min below 1
    fix: "In checkLaidCodeModels, give reviewer_model and fixer_model the load's rule: skip the key when the laid list's Unset() holds, and otherwise refuse every entry modelspec.Parse refuses, the empty entry included; keep skipping empty entries only for assist_reviewer_model, judge and seed. In ApplyCodeProfile, after the lay loop, when the block holds review_parent_timeout_min and the laid code.ReviewParentTimeoutMin is below 1, return an error starting with codeKeyPath of that leaf: `must be at least 1, got <n>`. The leaf has no named constant in the loomengine leaf set (unverified: grep for a leafReviewParentTimeoutMin or the codeReviewParentTimeoutKey definition, and reuse or add one named constant). Add one TestApplyCodeProfile row for each refusal."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomengine/config_test.go#TestApplyCodeProfile
    summary: The refusals ApplyCodeProfile adds, an unknown loom.code key, a model entry that is no model-spec and an undefined fan, have no test row, so breaking any of them fails no test
    fix: "Add three rows to the TestApplyCodeProfile table, each with want Config{} and an exact wantErr literal taken from running the code once and checking it by hand: codeBlock(map[string]any{\"reviewr_fan\": \"\"}) refused with an error starting `loom.code.reviewr_fan: `; codeBlock(map[string]any{\"reviewer_model\": \"bad spec\"}) refused with an error starting `loom.code.reviewer_model entry 1: `; codeBlock(map[string]any{\"reviewer_fan\": \"no-such-fan\"}) refused with an error starting `loom.code.reviewer_fan entry 1: `. Unverified: that the test still fails once the code it covers is broken; check by dropping decoder.KnownFields(true) once and seeing the first row fail."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/runprofile/doc.go:18
    summary: The runprofile package doc still says a profile picked by risk level contributes only the Code-Review budget, which the diff makes false
    fix: "Replace `The exception is the Code-Review budget of a profile picked by risk level.` with `The exception is the Code-Review settings of a profile picked by risk level, every loom.code key of its block for the recipe.`, and replace `A loom run reads the budget from the profile each time it needs it.` with `A loom run reads those settings from the profile each time it needs them.`"
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: The change description calls the door two-way though the diff changes what gate.risk.high_profile and gate.risk.low_profile mean
    fix: "In the `## Merge danger` section of _lym/landing/summary.md, change the line `**Door:** two-way` to `**Door:** one-way`. Leave `**Blast radius:** loom` as it is."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/doc.go:362
    summary: The Risk budget section the diff edits still says the level sets and keeps only the run's budget in four sentences, beside the rewritten lines that say it lays every loom.code key
    fix: "In internal/loomcli/doc.go replace `sets the budget of the steps that follow it` with `sets the Code-Review settings of the steps that follow it`, `keeps the budget it wired at its start` with `keeps the settings it wired at its start`, `keeps the run's own budget, with a warning in the log` with `keeps the run's own settings, with a warning in the log`, and `leaves the run's budget as it is` with `leaves the run's settings as they are`."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomengine/codeprofile.go#ApplyCodeProfile
    summary: A block whose loom.code value is no mapping, such as code set to 5, is ignored without an error, though the doc promises a value of the wrong shape is refused
    fix: "In ApplyCodeProfile, read the area as `raw, held := module[areaCode]`, and when held and raw is neither nil nor a map[string]any, return `fmt.Errorf(\"%s.%s: want a mapping, got %#v\", loomModule, areaCode, raw)` rendered through FullKeyName(areaCode) instead of the literal format, so it stays in line with F2."
---

### [BLOCKING] A meaning change to gate.risk's profile keys ships no reinterpretation

**Location:** `internal/gateslot/reinterpret.go`, registered in `internal/configreg/configreg.go:162`

**Issue:** Before this diff, a hub value `gate.risk.high_profile` or `gate.risk.low_profile` meant "the profile whose `loom.code.max_bounces` and `loom.code.hard_max_bounces` a run takes".
Now it means "the profile whose every `loom.code` key a run takes".
The shipped `speed` and `light` profiles' `darn` blocks hold `reviewer_model: "opus[medium]"`, and the `speed` `tapestry` blocks hold `reviewer_fan: ""` (`internal/runprofile/template.yaml:28,31,36,51`).
A hub that already named one of them starts laying those keys on its risk-ranked runs with no notice.
PATTERN-config-layers (`pattern/PATTERN-config-layers.md:177`) requires a binary that changes a hub value's meaning to carry a `configreg.Reinterpretation` that rewrites or flags the value.
The decision record asks for the new meaning, so the fix is a flag with a way forward, not a rewrite back to the old meaning.

### [BLOCKING] codeKeyPath builds a config key name by hand

**Location:** `internal/loomengine/codeprofile.go:51-53`

**Issue:** PATTERN-config-key-names requires every config key name in a message to be rendered by configengine's one key-name helper.
`codeKeyPath` joins `loomModule`, `areaCode` and the leaf with `fmt.Sprintf`, and every refusal in `ApplyCodeProfile`, `checkLaidCodeModels` and `checkLaidCodeFans` prints its result.
`FullKeyName(segmentKey(areaCode, leaf))` renders the same text through the helper.

### [BLOCKING] template.yaml names loom keys by bare leaf

**Location:** `internal/gateslot/template.yaml:59`

**Issue:** The rewritten comment lists `max_bounces, hard_max_bounces, reviewer_model and reviewer_fan`.
These are another module's keys, and PATTERN-config-key-names requires a comment to name them in full as `loom.code.<leaf>`.
The text it replaced named both budget keys in full.

### [MEDIUM] ApplyCodeProfile drifts from the loom config load's checks

**Location:** `internal/loomengine/codeprofile.go:101-126` and `:31-48`

**Issue:** The doc promises that a value the loom config load would refuse is an error, but the new checks re-implement the load's rules and drift from them in two places.
`checkLaidCodeModels` skips empty entries in every model key.
`LoadConfig` skips only an `Unset()` list for `reviewer_model` and `fixer_model`, and otherwise runs `ValidateModelSpecList`, which refuses `""` through `modelspec.Parse` (`internal/loomengine/config.go:911-917`, `internal/modelspec/parse.go:41`).
So `reviewer_model: [opus, ""]` passes the lay and would fail the load.
`review_parent_timeout_min` is decoded and laid unchecked, while the load refuses a value below 1 (`config.go:1040`).
A laid 0 becomes a zero-minute parent-review deadline (`internal/loomengine/review.go:104`).
`checkLaidCodeFans` copies `lenses.ValidateFanKeys` line for line.
The copy is correct today, but it is the same duplication that let the model rule drift.
Reusing the validators directly would collide with the caller's `config key profiles.<name>.<recipe>.%w` wrapper, since the load's validators open with their own `config key "…"`.
The fix therefore aligns the copied rules instead.

### [MEDIUM] The new refusals have no test row

**Location:** `internal/loomengine/config_test.go:1220-1262`

**Issue:** The only refusal rows in `TestApplyCodeProfile` are about bounce counts.
Dropping `decoder.KnownFields(true)`, `checkLaidCodeModels` or `checkLaidCodeFans` fails no test.
That leaves the change description's claim that "a typo in a profile fails instead of being silently ignored" unpinned.
The operator's decision against per-refusal tests covers `withRiskBudget`'s messages (F18 of the earlier task), not the validation this diff adds.
The rows extend the existing table, so no new test is added.

### [MEDIUM] runprofile's package doc still describes a budget-only risk profile

**Location:** `internal/runprofile/doc.go:18-20`

**Issue:** The doc says the exception to seeding is "the Code-Review budget of a profile picked by risk level" and that "a loom run reads the budget from the profile".
After the diff the run takes every `loom.code` key of that block.

### [MEDIUM] The merge-danger door is called two-way for a config meaning change

**Location:** `_lym/landing/summary.md`, `## Merge danger`

**Issue:** The rubric makes a `two-way` call a finding when the diff changes what a config setting means.
This diff changes what `gate.risk.high_profile` and `gate.risk.low_profile` mean: a hub's existing value now lays reviewer models and fans as well as the budget.

### [LOW] The Risk budget section still says "budget" in four sentences

**Location:** `internal/loomcli/doc.go:362-366`

**Issue:** The section's rewritten opening says the run takes every `loom.code` key.
The sentences on step wiring, `lym loom run`, an unreadable change and a profile with no block still speak of the budget alone.

### [LOW] A non-mapping loom.code area is ignored

**Location:** `internal/loomengine/codeprofile.go:32-33`

**Issue:** `block, _ := module[areaCode].(map[string]any)` drops the assertion's result.
A profile block holding `loom: {code: 5}` lays nothing and returns no error.
runprofile checks only that each module value is a mapping, so nothing else refuses it on this path.

## Rejected

- F16 and F17 having no change in the range: `codeReviewSegment`, `gateslot.RiskKey` and `RiskKeyName` already exist at the merge base, and both messages already render through the helpers, so the goal point is met without a change.
- The second `ApplyCodeProfile` call over `Config{}` in `withRiskBudget` repeating the fan check: its error branch cannot fire where the first call passed, so the cost is one extra lenses load and no defect.
- The `Root-Cause:` trailer on 9ecfa1341: it names the defect the diff removes, `ApplyCodeBudget` reading only the two budget leaves.
- A scalar judge or seed key reported as `entry 1`: a cosmetic wording point with no effect on behaviour.

---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/gatecli/farmroute.go:137
    summary: farmLanguages is a production map keyed by the language literals go, none and dotnet, which PATTERN-language-table and PATTERN-code-conventions forbid, and no commit carries a Pattern-Departure trailer for it
    fix: "Move the farm language onto the language row and delete the farmLanguages map. In internal/langtable/langtable.go add to Gate a field `FarmLanguage string` (spelled `farm_language` in gateFile, copied in parseRow; a string, since langtable imports only the standard library and yaml), and in internal/langtable/languages.yaml set `farm_language: go` on the go and none rows, `farm_language: dotnet` on the dotnet row and `farm_language: \"\"` on the python row. In internal/gatecli/farmroute.go change `farmLanguage(scoper string)` to `farmLanguage(cfg gateslot.Config)`: return farmwire.LanguageGo when cfg.Scoper is empty, otherwise `farmwire.Language(cfg.Language().Gate.FarmLanguage)`; update its callers at farm.go:139, farmchoice.go:245 and :303, and farmroute.go:169, :362 and :510 to pass the config they already hold. Test configs built without Languages that reach farmLanguage (farmroute_test.go:223 dotnetHub, farmchoice_test.go:329) gain `Languages: langtable.Shipped()`. Add the new key to the gate group's list in docs/languages.md. Unverified: whether part 2's farm group would rather own this fact under another key; the key name is the fixer's choice so long as no language literal stays in gatecli."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-tests
    location: internal/langtable/langtable_test.go:410
    summary: the old TestScoperRows pinned each row's farm language (go to go, none to go, dotnet to dotnet, python to none); the rewrite drops those assertions with no Loosened-Check trailer and no test pins none to go or python staying local
    fix: "Once F1 puts the farm language on the row, add `FarmLanguage` to each row's want in TestShipped_RowsKeepTheGateFactsOfEachLanguage, with literals go, go, dotnet and empty for the go, none, dotnet and python rows. If F1 is settled otherwise, add one table test of farmLanguage in internal/gatecli/farmroute_test.go over go, none, dotnet, python and the empty scoper with literal expectations go, go, dotnet, empty, go. Unverified: that the restored assertion fails once the mapping breaks; check by flipping one row's value."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: the blast radius names gate, but the diff also changes the shell guard pattern every agent session's settings render, the landing's fixer cap and merge overlap, and the build cache trim, and a shipped table that fails to parse panics at shellguard's package init
    fix: "In the change description's `## Merge danger` section replace `**Blast radius:** gate` with `**Blast radius:** hub`, one word covering the gate, the landing and the shell guard of every hub's agent sessions."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: docs/languages.md:55
    summary: docs/languages.md says red_first_shared_build runs the hub's shared build before the red-first check's tests, but no code reads the fact, as the change description itself states, and the dotnet red-first in internal/gatecli/redfirstdotnet.go runs no shared build on it
    fix: "Reword the `red_first_shared_build` bullet in docs/languages.md, and the RedFirstSharedBuild field comment in internal/langtable/langtable.go:177-178, to say what the fact records (the language's tests run from built output, so a red-first check needs the hub's shared build first) and that the red-first check does not read it yet, instead of stating it as behaviour the gate performs."
  - id: F5
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1136
    summary: the overview still says a hub whose scoper has no red-first mode, while the diff renamed that concept everywhere else to a language row naming the red-first kind none
    fix: "In docs/overview.md:1136 replace `a hub whose scoper has no red-first mode` with `a hub whose language row names the red-first kind none`."
  - id: F6
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/langtable/langtable.go:301
    summary: Parse decodes only the first YAML document, so a table file with a stray --- separator drops every later fact without a refusal
    fix: "In Parse, after the first successful decoder.Decode(&file), call decoder.Decode once more into a throwaway value and return an error such as `language table: more than one YAML document; want one` unless it returns io.EOF. Add one row to TestParse_RefusesAMalformedTable for a file of two documents."
  - id: F7
    severity: NIT
    class: design
    origin: lens:code-tests
    location: internal/gateslot/config_test.go:121
    summary: the go, none and dotnet rows of TestConfig_LanguageRowReads re-pin the red-first kinds TestShipped_RowsKeepTheGateFactsOfEachLanguage already pins per row
    fix: "Keep the go row and the no-such-row row in TestConfig_LanguageRowReads, which show that RedFirstMode and GoExtras read the named row and fall back to the zero row; drop the none and dotnet rows, whose values langtable_test.go:403 pins."
---

### [BLOCKING] The farm language is a map keyed by language literals

**Location:** `internal/gatecli/farmroute.go:137`

**Issue:** Removing `internal/gateslot/scoper.go` removed the row field `FarmLanguage`, and the diff replaced it with `farmLanguages`, a map in gatecli keyed by `"go"`, `"none"` and `"dotnet"`.
PATTERN-language-table, which this diff adds, says a choice by a hub's language reads only `langtable`'s rows, with code only behind a kind a row names;
PATTERN-code-conventions' Language bullet says no code path branches on a language literal outside the table.
The decision record leaves the farm to part 2, which is why the writer kept the map, and the change description admits it as a stop-gap.
The constraint wins over that scope line: the fact existed on the old row and only moves here, so carrying it on the new row is no part-2 farm work.
No `Pattern-Departure:` trailer names the departure. The code-scope lens raised the same map as a LOW trace gap, merged here.

### [MEDIUM] The farm-language assertions were dropped

**Location:** `internal/langtable/langtable_test.go:410`

**Issue:** At the base, `TestScoperRows` (`internal/gateslot/config_test.go:162-166`) asserted each row's `FarmLanguage`.
Its replacement asserts red-first and extras only, and no test anywhere now names `farmLanguage`.
The farm tests build configs only for go and dotnet, so nothing pins none running on the farm as Go or python staying local.
No commit carries a `Loosened-Check:` trailer.

### [LOW] The blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md#Merge danger`

**Issue:** The diff changes the shell guard's source-file pattern, rendered into every agent session's settings, and the landing's fixer cap and merge overlap.
`sourceFilePattern` now calls `langtable.Shipped()` at package init, which panics on a table that does not parse.
`gate` covers only part of that. The `two-way` door holds: no record format, config meaning or outward push changes.

### [LOW] languages.md describes a fact no code reads as behaviour

**Location:** `docs/languages.md:55`

**Issue:** The bullet reads "`red_first_shared_build` runs the hub's shared build before the red-first check's tests."
The change description says no code reads `red_first_shared_build`, and a grep finds no reader outside `internal/langtable`.
A reader adding a language would expect the gate to act on it.

### [NIT] The overview keeps the old red-first wording

**Location:** `docs/overview.md:1136`

**Issue:** "a hub whose scoper has no red-first mode" names the removed `RedFirstUnsupported` concept that `gatecli/doc.go` and `gateslot/redfirst.go` now call the red-first kind none.

### [NIT] Parse ignores every YAML document after the first

**Location:** `internal/langtable/langtable.go:301`

**Issue:** One `Decode` call reads the stream, so facts after a stray `---` are dropped silently, against the strict parser's intent that a misspelt fact never reads as its zero value.

### [NIT] TestConfig_LanguageRowReads repeats the langtable row pins

**Location:** `internal/gateslot/config_test.go:121`

**Issue:** The none and dotnet rows assert red-first kinds that `TestShipped_RowsKeepTheGateFactsOfEachLanguage` already pins; the config-side test needs only one real row and the missing-row case to show the read.

## Rejected

- `pattern/PATTERN-gate-slot.md:141` naming "the scoper's source files" (lens:code-affected-set F4): the scoper still names the row whose narrowing source it is, so the sentence stays true.
- The scope lens's LOW scope finding on `farmLanguages`: the same defect as F1, merged there.
- The `Directory.Build.` prefix still fixed in `internal/landingshed/fixcap.go`: it predates the diff, the fixer cap applies it in every hub without choosing by language, and the record asks the site to keep today's set.
- The golden `settings-golden.json` change: every one of its changed lines differs only in the order of the alternation, as the commit message says (112 old-order against 112 new-order occurrences).

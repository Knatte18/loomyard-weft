---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/heddleengine/shipped_test.go:149
    summary: TestCoreGlossaryTermsAreInTheFullGlossary and its glossaryTerms helper are a new test that asserts on the static prose of two embedded markdown files and guards nothing critical.
    fix: "Delete the glossaryTerms helper and TestCoreGlossaryTermsAreInTheFullGlossary from internal/heddleengine/shipped_test.go (lines 149-178), and restore the file header at line 1 to \"// shipped_test.go drives the shipped layer's decoding checks.\". Drop the test's bullet from the Tests section of _lym/landing/summary.md. The core-to-full agreement is carried by the prose rule F2 adds."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/heddleengine/glossary.md:4
    summary: Nothing tells a writer who changes or adds a term in the full glossary to change or add its core line, so the core's meanings and banned words can drift from the full glossary unnoticed.
    fix: "In internal/heddleengine/glossary.md, after the sentence on lines 4-5 that names the core, add the line: \"A change to a term that has a core line changes that line too, and a settled term in everyday use also gets a core line.\" In internal/heddleengine/glossary-core.md line 8, extend the rule so it reads: \"A term settled that the full glossary lacks is added to it, in lym's repository at `internal/heddleengine/glossary.md`, and to this list too when it is in everyday use.\""
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/heddlecli/cli.go:77
    summary: The hub-free exception matches any command whose leaf name is glossary, so a later heddle subcommand of that name at another depth would skip hub resolution and run with a nil location.
    fix: "In resolvePersistentPreRun, replace `cmd.Name() == glossaryVerb` with `cmd.Name() == glossaryVerb && cmd.HasParent() && cmd.Parent().Name() == groupName`, so only the direct heddle verb skips resolution. Update the doc comment above it only if its wording no longer fits."
  - id: F4
    severity: NIT
    class: consistency
    origin: handler
    location: internal/heddleengine/glossary-core.md:15
    summary: The core's autonomy line bans unattended mode and overnight mode for autonomy itself, while the full glossary bans them only for full autonomy, so the core gives those words a different term than the full line does.
    fix: "In internal/heddleengine/glossary-core.md, change the autonomy line's banned words (line 16) to: \"Never: autopilot; for `full`, never unattended mode or overnight mode.\""
---

The review range is the one commit 1838b78ab over `83bdab2c1`.
It makes the change the board entry asks for.
The core holds every term the entry names, each in one clause with its banned words where the full glossary gives any.
It keeps the rule to name a ruled-out word and the rule to add a settled term, and it names `lym heddle glossary` and when to read it.
The full glossary stays one file with every term.
`Glossary()` still feeds the Discussion prompt, and only the `lym-glossary` shipped entry carries the core.
The verb runs with no hub: the root pre-run needs none outside an area, and on a terminal the summary writer passes the raw text through.
The change description's byte figures check out: the full glossary was 6078 bytes at the base, and `glossary-core.md` is 2015 bytes.
Its two-way door and `heddle` blast radius fit the diff, which changes no record format, config meaning or outward push.

### [LOW] A new test asserts on static glossary prose

**Location:** internal/heddleengine/shipped_test.go:149

**Issue:** The rubric's test economy names a new assertion on the static prose of a doc or other text as a finding.
`TestCoreGlossaryTermsAreInTheFullGlossary` checks only that each term in one embedded markdown file appears in another.
A break would land no wrong code, lose no data and corrupt no record.
It also checks only the term names, not the meanings or banned words, so it does not hold the core to the full glossary in the way its file header claims.

### [LOW] No rule keeps the core in step with the full glossary

**Location:** internal/heddleengine/glossary.md:4

**Issue:** The full glossary's header says that a core exists but not that a change to a term changes its core line.
The core's own rule sends a settled term only to `glossary.md`.
The Discussion stencil, which reads only the full glossary, adds settled terms there alone.
A term's meaning or banned words can therefore change in the full glossary while the orch prompt keeps the old core line.

### [LOW] The glossary exception is keyed on the leaf name alone

**Location:** internal/heddlecli/cli.go:77

**Issue:** `cmd.Name() == glossaryVerb` matches any command named `glossary` under the heddle group, at any depth.
Heddle's verbs are flat today, so the defect is latent.
A later nested command of that name would skip `wire` and run with a nil `c.location` and an empty `c.boltDir`.
This answers the focus's question about the exception: it is not keyed to the one verb.

### [NIT] The autonomy line moves full autonomy's banned words onto autonomy

**Location:** internal/heddleengine/glossary-core.md:15

**Issue:** In `glossary.md`, autonomy bans only autopilot, and full autonomy bans unattended mode, overnight mode and autopilot.
The core attaches all three to autonomy, so an orch that meets "overnight mode" names autonomy instead of its `full` level.
The change description says the fold is deliberate, and it loses nothing material, so this is a NIT.

## Rejected

- The `cli_integration_test.go:578` glossary assertion as tautological: its expected value is the embedded source text, and the assertion tells the full glossary apart from the core, which is what it checks.
- The `render_test.go` expectations on `glossaryCoreText` as tautological: they tell the core apart from the full text, as they did against `Glossary()` before the diff.
- Unrequested scope for the extra core terms (row, gate, card, change description, landing, knock-off): the entry lists its terms with "such as", so these fall within it.

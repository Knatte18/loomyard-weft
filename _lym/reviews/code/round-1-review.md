---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: contracts/orchrole/role-run-calls.md:105
    summary: The orch needs the timed-host rule, so PATTERN-one-job-text makes it a deployed spec with a specverb verb; instead the rule is a stencil-only fragment and the orch role restates it in its own words, already without the fragment's fallback.
    fix: "Move the rule out of contracts/stencils/loom/loom-fragment-timed-host.md into a deployed spec under contracts/specs (registered in contracts/specs/specs.go like the other specs), and add a read-only verb for it with internal/specverb.Command, wired as the existing triage-rules (internal/beamcli/cli.go:60) and entry-types (internal/boardcli/picklists.go:76) verbs are. Replace role-run-calls.md lines 105-107 with one line saying an answer that allows a run's timed gate calls names the --host value the spec's rule gives, naming the verb. Make the darn Step 4 lists and autonomy-answerer.md name the verb or spec instead of including the fragment, or keep the fragment only as a pointer naming the verb; restate no rule in either. Then drop the fragment and its registry, embed and marker-test rows if nothing includes it, revert answerer.go to whichever read its stencil then needs, and set the darn pair's repeatedLineList count to what the scan reports. Unverified: which verb group the spec's verb belongs under; pick the gate's or loom's verb tree."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: contracts/stencils/jobtexts_test.go:65
    summary: The change merges the darn pair's copies of the timed-host rule into one text but adds no jobPhraseRows row, which PATTERN-one-job-text's enforcement and the table's own doc comment require of the merging change.
    fix: "Add a jobPhraseRows entry whose job is the timed gate call host rule, whose owner names the text that holds the rule after F1 (the deployed spec, keyed by its registered name in jobTexts), whose owns function accepts that text alone, and whose phrases are lower-case phrases only that rule uses, such as \"times from different hosts do not compare\" and \"names local times\". Check each phrase appears in no other shipped text before adding it."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: contracts/stencils/loom/loom-fragment-timed-host.md:7
    summary: "The fallback sentence reads a `host local` summary line under --host farm as proof that no farm serves the package, but the gate prints it for per-run bars, failed sends and the local rerun after a farm attempt with no verdict while a farm does serve the language; it then moves the comparison's later calls to the hub and leaves earlier farm times mixed in, and a --host farm call with no farm connected fails outright, a case the rule never covers."
    fix: "Rewrite the fragment's lines 7-9 (in whatever text holds the rule after F1) to say: times compare only between tier runs whose summary lines name the same host; a run whose line names another host than the comparison's, such as `host local` after a farm attempt fell back, is no figure of the comparison and is run again; a --host farm call that fails because no farm is connected or expected is run again once one is, or reported to the parent; only when every --host farm call of the package's comparison runs `host local` for a bar the gate names, such as the scoper naming no farm language, does the whole comparison, its earlier calls included, run again with --host local."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: contracts/stencils/loom/loom-fragment-timed-host.md:4
    summary: "One --host value no longer means one host: --host farm weighs every connected peer and may run on host farm:A in one call and host farm:B or a farm-throttled run in the next, so the rule's own reason, that times from different hosts do not compare, fails silently."
    fix: "Add to the rule (in whatever text holds it after F1) that the compared tier runs' summary lines must name the same `host farm:<machine>` and the same farm-throttled mark, and that a run on another machine or under another throttle state is run again rather than compared."
  - id: F5
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/farmroute.go:716
    summary: Go-composed way-forward messages still tell an agent to pass --host local with no word on timed comparisons, at farmroute.go:716 and :838, closing.go:181 and farmattempt.go:573; the record asks that other shipped text naming --host local for agents carries the same rule, and a timed call that follows one mixes hosts.
    fix: "In each of internal/gatecli/farmroute.go:716 (failOnCarriedToolSkips), farmroute.go:838 (toolSkipLine), closing.go:181 and farmattempt.go:573, append to the way forward a clause that a call whose times are compared with farm runs is not repeated with --host local, naming the rule's verb from F1. Update the matching package-doc sentences, farmdoc.go:330 included, in the same commit."
---

### [BLOCKING] The orch restates the timed-host rule instead of the rule being a deployed spec

**Location:** `contracts/orchrole/role-run-calls.md:105`
**Issue:** `pattern/PATTERN-one-job-text.md` says that when the orch needs a job's rules too, the text is a deployed spec under `contracts/specs` with an `internal/specverb` verb, and every other text names it and restates none of it.
The orch role is embedded with no include support (`contracts/orchrole/orchrole.go:1-7`), so the diff gave it its own wording.
That wording already lacks the fragment's fallback (fragment lines 7-9), so the orch and the answerer answer the same question differently.
The fragment's header comment also says every text that rules on such calls includes it, which the orch role does not.
No `Pattern-Departure:` trailer is on the commit, and the change description names the restatement as a choice.
The scope lens raised the same drift at LOW, and it is merged here.

### [BLOCKING] No phrase-table row for the merged job

**Location:** `contracts/stencils/jobtexts_test.go:65`
**Issue:** The darn pair each held the `--host` line; the diff merges them into one text and lowers the repeated-line count, but `jobPhraseRows` still holds only the edit rule.
`jobtexts_test.go:63-64` and the pattern's Enforcement section both require the merging change to add the job's row, so a later copy of the rule in another text goes uncaught.

### [MEDIUM] The fallback sentence misreads `host local`

**Location:** `contracts/stencils/loom/loom-fragment-timed-host.md:7`
**Issue:** `farmBar` (`internal/gatecli/farmroute.go:183-256`) keeps a run local for a memory cap, a build-only run, a results file, several counted invocations, an overlay, a temp checkout, an unread toolchain or dependencies that cannot be sent.
`placeRun` (`farmroute.go:314`) and `runFarm` (`farmroute.go:509-511`) also run a tier here after a failed send or a farm attempt with no verdict.
In each case the summary line names `host local` (`internal/gateslot/runlog.go:902-914`), though a farm serves the language.
The fragment then sends the comparison's other calls to the loaded hub, which the task set out to avoid, and leaves farm times already taken in the same comparison.
A `--host farm` call with no farm connected or expected fails (`internal/gatecli/farmdoc.go:249-250`) and prints no summary line, and the rule gives no next step for it.
This answers the round's first focus question: the cases that print `host local` do not all mean no farm serves the package, and earlier times do not stay comparable.

### [MEDIUM] One `--host farm` value can span several machines

**Location:** `contracts/stencils/loom/loom-fragment-timed-host.md:4`
**Issue:** `farmdoc.go:244-250` weighs every connected peer, and `countersdoc.go:15-16` adds `farm-throttled` for a throttled farm, which runs at another parallelism.
The old `--host local` pinned one machine; `--host farm` does not, and the rule does not tell the agent to check that the compared lines name the same machine.

### [LOW] Way-forward messages still name `--host local` unconditionally

**Location:** `internal/gatecli/farmroute.go:716`
**Issue:** The messages at `farmroute.go:716`, `farmroute.go:838`, `closing.go:181` and `farmattempt.go:573` tell an agent to rerun with `--host local` when a farm lacks a program or package.
The change description keeps them as the case where no farm serves the package, which is a fair reading for ordinary calls.
For a timed call, though, following one mixes hosts within a comparison, and the record asks that such text carries the same rule.
The scope lens rated it MEDIUM; it is lowered because the messages target a farm that lacks what the package needs, which the rule already lets run local.

## Rejected

- The NIT that the fragment's trailing newline and unindented lines change the layout of item 3 in the darn lists: the expanded text still reads as one list item and the instruction is unchanged, so there is no defect in what the agent reads.

## Focus departures

- "can an agent or the orch tell before the first call whether a farm peer's scoper serves the package's language?" I did not drive `lym gate status` on this hub to see whether its `farm` object shows the language; F3's fix makes the first call's summary line the test and covers the no-farm failure, so the answer no longer decides the rule.

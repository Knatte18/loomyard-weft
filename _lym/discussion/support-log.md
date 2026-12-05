# Support log — language-as-config

## Interview

The session ran autonomously, with no advisors: every pick below is an auto-pick, recorded in the question ledger.

### Turn 1 — the task and the board

Read the entry, the board, the `python` project and its six drafted members, the `quarry-v050-tagged` wait note, and the python Sketch's goal sections on the board.
The operator stopped python work until this design exists and asked that the drafts be rewritten against it or replaced by it.
No `Decision for language-as-config:` note exists.
`lym loom peers` lists `area-host-exits`, `gate-target-list-read-cost` and `full-arbiter-rulings`; none touches language handling beyond shared packages.

### Turn 2 — exploration

Five research subagents mapped the scoper table, the gate's counters and red-first, the farm's language seams, the plan and glyph side with quarry, and config layering.
Findings the design rests on:

- `internal/gateslot/scoper.go` already holds a partial language row per `gate.scoper` value: scope, red-first, farm language, build cache, Go extras and narrowing source.
- The farm has one hub-side and one server-side language map, each a Go interface per language; most server-side fields are data, while the go.sum, NuGet lock and assets readers, archives and cache walkers are code.
- The plan side keys on `go` and `csharp` through `planparser`'s maps, `planglyph`'s language mismatch and method check, and `loomshed`'s citation check.
- quarry v0.4.0 implements the `go` and `csharp` alphabets; its extension map is internal and not exported.
- Config open maps replace an entry whole across layers, so a hub override of a row pins it against later shipped fixes.
- `language.yaml` already exists, holding only skills and rename tools.
- Language literals also sit in `landingshed`, `shellguard`, `commentlint`, `buildcache` and `loomcli`'s fmt verb.

### Turn 3 — design picks

Each open point of the entry was settled by auto-pick:

- Pure data versus adapter: every value is data; every parser, walker, probe and filter syntax is code behind a kind the row names (D2, D3).
- Where the table lives: shipped with lym, no hub override (D1).
- How the python drafts are rewritten: by the parent after approval, per D9's mapping.

### Turn 4 — lens review

Before the forks, research showed the hub sends a farm its own `lymfarm` build before any run (`internal/farmlisten/update.go`), so D7 changed from a route rule to a shared-table fact.
All six forks returned a report; findings merged across lenses:

- interactions, bound-breaker, existing-paths, walkthrough — `none` row borrows Go's farm language, which a per-row block could not say (BLOCKING): fixed, a row may name another row's farm block; farm languages are rows owning one (D2, D7).
- interactions, bound-breaker, existing-paths, walkthrough — D6 scan of row names hits `"go"` and `"none"` across the tree (BLOCKING): fixed, the scan covers source extensions and build-config names only, `internal/testkit/` exempt (D6).
- walkthrough, interactions, bound-breaker — the extra-row test cannot reach consumers reading an embedded global (BLOCKING): fixed, consumers take the table as a value from their config load (D3, Constraints).
- interactions, bound-breaker, existing-paths, walkthrough — shell guard and fixcap would lose language-neutral entries: fixed, those stay fixed in their site and only the language part is the rows' union (D5).
- interactions, existing-paths, walkthrough — commentlint lexes Go, so a marker field misleads and linting `.py`/`.cs` would change results: fixed, marker dropped, commentlint stays exempt Go tooling (Scope).
- interactions — python test-file patterns would change `IsAnyLanguageTestFile` in every hub: fixed, test-file patterns sit in the plan group and python carries none yet (D2).
- interactions, walkthrough — .NET's `DOTNET_ROOT` is code with no server-side kind: fixed, the toolchain kind has a server registry too (D3).
- walkthrough — held-file layouts live in farmwire for both sides: fixed, the dependency kind's layout sits in `internal/farmwire/dependency.go` (D3).
- bound-breaker, walkthrough — D7's same-table claim fails for a stale `lymfarm` or an empty farm binary: fixed, D7 states the one-deploy bound and the outcome when it breaks.
- existing-paths — join-parts compares raw language strings: fixed, every reader compares the resolved row (D1).
- existing-paths — plan specs and the parser message list the old language values: fixed, added to Scope and a Review criterion.
- interactions, bound-breaker — glyph name colliding with another row's name: fixed, the parser refuses it (D1).
- bound-breaker — "leaf" claim needs a PATTERN-leaf-packages change: fixed, the word and constraint dropped; D1 states the import bound.
- bound-breaker — "one entry" oversold for farm languages: fixed, D3 and D10 say a farm language needs a toolchain kind.
- interactions — glossary forbids "scoper row" while D5 kept the type: fixed, D10 removes the scoper table and its row type.
- interactions — fmt on an extension no row holds: fixed, D3 refuses it by name.
- interactions — `closing.go`'s `dotnet restore` text: fixed, D3 puts the dotnet-only gatecli text under the dotnet scope kind.
- board-scope — test command and result format left uncovered: fixed, D4 says the tier keys meet them.
- board-scope — "one adapter seam" read as per-concern registries: fixed, D3 states the row is the one seam.
- board-scope — `python-plan-glyphs` still claims the table-driven plan checks: fixed, named in Open risks and D9.
- board-scope — "one config entry" may mean hub config (class `decision`): kept in Open risks as a question for the parent; the writer cannot settle what the operator meant.
- leanness — D5's per-symbol call-site list: fixed, D5 keeps the rule and per-site reading; one symbol hint moved to Notes.
- leanness — no-op `changes:` bullets for sole-parsers and code-conventions: fixed, dropped; Notes keep the background changes.
- leanness — `Review: D9` bullet checked the support log: fixed, cut to the board-entry check.
- leanness — file-length constraint on untouched `counters.go`: fixed, dropped.
- leanness — tallies in Constraints: fixed, rows named without counts.
- leanness — D9 invented other tasks' kind names: fixed, D9 names the kinds generically.
- leanness — YAML only an assumption: fixed, D1 states it.
- leanness — D1 rationale repeating rejected-alternative reasoning: fixed, trimmed to one sentence.
- leanness — Goal repeating Scope's list: fixed, Goal trimmed.

## Rejected alternatives

- **Table in hub config (`language.languages` open map), shipped defaults in its template, hub override allowed.**
  Rejected: an open-map entry replaces the shipped row whole and stops taking lym's later fixes; a hub-defined row can only recombine lym's kinds; the farm server reads no hub config, so a hub row's farm block would have to travel over the wire as a new trust surface.
- **One adapter interface per language spanning gate, farm and plan.**
  Rejected: one interface would make plan packages import farm code and the farm import gate code, breaking the package boundaries; one registry per concern keeps each adapter where its concern lives.
- **Counter in the row.**
  Rejected: one hub's tiers run several runners, as lym's Go tiers drive `dotnet`; the counter stays tier-level.
- **Ask quarry for its extension map.**
  Rejected: quarry v0.4.0 does not export it, and lym needs the extensions for gate and shell guard facts quarry does not hold; a test pins that each row's alphabet name is one quarry implements.
- **Move `gate.scoper` into the `language` module.**
  Rejected: the key move buys nothing, since its values already are the row names, and costs a move table and a reconcile on every hub.
- **Leave the Go-only tooling (`testcover`, `failuretrace`, module-path reads) on the table too.**
  Rejected: they serve lym's own Go code, not a hub's language, and stay as Go adapter files exempt from the scan.
- **A line-comment marker in the row for commentlint.**
  Rejected after the lens review: commentlint lexes Go with `go/token`, so a marker drives nothing, and linting `.py` or `.cs` comments would change those hubs' results.
- **Scan row names as literals.**
  Rejected after the lens review: `"go"` and `"none"` are ordinary literals across the tree, so the scan would need an exempt set covering most of it.

## Review rounds

_No rounds yet._

## Question ledger

- Q1 (auto-pick): Which parts can be pure data, and which need an adapter? — Values are data, parsers and walkers are code behind a named kind per concern; a row naming only `none` and `whole` kinds needs no Go change (D2, D3).
- Q2 (auto-pick): Where does the descriptor live? — Shipped with lym in one embedded YAML file, sole parser `internal/langtable`; no hub override (D1). Raised as an open risk for the parent, since the entry says "config entry".
- Q3 (auto-pick): How are the drafted python tasks rewritten? — By `ly:orch` after approval, per D9's per-draft mapping; this run edits no other entry.
- Q4 (auto-pick): Does the counter join the row? — No, it stays tier-level (D4).
- Q5 (auto-pick): Does `gate.scoper` move or get renamed? — No; its values are the row names (D1).
- Q6 (auto-pick): Do the formatter and comment marker join the row? — The formatter does (D2, D3); commentlint stays exempt Go tooling, since it lexes Go.
- Q9 (auto-pick): How does the `none` row keep running farm tiers as Go? — A row may name another row's farm block; `none` names `go` (D2).
- Q7 (resolved by research): Can a farm lack a row the hub has? — No: the hub sends its own farm server build to a farm running another before any run, so both read the same table; no wire change (D7).
- Q8 (auto-pick): Is a regression guard needed? — Yes, a tier0 literal scan with an exempt set (D6).

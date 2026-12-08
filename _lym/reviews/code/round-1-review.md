---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dotnetimpact/source.go#attribute
    summary: "A test renamed by an attribute argument keeps its source method name, so a Name or FullyQualifiedName condition on the runner's name gives a definite no and drops a class dotnet test would run: NUnit TestCase(..., TestName = \"X\"), TestFixture(TestName = ...), MSTest TestMethod(\"X\") or DisplayName = \"X\", DataRow(..., DisplayName = ...)."
    fix: "In internal/dotnetimpact/source.go, give testMethod and typeDecl a field (for example Renamed bool) that attribute lists set when a test-method or fixture attribute (methodAttributes, typeAttributes, DataRow) takes a TestName or DisplayName named argument, or when TestMethod/DataTestMethod takes a positional string argument; read it in sourceParser.attribute beside namesCategory, which already scans the argument tokens for identifiers. In internal/dotnetimpact/filter.go newTestCase, for a renamed method set name to openName{text: \"\", open: true} and fullName to openName{text: class + \".\", open: true}; for a renamed fixture set className and fullName to openName{text: \"\", open: true}. matchName then returns maybe for every operator on those names. Add one row to TestProject_TermsUnderFilter whose filterCorpus class carries TestCase(1, TestName = \"Nice\") and assert it is kept under Name=Nice."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dotnetimpact/filter.go#classTests
    summary: "Each part of a partial test class is judged alone: a part's tests miss the class-level categories, and the test methods, that another part declares, so a part holding [Test] M1 is dropped under Category=Slow when the other part carries [Category(\"Slow\")] and is no test class itself."
    fix: "In internal/dotnetimpact/filter.go classTests, gather every typeDecl in byName[decl.Name] whose qualifiedName equals qualifiedName(decl) (the parts of one partial class), and walk their TestMethods and Traits together as the class's own, taking the Base of whichever part declares one. byName holds every declaration of every scanned source, selected or not (narrow.go builds it before selectClasses), so a non-test part is reached. Add a filterCorpus row with two partial parts in two files and assert the class is kept under Category=Slow."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dotnetimpact/filter.go#classTests
    summary: "A class that shows its own tests but derives from a base outside the scanned sources is judged on its own tests only, so its inherited tests and the base's categories are lost and it can be dropped; a base whose simple name equals the class's own (class Foo : Other.Foo) is never walked because visited is seeded with decl.Name."
    fix: "In internal/dotnetimpact/filter.go classTests, when current.Base is not empty and byName[current.Base] is empty, append newTestCase(class, decl.Open, \"\", true, traits{Unknown: true}) so the unseen base counts as a possible match; and seed visited with nothing, marking a base visited only by the identity of the typeDecl walked, so Foo : Other.Foo walks Other.Foo. This keeps every class whose first base-list entry is an interface outside the scan, such as IClassFixture<T> or IDisposable, since the scan cannot tell an interface from a class; that is the safe direction the summary's Design decisions take (a wrong keep costs one build). Update the doc.go Bound line to say such a class is kept."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dotnetimpact/source.go#typeDecl
    summary: "Two category sources read as a definite no category, so a Category=Slow tier drops the class: an xUnit v3 trait attribute type (class SlowAttribute : Attribute, ITraitAttribute, no TraitDiscoverer), which the scan only checks by the first base name, and NUnit's [Property(\"Category\", \"Slow\")] or a PropertyAttribute subclass; doc.go claims a declared trait attribute type makes categories unknown."
    fix: "In internal/dotnetimpact/source.go typeDecl, set p.file.CustomCategories when any identifier between the type's ':' and its '{' is ITraitAttribute or PropertyAttribute (with or without the Attribute suffix), not only the first base name decl.Base. In addTraits, treat a Property attribute whose first literal argument is \"Category\" as NUnit's Category (add the second argument to both category and testcategory), and a Property attribute with non-literal arguments as Unknown. Add a row to TestProject_TermsUnderFilter with [Property(\"Category\", \"Slow\")] on a test and assert it is kept under Category=Slow."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/dotnetimpact/filter_test.go#filterCorpus
    summary: "No test pins that a class whose name the runner extends (a generic class, a TestFixture with arguments, a TestFixtureSource) has an open class name; TestParseSource ignores Open, so a break of decl.Open would drop such classes under a FullyQualifiedName= or ClassName= condition unseen."
    fix: "Add to filterCorpus in internal/dotnetimpact/filter_test.go a class such as \"Tests/Fx.cs\": \"namespace Ns; [TestFixture(1)] class Fx { [Test] void M() { } }\", add \"Fx\" to every row's want where a FullyQualifiedName or Name condition keeps open names, and add a row with filter FullyQualifiedName=Ns.Fx\\(1\\).M whose want holds Fx. Unverified: the exact want lists of the existing rows once Fx joins the corpus; recompute each by hand from the row's filter."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/scopes_integration_test.go#TestGateTest_ScopeFlows
    summary: "No test pins that shareUnderTierFilter judges the classes against the call's own --filter in place of the tier's filter; a break would drop the very classes a caller's filter asks to run."
    fix: "In the .NET step of TestGateTest_ScopeFlows that sets tier1 filter TestCategory=Slow, add one more call f.gate(t, f.pair, nil, \"--gate\", \"finalize\", \"--\", \"--filter\", <an expression that selects the one selected class, such as its FullyQualifiedName~ term>) and assert with f.wantArgs that tier1 runs again beside tier0 and that the output lacks the \"runs no test\" line. Unverified: that the step's tier1 command holds {args}, which a call's words after -- need; read the tier written by writeDotnet before adding the call."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dotnetimpact/source.go#attributeList
    summary: "The lexer drops preprocessor lines, so category attributes in both #if and #else branches count for one test, and a negative filter such as Category!=A drops a class that a build without the #if symbol runs."
    fix: "In internal/dotnetimpact/lex.go the case c == '#' && l.atLineStart() skips the line; record there, on the lexer, that the file holds a line starting #if, and have parseSource set sourceFile.CustomCategories for such a file, so its categories count as unknown. Note in the doc.go paragraph on TermsUnderFilter that a file with conditional compilation leaves categories unknown."
  - id: F8
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/dotnetscope.go#shareUnderTierFilter
    summary: "The change trims the class terms of a tier that still runs, which the entry does not ask for and which saves no build, while a wrong no from TermsUnderFilter now also removes a class from a running tier."
    fix: "In internal/gatecli/dotnetscope.go shareUnderTierFilter, compute TermsUnderFilter for each module only to decide whether any module keeps a term; when one does, return share unchanged, and return tierScope{noTests: true} with the stderr line only when every module's TermsUnderFilter is empty. Update the matching sentence in _lym/landing/summary.md (\"and trims the terms of the rest\") and the shareUnderTierFilter doc comment."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gatecli/scopes_integration_test.go#TestGateTest_ScopeFlows
    summary: "No test pins that the multi-project shared-type rule is read before the tier filter; swapping them in narrowTiersByDir would narrow tier1 to one project where the rule keeps it whole, and the shared-type step would still pass because it sets no filter."
    fix: "In the shared-type step of TestGateTest_ScopeFlows, give tier1 a filter that rules out one of the two selected projects' classes but not the other's (for example FullyQualifiedName!~ShapeTests), and keep the step's assertion that tier1 runs whole. Unverified: the class names of the two projects in that step's fixture; read them from the step before choosing the filter."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/dotnet-hub.md:76
    summary: "The new docs/dotnet-hub.md paragraph says the tier's filter is read against the selected classes, but the code reads the call's own --filter in its place when the call gives one, and reads either only when the command holds {filter}."
    fix: "In docs/dotnet-hub.md, change the line \"Such a tier's `filter` is then read against the selected classes' source.\" to say that the call's own `--filter`, else the tier's `filter`, is read against the selected classes' source when the tier's command holds `{filter}`."
---

### [MEDIUM] A renamed test is judged by its source method name

**Location:** `internal/dotnetimpact/source.go#attribute`, read by `internal/dotnetimpact/filter.go#newTestCase`

**Issue:** `newTestCase` builds `Name` and `FullyQualifiedName` from the source method name, open only for generic or parameterized methods.
NUnit's `TestName` named argument, MSTest's `TestMethod("x")`, `DisplayName = …` and `DataRow(…, DisplayName = …)` all change the name the runner filters on (`Name` is VSTest's display-name label).
`matchName` then returns a definite no for an `=` condition on that name: even an open name fails `strings.HasPrefix(value, text)` (`filter.go:280`).
The class is dropped although `dotnet test` selects it, the outcome the focus directive names as the main risk.
`attribute` scans argument identifiers only for `Category` and `Traits` (`source.go:261-265`).

### [MEDIUM] Partial class parts are judged one by one

**Location:** `internal/dotnetimpact/filter.go#classTests`

**Issue:** `narrow` makes one `classRef` per declaration (`narrow.go:64-70`), and `classTests` reads only `decl.TestMethods` and `decl.Traits`.
C# merges the attributes and members of every part of a `partial` class.
A part with tests and no category is judged without the `[Category("Slow")]` another part carries, so under `Category=Slow` its term is dropped.
If that other part has no test and no `TestFixture` it is no test class, is never selected, and nothing else keeps the term.

### [MEDIUM] A base outside the scan is ignored once the class shows a test

**Location:** `internal/dotnetimpact/filter.go#classTests`

**Issue:** The unknown test is added only when `len(tests) == 0` (`filter.go:176`).
A class with its own test that derives from a fixture outside the scanned sources loses the inherited tests and the base's categories, so `Category=Slow` or `Name=<inherited>` drops it.
`visited` is seeded with `decl.Name` (`filter.go:160`), so `class Foo : Other.Foo` never walks its base.
`doc.go` states the bound, but the summary's own principle is that anything the source does not settle keeps the class.

### [MEDIUM] Two category sources are read as no category

**Location:** `internal/dotnetimpact/source.go#typeDecl`

**Issue:** Custom category types are found only through the first base name (`Category`, `TestCategory`, `TestCategoryBase`) or a `[TraitDiscoverer]` (`source.go:589`).
An xUnit v3 trait attribute implementing `ITraitAttribute` is not found, though the `dotnetimpact` package doc says a declared trait attribute type makes categories unknown.
NUnit's `[Property("Category", "Slow")]` gives a category through the property the adapter reports; `addTraits` has no case for it and `namesCategory` misses the string literal (`source.go:281-295`).
A `Category=Slow` tier, the usual `diff_only` tier, then drops the class.

### [MEDIUM] No test pins an open class name

**Location:** `internal/dotnetimpact/filter_test.go#filterCorpus`

**Issue:** `filterCorpus` holds no generic class, no `TestFixture` with arguments and no `TestFixtureSource`, and `ignoreFilterFacts` hides `Open` from the parse tests (`source_test.go:966-967`).
A break of `decl.Open` (`source.go:580-582`) would drop such classes under a `FullyQualifiedName=` condition, and no test would fail.

### [MEDIUM] No test pins the call's own filter replacing the tier's

**Location:** `internal/gatecli/scopes_integration_test.go#TestGateTest_ScopeFlows`

**Issue:** `shareUnderTierFilter` reads `takeCallerFilters(request.args)` before the tier's filter (`dotnetscope.go:84-85`).
The new step passes no `--filter`, and the existing `--filter` tests reach only `filterArgument`, so a break here would skip classes a caller's filter asks for.

### [LOW] Both preprocessor branches count

**Location:** `internal/dotnetimpact/source.go#attributeList`

**Issue:** `lex` drops `#` lines (`lex.go`, the `c == '#' && l.atLineStart()` case), so `#if X [Category("A")] #else [Category("B")] #endif` gives a test both categories.
Under `Category!=A` it is dropped, though a build without `X` runs it.

### [LOW] A running tier's terms are trimmed too

**Location:** `internal/gatecli/dotnetscope.go#shareUnderTierFilter`

**Issue:** The entry asks to skip a tier whose filter selects none of the classes, which saves its build.
Trimming the terms of a tier that still runs saves no build, and every wrong no in `TermsUnderFilter` then also removes a class from that run.

### [LOW] No test pins the shared-type rule's order

**Location:** `internal/gatecli/scopes_integration_test.go#TestGateTest_ScopeFlows`

**Issue:** `narrowTiersByDir` applies `sharedTypeShare` before `shareUnderTierFilter` (`scope.go:748-754`), as the summary claims.
The shared-type step sets no tier filter, so swapping the two would leave it passing.

### [LOW] docs/dotnet-hub.md names only the tier's filter

**Location:** `docs/dotnet-hub.md:76`

**Issue:** The new paragraph omits that a call's own `--filter` replaces the tier's `filter` in the judgement and that either is read only when the command holds `{filter}`.
`internal/gatecli/doc.go` and `internal/gateslot/template.yaml` both say so.

## Rejected

- Inherited categories on a base class wrongly attributed to derived tests (handler's own check): NUnit's `CategoryAttribute`, xUnit's `TraitAttribute` and MSTest's `TestCategoryAttribute` are inherited, so walking base-class traits matches the runners.
- xUnit `Name=` conditions dropping tests wrongly (handler's own check): xUnit's adapter treats `Name` as a trait it never sets, so the code's keep under `Name=<method>` is only conservative, and no wrong drop follows.
- The integration step asserting the skip line on `g.stdout` although `shareUnderTierFilter` prints to stderr (handler's own check): the step ran green under the verify gate, so the fixture's output holds that line; a failing test is the gate's to report.
- `[method: Category("x")]` targeted lists ignored (lens code-correctness, not raised by the lens): a rare form whose only effect is under a negative filter; not kept.

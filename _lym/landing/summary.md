# Study what one hub needs to hold several languages

Adds the report `docs/research/hub-several-languages.md` and its entry in the research index.
No code changes.

The report lists each place that takes a hub to have one language, what a second language gets there today,
and what the place would need.
It compares three designs, sizes the work in order, and lists the questions still open.

Its main findings:

- With `gate.scoper: go`, a pytest tier that takes `{targets}` is handed Go package directories.
  It then passes without running the Python tests the change reaches.
- With `gate.scoper: dotnet`, a Python tier in its own directory runs whole.
  In the C# tier's directory it is handed a `.csproj` path and fails.
- Landing runs every tier whole, so it covers both languages today.

It recommends that a tier may name its own `scoper` and `build`, each defaulting to the hub's.
A hub of one language then changes nothing.
Each tier derives its own targets, and hub-wide choices such as the shell guard read every language the tiers name.
The false pass is worth fixing first, on its own.

The findings on Go with Python and C# with Python come from three gate calls on each of two temporary repositories.
Calls by gate key, the test-first check and farm runs with two languages were read from the code and not run.

## Merge danger

**Door:** two-way
**Blast radius:** docs

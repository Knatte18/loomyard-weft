# Study tent grants from a fixed system read and the caches tools name

Adds the study `docs/research/tent-grants-by-tool-query.md` and its entry in `docs/research/README.md`.
It changes no code, config or policy.

The shipped agent policy names by hand each path a tented session reaches, and its language entries serve Go alone.
The study asks whether every tented agent, whatever its hub's language, can run on three kinds of access instead:
a fixed read of the system directories;
writes in the worktree and in tenter's private `/tmp` and private home alone;
and a read-only grant on each tool's package cache, at the path the tool names on the host.

Its verdict is plausible with named changes:

- Go already runs in this shape, through a `file://` proxy over the host's download cache.
  C# fits it by settings, through `NUGET_FALLBACK_PACKAGES`.
- uv and npm have no mode that reads a read-only cache and writes elsewhere.
  For Python and TypeScript the third kind means a dependency directory built from the lock, as a farm run gets,
  or a download per start.
- The cache queries are fast enough to run at every start:
  8 to 11 ms for Go, 12 to 20 ms for uv, 143 to 172 ms for npm and 263 to 365 ms for .NET on Neve.
  A worktree's own config can steer npm's, uv's and NuGet's answer, so the query has to run outside the worktree.
- The three kinds leave out the toolchains installed in the home, lym's own writes outside the worktree,
  and a place a nested start can write.
  uv's CPython and fnm's Node are reachable in no tent today.
- lym requires tenter v0.11.0, which has no private places; v0.12.0 has them.
- The read on `/etc` is in the shipped policy already.
  The study lists what it opens and two narrower rules.

The report also holds a table of the home files each tool still reads with a proposal for each,
a table of the shipped grants the design removes and keeps, each break with the change it needs,
and the open questions for a design.

## Design decisions

- **No tool ran in a tent.**
  The study's bounds allowed code reading and read-only queries alone.
  Every statement on how NuGet, uv and npm treat a read-only cache comes from the tool's documentation
  or its installed code, and the report marks each as not tried.
- **Published documentation was read on the web** for those statements, beside the code and the queries on Neve.
- **The queries went past the cache commands in two places**, both read-only and by name alone:
  existence checks of tool config paths in the home, and a listing of `/etc` by name and mode.
  No file's content was read in either.
- **Python is answered for uv.**
  Neve has no pip, and the language table's Python row runs uv; pip is covered from its documentation.
- **Rust has a short section**, since the language table holds it,
  though it is outside the four languages asked for and not installed on Neve.

## To check by hand

- `cmd/lym/researchpreamble_test.go`, which holds the new report's preamble and index entry to their format, was not run.

## Merge danger

**Door:** two-way
**Blast radius:** docs

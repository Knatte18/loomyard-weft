# gate test: filter any tier's test, full failure lines, guard kill split

`lym gate test` could not run one test of tier 2 in a .NET hub, could not select an NUnit `[Explicit]` test under a tier filter, cut a failure's lines at eight with no sign that more existed, and killed an over-limit test binary without saying where its memory sat.
This change fixes all four.

## Changes

- **Tmux-tier refusal reads the config.**
  A run agent's call of `gateslot.TmuxTier` that names no package was refused in every hub, before the config was read.
  In a .NET hub tier 2 is an ordinary `dotnet test` tier whose command names its project itself, so no call form could reach one of its tests.
  The refusal now runs after the config loads (`tmuxTierRefusal` in `internal/gatecli/run.go`).
  It applies only under the `go` scoper, and only to a tier whose command takes targets, since only there does naming a package narrow the call.
- **A caller's `--filter` replaces the tier's filter.**
  `filterArgument` (`internal/gatecli/tiers.go`) ANDed the tier's own `filter`, such as `Category!=Slow`, with the `--filter` after `--`.
  NUnit runs an `[Explicit]` test only when every part of the expression selects it, and a category exclusion never does, so the run selected nothing.
  The caller's filter now stands in for the tier's, still ANDed with the scope's class terms.
- **The failure report shows every line it can hold.**
  The go-json and vstest counters and the TRX reader cut each failure at eight lines and kept no count of the rest.
  A failure now keeps up to the report's own 80-line bound and counts the lines past it.
  While the whole report fits that bound every kept line shows.
  Otherwise each failure shows its first eight lines.
  Either way a `... N more lines of this failure; the log named above holds them` line follows a failure with lines not shown.
- **An over-limit memory guard kill names what held the memory.**
  The kill line now says that the processes a test binary starts count toward `gate.memory_quit_mb`.
  It splits the tree's memory between the binary and the processes it started, and names the three largest executables among them, each with its process count.
  The way forward now says the memory may sit in the binary or in the processes it starts.

The package docs of `internal/gatecli` and `internal/gaterun`, the `lym gate test` help, the `Tier.Filter` field doc and `docs/dotnet-hub.md` say the same.

## Design decisions

- The tmux tier stays the fixed number 2 for a `go` hub instead of becoming a config key.
  A new key would have to be set in the hub's own gate config before the refusal applied again there.
  Scoping by scoper and by a command that takes targets keeps the refusal where it protects something and drops it where its way forward could not be followed.
- A caller filter replacing the tier's filter means a name filter run through one tier also runs a matching test of another category in the same project.
  A call that names a test means that test, so this is the intended reading.
  A call whose `--upto` range or gate key lists several tiers that share a project runs that test once per such tier.
- A failure keeps at most the report's own bound, so a test printing without end cannot grow the counter's memory without bound.
  The eight-line view applies only when the report would pass its bound with every failure whole, so a panic's long stack cannot crowd out the other failures.

## Tests

- `TestTmuxTierRefusal` replaces the flag-shape test.
  It adds a .NET hub whose tier 2 takes a filter alone or an `--upto` range, and a `go` hub whose tier 2 command takes no targets; all three pass.
- `TestRenderTierCommand` rows now expect the caller's filter in place of the tier's.
- `TestCounters` pins the kept lines and the dropped count for a failed test, a package that fails outside any test, and a VSTest block.
- `TestRenderFailureReport` pins a fitting report that shows every kept line plus the dropped-line count.
  It also pins a long report that shows each failure's first eight lines and counts the rest.
- `TestMemoryGuard` pins the new over-limit reason, including a tree whose started processes of three executables take it over the limit.

## Merge danger

**Door:** two-way
**Blast radius:** gate

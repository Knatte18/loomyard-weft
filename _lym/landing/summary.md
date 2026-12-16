# Read PATTERN.md at the worktree anchor and keep the harden sandbox there

In a subfolder-anchored hub, everything lym keeps in a worktree lies at the anchor: `CLAUDE.local.md`, `AGENTS.override.md`, `.claude/`, `.lym` and `_lym`.
`PATTERN.md` and `pattern/` did not.
`internal/pattern` joined the git worktree root with the file name, and every reader of PATTERN did the same:
the directive callers, `patternlint`, the plan gate's PATTERN checks, the verify gate's headroom lint, the gate's `pattern` lint step and the raddle board context.
A repository that moved `PATTERN.md` to its anchor therefore ran as if it had no PATTERN entries.

## What changes

- `internal/pattern` reads the overview at the anchor first, then at the worktree root.
  The fallback keeps a repository that still has `PATTERN.md` in its root working until it moves the file.
  - `Directive` now takes `(anchorPath, worktreeRoot, …)`.
  - The new `ReadOverview(anchorPath, worktreeRoot)` reads the working tree.
  - `TreeDirs(anchorPath, worktreeRoot)` returns the same order as slash paths relative to the root, for reads from commits.
  - `InTree(path, dirs)` tells whether a repository path is the overview or a background file in one of those directories.
- `patternlint.Lint` and `BaseAt` take the anchor.
  Each side of the headroom comparison reads the anchor's overview, or the root's when the anchor holds none.
  A branch that moves the overview from the root to the anchor is therefore measured across the move.
- Each caller passes the anchor it already holds:
  - `PaneCwd` for the webster, weaver and fixer prompts;
  - `Location.AnchorPath()` for the loom tables, the darn, sampler and operator-agent specs, and the card fixer;
  - the bouncer's `AnchorPath`;
  - burler's `WorktreeRoot`, which is the anchor in hub mode and the target standalone.
  `loomshed.NewVerifyGate`, `PatternBaseReader` and `PlanContext` (new `AnchorPath` field) carry the anchor to the lints.
  `gatecli` joins the gate root with `Location.AnchorRel`.
- The landing's merge overlap reads PATTERN at the anchor as well as the root.
  It counts a parent change to `<anchor>/PATTERN.md` or `<anchor>/pattern/…` as a pattern overlap.
  `landingshed.Deps` gains `AnchorPath` for this, and `landingDeps` sets it.
- The judge and fixer directive stencils now point at `PATTERN.md` in the agent's working directory, which is the anchor, rather than "at its root".
  The directive banners, the package docs, `docs/overview.md` and `pattern/PATTERN-lym-files.md` say where PATTERN is read.

## The sweep: other paths lym kept at the worktree root

The one other offender is the hardener's sandbox root.
`hardenshed.SandboxRoot` was given `Location.WorktreePath()`.
In a subfolder-anchored hub, `lym harden sandbox` therefore created a real `.lym/harden-sandbox` at the worktree root, outside the anchor.
Pair teardown also ran `lym harden sandbox clear` from the worktree root, which the strict cwd gate refuses when the anchor is a subfolder.
The fix:

- `SandboxRoot` takes the anchor, and the harden verbs and `HardenReapDeps` pass `Location.AnchorPath()`.
- Pair teardown looks for the sandbox root at the pair's anchor, read through `lymcwd.NamedWorktree`, and runs the clear verb there.
- The fabric role guard used to assume the sandbox root sits directly in a worktree or its records sibling.
  It now walks up from a resolved `.lym/harden-sandbox` to the nearest worktree root, or to the worktree that owns the records sibling.
  It then compares the directory with the sandbox root at that worktree's anchor.
  The refusal text names `<anchor>/.lym/harden-sandbox`.

The sweep checked these root-relative paths and left them alone:

- Git operations and their repository-relative pathspecs and diff paths.
- `.lym-anchor`, which by design lies at the root of the records sibling.
- Project files a plan or review names.
- `.dev-bin`, this repository's own development build, which `hardencli` rebuilds.
- `contracts/stencils`, which the stencil verbs read as this repository's source tree.
- `tools/plandag`, a development tool for this repository.

## Design decisions

- The anchor and the root are passed in, never derived.
  The bound packages stay free of `lymcwd`, as `PATTERN-cwd-resolution` asks.
  An empty anchor, or one outside the worktree root such as a standalone state directory, reads the root alone.
- The overview found first wins outright.
  A whitespace-only `PATTERN.md` at the anchor makes PATTERN inactive even when the root holds one.
- The directive stencils keep the fixed relative `pattern/` pointer, which resolves at the agent's working directory, the anchor.
  Take a subfolder-anchored repository that still keeps PATTERN in its root.
  Its agents get the overview inlined, but the relative pointer and the judge's and fixer's "in your working directory" do not reach the root copy.
  Moving the files to the anchor resolves both.
- No sandbox root at the worktree root is read as a fallback.
  Before this change a subfolder-anchored hub could not run the clear verb from teardown at all.
  A sandbox root a hardener run left at the worktree root is torn down with the worktree.

## Tests

- `pattern`: a new table test, `TestReadOverview`, pins the order.
  The anchor wins, the root is the fallback, an anchor at the root reads the root, and a directory between them is never read.
  The directive tests pass both paths.
- `loomshed.TestPatternBaseReader` gains two rows: the anchor's committed overview wins, and a revision without one reads the root's.
- `landingshed.TestComputeOverlap` gains a row for anchor-level PATTERN paths and a sibling directory that is not the anchor.
- The webster template test that pinned "master does not read PATTERN.md from the anchor root" now pins that the master reads the anchor's overview before the root's.
- The sampler spec test writes its overview at a subdirectory anchor.
- The `loomengine` plan-table case that pinned "PATTERN.md under the anchor path alone is not read" now expects that overview in the plan prompt.
- `landingshed`'s import allowlist admits `internal/pattern`, a leaf that resolves no geometry.
- `fabriccli`'s role-guard test gains two rows.
  A sandbox hub at a subfolder anchor is admitted.
  A sandbox root at that worktree's git root is refused.

## Merge danger

**Door:** two-way
**Blast radius:** pattern

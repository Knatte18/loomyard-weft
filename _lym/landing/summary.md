# Shorten PATTERN.md entries to leave room under the headroom line

`PATTERN.md` stood at 15,636 bytes, above the headroom line of `internal/patternlint` (15,564, 95% of 16 KiB).
While a file stands above the line, a new entry fails the headroom lint.

This change shortens the wording of the long entries, dropping some qualifiers and clauses along the way.
Whether every dropped rule survives in a background file is unverified, since no background file is in the diff.
`PATTERN.md` is now 13,470 bytes, 2,094 under the line.
The change also tells the designer's instructions and the discussion spec to list the entries a design shortens,
when its new entries would grow `PATTERN.md` past the line, or grow it at all while it stands above the line.

## What changes

- `PATTERN.md`: most entries in the Code, Docs, Paths and geometry, CLI and config, Fabric and git, Shed and loom,
  Agents and prompts, Processes and waits and Testing groups are reworded shorter.
  Entry names, `(test)` markers and background links are unchanged.
  Where a clause was dropped, the entry now states the rule in a general form, such as `PATTERN-github-auth` pointing at "the callers the background names".
- `contracts/specs/loom-discussion-spec.md`: the `## PATTERN changes` section rules add that,
  when the declared entries would grow `PATTERN.md` past its headroom line, or grow it at all while it stands above the line,
  the section also lists the entries the change shortens as `changes` bullets.
- `contracts/stencils/pattern/pattern-directive-designer.md`: the designer's instructions carry the same requirement.

## Design decisions

- No background file under `pattern/` is edited, so detail cut from an entry is not moved there by this change.
- The spec and the designer's instructions state the same condition, so a design that adds an entry says up front which entries make room.

## To check by hand

- Check that no rule was lost, not only wording.
  The diff removes clauses that read as rules, for example:
  - `PATTERN-network-module`: "each owner a lym rule names has one module counterpart" and "tests use the module's test main".
  - `PATTERN-fabric-core`: "`fabricengine` reads a field once a phase unless reread" and "broad flow tests only".
  - `PATTERN-test-speed` and `PATTERN-refusal-way-forward`: the references to the shipped test-economy rules.
  - `PATTERN-cwd-resolution`: "never import lymcwd".
  - `PATTERN-test-isolation`: `permkit.Chmod` and "a farm server only through `lymbin`".

  Read every shortened entry against its removed text for the same kind of loss, and restore or relocate what is a rule.
- `PATTERN-dobby-runs`: the clause "through Bolt's holds" is gone from the adopt hold ("an adopt holds the hub until its check is green").
  Check that nothing the entry required of the hold is lost.
- The overview-level entries dropped exceptions and qualifiers, for example in `PATTERN-fabric-core`, `PATTERN-test-stand-ins` and `PATTERN-test-isolation`.
  Check that each dropped exception is held by its background file, and restore it where it is not.
- Several entries lost detail with no background file edited in this change, such as `PATTERN-gate-farm`, `PATTERN-peer-join`, `PATTERN-run-fsm` and `PATTERN-lym-files`.
  Check that each background file still states the dropped detail.
- Run the headroom lint of `internal/patternlint` and the entry lint over the new `PATTERN.md`.
  Neither was run for this description.

## Merge danger

**Door:** two-way
**Blast radius:** pattern

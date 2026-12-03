# Open every research report with a metadata and outcome preamble

Reports under `docs/research/` had an outcome line but no common header,
so a reader could not see when a study ran, on what, by whom, and what became of it.
An outside review cited two reports whose problems had long been fixed, because nothing in them said so.

## What changes

- `docs/research/README.md` defines a preamble: a fenced `yaml` block right under a report's title with
  `date`, `commit`, `by`, `status` (`open`, `acted-on`, `declined` or `superseded`) and `outcome`.
  Every report the index lists now opens with it, and the former outcome line moved into the block.
  A value the sources do not give is `unknown`.
- Index outcomes stay.
  Those of `open`, `declined` and `superseded` studies open with the status.
- A landing that acts on, declines or replaces a study updates its preamble and its index entry in the same landing.
- `PATTERN-research-preamble` and `cmd/lym/researchpreamble_test.go` enforce this.
- A new darn-only run profile, `research`, serves studies, benches and spikes:
  an `opus[medium]` writer, `report_dir: docs/research`, and otherwise the settings of `docs`.
- `docs` drops `report_dir` and is for documentation and config value edits that write no report.
- The shipped board policy, the raddle agent template and the retro task now select `research` for studies.
- The darn writer's right to add, remove and push its own bench pairs moves from `docs` runs to `research` runs.

## Design decisions

- The report passage orders a preamble and an index listing only when `<report_dir>/README.md` defines a preamble,
  so another `darn.report_dir` with no such index is asked only for the report.
- The check covers what the index lists: a study committed without an index entry passes.
  It cannot tell whether a status is still true, and it checks a commit's shape, not that it is on `main`.
- A list item in the index that opens with a link but is not in the `- [name](path)` shape fails,
  so a report cannot slip past the check through its entry's formatting.
- The index entry's outcome may be shorter than the preamble's; only its opening word is held to the status.

## To check or do by hand

- Hub settings outside the repository need an edit from the prime worktree.
  The `research` type label in the hub's `board.yaml` still names profile `docs`;
  set `types.research` through `lym config board` to
  "a measurement, bench or study; runs as darn with profile research, never as tapestry".
  A line of the hub's orch rules in the `heddle` config may still send an exploration to profile `docs`
  (its current text was not read); change it to name `research`, through `lym heddle set`.
- An existing task or in-flight run on `docs` that expects to write a report or make bench pairs should be checked:
  the bench-pair guard no longer admits a `docs` run,
  and a run that takes the new `docs` settings gets no report passage.

## Merge danger

**Door:** one-way
**Blast radius:** darn

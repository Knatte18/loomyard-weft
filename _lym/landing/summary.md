# Show each slug's gate fixer episodes in lym gate report

`lym gate report` totals this machine's tier run records per slug, gate key and host, but said nothing about the row gate fixers those runs spawned.
The fixer records already outlive the worktree in each run's kept directory, so the report now reads them and shows fixer time, hand-backs and timeouts beside its rows.

## What changes

- Inside a hub, the report's JSON envelope gains two lists after `droppable_exemptions`:
  - `fixers`, one row per reported slug and run row, such as `Darn-Write`.
    A row holds `episodes`, `running`, `done`, `dead`, `timeouts`, `interrupted`, `passed`, `handed_back`, `pending`, `terminal`, `seconds` and `timed`, the same tally `lym report fixers` gives per run.
  - `fixer_findings`, each fixer records file that does not decode and each fixer directory that names no run row.
  Outside every hub both lists are empty, since no fixer runs there.
- The slugs are those of the gate rows the report keeps, so `--slug` narrows the fixers too.
  `--since` drops a fixer spawned before that day, as it drops a tier run record started before it.
- The records come from the hub's records repository: every archive tag of a reported slug, and its records branch.
  Landed runs and runs in flight both count.
- `reportengine.ComputeSlugFixers` tallies them.
  `ComputeFixers` now shares its records reader, `readKeptFixers`, which returns each row's records instead of a tally.
- The report's help text, the `gatecli` and `reportengine` package docs and `docs/overview.md` describe the new lists.

## Design decisions

- A fixer whose records file sits at several refs (an archive tag and the records branch, or two tags of one slug) counts once, keyed by its strand.
  The last ref read wins, and branches are read after tags, so an in-flight branch's newer state of an episode replaces an older tag's.
- The fixers are a list of their own rather than columns on each gate row.
  A row is keyed by gate key and host, and a fixer by run row; folding one into the other would count a slug's fixers once per host or gate key.
- Only slugs that this machine's tier run records name are read, which keeps the fixers to this machine's runs.
  A run on the prime records no slug, so it has no fixer row.
- A fixer whose spawn time does not parse is kept under `--since`, as it cannot be judged; it adds no time.

## Check by hand

Inside a hub with a landed run whose writer gate needed a fixer, run `lym gate report --slug <that slug>` and compare its `fixers` row with that run's row in `lym report fixers`.

## Merge danger

**Door:** two-way
**Blast radius:** gate

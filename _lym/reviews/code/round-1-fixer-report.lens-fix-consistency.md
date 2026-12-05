```yaml
lens: fix-consistency
outcome: reported
```

Two siblings are stale. Both are in the change description (`_lym/landing/summary.md`). The code, docs and tests agree with each other.

- **LOW**, `_lym/landing/summary.md:11-12` (the `internal/langtable` bullet):
  - The bullet lists the gate facts as "own and card as diff, test unit, red-first shared build, narrowing source". It does not name `farm_language`.
  - The fixer added `farm_language` to `languages.yaml`, `docs/languages.md:39` and the shipped-rows test. The description's own farm decision (the lines the fixer rewrote) now cites that fact, so the two disagree.
  - I did not re-read that file's current text in this fork; this rests on the earlier Read of the file.
- **LOW**, `_lym/landing/summary.md:65-67` (the decision that no code reads `red_first_shared_build`): this still reads correctly and matches the reworded `docs/languages.md:36-38` and `langtable.go:177-179`. It lists `fixture_dirs`, `tool_paths` and `red_first_shared_build` as unread but not `farm_language`, which is correct because `gatecli` reads it. I raise it only so the parent knows I checked it: no change is needed.

No stale reference to the removed `farmLanguages` map or to "no red-first mode" remains in `*.md`, `*.go` or `*.yaml`. The `farm.go:142` and `farmroute.go:147,167` messages, and the `gatecli/doc.go:233` comment, still say "scoper names no farm language". That stays accurate, since the scoper names the row.

Tool calls (1 of 6):
1. `grep -rn` for `farmLanguages`, `FarmLanguage`, `farm_language`, `red_first_shared_build`, `no red-first mode` and `farm language` across `*.md`, `*.go` and `*.yaml`, excluding run records. My context held the edits but not a repository-wide search for twins.

I created no throwaway repository.

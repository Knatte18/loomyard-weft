# Card 23 — research-preamble

**Prosa:**
- `docs/research/no-fake-other-modules.md`
- `docs/research/README.md`

**After:**
- `10-dobby-cut`
- `17-batten-cut`
- `22-shed-cut`

**Intent:**
Record in the study `docs/research/no-fake-other-modules.md` that this cut removed the fakes its deleted tests used (D8).

- The report's yaml preamble keeps `date`, `commit`, `by` and `status: acted-on`, and its `outcome` gains one clause: the test cut of `internal/dobbyengine`, `internal/battencli` and `internal/battenshed` removed the fakes its deleted tests used, while their kept `tier0` flows still use standing fakes, so the sweep of these packages is not finished.
- Its entry in `docs/research/README.md` carries the same outcome, opening with no status word, as `PATTERN-research-preamble` asks of an `acted-on` study.
- The rest of the report and the tables under `docs/research/no-fake-other-modules/` stay as they are.

The fakes the clause speaks of are the ones cards 10, 17 and 22 deleted, so this card runs after them.
`cmd/lym/researchpreamble_test.go` checks the preamble's shape; the outcome's wording is the reviewer's to read.

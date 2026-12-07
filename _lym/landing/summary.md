# docs/research: report a Python test run on Septim's farm

Python on a test farm was covered only by tests against a local farm.
Python counts as fully supported only after a run on the real farm, and this change reports that first trial.
It adds `docs/research/pyt-septim-farm-trial.md` and its entry in `docs/research/README.md`, and changes no code.

The report records one change to the `tally` package of a Python repository, `pyt`, with every test run sent to Septim:

- The change landed with no fault in the tooling, and no test run stayed on the local host.
- The farm was provisioned with Python 3.12.16 and uv 0.13.9.
- Pytest passed 76 of 76 on three runs and 64 of 64 on the targeted run, with none failed or skipped.
- Pairing `pyt` with the farm succeeded while it had no `.venv`.
  Without one no Python toolchain is read, so test runs would have stayed local with no word why.
  The report records this as a gap.

## Limits of the trial

The trial was meant to cover test tiers 1 and 2.
`pyt` declares neither, so every run was tier0, and the farm is still untried with a Python tier1 or tier2.

The figures come from logs and run records on the machine hosting `pyt`, not from anything in this repository, so the diff alone cannot confirm them.
The commit of the binary that ran the trial is not in those sources, and the report gives it as `unknown`.

## Merge danger

**Door:** two-way
**Blast radius:** docs

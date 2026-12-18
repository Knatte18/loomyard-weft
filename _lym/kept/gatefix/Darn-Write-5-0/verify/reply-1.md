Fixed `TestRegistry_NamesAndDefaults` in `contracts/specs/specs_test.go`.

The registry now also lists the board policy specs and the board intake spec, so I added them to the expected ordered names.
I also added them as `RelPath` rows in `TestRegistry_RelPathPlacesBothUnderLoomFamily`.
Both edits are in commit `fix: pin the board policy and intake specs in the specs registry test`.

`lym gate test --gate darn-write ./contracts/specs` passed afterwards: 40 passed, 0 failed.

Left: nothing from the report.
The gate said it ran none of the tier0 tests in `contracts/stencils` and `internal/heddleengine`.
Those tests are not in the report and my edit did not touch them.

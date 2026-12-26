# Send a farm run in its tier's language

A hub's tiers may each name their own language, but the farm paths followed `gate.scoper` alone.
A farm run now follows the row of its tier, `gate.tiers.<tier>.scoper` or else `gate.scoper`:
its toolchain, its dependencies, its lease and the kept-off check.

## What changes

- The farm listener provisions the toolchain of every farm language the hub's tiers name,
  with no entry in `gate.farm.toolchains`.
  That key is now for languages no tier names.
- A Python tier of a Go hub goes to the farm with its CPython and wheels.
- A run also gets the toolchains and dependencies of the hub's other languages,
  so a Go tier of that hub gets the CPython and wheels too.
  The system packages offered for a hub cover every one of its languages.
- A toolchain that cannot be read, or whose version no farm keeps, such as a development build's,
  holds back the tiers of its own language alone.
- `lym peer keep-off <row>` covers the tiers of that row and leaves the hub's other tiers running as before.
  `lym peer list` names, per row, the hubs whose runs stay here.
- `lym gate status` shows `row_refusals` when a farm refuses some of a hub's rows while the farm is up.

## Design decisions

- No code that chooses between languages names one: it reads the rows of `internal/langtable`.
  `Config.FarmLanguages` derives what a hub needs,
  and `TestKindRegistries_CoverEveryDeclaredKind` goes over every row of the table, each as a hub's own beside the others.
- The wire additions are optional: `Pairing.OtherRows`, `LeaseRequest.Row`, `Hello.Languages` and `QueueReport.RowRefusals`.
  A caller of an earlier build names no tier's row, so a new farm judges its hub by `gate.scoper` alone,
  and an earlier farm judges a new caller the same way.
- A farm that lists its languages is sent no toolchain of another and relayed no run of one.
  A farm that lists none, as an earlier build does, is sent the toolchains of all the hub's farm languages, unfiltered,
  so it now gets those of the tiers' languages that `gate.farm.toolchains` does not name.
- When dependencies would take a lease request over the frame cap,
  those of a language only another tier names are left out.
  Languages in `gate.farm.toolchains` are added first.
- Another language's dependencies are gathered within a time bound of their own.
  When that fails, the run goes ahead without them.

## To check by hand

No run against a real farm machine is recorded for this change.
A Python tier of a Go hub, sent to a farm, would show the toolchain and wheel path end to end.

Confirm each of these:

- Which languages' dependencies are left out under the frame cap does not depend on the order of the languages
  (`farmDependencies` in `internal/gatecli/farmlanguage.go`).
- `lym gate status` shows a farm's refusal of one row (`farmStatusOf` in `internal/gatecli/farm.go`).
- A slow dependency fetch for another language does not end the run's farm attempt
  (`runFarmAttempt` in `internal/gatecli/farmattempt.go`).
- The test over every row reaches the choice of a tier's dependencies
  (`checkFarmRunsBeside` in `internal/gatecli/farmroute_test.go`).
- One toolchain the farm cannot keep does not take the farm down for the whole hub
  (`anchorProvision` in `internal/gatecli/farm.go`).

These behaviours have no test of their own:

- `queueLease` in `lymnet/farmserve` judging the request's row ahead of the down cause.
- The separate time bound for each other language.
- The refusal of each row for a hub with every row kept off (`admitHub`).
- The unkept-version cause, and the provision leaving out languages the farm does not list.
- Listed languages going first under the frame cap, and the `row_refusals` status key.

## Merge danger

**Door:** two-way
**Blast radius:** farm

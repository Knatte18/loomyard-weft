# Card 10 — farm-provision-rule

**Create:**
- `lymnet/farmserve/provisionrule.go`
- `plan:lymnet/farmserve#provisionStartFacts` -> `type provisionStartFacts struct`
- `plan:lymnet/farmserve#provisionStartRefusal` -> `func provisionStartRefusal(f provisionStartFacts) (refusal string, keptOff bool)`

**Edit:**
- `lymnet/farmserve#connection.beginProvision`
- `lymnet/farmserve#TestBeginProvisionRefusesWhatItCannotMeet`

**Uses:**
- `lymnet/farmserve/doc.go`
- `lymnet/farmserve#connection.finishProvision`
- `lymnet/farmserve#callerPair`
- `lymnet/farmserve#connectionOn`
- `lymnet/farmserve#keptOffPolicy`

**After:**
- `8-farm-rig`

**Intent:**
Move the provision refusals of a provision start (D2) into a pure function in the new production file `lymnet/farmserve/provisionrule.go`.

- `provisionStartFacts` holds what `connection.beginProvision` has read so far: the admission and its refusal, the decode error of the Provision body, and the error of opening a toolchain stream.
  `provisionStartRefusal` returns the refusal of the first fact that refuses, in today's order, and whether it is the kept-off one:
  a kept-off or unnamed row gives the admission's refusal with `keptOff` true; a body that does not decode gives the decode refusal with its way forward; a stream that cannot open gives the toolchain-distribution refusal.
  With no refusing fact it returns `""`.
- `beginProvision` calls it after each read with the facts read so far, so it reads nothing it did not read before, and keeps the `provisionSeen` latch, the `keptOffRefused` mark, the stream discard, the package memory and each `finishProvision` goroutine at its site.
- `machine.provision`'s restart and floor refusals are not a provision start's and stay; `provisionPackages` and `lackingPackages` are already pure, their tables `TestProvisionPackages` and `TestLackingPackages` (D2's already-pure clause).

`TestBeginProvisionRefusesWhatItCannotMeet` already tests this rule, so the function's table joins it (D2): a subtable over `provisionStartFacts` rows (each admission, a decode error, a stream error, no refusing fact) with literal refusal prefixes and `keptOff` values.
Its connection rows keep the kept-off end and the ignored second Provision, which the function does not hold.
Its rows of a bad Go version, a bad dotnet version, an unknown language and a distribution it cannot keep stay connection rows: `connection.openToolchainStream` decides them and the function only receives its error, and no other `tier0` test reaches those checks.
The subtable adds under 0.1 seconds to one `tier0` run.

Bound: the function holds no wait, sleep, lock or spawn and assigns no deps field.

**ImpactSummary:** One production method of `lymnet/farmserve` calls a new pure function, its signature and refusals unchanged; one existing test widens, no other package changes.

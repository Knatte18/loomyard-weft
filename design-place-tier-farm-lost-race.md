# Race in TestPlaceTier_FarmRequestLostWithTheFarm hangs a gate for the tier timeout

`place-tier-farm-lost-race` · Note · bug, gate, testkit, farm

Imported from [issue #486](https://github.com/Knatte18/loomyard/issues/486).

## What happened

A card gate hung until the tier timeout in a test the card did not touch:

> The first gate run stuck for the tier's 20 minute timeout in `TestPlaceTier_FarmRequestLostWithTheFarm` (`internal/gatecli`), a race in that test's fake that the card does not touch.
> The gate's cold fixer raised its `choicePeriod` in `farmchoice_test.go`

## Why it is abnormal

A race in a test fake costs a whole tier timeout in any run that hits it.
Raising a period is a timing change and may leave the race in place.

## What to do

Remove the race in the test's fake, and make the test fail quickly when the fake's event is missed instead of blocking until the tier timeout.

Provenance: lymnet-farm-layer/weaver-09-link-channels-a1.md

# The card gate passed over a broken integration test the card did not list

`internal/loomcli/notifystamp_integration_test.go` wrote and expected `autonomy: true` through table rows, so the card's repository search missed it and the card did not list it.
The card gate runs tier0 only, so it passed; an extra tier1 run over the packages with edited integration tests found the failure, fixed in the `(fix)` commit.

Reading the card's long target list also compacted the session's context several times.

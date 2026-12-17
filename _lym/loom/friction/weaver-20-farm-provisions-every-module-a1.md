# Adding the nested-module farm subtest (card 20)

The card says the tier0 call on the live farm rig runs both modules' tests, but the rig's hub declares no scoper.
The default `none` takes no Go extras, so no nested module ran and nothing on stderr said so.
The subtest had to set `scoper: go` itself; finding that took several farm test runs with temporary debug output.

**LOW** — `internal/loomcli/smoke_recordseedresume_test.go:91,99` and `internal/loomcli/smoke_driverstrand_test.go:196,200`.
Both still call `registerBootstrapTeardown` first and `loggedInAccountEnv(t)` after it.
This is the ordering F1 fixed in `smoke_drivingsurface_test.go`, so the temp dirs are removed before the teardown kills the driver.
The review named only `smoke_drivingsurface_test.go`; these are the twins the lens asks about.

Within the changed file, all four scenarios (`:150`, `:223`, `:264`, `:347`) create `env` before `registerBootstrapTeardown`, and no other `scenarioEnv` use is left.
`integration_driverbootstrap_test.go:121` calls `loggedInAccountEnv` but is not paired with the teardown in the grep output; its ordering was not checked.

Tool calls (1 of 6):
1. grep of `loggedInAccountEnv|scenarioEnv|registerBootstrapTeardown` across `internal/loomcli` tests: my context held only the one changed file.

No throwaway repositories created.

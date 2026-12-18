# Fixing the code review of the shared code rules, round 1

The branch arrived with failing tests in `internal/burlerengine`: `template_test.go` lacked include entries for two fragments that the reviewed change added to burler stencils.
The review did not raise it, and it surfaced only when a finding's fix pulled the package into the gate.

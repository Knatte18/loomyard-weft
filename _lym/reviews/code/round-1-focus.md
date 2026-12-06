---
round: 1
focus:
  - "internal/gatecli/farmpython_integration_linux_test.go: does the test match the board entry's tier1 round-trip (shared_build tier on a test farm, uv-managed CPython, the `gate.build` from docs/python-hub.md, a lock of one small wheel, counts read from the returned JUnit file, a local index the test runs itself, a skip that names what the machine lacks)? Check every skip path and that no step reaches PyPI."
  - "farmpython_integration_linux_test.go and farmrun_integration_linux_test.go: the `listenerEnv` rig change and the anchor `.venv` setup. Do they leak the machine's UV_PYTHON_INSTALL_DIR or home into other farm tests, leave processes or files behind, or change what existing farm tests assert?"
  - "internal/gatecli/testdata/junit and sources.txt: are all four earlier recordings and the new class-parametrized.xml real pytest output, and does each sources.txt line state the command and pytest version that produced it? Check that no recording path carries the bare weft token or a machine-specific path."
  - "junit_test.go, junit_integration_test.go, redfirstpython_integration_test.go: do the rows added cover junitNamesTest's class, parametrized-id and other-module matching, and were any assertion, tolerance or limit of a test that exists at the base widened or removed (Loosened-Check trailers)? Is the collection-error expectation tied to real output?"
  - "testdata/pythonwheels: do the README's SHA-256 values match the committed wheels, and do the wheels in the lock cover everything pytest needs? Is anything else committed that the board entry does not license (scope against the board entry)?"
  - "Commit messages and the repo's own rules: any claim of agreement or measurement in the commits that lacks figures, any tooling names in new repository files, and any docs the change should have updated (docs/python-hub.md) but did not."
---

Seed focus for round 1 over `bf54a3bdd..HEAD`. The answer key is the board entry under `## Goal` in the decision record; its other sections are empty.

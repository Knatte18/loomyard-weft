# Rewrite the docs to the writing rules; remove the manual sandbox suites

This change does two things.

It rewrites the Markdown docs to the repository's writing rules:
the pattern files under `pattern/`, `README.md`,
pages directly under `docs/` and in `docs/design`, `docs/reference` and `docs/shared-libs`,
and the fixture READMEs in `internal/gatecli/dotnettestpackages` and `internal/gatecli/testdata/pythonwheels`.
`docs/overview.md` is not rewritten, and neither are the records:
`docs/quarry-holistic-fix-log.md`, `docs/research` and `docs/benchmarks`.
The rewrite is meant to change wording and layout, not rules:
every "must", "never" and "only" should keep its force and reach, and every name, path and ID should stay as it was.

It also removes the manual sandbox suites.
No trace of a run of them has been found since lym has been developed on its own repository,
yet changes still had to keep them up to date and a test demanded it.
Removed:

- `tools/sandbox` and the launchers under `sandbox/`;
- `cmd/lym/sandbox_coverage_test.go`, so a module no longer needs a suite scenario or a listed exclusion;
- `docs/sandbox-howto.md`, `docs/sandbox-hub.md` and the "Sandbox Hub" section of `docs/overview.md`;
- `devbin.BinPath`;
- the references to the suites in the guard allowlists, comments, `docs/getting-started.md`,
  and the `lym-hub` brief in `internal/hardenshed/substrate.go`,
  which no longer tells a fix to extend a suite file.

`lym harden sandbox`, `internal/sandboxhub`, `internal/sandboxcli` and the `creel.sandbox_hubs` key stay.
So do the records under `docs/research` and `docs/benchmarks`,
and the guards' skip of the repo-root `sandbox/` tree.

## To check by hand

- The rewritten prose was not compared with the code, and some facts may have been dropped or altered.
  The files under `pattern/` deserve the closest reading, since they state rules.

## Merge danger

**Door:** two-way
**Blast radius:** docs

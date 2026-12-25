# Correct docs the code contradicts and delete the logging inventory

The README, the guides under `docs/` and the rule backgrounds under `pattern/` said things the code does not do.
Each of 209 reported contradictions was compared with the code, and all of them describe a real difference.
162 are corrected, most by a changed sentence, some by cutting a list that goes out of date
or pointing to the test or function that holds it.
The other 47 are left as they are:

- 18 are places where the hub view differs from `docs/design/gui/spec.md`, which states a design and not what is built.
- 26 concern rule text the code seems to break, or a rule and a test that disagree; they are named below.
- 3 needed no edit: a decision log whose opening now says how the built code differs,
  the retry timing of the board squash, and the web log hook, which an engine may lack by design.

`docs/logging-inventory.md`, a count of one day's trace logs, is deleted,
with its link in `docs/overview.md` and its row in `vocabScanAllowlist` in `internal/lymcwd/enforcement_test.go`.
That row is the only change outside the docs.

## Design decisions

A rule under `pattern/` keeps its force and reach: only sentences that describe the code changed.
Where the code seems to break a rule, both stand as they were.

Rules the code seems to break:

- `PATTERN-action-scripts`: a run that never started frees both locks before its outcome is recorded (`internal/actionengine/runner.go`),
  and a done action first seen over an hour after it settled is never told (`internal/dobbyengine/actionreports.go`).
- `PATTERN-child-processes`: the action runner removes its own process record (`internal/actioncli/cli.go`).
- `PATTERN-config-layers`: `internal/modelspec` and others read layers through `StackLayers`,
  and the `assist_reviewer_fan` keys are open to the local layer.
- `PATTERN-cwd-resolution`: the test allows raw `os.Getwd` in `cmd/lym/main.go`, `scankit` and research probes;
  `loomengine`, `fabricengine` and `ideengine` import `lymcwd`;
  and `internal/reportcli/cli.go` and `internal/fabriccli/clone.go` build `Geometry` structs.
- `PATTERN-dobby-runs`: the adopt's hold check also starts a dobby without its orch (`internal/adoptcli/holdcheck.go`).
- `PATTERN-fabric-boundary`: some teardowns do not tag the weft tip first (`internal/fabriccore/removal.go`),
  and `destructiveGuardAllowlist` admits more files than the rule names.
  The rule also gives `configsync` a carve-out that `internal/fabricvocab` and the scan do not have.
- `PATTERN-fabric-core`: `internal/fabricengine` holds narrow tests, such as `config_test.go`.
- `PATTERN-gate-farm`: the farm's start probe dials a closed loopback TCP port (`lymnet/farmserve/probe.go`).
- `PATTERN-language-table`: the literal scan exempts `internal/hubview/server.go`.
- `PATTERN-lym-files`: the link call allowlist holds two whole directories of research trials.
- `PATTERN-reed-panes`: `internal/orchcli/start.go` types the orch's start prompt without creel.
- `PATTERN-single-repo-hub`: `internal/hardencli/cli.go` spells `refs/lym/` in help text,
  and the cleanup branches on `facts.OneRepository` (`internal/fabriccore/cleanup.go`).
- `PATTERN-sole-parsers`: `CheckReviewRound` reads the review frontmatter itself (`internal/burlerengine/roundcheck.go`).
- `PATTERN-test-isolation`: `farmstart` runs `newuidmap`, `newgidmap` and `sshd`,
  and `fabrickit` and `stencilkit` assert beyond their own setup.
- `PATTERN-test-only-code`: the allowlist also admits a temporary entry (`cmd/lym/testonlycode_linux_test.go`).
- `PATTERN-test-speed`: `TestFarmRunRoute` and `TestNetworkModule_ImportsKeepTheModuleAndItsLayersApart`
  carry `//lym:guard` with neither `//lym:watch` nor `//lym:only`.
- `PATTERN-tolerant-records`: `ParseArbiterAttemptDir` ignores unknown keys in `verdict.yaml` (`internal/loomengine/arbiter.go`).

A comment on what switches PR-Review off is wrong in four recipes under `contracts/recipes/`
(`hardener`, `sampler`, `arras` and `darn`) and in `internal/loomrecipe/testdata/tapestry-rows-before-motif.yaml`.
It is unchanged, since those files are not docs.

## Merge danger

**Door:** two-way
**Blast radius:** docs

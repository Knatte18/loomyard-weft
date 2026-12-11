# Ship the starting tenter network section and refuse GitHub writes from a tent

`tent-github-writes` · Task · feature, docs, board, landing, loom, git, selfreport, stencil · running · Code-Burler-Review

Decision record: [Sketch](decision-tent-github-writes.md)

Filed from the Sketch `area-network-policy`.

Takes: D1 whole but the overview rows, D9 and D10. The doc test reads `docs/tenter-network.md`'s YAML block from a new test-only package `internal/tenternetdoc` through `tenter.ParsePolicy` (github.com/Knatte18/tenter/tenter), with the operator's marks filled. gitkit's `dropProtocolKeysFromConfigEnvList` (hermetic.go) widens to `url.*`. `intakeClose` and `intakeImport` (internal/boardcli/intake.go) read `tenting.Inside()`. The Finalize refusal is a non-transient `HaltKind` (internal/landingshed/handback.go) returned through `landingHalt` before `PushTask` and the pull-request writes in finalize_pr.go, its mark read through a Deps field loomcli's landingdeps.go wires; sheddriver's transient check needs no edit. D1's `LYM_GITHUB_API_URL` and `account_dir` are the names tent-credentials-out and tent-account-dir build; the doc only names them.
Delivers: `docs/tenter-network.md` with the block, setup steps and statements; its tier0 test; gitkit's `url.*` drop; the intake close refusal, the import's skipped close, the stencil's close steps; Finalize's halting refusal; `lym selfreport create` refusing inside a tent; the D10 note in `closed-area`.
Exports: the new landing `HaltKind`, whose production caller is landingshed's Finalize in this part; the landing Deps field for the tent mark, whose production caller is loomcli's landingdeps.go in this part.

The part changes these packages:

- docs (about 220 changed lines)
- internal/tenternetdoc (about 60 changed lines)
- internal/gitkit (about 25 changed lines)
- internal/boardcli (about 40 changed lines)
- internal/landingshed (about 60 changed lines)
- internal/loomcli (about 15 changed lines)
- internal/selfreportcli (about 30 changed lines)
- contracts/stencils/beam (about 10 changed lines)

```yaml
lens: code-affected-set
outcome: reported
```

My lens was code-affected-set: what the diff's changes force outside the lines it touches. I found nothing the diff leaves wrong and raise no findings.

**Per change, the set found, and whether it is covered:**

- **`lymProgram` drops its `dev` parameter** (`tools/deploy/main.go:149`).
  - The callers are `tools/deploy/main.go:83` and `tools/deploy/main_test.go:262`. The diff updates both. Covered.
  - A grep of `.go`, `.md`, `.yaml` and `.sh` outside `_lym` and `.lym` found no other reference. Covered.
- **Test rename from `TestBuildCommand_ProductionLymLinksStatically` to `TestBuildCommand_LymLinksStatically`.**
  - The same grep found no reference to the old name. Covered.
- **The dev lym now builds statically outside macOS.**
  - `internal/hardencli/cli.go:51,65,85` and `internal/hardencli/doc.go:17` run `go run ./tools/deploy -dev`. None of them describes how the binary is linked, so nothing goes stale. Covered.
  - `internal/buildinfo/buildinfo.go:6-12` covers the channel stamp only, which the diff does not change. Covered.
  - Docs that describe the dev build, `.dev-bin` or `deploy-dev`: `docs/getting-started.md:51`, `docs/sandbox-hub.md:11,74,123`, `docs/sandbox-howto.md:10,26,41,67,239` and `docs/overview.md:1418`. None says the dev build is linked dynamically or that only the production build is static. Covered.
  - Farm docs: `docs/gate-farm.md:5,106` say the farm server is the hub's `lym`, with no linkage claim. Covered.
  - `tools/deploy/doc.go:8-10` is updated in the diff. Covered.
  - The file header of `tools/deploy/main_test.go:1-7` ("It covers the build flags of each program") is still accurate. Covered.
- **Wording that names the production lym.**
  - `tools/deploy/main.go:112` says the production lym lives only in the destination directory. That message is about the production install and is still correct. Covered.
- **Rule documents.**
  - No PATTERN entry is declared, so the declared-changes check does not apply.
  - No PATTERN entry or `pattern/` background describes deploy linkage. `pattern/PATTERN-test-speed.md` holds: the test stays tier0, spawns nothing and runs in parallel. Covered.
- **Commit messages and departures.**
  - The only commit is e65dc3db. Its body matches the diff, including the loss of the `dev` parameter.
  - It carries no `Pattern-Departure:` or `Loosened-Check:` trailer and needs none. The test drops the dev row because the dev build now equals the production build, so no check is loosened.
  - Its `Root-Cause:` names the `!dev` condition, which the diff removes. Covered.

No findings.

Tool calls:
1. A grep of `docs/`, `pattern/`, `PATTERN.md`, `README.md`, `CLAUDE.md`, `internal/farmserve`, `internal/farmlisten` and `internal/testkit/lymbin` for wording about the dev, production or static lym. The manifest's grep covered only flag names and symbol names, not prose describing how the dev build is linked.

No throwaway repositories created.

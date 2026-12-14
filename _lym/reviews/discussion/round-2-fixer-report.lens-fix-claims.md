```yaml
lens: fix-claims
outcome: reported
```

no findings

Task: check that every claim the fix added or rewrote holds against the code at HEAD.

- The node rule in the F2 bound ("not a node under `/usr` or `/usr/local`") matches `docs/typescript-hub.md:272-273`.
- The dotnet rule ("the SDK the worktree's `global.json` names") matches `internal/farmlisten/language.go:210`.
- The F3 Constraint quotes `internal/toolfloor/doc.go:12` correctly: GitFloor 2.43.0 and TmuxFloor 3.4 are "the versions Ubuntu 24.04 ships".
- The D3 pipefail claim holds. Both install commands pass curl's `-f` (`-LsSf` and `-sSf`), so a failed download exits non-zero. An absent curl exits 127. Either way pipefail fails the pipeline even when the downstream `sh` exits 0. `/bin/sh` is dash here, as observed in the fixer's earlier check.
- The PATH claim in D3 follows from D3's own `bin_dir` ordering rule now that `rustup` leads the rust row.
- The rustup facts (proxies written whatever the profile, a proxy exiting non-zero without its component, `-y` passing the existing-Rust check) are marked as unverified in the Constraints. They are not stated as verified.

Tool calls:
- Read `docs/typescript-hub.md:265-280` and grepped `internal/farmlisten/language.go` for `global.json`. My context did not have the text the new `requires` facts rest on.

No throwaway repositories created.

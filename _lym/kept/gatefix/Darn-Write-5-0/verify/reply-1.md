**The `darn-write` gate still fails**, on one stale assertion the report does not list.

## Fixed

Commit `1f99ffb53`, in `internal/boardcli/verbs_test.go`:

- `TestCLI/RunSettings/refuses_an_unknown_profile`
- `TestCLI/RunSettings/upsert-batch_refuses_an_unknown_profile`
- `TestCLI/RunSettings/merge_refuses_an_unknown_profile`

All three expected a list of known profiles without `groundwork`, the profile added in `09fabafb3`.

## Left

- `TestCLI/Profiles`, `internal/boardcli/verbs_test.go:1281`:
  `profile names = [docs driver groundwork light research solid speed wide], want [docs driver light research solid speed wide]`.
  It has the same cause.
  `TestCLI` stops at its first failed step (`internal/boardcli/cli_test.go:147`), so this step did not run while `RunSettings` failed.
  It is left because the report does not list it and my edit did not cause it.
  The fix is to add `"groundwork"` between `"driver"` and `"light"` in the `want` slice.
  The steps after `Profiles` have not run either, so they may hold further failures.

The same gate run reported no other failure.
It did not lint comments.

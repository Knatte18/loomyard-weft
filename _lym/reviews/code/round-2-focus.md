---
round: 2
focus:
  - "In `scopeInvocations` (internal/gatecli/tiers.go), which `all_targets` values are split into one invocation per word under the dotnet scoper and which stay in one command? Settle it for MSBuild switches spelled with `-` and with `/` (such as `/p:X=1`, `/m:4`, `/nologo`), for absolute paths to a project, which also start with `/`, and for options that take a separate value (such as `-c Release`)."
  - "For an `all_targets` value of no word (only spaces), one word, and several words, does `scopeInvocations` leave at least one invocation, so that no tier passes and is recorded without a test having run?"
  - "Do the statements of the split rule and of when a whole run may go to the farm (internal/gatecli/doc.go, docs/dotnet-hub.md, its example tier included) agree with the code in `scopeInvocations` and with `RunBar` in lymnet/farmcore/placement.go?"
  - "Do the rows in internal/gatecli/tiers_test.go that cover the split fail when the behaviour they name is removed?"
---

# P4 Delete about two thirds of the test code

Rendered 2026-12-19 14:11 UTC; every age below is as of then.
Under: [Board](README.md).

[`test-cut`](design-test-cut.md) · Age 0m · Owner `neve`

Test code outweighs production code (about 726,000 lines against 630,000 on 2026-12-19), built up from one narrow test per fix and finding.
The operator asked to delete most of it: about two thirds, keeping a few broad flows per package.
Each member task covers one area; the motif member settles the policy that stops the regrowth.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | `draft` **Cut the shuttle engine's tests by 60%** | [`test-cut-shuttle`](design-test-cut-shuttle.md) | darn |  |  |  | 0m<br>0m | testkit |

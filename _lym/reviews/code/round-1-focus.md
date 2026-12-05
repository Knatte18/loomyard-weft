---
round: 1
focus:
  - "internal/langtable/literalscan_enforcement_test.go: for each exemption the diff drops or keeps, does the `Why` say where the code runs, and does a kept exemption run only on lym's own repository?"
  - "internal/commentlint, internal/testcover, internal/failuretrace, internal/weaverengine/verify.go, internal/websterengine/verifygate.go, modulePathOf in internal/gatecli/tierrun.go: is any Go literal or go.mod read still reachable on a python or C# hub's worktree, directly or through a caller?"
  - "internal/impactset/modulepath.go and its callers (gatecli, failuretrace, weaverengine, websterengine, loomcli/landingdeps.go): is the go.mod read gated on the row narrowing by Go packages, with a defined result on a hub whose row does not?"
  - "Rest of internal/gatecli/tierrun.go and the other gatecli files: is any go.mod read left outside the row-gated path?"
  - "Go-kind exemptions (scope, red-first, plan, gate extras), including internal/loomcli/lintcomments.go, roundgate.go, internal/loomshed/verifygate.go and internal/commentlint/diff.go: is each reached only when the row picks that kind, with a non-Go row taking the neutral path?"
  - "Change description: does it report which exemptions stay and why, as the decision record's last bullet asks, and does each claim match the diff?"
  - "Test changes (impactset/modulepath_test.go, failurereport_test.go, trace_test.go, removed verifygate_test.go lines, envkit.go, loomshed verifygate tests): any assertion widened or removed without a covering test or a Loosened-Check trailer, and any redundant or tautological test?"
---

Seed focus only; the reviewer judges the whole range `92a35f33a..HEAD` against the decision record's `## Goal`.

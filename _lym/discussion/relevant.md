# Relevant files

- `internal/hubforge/template.go` `Shape`, `Shapes`, `Registration`, `buildTemplateIn`, `requireBoardAtUpstreamTip`, `copyTemplate`, `commitRelocatedBinding`, `CopyHub`, `CopyRegistered`, `SharedHub`, `hubAt` — the template cache, build and copy D2 and D3 extend
- `internal/hubforge/hub.go` `NewOneRepoHub`, `OneRepoOptions`, `CloneSecond`, `cloneHub`, `AddPair`, `AddPairWith` — the per-test builders the templates replace
- `internal/hubforge/doc.go` — the package doc D9 updates
- `internal/fabriccore/cloneflow.go` `CloneFacts.binding` — a one-repository clone writes the warp binding naming its origin
- `docs/research/test-git-call-sources.md` — the study, its per-package table and recommendation
- `pattern/PATTERN-test-isolation.md` — the Hub fixtures rules for templates and registrations
- `pattern/PATTERN-single-repo-hub.md` — where a one-repository hub keeps its board
- `internal/fabricengine/builderbudget_test.go` `builderCallCap` — the builder cap D8 bounds
- `internal/fabricengine/broadrig_test.go` — the helpers through which fabricengine copies hubs and adds pairs
- `internal/battencli/hubtemplates_integration_test.go` — existing registrations in a package of this task

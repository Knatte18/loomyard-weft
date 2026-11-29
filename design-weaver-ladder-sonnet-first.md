# Weaver default ladder starts at sonnet medium, no Haiku

`weaver-ladder-sonnet-first` · Note · enhancement, weaver

## Seen

The bench `docs/research/weaver-bench-revised.md` found `haiku[medium]` slower than `sonnet[medium]` on model time alone, with three times the blocking findings;
its only gain was price.
The shipped default in `internal/weaverengine/template.yaml` leads the ladder with `haiku[medium]`, and its comment says why.

## Decision (operator, 2026-11-29)

Weaver stays, run on `sonnet[medium]`.
The shipped ladder becomes `sonnet[medium]`, then `opus[medium]`, and the template comment drops the Haiku reasoning.
The loomyard hub already sets this ladder in its own `weaver.yaml`.

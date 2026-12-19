```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1 comment fix in `internal/dobbyengine/template.yaml`.

Findings with their set left unchecked: none.

no findings. The reworded `land_notice` comment agrees with:
- `landNoticeClass`, `rememberRuns` and `deliversBatched`;
- the `orch_wake_batched` comment on line 22 of the same template;
- the passages on waking and batching in `docs/overview.md` and `contracts/orchrole/orch-role.md`.

Tool calls:
1. `grep` for `land_notice`, `LandNoticeKey` and "landing notice" lines that mention waking or batching, under `cmd`, `contracts`, `internal` and `docs/overview.md`: my context did not cover `contracts/`.
2. `sed -n` of `orch-role.md:262-278` and `overview.md:2614-2628`: my context held only single matching lines, or none.

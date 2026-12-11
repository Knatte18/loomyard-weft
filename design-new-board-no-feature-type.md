# A new hub board has no feature type, so a feature task is refused

`new-board-no-feature-type` · Note · enhancement, board

Seen in the TypeScript sandbox hub trial (docs/research/typescript-hub-trial.md), 2026-12-11.

The first `lym board upsert` on the new hub carried the label feature and was refused: the shipped board.types holds bug and enhancement only, while the loomyard hub also has feature. The refusal named the way forward and the task went in as enhancement.
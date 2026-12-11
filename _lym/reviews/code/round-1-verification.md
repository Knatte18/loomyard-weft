---
round: 1
entries:
  - key: rerender-swallows-render-error
    status: closed
    finding: F1
    reason: "Commit 45d70077e makes Rerender's fn return rerenderOnly{} and boardCriticalSectionRollingBack return fmt.Errorf(\"render: %w\", err) for that marker in the RenderToDisk branch (internal/boardengine/board.go:276-279), keeping logger.Warn for other writes; Rerender's doc says it returns the render's error, TestRenderFailureAfterTheSaveKeepsTheWrite asserts b.Rerender() fails, so boardcli/cli.go:440 and configcli refreshBoardAfterWrite see the error again"
---

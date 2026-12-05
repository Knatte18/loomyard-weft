# Inside the area Go is denied its telemetry file under ~/.config/go

`area-go-telemetry` · Note · enhancement, shuttle

## Seen (docs/research/platform/landlock-trials-2026-12.md, trial 4)

Under the area's allow list, `go version`, `go env` and `go build` succeed with the baseline's output, but `openat ~/.config/go/telemetry/local/weekends` is denied; Go goes on without it.

## Idea

Set `GOTELEMETRY=off` in the area's environment so Go makes no denied access, rather than leaving a denied open in every Go call.
```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I challenged the F6 and F7 proposals as the fixer carried them out. Neither breaks anything; one LOW finding.

**F6 (spelled-out CSP with `frame-ancestors 'none'`): no finding.**
- The `default-src 'none'` fallback for images, fonts and media blocks nothing the design draws:
  - the bars and charts are SVG drawn in the page;
  - no image or font is served;
  - neither the board engine, the board server nor `docs/design/gui` references `<img>`, `img-src` or `font-src`.
- `form-action 'self'` is looser than the board server's `form-action 'none'` (`internal/boardserve/server.go:371`). It admits only a native form submit to the server's own origin, which D2 already admits. It opens no new path.
- `connect-src 'self'` covers the htmx refreshes and the D15 reload.
- An old dev-mode tab could open the new server with a top-level navigation or `window.open`. Either way it is the real page in full view, so no clickjack.

**F7 (anchor move waits for every owner it ends; D1's hung-child sentence; D10 hands back the child's pid): one LOW finding.**
- LOW. Changed text, D1: "it holds them until it ends, and the closing server's 409 names that child's process id, which the operator ends."
  - Summary: the operator learns the hung autonomy child's pid only by clicking an action on a closing server and getting the 409. Nothing else says why the re-exec or idle exit is held, because panel GETs keep answering normally while closing.
  - Evidence: D1 says "While closing, it answers every new action but D9's end of a running child 409". No other state named in the record carries the pid: the state file holds pid, token, ports and hub paths, and the header marks only dev mode.
  - Why only LOW: the reviewer gave the 409 as their own example, and the sentence is not false. A one-line note in the header or the state file while the server is held would make the pid visible without a click.

Tool calls:
1. Read `internal/boardserve/server.go:360-375` for the board server's full CSP string, and grepped `internal/boardengine`, `internal/boardserve` and `docs/design/gui` for image and font use. My context held only the grep line that matched `frame-ancestors`, not the full policy.

I created no throwaway repositories.

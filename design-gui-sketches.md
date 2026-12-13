# Sketch the hub view as static SVGs with the operator

`gui-sketches` · Task · feature, board, docs · draft

## Aim

Draw static SVG sketches of the hub view that `docs/research/gui-contents-research.md` lists, together with the operator, one view at a time.
The sketches are the template for the later build: layout, hierarchy, and which figures sit where.

## How

- One SVG per view of the report, starting with its must items: header, attention inbox, runs in flight with run detail, board, cost.
- Dummy data that looks like a real hub's, never read from a live hub.
- The operator opens each SVG in a browser or VS Code and says what to change; the agent draws it again.
- Interaction the SVG cannot show, such as filters, drill-downs and writes, goes as short notes in a spec beside the sketches.

The stack is decided and shapes what the sketches may assume:
the view is part of lym, served by lym's Go server, with Go templates, htmx and SVG charts drawn in Go,
with no hand-written JavaScript, no TypeScript and no Node.

## Lands

The SVGs and the spec under `docs/design/gui/`. No code.

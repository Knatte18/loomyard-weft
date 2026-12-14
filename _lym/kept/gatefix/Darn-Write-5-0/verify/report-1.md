The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/hub-view-now/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/hubview.TestServer/RefusedLayoutNamesShowOnThePage:
internal/hubview/server_test.go:188: GET /h/names = 422 to ""; want 302 to /h/names/l/now
internal/hubview/server_test.go:192: status = 422; want 200, body <!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>The layouts cannot be read</title>
<link rel="stylesheet" href="/static/view.css">
</head>
<body>
<main class="refusal">
<h1>The layouts cannot be read</h1>
<p>view.layouts: config file /srv/lf/d2pg/tmp/lym-1001/rt7e0/TestServer2589000383/001/_lym/config/view.yaml: missing keys: layouts[0].tiles[1].col, layouts[0].tiles[1].height, layouts[0].tiles[1].panel, layouts[0].tiles[1].row, layouts[0].tiles[1].width, layouts[0].tiles[2].col, layouts[0].tiles...
<p>Way forward: change it with `lym config view` from the prime.</p>
<ul>
<li><a href="/h/broken">broken</a></li>
<li><a href="/h/aa">aa</a></li>
</ul>
<p><a href="/">All hubs</a></p>
</main>
</body>
</html>

github.com/Knatte18/loomyard/internal/hubview.TestGateRows_ShowTheHubsRunsInFlightAndOfTheLastDay:
internal/hubview/gateruns_test.go:134: gateRows() = map[held:{Hub:aa Name:held Tier:tier1 Host:here State:running InFlight:true Start:2026-12-14 16:52:53.347434516 +0100 CET Progress:{Text:0s Bar:false Fill:0 Over:false}} onfarm:{Hub:aa Name:onfarm Tier:tier1 Host:farmbox State:running InFlight:...
internal/hubview/gateruns_test.go:148: row landed = {Hub: Name: Tier: Host: State: InFlight:false Start:0001-01-01 00:00:00 +0000 UTC Progress:{Text: Bar:false Fill:0 Over:false}}, found false; want tier tier1, host here, state passed, in flight false
internal/hubview/gateruns_test.go:155: held run's progress = {Text:0s Bar:false Fill:0 Over:false}; want a bar against the five minutes the landed run took

gate test: failed runs: tier1 (exit 1); the exit code is tier1's

```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the changed code in `internal/hubview/run.go` and `run_test.go`. I found no defects.

**`run.go`**

| Function or branch | Case I ran | Result |
|---|---|---|
| `Run`, `opts.Listen == nil` | Nil, as `serveOptions` leaves it | Becomes `net.Listen` before `listenForMode` uses it; same behaviour as before. Correct. |
| `Run`, `opts.Listen` set | `heldPorts.Listen` | Passed unchanged to `listenLoopback`. Correct. |
| `listenForMode` | Injected `*heldListener` | `Addr()` is promoted from `*net.TCPListener`, so the `*net.TCPAddr` assertion holds. Correct. |
| `listenLoopback`, `previous == 0` | First dev server | Skips the recorded port and asks for port 0. Correct. |
| `listenLoopback`, `previous` excluded | Recorded port in `DevPorts` | Skips to a free port. Correct. |
| `listenLoopback`, `previous` refused | `listen` returns an error | Falls back to a free port, as before. Correct. |
| `listenLoopback`, port-0 `listen` fails | Error returned | Wrapped with `%w`; the deferred close still releases rejected listeners. Correct. |
| `listenLoopback`, port 0 gives an excluded port | Kernel returns `plainPort` | The listener is rejected and the loop asks again. The held one stays bound after its close, so it is not offered twice. Correct. |

**`run_test.go`**

| Function or branch | Case I ran | Result |
|---|---|---|
| `heldPorts.Listen`, port 0 | Empty map, then a repeat call | Stored under the bound address, never under `127.0.0.1:0`, so a repeat call binds a new port. Correct. |
| `heldPorts.Listen`, `net.Listen` fails | Port taken | Returns a nil interface and the error; the type assertion is not reached and the map is unchanged. Correct. |
| `heldPorts.Listen`, held and still open | Earlier server never closed its listener | Refused, so the server falls back to another port and the test's port assertion fails. Correct. |
| `heldPorts.Listen`, held and closed | Restart on `st.DevPort` or `st.Port` | The key equals `JoinHostPort("127.0.0.1", port)`. The deadline is cleared and a new wrapper starts with `closed` false. Correct. |
| `heldPorts.Listen`, `SetDeadline` fails | Underlying listener closed | Returns the error and leaves the map unchanged. Correct. |
| `heldListener.Close` | Blocked `Accept` | `closed` is stored before the deadline is set, so the woken `Accept` always sees it. Correct. |
| `heldListener.Close`, repeated | `Run`, `Shutdown` and `Serve`'s deferred close | Idempotent. `Run` receives `Serve`'s result before it returns, and both tests wait for `Run`, so no late close can expire the next server's deadline. Correct. |
| `heldListener.Accept`, closed | Timeout error | Becomes `net.ErrClosed`. `Serve` returns that or `ErrServerClosed`, both of which `Run` accepts, and it never enters the temporary-error retry. Correct. |
| `heldListener.Accept`, open | Success, or a real accept error | Passed through unchanged. Correct. |
| `newHeldPorts` cleanup | Empty map; listeners present | Registered before `startRun`'s cleanup, so it runs after the servers end. Map access is ordered by the `done` channels. Correct. |
| Both restart subtests | First server ends, second starts with the same `Listen` | The second gets the recorded port only by asking for it. Every client request has completed by then, so none of the test's own connections is left queued. Correct. |

**Findings:** none.

I judged this by reading; I ran no tests, since gate runs belong to the main conversation.

**Tool calls:** none. **Throwaway repositories:** none.

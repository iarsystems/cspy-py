# Backend notes

Behavior of the C-SPY backend (CSpyServer2, IarServiceLauncher) observed in
live testing. The ones marked *handled* are dealt with by `iar_cspy`, and so
also by the MCP server. The others are useful to know when a call fails.

## Sessions

- **One session per CSpyServer2 process.** Per `cspy.thrift`, there is a
  single start/stop cycle per process. *Handled:* in managed mode,
  `stop_session()` shuts the process down and `configure_and_start()` always
  begins with a fresh one.
- **Products before IDE platform 9.5 (e.g. EWARM 9.70) cannot resolve a
  launch configuration**: they lack `resolveLaunchConfiguration`,
  `configureSession` and `startSMPSession` (Thrift `UNKNOWN_METHOD`, raised as
  `UnsupportedMethod`). *Handled:* `configure()` then builds the
  `cspy.SessionConfiguration` itself from the installation's target
  libraries, and `start()` runs `startSession`, the device macros, the flash
  loader, the setup macros and `loadModuleWithOptions`, as the VS Code
  extension does (`_legacy_launch.py`). The launch configuration needs
  `driverOptions`, and the installation must be known (`iar_path`, or
  `workbenchPath` in the launch configuration).
- **Attach depends on the driver.** If the driver can't attach, the
  session still starts, without an error, but the core may or may not have
  been interrupted, and may or may not be running. Nothing is downloaded or
  reset. Whether an attached core is left halted or running is also up to
  the driver; C-SPY logs a message when it cannot honor
  `leaveTargetRunning`. (Seen with a J-Link on an STM32H5, EWARM 9.70.4: the
  core is left halted.) *Handled:* `configure_and_start()` always follows an
  attach with `go()`, or with the run to `stopOnSymbol`, as the IDE and the
  VS Code extension do. The backend needs it to get back in sync, whether or
  not the core actually stopped.
- **Clients end a session with `Debugger.exit()`, not `stopSession`.**
  cspy.thrift deprecates calling `stopSession` directly: `exit()` stops the
  session itself, and CSpyServer2 then exits (code 0). The VS Code extension
  never calls `stopSession`. *Handled:* in managed mode `stop_session()` and
  `cleanup()` ask the process to exit that way and wait up to 15 s before
  terminating it. Terminating instead would skip the driver's disconnect,
  and on Windows it is `TerminateProcess`.
- **`stopSession` can fail benignly or crash.** A `DkStop` kDcError ("failed
  to suspend debugger") is reported when the target is already halted.
  *Handled* (standalone mode, where `stop_session()` still uses it, because
  the process is not ours to exit): treated as success when probing shows the
  cores are stopped. In `-standalone -sockets` mode stopSession has also been
  seen to hit a backend assertion and end the process (not reproduced with
  EWARM 10.10).
- **Calling stopSession in some lifecycle states can crash some builds.**
  `configure()` therefore does not stop anything first;
  `configure_and_start()` does a guarded handoff instead.
- **`stopOnSymbol` is a frontend contract.** CSpyServer2 never acts on it: the
  IDE and the VS Code adapter run to the symbol after start. *Handled:*
  `configure_and_start()` does it.
- **`runToULE` and the steps return before the target gets there**, and
  right after `go` the core state can still read "stopped". The backend posts
  a target-started and then a target-stopped debug event for every run and
  step. *Handled:* `run_to()`, `go_and_wait()` and the steps wait for that
  pair (this process hosts `debugger.eventhandler`), then confirm the core
  state; a stop event left over from an earlier halt does not count. When
  another frontend owns the event handler (e.g. attaching to an IDE), they fall
  back to polling.
- **A stop is posted before the inspection context has moved.** The
  target-stopped event arrives some 30-50 ms before
  `kDkInspectionContextChanged`, which marks the variable windows starting
  to update for the new location. *Handled:* the waits above then wait for
  that event too (at most 0.5 s more), as the VS Code extension does.
- **A fatal error ends the session.** The backend logs the reason ("Fatal
  error: ... Session aborted!") and posts `kDkFatalError` (or
  `kDkSilentFatalError`). *Handled:* a wait in progress ends right away, and
  the next session call raises `SessionError` with that message.
- **Multicore sessions need the core count on the CSpyServer2 command
  line.** With `--multicore_nr_of_cores=N` (N > 1) in the driver options,
  configuring fails with `kDcFatalError`, "failed to configure debugger
  driver" ("Unknown exception in driver (SD2)"), unless CSpyServer2 was also
  started with that argument. *Handled:* in managed mode `configure()` starts
  CSpyServer2 with the configuration's core count. In standalone mode the
  configure error says what is missing.
- **A crashed CSpyServer2 takes the session with it.** *Handled:* in managed
  mode it is replaced on the next call, and calls that needed the old session
  raise `SessionError` with its last output, rather than failing against a
  process that has no session.
- **Some backends require a registered `debugger.eventhandler`** before
  configure/start succeed. *Handled:* registered automatically.
- **The target's stdin reads ask the frontend for input** through
  `libsupport` (`requestInputBinary`, one byte at a time for `getchar`). An
  empty answer is end-of-file to the program. *Handled:* like a console (and
  like the IDE and the VS Code extension), the read waits until
  `terminal.send()` queues input, however long that takes; the backend does
  not time it out. The target can be halted meanwhile. Ending the session, or
  `terminal.cancel_input()`, answers it with end-of-file.

## Services

- **CSpyServer2 hosts only the debugger services.** ProjectManager and
  OptionsService need IarServiceLauncher or iaride; see
  [ide-services.md](ide-services.md).
- **Stale registrations in a shared registry.** A CSpyServer2 that joined the
  launcher's registry leaves its services registered when it exits.
  *Handled:* entries with unreachable endpoints are removed before a new
  CSpyServer2 joins.
- **A `frontend` service is expected by some calls.** Without an IDE
  frontend, `ContextManager.getStack`/`getContextInfo`, source lookup,
  disassembly at the current location, and `stepOver` with an explicit
  argument fail with `ServiceException: No such service,
  serviceName=frontend`. That service (`frontend.thrift`) is the IDE's UI:
  message boxes and file dialogs. *Handled:* configure/start registers a
  headless stand-in (`client.frontend`) unless a reachable frontend is
  registered already; it answers prompts by declining and records them
  (see the guide). With the example firmware (EWARM 10.10, CXARM 9.70),
  getting the stack makes the backend call `resolveAliasForFile` for the
  debug info's Windows build path, with an empty suggestion.
- **Registry files.** CSpyServer2 and IarServiceLauncher write
  `CSpyServer2-ServiceRegistry.txt` into their working directory, which fails
  in a read-only installation. *Handled:* managed processes run in a private
  temporary directory.
- **`CRunDisplay.updateAll` carries no data.** `client.crun_messages` clears
  that namespace's stored messages and rebuilds them from the `itemAdded`
  pushes that follow, so it can hold fewer messages than the backend's list
  until they arrive.
- **`CodeCoverage` is per session and optional.** CSpyServer2 registers
  `codecoverage` after the program is loaded, and only when the driver
  supports code coverage. `getXMLData` returns `""` until
  `initializeMetaData` has run. *Handled:* `client.coverage.xml()`
  initializes first.
- **`CodeCoverage.enable(true)` returns false when it switches coverage on**
  from off, yet coverage is on afterwards and counts executions (seen on the
  EWARM simulator). *Handled:* `client.coverage.enable()`/`disable()` check
  `isEnabled` instead. The on/off state is saved in the session's `.dnx`
  settings, so later sessions of the same program start with it.
- **Coverage counts mean different things per level.** Program, module and
  function `execCount`/`totalCount` count steps, `execCount` being the steps
  executed fully; a step's own counts are of the machine-code units it is
  made of, so a step can be partly executed (seen on the EWARM simulator
  under iaride: 96 + 9 partial + 17 unexecuted steps of 122). Newer backends
  throw from `getXMLData` before `initializeMetaData` instead of returning
  `""`. Under iaride, the program `<name>` can be the IDE's current project
  rather than the debugged one. The XML writes names and file paths
  unescaped. *Handled:* `parse_report` escapes a bare `&` before parsing.

## Values and formats

- **Values are text, digit-grouped, and formatted per type**:
  `eval("x", format="Hex").value` gives `cafe'babe` (no `0x` unless
  `prefix=True`), a pointer shows as `g_phase (2000'0054)` and a `char` as
  `A`. *Handled:* `eval_int()` asks for decimal and parses that.
- **Register group names differ per target.** `registers()` falls back to
  the first group when the requested one (default `CPU Registers (ABI)`) does
  not exist; `available_groups` lists them.
- **Created breakpoints report `accessType` 0.** A code breakpoint set with
  `AccessType.FETCH` (1) reads back as `accessType=0`, which is not a
  `shared.AccessType` value. Pass 1-4 when creating; do not branch on the
  value read back.
- **`removeBreakpoint` reports failure by returning false**, not by
  raising. *Handled:* `breakpoints.clear()` raises for the ones it could not
  remove; `remove()` returns the flag.
- **Breakpoint categories are translated**, e.g. `STD_CODE` becomes
  `STD_CODE2`. Emulator drivers have been seen rejecting the default
  categories, which leaves breakpoints effectively simulator-only there.
  Explicit category ids outside the backend's translation map are dropped,
  so `setBreakpointOnUleWithCategory` cannot set `EMUL_CODE` either.
  *Handled:* `add_source`/`add_code`/`add_data`/`add_log` set breakpoints
  from a descriptor with the driver's category, as the VS Code extension
  does. `run_to(ule)` is an alternative for "stop at X".
- **The cycle counter** has been seen returning a negative, 32-bit truncated
  value on hardware.

## Transport

- Everything is loopback TCP (`-sockets`); the Python Thrift runtime cannot use
  Windows named pipes. Connection resets (`WinError 10054`) and refused
  connections during or after configure/start usually mean the backend process
  died. `exc.diagnostics` / `backend_diagnostics` show its last output, and a
  managed backend is restarted on the next call.
- Flash loading and license failures (`kDcLicenseViolation`; check
  `IAR_LMS_BEARER_TOKEN`) surface as `BackendError` from configure or start.

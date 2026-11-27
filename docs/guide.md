# Usage guide

> **Experimental.** The `iar_cspy` package is experimental. IAR makes no
> guarantees about its stability: it may change incompatibly, or be removed,
> in any release and without notice.

`iar_cspy` scripts the IAR C-SPY debugger. This guide shows the model and a
set of recipes; the [README](../README.md) has the reference
overview, and every class and method has a docstring (`help(client.debugger)`).

If you are an AI agent with the [MCP server](https://github.com/iarsystems/cspy-mcp)
available: use a script like the ones below when a task needs loops,
conditions or many steps. The objects mirror the MCP tools (`debugger_go_and_wait_for_core_state` is
`client.debugger.go_and_wait`, `breakpoints_set_on_ule` is
`client.breakpoints.add`, and so on).

Install it with

```sh
pip install "iar-cspy @ git+https://github.com/iarsystems/cspy-py"
```

## The model

- A **backend** is the set of IAR processes hosting the services:
  CSpyServer2 for debugging, IarServiceLauncher for projects and options. A
  managed backend (`iar_cspy.launch(iar_path)`) is started and restarted for
  you. A standalone one (`iar_cspy.connect(...)`) is someone else's, usually
  found through remote-control discovery rather than a port you already know
  — see [Attach without knowing the port](#attach-without-knowing-the-port)
  below. [Backend modes](../README.md#backend-modes) has the details.
- A **client** is your connection to it. Everything hangs off the client, and
  closing it stops a managed backend.
- A **session** is one debug session: configure (from a launch
  configuration), start, and finally stop. CSpyServer2 supports one session
  per process, so with a managed backend each session gets a fresh process.
  That is why `client.debugger.session(...)` is a context manager. The
  methods that talk to a session (run control, `eval`, registers,
  breakpoints, memory, the stack) raise `SessionError` without one.
- Calls return the backend's own data structures (thriftpy2 structs with
  attribute access). `iar_cspy.to_plain(x)` turns any of them into
  dicts/lists, handy for printing or JSON.

```python
import iar_cspy as cspy

client = cspy.launch("/opt/iar/ewarm")            # nothing starts until first use
try:
    with client.debugger.session("launch.json") as dbg:
        ...
finally:
    client.close()
```

`launch()` takes any `Config` field as a keyword, e.g.
`cspy.launch("/opt/iar/ewarm", host_ide_services=False, timeout_ms=30000)`;
the rest comes from the environment variables the MCP server uses (see
[`.env.example`](../.env.example)), so `cspy.launch()` alone works with
`IAR_INSTALL_PATH` set. `cspy.Client(cspy.Config.from_env())` also honours
`THRIFT_CSPYSERVER_MODE`, and like `launch()` stops the processes it started
when closed.

`session()` runs to the launch configuration's `stopOnSymbol` and raises
`SessionError` when the target does not get there, so the body never starts
from an unexpected place; `session(launch, require_stop_on_symbol=False)`
lets it through, and `dbg.last_start` tells what happened.

## Recipes

### Run to a function and look around

```python
with client.debugger.session("launch.json") as dbg:
    client.breakpoints.add("parse_header")
    dbg.go_and_wait(timeout=10)

    print("PC", hex(dbg.registers()["PC"].value))
    for name in client.context.visible_symbols().all:
        print(name, "=", dbg.eval(name).value)       # the value as C-SPY shows it
    print("len =", dbg.eval_int("len"))              # as a Python int

    info = client.context.info()
    for frame in client.context.stack(0, 10):
        print(" ", frame.functionName)
```

The call stack, context info, source lookup and disassembly make the backend
call back into the IDE's `frontend` service. Without an IDE, the package
hosts a headless one; see [Prompts from the backend](#prompts-from-the-backend).

### Capture state on a fault

```python
with client.debugger.session("launch.json") as dbg:
    client.breakpoints.add("HardFault_Handler")
    try:
        dbg.go_and_wait(timeout=60)
    except cspy.WaitTimeout:
        print("no fault within a minute")
    else:
        regs = dbg.registers("CPU Registers")
        print({r.name: hex(r.value) for r in regs.registers if r.value is not None})
        sp = regs["R13_main"].value
        print("stack:", client.memory.read(sp, 64).hex(" ", 4))
```

### Step through a function

```python
with client.debugger.session("launch.json") as dbg:
    with client.breakpoints.temporary("parse_header"):   # removed after the block
        dbg.go_and_wait(timeout=10)
    for _ in range(5):
        dbg.step_over()                                  # waits until it has stopped
        print(hex(dbg.registers()["PC"].value), dbg.eval_int("offset"))
    print(client.memory.read(dbg.eval("header"), 8).hex())   # a variable's memory
```

### Watch a variable

```python
from iar_cspy import AccessType

with client.debugger.session("launch.json") as dbg:
    client.breakpoints.add_data("g_state", AccessType.WRITE)   # data watchpoint
    for _ in range(5):
        dbg.go_and_wait(timeout=10)
        print("g_state =", dbg.eval("g_state", format="Hex").value,
              "at PC", hex(dbg.registers()["PC"].value))
```

### Breakpoints of a given kind

`add_source`, `add_code`, `add_data` and `add_log` build the location
expression and pick the breakpoint category the session's driver uses
(`STD_CODE2` on the simulator, `EMUL_CODE` on I-jet, J-Link, ST-LINK, ...),
as the IDE does:

```python
from iar_cspy import AccessType, CodeBreakpointMode

bps = client.breakpoints
bps.add_source("/abs/path/main.c", 82)                     # a source line
bps.add_code("parse_header", CodeBreakpointMode.HARDWARE)  # a function, or an address (int)
bps.add_data("g_state", AccessType.WRITE)                  # default: READ_WRITE
bps.add_log("phase_step", "phase = {g_phase}")             # logs, and goes on running
print(bps.modes())                                         # the modes the driver supports
```

The source path must be the one in the debug information. After
`debugger.attach()` the driver is unknown: name it with
`bps.use_driver("I-jet")` for modes other than the default.

### Run until the program prints something

```python
with client.debugger.session("launch.json") as dbg:
    dbg.go()
    if not client.terminal.wait_for_text("self-test passed", timeout=30):
        dbg.halt()
        raise SystemExit(client.terminal.text)
```

`client.terminal.send("input\n")` feeds the program's stdin, and
`wait_for_exit()` waits for a program that calls `exit()`. A stdin read waits
for input as it would at a console, so the input can also be sent once the
program asks for it:

```python
dbg.go()
assert client.terminal.wait_for_input_request(timeout=10)
client.terminal.send("42\n")
```

### Build and debug an Embedded Workbench project

```python
client.project.load("/abs/path/app.eww")
build = client.project.build()                   # current project and configuration
if not build.succeeded:
    raise SystemExit("\n".join(build.tail(40)))

result = client.project.start_debugging(build=False)   # uses the project's own launch configuration
try:
    ...
finally:
    client.debugger.stop_session()
```

Project and option calls need the IDE services, which a managed backend from a
full IAR installation provides; see [ide-services.md](ide-services.md).

### Read the IDE's logs

`client.logs` holds what the IDE logged since the client started listening,
with severities and source positions. Each log is a category with the IDE's
id: `Log_Build`, `Log_Debug`, `Log_Tool_Output`, `Log_Find_in_Files`, ...
`cspy.LogCategory` has constants for them (`LogCategory.BUILD`, ...).

```python
from iar_cspy import LogCategory

mark = client.logs.mark()
client.project.build()
for entry in client.logs.problems(LogCategory.BUILD, after=mark):   # warnings and errors, with their detail lines
    print(f"{entry.path}:{entry.line}: {entry.severity.name}: {entry.text}")

print(client.logs.text(LogCategory.BUILD, session="current"))       # the last build, as the Build window shows it
```

Without filters or a `limit`, you get everything stored (the newest 5000
entries of each category):

```python
all_entries = client.logs.entries()                  # every category, oldest first
build_log = client.logs.entries(LogCategory.BUILD)   # one category
```

Long logs, or reads that must stay small (an AI agent's context, say), go
in pages. Page bounds are `seq` positions, not offsets,
so they stay valid while the log grows and old entries are dropped:

```python
page = client.logs.page(LogCategory.DEBUG, match="flash", limit=50)  # the newest 50 matching
while page.before:                                             # older matching entries remain
    page = client.logs.page(LogCategory.DEBUG, match="flash", before=page.first_seq, limit=50)
```

Past entries are not replayed by the IDE, so the client starts listening as
early as it can: before its first project or options call, and on
configure/start (`client.logs.ensure_registered()` does it by hand). The logs
come from the IDE platform's log forwarder: a Thrift-enabled iaride runs one
while remote control is on, and a managed backend loads one into its
IarServiceLauncher when the installation ships it. CSpyServer2 alone has none.

The debugger's own log is there too, as category `CSpy_Debug`
(`LogCategory.DEBUGGER`): the log events CSpyServer2 posts to this
client, so it fills whenever this client receives the debug events, a managed
backend included, where the IDE's `Log_Debug` does not exist. Each
`debugger.configure()` starts a new session of it. With an IDE running the
session, `Log_Debug` has the same lines and `CSpy_Debug` may have none.

### Attach to an IDE's session

```python
client = cspy.connect(51926)              # the port iaride reports for its service registry
client.debugger.attach()                  # adopt the session the IDE started
print(client.debugger.version(), client.debugger.core_state())
print(client.breakpoints.all())           # the IDE's session: do not stop it from here
```

`attach()` checks that the target is online and then lets session calls
through without configuring or starting anything. Waits fall back to polling
the core state, because the IDE receives the debug events.

### Attach without knowing the port

Without a port (or `registry_uri=`), `cspy.connect()` auto-discovers the
registry itself, by reading the `*.remote` files a running IDE writes (default
`~/.iar/auto_discovery/*.remote`, or the Windows equivalent) — usually there's
exactly one IDE session to find:

```python
client = cspy.connect()                           # tries every live, discovered registry
client = cspy.connect(workspace="/path/to/project.eww")  # narrowed to IDEs running it
client.debugger.attach()
```

Pass `auto_discovery_enabled=False` to opt out and fall back to the plain
direct debugger endpoint (`host`/`port`) instead.

### Waiting for a backend that isn't up yet

A discovered (or explicitly configured) registry might not be reachable yet —
the IDE is still starting. By default that surfaces as a
`cspy.NotConnectedError` on first use (`client.debugger.attach()`, any RPC),
same as a plain misconfiguration would. To wait instead, pass
`discovery_timeout` — distinct from `timeout_ms`, the per-RPC connection
timeout once a registry *is* known:

```python
client = cspy.connect(discovery_timeout=30)   # blocks up to 30s for a live registry to appear
client.debugger.attach()
```

If the backend you're attached to later disappears (the IDE closes), the next
RPC raises `BackendUnavailableError` (a `NotConnectedError`; its `kind` and
`hint` say what to do, see [connecting.md](connecting.md#when-the-registry-is-missing-or-gone)),
and the call after that looks for a replacement automatically — nothing to do
on the caller's part.

### Code coverage

```python
with client.debugger.session("launch.json") as dbg:
    client.coverage.enable()          # the setting is saved with the session's settings
    dbg.go_and_wait(timeout=10)
    report = client.coverage.xml()    # the backend's <cpMetaDataInfo> XML, unparsed
    parsed = client.coverage.report() # the same, as a CoverageReport (modules/functions/steps)
    client.coverage.reset()           # start counting again from zero
```

The XML lists the program, its modules, their functions and each function's
steps, each with `execCount`/`totalCount` and a `<sourceLoc>`. `xml()`
initializes the coverage data on first use and refreshes it after that.
Program, module and function counts are of steps executed fully; a step's
own counts are of its machine-code units, so `0 < exec_count < total_count`
means a partly executed step (a branch taken one way only).
Without coverage support in the driver, the calls raise a `CSpyError` saying
so.

### Anything not wrapped

```python
zones = client.raw("debugger").getAllZones()
cycles = client.raw("debugger").getCyclesPerSecond()
```

`client.methods("debugger")` lists the RPCs. Arguments can be given
JSON-shaped (dicts for structs, enum names as strings); they are converted to
the IDL types.

## Errors and retries

```python
try:
    client.debugger.configure_and_start("launch.json")
except cspy.CSpyError as exc:
    info = client.classify_error(exc)            # {"code": ..., "retryable": ..., ...}
    if info["retryable"]:
        client.debugger.cleanup()
        client.debugger.configure_and_start("launch.json")
    else:
        raise
```

`BackendError.info` holds the debugger's result code (`kDcError`,
`kDcLicenseViolation`, ...), also for errors the package re-raised with more
context, such as a failed configure or a rejected breakpoint location. `exc.diagnostics` has the managed processes' last
output when the failure looks like a crash. Backend behavior worth knowing
about is collected in [backend-notes.md](backend-notes.md).

`BusyError` means ProjectManager refused a mutating call (`build()`,
`load()`, ...) because the IDE is occupied — a modal dialog, build, or
analysis in progress. It is always retryable; `.info.description` says why:

```python
import time

try:
    client.project.build()
except cspy.BusyError as exc:
    time.sleep(1)
    client.project.build()
```

## Prompts from the backend

The backend asks the IDE's UI (the `frontend` service) for message boxes,
file dialogs, progress bars and source paths. When no IDE has registered one,
configure/start registers `client.frontend`, a headless stand-in that
answers for the user, declining what it can:

| Prompt | Answered with |
|---|---|
| message box | Ok if that is the only button, else Cancel/No |
| file, save and directory dialogs | cancelled (no path) |
| element selection, generic dialog | cancelled |
| source alias (`resolveAliasForFile`) | the backend's suggested file, else the original name |

Every prompt is recorded, with how it was answered, and so are notices
such as asynchronous messages and "show this source location" requests:

```python
for prompt in client.frontend.recent(clear=True):
    print(prompt.summary())    # message_box: 'Flash / Erase?' -> 'no' (default)
```

To answer differently, add rules (a regex on the message or title; the most
recent match wins), or a handler that sees every prompt first and returns
None to fall through:

```python
client.frontend.answer(r"Erase", "yes")                                   # message boxes
client.frontend.answer(r"main\.c", "/src/main.c", kind="file_dialog")
client.frontend.answer(r".", "/src/app.c", kind="alias")

def map_build_paths(prompt):                    # Windows build paths -> this checkout
    if prompt.kind == "alias":
        return "/src/" + prompt.details["file"].replace("\\", "/").rsplit("/", 1)[-1]
    return None                                 # everything else: rules, then defaults

client.frontend.handler = map_build_paths
```

A declined prompt is often why a call fails, so an error raised by an RPC
carries the prompts and messages of that call: `exc.prompts`, a list in its
message, and `frontend_prompts` in `classify()`. When another frontend (a
Thrift-enabled `iaride`) is registered, it is left alone, the IDE's user
answers, and `client.frontend.hosting` is False. `THRIFT_AUTO_FRONTEND=0`
(`Config.auto_frontend`) never hosts it, leaving the backend without one.

## Tests

The pytest plugin comes with the package: pytest loads it wherever
`iar-cspy` is installed (install `iar-cspy[test]` to get pytest along). Each
test gets a started session stopped at `stopOnSymbol`, with the terminal
output and event buffer cleared, and tests are skipped when no backend is
configured:

```python
# conftest.py
from pathlib import Path

import pytest
from iar_cspy import LaunchConfig


@pytest.fixture
def cspy_launch():
    return LaunchConfig.from_file(Path(__file__).parent / "launch.json")
```

```python
# test_protocol.py
import pytest


@pytest.mark.live                      # registered by the plugin
def test_handshake(cspy_session):
    cspy_session.client.breakpoints.add("on_handshake_done")
    cspy_session.go_and_wait(timeout=5)
    assert cspy_session.eval("g_link_state").value == "LINK_UP"
```

```sh
pytest --cspy-iar-path=/opt/iar/ewarm             # or --cspy-registry=PORT for a running backend
```

For code that uses the package, `iar_cspy.testing.fake_client()` returns a client
whose RPCs you script, and no backend is needed. Scripted exceptions are
converted as real ones are, `rpc.struct()` builds a method's return struct,
and `rpc.sequence()` answers successive calls in turn:

```python
from iar_cspy import BackendError
from iar_cspy.testing import cspy_exception, fake_client

client, rpc = fake_client(started=True)
rpc.on("debugger", "go", cspy_exception(code=8, method="DkGo"))
try:
    client.debugger.go()
except BackendError as exc:
    assert client.classify_error(exc)["code"] == "CSPY_KDCLICENSEVIOLATION"
```

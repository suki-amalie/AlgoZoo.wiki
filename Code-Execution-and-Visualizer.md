# Code Execution and Visualizer

AlgoZoo lets students run their code and step through it line by line. Both features run untrusted code, so it never touches the API server: the server hands it to a self-hosted [Piston](https://github.com/engineer-man/piston) sandbox and reads back the result.

| Feature | What it does | Endpoint | Languages |
| --- | --- | --- | --- |
| **Run Code** | Runs the code once and shows stdout, stderr and the exit code | `POST /api/execution/run` | Any language with an installed Piston runtime (the editor offers Python, JavaScript, Java, C++, TypeScript) |
| **Visualize** | Replays the run step by step as call frames and heap objects | `POST /api/execution/trace` | **Python, JavaScript, C++** |

Both endpoints require a logged-in user.

## How it fits together

```mermaid
flowchart LR
    UI["Student workspace<br/>Run / Visualize"] -->|"code, language"| API["Express API<br/>executionController"]
    API -->|"Run: code as-is<br/>Trace: code wrapped in a harness"| PIS["Piston sandbox"]
    PIS -->|"stdout, stderr, exit code"| API
    API -->|"Trace: parse JSON from stdout"| UI
    UI --> VIZ["TraceVisualizer<br/>frames, heap, arrows"]
```

## 1. Setting up Piston

Run Code and Visualize need a Piston instance and the runtimes for each language you want to support. `PISTON_API_URL` in `server/.env` must point at it (see [[Getting Started]]).

```bash
docker compose -f server/piston/docker-compose.yml up -d --build
```

`--build` matters: `server/piston/Dockerfile` extends the upstream Piston image and installs **gdb**, which the C++ visualizer needs. Piston runs with `privileged: true` (it needs it for its own isolation), listens on port 2000 and keeps installed runtimes in `server/piston/piston_data/` (git-ignored).

**Install runtimes** with the Piston API. Run one call per language:

```bash
# see what can be installed
curl http://localhost:2000/api/v2/packages

# install one (example: Python)
curl -X POST http://localhost:2000/api/v2/packages \
  -H "Content-Type: application/json" \
  -d '{"language":"python","version":"3.12.0"}'

# see what is installed right now
curl http://localhost:2000/api/v2/runtimes
```

For the three visualizable languages you need Python, Node.js (Piston's JavaScript runtime) and GCC (which provides `c++`). Use the `packages` list to pick the exact package names and versions available on your instance.

> **Security:** Piston is a code-execution service. Do not expose port 2000 to the internet. Only the API server should be able to reach it.

### Piston limits we raise, and why

`docker-compose.yml` sets these environment variables. The comments in that file explain each one in detail; the short version:

| Variable | Value | Why |
| --- | --- | --- |
| `PISTON_OUTPUT_MAX_SIZE` | 8388608 (8 MB) | The default is 1024 bytes per stdio buffer. A trace is printed as one JSON blob, so anything beyond a few statements exceeded it and Piston killed the sandbox. That showed up as a confusing `Sandbox keeper received fatal signal 6` |
| `PISTON_RUN_TIMEOUT` | 15000 (ms) | Default is 3000. The C++ tracer makes many gdb round trips per traced step, which is much slower than native execution |
| `PISTON_RUN_CPU_TIME` | 15000 (ms) | A separate limit from the timeout, and raising one does not raise the other. gdb-driven traces are CPU heavy and were killed at the 3000 ms default |
| `PISTON_MAX_PROCESS_COUNT` | 128 | The C++ tracer needs at least three live processes at once (the driver, gdb and the program being debugged) |

## 2. The API

### Run Code: `POST /api/execution/run`

```json
{ "language": "Python", "code": "print(1 + 2)", "stdin": "" }
```

`language` and `code` are required; `stdin` is optional. Language names are case-insensitive and mapped to Piston runtimes in `server/src/utils/piston.js` (`js` to javascript, `cpp` to c++, and so on). The response is:

```json
{
  "status": "success",
  "data": {
    "language": "python", "version": "3.12.0",
    "stdout": "3\n", "stderr": "", "output": "3\n",
    "exitCode": 0, "signal": null,
    "compile": null
  }
}
```

`compile` is filled in (stdout, stderr, exitCode) for compiled languages such as C++ and Java.

### Visualize: `POST /api/execution/trace`

```json
{ "language": "JavaScript", "code": "let x = 1;\nx += 2;", "stdin": "" }
```

If `language` is missing it defaults to Python. The response `data` is the trace described in [The trace format](#3-the-trace-format).

### Validation and errors

- Code longer than **20,000 characters** or stdin longer than **5,000 characters** returns `400`.
- Tracing an unsupported language returns `400` ("Visualization is not supported for ...").
- Anything that goes wrong talking to Piston, such as an unsupported language or a crash, returns `502` with a message.
- For traces, `502 Tracer failed to run` means the harness exited non-zero with no output, and `502 Unable to parse trace output` means its stdout was not valid JSON. Both include a `detail` field to debug with.

## 3. The trace format

All three tracers produce the same JSON, so the client has one visualizer for every language. The TypeScript types are in `client/src/types/execution.ts`.

```json
{
  "steps": [
    {
      "line": 2,
      "event": "line",
      "frames": [
        { "fn": "<module>", "line": 2,
          "vars": [["x", { "kind": "value", "value": 1 }],
                   ["nums", { "kind": "ref", "id": "140234" }]] }
      ],
      "heap": {
        "140234": { "type": "list",
                    "items": [{ "kind": "value", "value": 4 }, { "kind": "value", "value": 1 }] }
      }
    }
  ],
  "stdout": "3\n",
  "truncated": false,
  "error": null
}
```

- **step**: one entry per executed line (`event` is `line`, `call` or `return`). `frames` is the whole call stack, outermost first, and `heap` is every object reachable from those frames, **re-serialized from scratch on every step**. Rebuilding it each time means a reused memory address can never be mistaken for a different object from an earlier step.
- **value kinds**: `value` (a primitive; also labels such as `<function>`, `<class>`, `Infinity`, `<heap limit reached>`), `ref` (a pointer to a heap entry), `undefined` (JavaScript) and `uninitialized` (C++, a variable declared but not yet assigned).
- **heap entry shapes**: `list`, `tuple` or `set` with `items`; `dict` with key/value pairs; an object with `fields` where `type` is the class name; or a `repr` fallback.
- **truncated**: `true` when the trace was cut short by a step, depth or size limit.
- **error**: `{ type, message, line }` when the program raised an exception or failed to compile. Steps recorded before the error are still returned, so the student can see how it got there.

## 4. How each tracer works

The server builds a **harness**: a complete program that contains the student's code (base64-encoded) plus the tracing logic. Piston runs it as a normal one-shot program and the harness prints the trace JSON to stdout. Piston only supports one compile-and-run pass per submission, which is why the tracer has to live inside the program instead of controlling it from outside.

| | Python | JavaScript | C++ |
| --- | --- | --- | --- |
| **File** | `utils/pythonTracer.js` | `utils/jsTracer.js` | `utils/cppTracer.js` |
| **Technique** | `sys.settrace` hook | Source-to-source instrumentation | gdb driven over its Machine Interface (MI) |
| **Step cap** | 500 | 500 | 300 |

**Python.** The harness compiles the student code as `<student>` and runs it with `sys.settrace`. On every line, call and return in that file it snapshots the stack and the reachable objects. Functions, classes and modules are shown as plain labels instead of empty heap boxes. `inf`, `-inf` and `nan` are turned into labels because bare `Infinity` is not valid JSON for the browser. Output is captured with a `StringIO`.

**JavaScript.** There is no built-in trace hook, so the server parses the code with [acorn](https://github.com/acornjs/acorn) (a server dependency, this parsing happens outside Piston), inserts small `__step__`, `__declare__`, `__enter__` and `__exit__` calls between statements, and sends Piston the instrumented plain JavaScript. Each declaration registers a getter, so a variable only appears once its declaration has run, like Python. `console.log` is captured. Maps become `dict`, Sets become `set`, arrays become `list`, and other objects show their constructor name.

**C++.** C++ has no runtime type introspection, so a generic serializer is impossible. Instead the harness is itself a C++ program that compiles the student code with `g++ -g -std=c++17`, starts **gdb** with `--interpreter=mi2`, steps line by line and reads locals from gdb's structured output. It also:

- Keeps only frames from the student's own file, so libc startup frames never appear.
- Uses gdb `skip` patterns to fast-forward through STL headers. Without them, a few `unordered_map` operations in a loop reliably time out.
- Detects declaration lines with a textual scan so a variable shows as `uninitialized` until its declaration line has run, instead of showing stack garbage.
- Redirects the program's own stdout to a file so it does not mix with gdb's protocol output, and force-kills gdb on exit so Piston is not left waiting.
- Returns compile failures as an error of type `CompileError` with the first line number found in the compiler output.

The student's file must be a complete program with a `main` function.

## 5. The visualizer in the browser

In `ProblemWorkspace.tsx` a student presses **Run** first. **Visualize** is only enabled when the current code and language match the last successful run and the language is one of Python, JavaScript or C++. Otherwise the button explains why it is disabled. Visualize then calls `/api/execution/trace`.

`client/src/components/problem/TraceVisualizer.tsx` renders the result:

- Code panel with the current line highlighted, next to a **Memory** diagram (call frames on the left, heap objects in a grid, arrows for references).
- Previous, next and play/pause controls (playback advances every 700 ms) and a step counter.
- Each heap object keeps the same grid position once it first appears, so boxes do not jump around between steps.
- Long variable names and values are shortened; a box shows up to five rows.
- An **Expand** button opens the memory diagram full screen (Escape closes it).
- Values are formatted per language (`None`, `True` in Python versus `null`, `true` in JavaScript).
- Banners appear when a trace was cut short or the program raised an error, and the program's own output is shown below.

## 6. Limits at a glance

| Limit | Value | Where |
| --- | --- | --- |
| Code length | 20,000 characters | API |
| stdin length | 5,000 characters | API |
| Trace steps | 500 (Python, JavaScript), 300 (C++) | Tracers |
| Call depth | 60 frames | Tracers |
| Heap objects per step | 150 | Tracers |
| Items shown per container | 200 | Tracers |
| String length | 300 characters (then `...`) | Tracers |
| Captured program output | 20,000 characters | Tracers |
| Piston output, wall time, CPU time, processes | 8 MB, 15 s, 15 s, 128 | `docker-compose.yml` |

Hitting a tracer limit sets `truncated: true`. The steps recorded so far are still shown.

## 7. Known limitations

- **All languages:** single-threaded programs only. The visualizer shows what the tracer records, not every machine-level detail.
- **JavaScript:** no `async`/`await`, Promises, generators or timers. Arrow functions with an expression body are treated as a single call and not stepped into. `var` behaves like `let` (visible once its line runs, not truly hoisted).
- **C++:** only **pointer** variables are expanded into heap boxes and arrows, which covers linked lists and trees. STL containers and structs held by value appear as gdb's pretty-printed text. Detecting declaration lines is a best-effort text scan, not a full C++ parser, so an unusual declaration can show a raw value.
- **Python:** only code in the student file is traced, not library internals.

## 8. Testing the tracers

```bash
cd server
PISTON_API_URL=http://localhost:2000/api/v2 node scripts/validate-tracer.js
```

`scripts/validate-tracer.js` builds a harness for each test case, runs it through Piston, parses the trace and checks specific facts. For example, that bubble sort visibly changes the array across steps, that recursion produces nested frames, that a linked list produces heap objects, and that `float("inf")` is sanitised. It covers Python (11 cases), JavaScript (`js-*`) and C++ (`cpp-*`, including a compile error). Raw and parsed output is written to `server/scripts/tracer-validation-output/` (git-ignored) so you can inspect it.

The script needs the Python, JavaScript and C++ runtimes installed in Piston. A GitHub Actions workflow (`validate-tracer.yml`) runs it on demand (manual trigger only). It currently installs only the Python runtime, so add install steps for the others if you want CI to cover them.

## 9. Adding a new visualizer language

1. Write `server/src/utils/<lang>Tracer.js` exporting `buildTraceHarness(code)`. It must produce a program whose stdout is a single JSON object in the format from section 3, and it should respect the same limits.
2. Register it in `TRACE_BUILDERS` in `executionController.js` (key is the lowercased language name, plus the Piston language).
3. Make sure the Piston runtime is installed and, if the tracer needs extra tools like gdb, add them to `server/piston/Dockerfile`.
4. Add the language to `VISUALIZABLE_LANGUAGES` in `ProblemWorkspace.tsx`. If its values format differently (like `None` vs `null`), update `formatPrimitive` in `TraceVisualizer.tsx`.
5. Add cases to `validate-tracer.js` (a straight-line, function, recursion, data-structure and error case at minimum).

## 10. Troubleshooting

| Symptom | Likely cause and fix |
| --- | --- |
| Run Code fails immediately, or "Unsupported language" | `PISTON_API_URL` is unset (the server falls back to the public API, which needs a whitelist), Piston is not running, or that language's runtime is not installed. Check `/api/v2/runtimes` |
| `Sandbox keeper received fatal signal 6` or "stdout length exceeded" in Piston's logs | `PISTON_OUTPUT_MAX_SIZE` is still at the 1024-byte default. Recreate the container so the compose settings apply |
| C++ visualize times out or is killed | `PISTON_RUN_TIMEOUT` / `PISTON_RUN_CPU_TIME` too low, or STL-heavy code. Confirm the container was built with `--build` so gdb exists |
| `502 Unable to parse trace output` | The harness printed something other than the JSON blob. Read the `detail` field; the student's code may have crashed the interpreter or written to stdout in an unusual way |
| `502 Tracer failed to run` | Harness exited non-zero with no output. Read `detail` (stderr) |
| Visualize button disabled | The code changed since the last successful Run, the last Run failed, or the language is not supported |
| Trace shows a "truncated" banner | The program exceeded a step, depth or size limit. Try a smaller input |

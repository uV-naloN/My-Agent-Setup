---
name: feature-debug-guide
description: Help the user read and step through an EXISTING feature by running it under a debugger. Finds the feature's lifecycle in the code, adds opt-in debug logs, can set up a VS Code debug session with breakpoints already placed, and gives a breakpoint table in firing order, a manual walk-through to reproduce the flow in the running app, and tips for async/server code. Use whenever the user asks how a feature behaves at runtime, wants to "see it in debug mode", asks for breakpoints, a trace, a lifecycle, "where do I put a breakpoint", "how do I step through X", or wants to understand what happens when they click, switch, send, or reconnect, even if they never say "debug".
---

# Feature debug guide

Turn "how does this feature behave when I use it?" into something the user can watch: a lifecycle trace, a short list of breakpoints, and manual steps in the real app. Reading code is not enough for the user here; they want to see it run.

## Principles

- **Behaviour first.** Describe each step by what the user does and sees ("you click New chat"), then name the code. The user decides on app behaviour; the dictation they use can mishear words, so confirm unusual terms.
- **Few breakpoints.** Ten at most, each on a line that is a real event in the lifecycle. If the user asks for "just the entry", give one.
- **Verify before you cite.** Every `file:line` must come from a fresh `grep -n` or Read. Line numbers drift after edits.
- **Read-mostly.** Debug log lines are the only code change, and only after the user asks for a trace. Never change behaviour. Do not commit.
- Omit automatic Codex attribution.

## Steps

### 1. Find the lifecycle

Read the feature's entry points and trace one full run: start, every state change, every hand-off (socket, task, timer, queue), and every end (success, failure, stop, timeout). Write it as a short ordered list of events before choosing breakpoints. Note which events happen in a different task or after the user has left.

### 2. Check how to run it

Read the project's launch config (`.vscode/launch.json`, `pyproject.toml`, `package.json`, README) and the app entry point. Reuse the existing launch config; do not invent one. Check the existing logging setup and whether a debug flag exists.

Then pick **how the user will debug**. If the user does not say, offer these and recommend the first that fits:

- **VS Code debugger** (default when `code` is installed and the user says "in VS Code", "let me see", or wants to watch it stop on a line). See _Option: VS Code_ below.
- **Browser DevTools** (frontend code, no VS Code): breakpoints in Sources, logpoints for hot paths.
- **Debug logs** (server or async code that cannot be paused): the trace in step 3.
- **Drive it yourself** (the user wants evidence, not a session): run the real app with the browser tools, count calls by patching one function in the page, and report what you saw. Say plainly that this is not a debugger run.

These can be combined. The VS Code option is the one where the user watches live, so set it up for them, do not just describe it.

### 3. Add a trace (only if asked, or if no logging exists)

- Use `logging.getLogger(__name__).debug(...)`, never `print`.
- One line per lifecycle event, with a short id of the object (`session_id[:8]`) so the user can search one chat/order/job in the output.
- Include the state that explains the decision (`replying=%s`, `page attached=%s`).
- Rate-limit anything in a hot loop (first event, then every Nth).
- Add an opt-in switch (for example a `--debug` flag) that raises only the project's own logger level. Default behaviour stays silent.
- Run the existing tests for the area, then run one test with `-s --log-cli-level=DEBUG` and show the trace.

### 4. Write the answer

Use exactly these sections:

0. **Mental model** — first, before any launch or breakpoint. One sentence saying what the feature does, then a small picture of where its data or state lives (a folder tree, a table, or a few arrows), then the moments that matter (usually "first time" and "every start" or "every request") with the branch each one takes and why that piece exists. Link each step to its verified `file:line`. End with a short "how to read it" order (files, then the test that tells the whole story). Plain words, no more than one screen. If the user only asks for the mental model, stop here and offer the breakpoint table.
1. **Launch** — which existing launch config, the URL to open, and the flag for the log lines.
2. **Breakpoints, in the order they fire** — a table: `#`, `[file.py:line](path:line)` with the function name, and what the user sees there (state to inspect). Number the rows so the user can say "row 4".
3. **Manual steps** — if the user says "do it for me", run them yourself with the browser tools and report what you saw per step, and what you could not do (for example a real install). Otherwise numbered, in terms of what the user clicks and types, saying which breakpoints to enable first and what should hit. Include how to shorten waits (a timeout constant, a gated tool) and one Debug Console expression per important breakpoint.
4. **Tips** — always cover: async/server code freezes every request while paused, so offer **logpoints** (with a ready expression); `justMyCode`; blocking entry points (a server's `main()` runs once, so the useful breakpoint is the per-request/per-connection function); how to filter the log by one id.
5. **Trace sample** (if a trace was added) — the real output from the test run, not an invented one.

## Option: VS Code

Use when the user wants to see the code stop. Do it for them; do not hand over a recipe.

1. **Check what exists.** Read `.vscode/launch.json` and `tasks.json`. Reuse a config that already starts the app. Add configs only if none fits, and tell the user the files are new and untracked.
2. **Browser code (TypeScript/React in a bundle):**
   - Add a `type: "chrome"` launch config with `url`, `webRoot`, `sourceMaps: true`.
   - Start the server with a background task in `tasks.json` (`isBackground`, `endsPattern` on the server's "running at" line) and link it with `preLaunchTask`.
   - Also add a twin config **without** `preLaunchTask` for when the server already runs. A second server on the same port fails the task and the debug start.
   - Read an inline source map from the served bundle to see its `sources` paths, then write `sourceMapPathOverrides` to match. js-debug normalises `..` in the URL, so add both `webpack://<scope>/<pkg>/../*` and the shortened `webpack://<scope>/packages/*` forms, plus a `webpack://<scope>/*` fallback.
   - Do **not** set `resolveSourceMapLocations` to exclude `node_modules` for a served bundle; it blocks the inline maps and every breakpoint stays grey. Set it to `null`.
   - **Keep the user inside the feature's own code.** Set `skipFiles` on every config so stepping never lands in libraries, the framework, other packages or the build output: `<node_internals>/**`, `**/node_modules/**`, the build folder, then the repo's other packages, then un-skip the feature's own folder with a `!` entry last (order matters). Add `smartStep: true` for compiled code. Breakpoints and Step Into then walk only the flow code.
   - **Offer the opposite as a second config** (the same one without `skipFiles` and `smartStep`, named "... + step into libraries"), so a user who wants to see inside a library can choose it. Say this in the answer. Do not make them edit JSON.
   - Python equivalent: `justMyCode: true` by default, and a twin with `false`.
   - **Breakpoints that work on first launch but are missed after a page reload** mean js-debug did not finish reading the big inline source map before the startup code ran. Set `timeouts: {"sourceMapMinPause": 30000, "sourceMapCumulativePause": 300000}` on every browser config. Then reload from inside the session and check that a load-time breakpoint still stops.
   - Put breakpoints on the whole data path the user names ("get packages", "after install"), not only the model: the function that sends the request, the line that awaits the reply, the line that parses it, and the signal handler that triggers a re-read. Do not leave breakpoints from earlier work in other files without telling the user.
   - After changing `skipFiles`, restart the session, trigger one event, and check that Step Over/Into lands in the feature's files.
3. **Python or Node code:** use the existing `python`/`node` config. Mind `justMyCode`.
4. **Set the breakpoints for them.** If the debugger tools are available (`mcp__vscode-debugger__*`, load with ToolSearch), call `debug_set_breakpoint` for the 3 to 5 rows of the table that matter most, on lines that are a statement (not a signature or a comment). Check `debug_list_breakpoints`; old ones from earlier work may be there, tell the user. Without those tools, give the table and say to click the gutter.
5. **Start and prove it binds.** `debug_start`, then trigger one real event (`debug_evaluate` can click a button or run an app command in the page) and check `debug_status`. If it stays "Running", the breakpoints are unbound: fix the source-map settings (step 2) and restart the session, not the user's patience.
6. **Leave it paused on a useful line** and tell the user where, what the Locals show, and that F5 resumes. A paused page looks frozen; say so.
7. **Cleanup.** Stop any server you started yourself (by its pid) when the user is done, and say you did.

## Gotchas

- A breakpoint in `main()` of a server only hits at startup; the loop then blocks. Put the entry breakpoint in the per-connection or per-request handler.
- Pausing one task pauses the whole event loop; the browser will look hung.
- Timers (grace periods, timeouts) make "wait 2 minutes" flows slow. Point at the constant, and say to revert it.
- If the flow needs a paid or external service (a real model, an API key), say so and offer the test fakes the project already has instead.
- If a line you cite cannot be verified, say so rather than guess.
- Breakpoints that stay unbound with no error almost always mean a source-map path or `resolveSourceMapLocations` problem. Test with one forced event before telling the user to click.
- `debug_start` on a config with `preLaunchTask` fails if the port is already taken; use the no-task twin.
- Do not claim a debugger run when you only drove the page; say which one you did.

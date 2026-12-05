---
name: pi-delegate
description: Hand coding work to the local llama.cpp model (through pi, in a visible Rex tab) so Claude spends its own tokens on writing the task and reviewing, not on editing. Use whenever the user says "run pi", "have pi do it", "use the local model", "delegate to pi", "offload this", "save tokens on this edit", "give this handoff to pi", or names a model alias (see models.md), even if they do not mention pi or Rex explicitly.
---

# Delegating work to a local model: Claude + Rex + pi + llama.cpp

Claude designs and reviews. Pi (a local llama.cpp model in a visible Rex tab) writes all
the code. The point is to spend pi's tokens, not Claude's, and to see how well the local
model really does: if Claude puts the solution into the task, or quietly patches pi's
mistakes, the user never learns where the model fails and the token saving disappears.
So Claude's work is the goal, the requirements, the interface of what already exists and
a strict check; defects go back to pi (Review loop); and Claude writes or edits project
code itself only when the user says so.

## Workflow

0. **Pick the model.** If the user named one (alias, partial name, "the liquid one"),
   resolve it to a full ID with `models.md`. If they did not, run
   `llama serve --cache-list`: with one cached model, use it and say which; with several,
   ask with AskUserQuestion, one option per model (alias and one-line description from
   `models.md`; the "use for" column says which to recommend). Reuse the answer for the
   session unless the user changes it. A cached model that `models.md` lacks is still
   valid: offer it by its ID and add a row after.
1. **Write the task file** in the scratchpad from `references/task-template.md`: the goal
   and why, what already exists that pi must use (names and signatures, not
   implementations), numbered requirements stated as observable behavior, what must not
   change, and a **check command that prints OK**. Do not write the solution: no code
   bodies, not even for small changes, because pi must write it for the saving and the
   measurement to be real. A small model needs precision, not code, so spend effort where
   it is cheap: exact file paths, the exact names other code expects, example inputs with
   expected outputs, and one requirement per item. Make the check strict: if existing
   behavior must not change, compare against the original (see the template). A check
   that only greps for expected strings lets pi report OK while regressing things.
2. **Snapshot** every file pi may touch (`cp -p f f.orig` in the scratchpad, or rely on
   `git diff` in a repo). Without it you cannot see what pi really changed, or catch
   edits outside the task. Many directories are not git repos.
3. **Run it** (in the project dir) as a Bash call with `run_in_background: true`. Nothing else
   delivers the exit notification:
   - Never end the command with `&`, never wrap it in `( ... &)`, never pipe it into `tail`
     in a foreground call. With `&` the harness only sees the launcher exit, so no notification
     ever arrives for pi, and a foreground call is moved to the background after 600 s with
     the same problem for the wrapper. Redirect inside the command instead
     (`pi-run.sh ... > out.txt 2>&1`) and read `out.txt` when notified.
   - Do not end your turn after launching without a waiting call in flight. If a pi run was
     started the wrong way, start a `run_in_background` Bash that loops
     `while pgrep -f "pi-run.sh.*<task name>" >/dev/null; do sleep 5; done` and then prints
     the output file and runs the task's check; that call is the notification.
   - The exit code of `pi-run.sh` is the signal (table below); read it from the notification,
     not from the screen text.
   ```sh
   ~/.claude/skills/pi-delegate/pi-run.sh [-s SESSION] -m MODEL_ID [-t SECONDS] [-r] [-k] [-n NAME] [-l LOG] /abs/task.md
   ```
   - `-m` takes the full model ID from step 0 (required; no default, no alias handling).
   - `-s` is the Rex session (default: the session of your own pane).
   - Default: a **fresh** pi session for every task. The old tab with the same label
     (`pi-<model name>`, or `pi-<model name>-<NAME>` with `-n`) is closed and a new one opens
     in the current directory, so pi starts with only the task file, no memory of earlier
     work, and the right cwd.
   - Fix rounds (`fix-N.md`) also start a **fresh** session by default: the fix file carries
     what pi needs, and a long context is what makes pi abort. `-r` reuses the running tab so pi
     keeps its context; use it only when the earlier rounds were short and clean, with the same
     `-n`, and only if the previous run used `-k` (see next item); never for an unrelated task.
   - By default the script **closes the pi tab when the run ends** (after saving the log), so a
     finished pi stops holding KV cache on the server and the next run starts clean. `-k` keeps
     the tab open, needed only when the next round will use `-r`.
   - `-n NAME` gives the task its own tab so it can run in parallel with others (see
     "Running tasks in parallel"). Without it, one task per model at a time.
   - `-l` is where pi's full screen and scrollback are saved (default `<task>.log`). The
     script prints only the last 25 lines; read the log when you need to know what pi did.

   The script starts the llama server and loads the model if needed, then waits on pi's
   own reported status (not screen text) and prints pi's last screen. Rex shows the tab
   indicator and a macOS notification when pi finishes (Rex setting: Notifications >
   Program Activity > Show system notifications); do not send your own.

   | Exit | Meaning | What to do |
   |------|---------|------------|
   | 0 | pi reported done | Verify (step 4). Done does not mean correct. |
   | 1 | pi reported error/blocked, or exited | Read the log, then write a fix file with what blocked it. |
   | 2 | timeout (pi was sent Escape) | Read the log. If pi was making progress, rerun with `-r` and a larger `-t`; if it looped, treat as a failed round. |
   | 3 | setup failed (server, model, tab) | Not pi's fault: read the message, fix the environment, rerun. Does not count as a failed round. |
   | 4 | pi stopped with `Operation aborted` (the script saw it at the end of pi's screen) | Failed round: diff against the snapshot to see what landed, then send a smaller fix in a fresh session. |

   Pi can also stop on its own with the last screen showing `Operation aborted` (seen when its
   context passes roughly 40-70% of the window while it is deliberating). The script reports
   this as exit 4 when the message is on pi's last screen; if it is missed, the script may
   still report done. Treat it as a failed round: diff the file against the snapshot to see what
   really landed, because nothing from the report can be trusted, and shrink the next task
   (one method or one edit at a time, numbered steps, no more than about 60 new lines).
4. **Verify yourself**: diff against the snapshot, compile, run the check and the real
   program. Do not trust pi's summary; it often says done after only checking syntax.
5. **If anything is incomplete or wrong, send it back to pi** (Review loop).

## From a handoff prompt

A handoff (a markdown plan written for a capable agent, e.g. "make me a handoff prompt for
another trusted agent") is a plan, not a pi task: it trusts the reader and leaves out the
precision a small model needs. When the user says to hand it to pi:

1. Keep the handoff as the plan (`handoff.md` in the scratchpad, or the artifact if one was
   published). Never send it to pi as is.
2. Split it into `task-N.md` files from `references/task-template.md`: one concern per task,
   no more than about 60 new lines each, ordered by dependency, and mark which tasks can run
   in parallel (different files, no shared build). Fill in what the handoff left to the
   reader's judgment: exact paths, signatures of existing code, examples, a strict check.
   Where the handoff leaves a decision open, decide it and say so in the task's goal; ask
   the user only when the choice changes behavior they care about.
3. Review if the user asked for it (below), then run each task through the Workflow
   (snapshot, run, verify, Review loop). After the last task, check the handoff's own
   acceptance criteria yourself: the tasks passing does not mean the plan is done.

### Review before delegating (opt-in)

Default: no review; launch pi once the tasks are written. Review only when the user asks
("let me review first", "revisemos antes", "quiero ver las tareas", or the handoff itself
says so). Once asked, keep reviewing handoffs for the rest of the session until they say
otherwise.

Review inside Claude Code with AskUserQuestion previews, so the user reads each task in the
side panel without opening files:
- First, if there is more than one task, one question on the split: header `Plan`, options
  "Looks right" (Recommended) and "Change the split", both with a preview of the task list
  (number, title, files, order, parallel groups, model).
- Then one question per task, up to 4 per call (more tasks: more calls, in order). Header
  `Task N`, question "<title>: delegate to pi as written?", options "Delegate as is"
  (Recommended), "Amend", "Skip". Give every option the same `preview`: the task's goal,
  requirements and check (cut the rest if long; put the file's absolute path in the question).
- Act on the answers and the user's notes: notes on "Delegate as is" are applied without
  asking again; "Amend" means apply the notes (or ask what to change if there are none) and
  show that task again; "Skip" drops it, and you say which later tasks depended on it.
- Launch pi only after every task is approved or skipped.

## Running tasks in parallel

The router server handles several pi sessions at once, including two on the same model.
Use at most two at a time: with three on the same model the sessions share one context
window and fail with `Context size has been exceeded`. Give each task its own name:

```sh
# two separate Bash calls, each with run_in_background: true (no trailing &)
pi-run.sh -m ID -n parser  /abs/task-13.md > out13 2>&1
pi-run.sh -m ID -n runner  /abs/task-14.md > out14 2>&1
```

- Run tasks together only when they edit **different files** and need nothing the other
  holds: one `swift build`, `uv run`/`uv sync` (rewrites `uv.lock`), `cargo`, `npm install`
  at a time. The check command inside each task file counts, so keep build-style checks out
  of tasks that run side by side and run them yourself after all finish.
- Name the fix round with the same `-n` (`-r -n parser fix-1.md`). Each running task is a
  separate background call, so you are notified as each one exits.
- Verified on 2026-11-30: two tasks on the same model with `-n` ran at once and both finished;
  a run without `-n` replaced only its own tab; `-r -n` reused the named tab; a bad `-n` exits 3.
- Both tasks share one model's GPU time, so each runs slower than alone: parallel pays off
  for independent tasks, not for splitting one task.
- The script restarts the `llama-server` tab only when the server does not answer three
  times in a row, since that restart kills every running pi. If you see "starting llama
  server" while other tasks run, expect them to need a rerun.

## Review loop

1. List each defect: what you ran, what you expected, the exact output, file/function.
2. Write `fix-N.md` from `references/fix-template.md`: numbered items with symptom,
   expected behavior in words and an acceptance check, what already works (so pi does not
   undo it), and a final command that prints OK only when every item passes. Describe the
   defect, never the fix in code.
3. Run `pi-run.sh ... fix-N.md` (a fresh session; the fix file has all the context) and
   re-verify. Use `-r` only if the previous round ran with `-k` and was short.
4. Escalate detail each round without writing the code: symptom, then expected behavior
   and where it goes wrong, then the item split into smaller requirements with an example
   input and its expected output. After 3 failed rounds, or if pi loops, stop and tell
   the user; offer `qwen-27b` (its full ID, fresh session) or ask whether you should
   patch it yourself.
5. A one-line fix still goes back to pi: put it in the fix file.

## How pi reaches the model (for debugging)

- Pi does not start llama.cpp; it talks to a llama.cpp router server at
  `http://127.0.0.1:9931` (`llama serve --no-models-autoload`). The script starts it in a
  `llama-server` tab if missing.
- With `--no-models-autoload`, pi fails with `400 model is not loaded` until the model is
  loaded: `curl -s -X POST http://127.0.0.1:9931/models/load -H 'Content-Type: application/json' -d '{"model":"<ID>"}'`.
  The script does this and waits for status `loaded`.
- Check the model answers before the first task of a session (a loaded model can still be
  broken): `curl -s -m 60 :9931/v1/chat/completions -H 'Content-Type: application/json'
  -d '{"model":"<ID>","max_tokens":8,"messages":[{"role":"user","content":"hi"}]}'`.
  `500 Compute error` means that model cannot run now: seen with Qwen3.8-27B on this Mac
  while the GPU was busy; unloading and reloading did not fix it and the cause was not
  confirmed. Use the other model, and tell the user instead of retrying.
- `llama serve --cache-list` lists downloaded models; `curl -s :9931/v1/models` shows
  load status. `pi --list-models` only shows models registered in
  `~/.pi/agent/models-store.json`.
- Pi reports its state (working/done/error/blocked) to Rex via the Program Status
  Protocol; read it with `rex block call -s S -b B program_status`. The script snapshots
  that record before sending the task and treats a changed `done`/`error`/`blocked`
  record as the result, so a fast run cannot be missed.

## Gotchas

- `rex send-key` takes one key per call; `rex send` for text. Never send input to your
  own pane.
- Wrapping `rex send-key ...` in a zsh variable breaks word splitting; use a function.
- Task files must use absolute paths. Pi runs in the cwd where `pi-run.sh` was called.
- Pi often reports "done" with only some edits landed. Always run the real program.
- Pi's own tests can pass while testing nothing (mocks that never fire, results passed where a
  callable was expected). After pi writes tests, break the code under test on a scratch copy,
  one behaviour at a time, and require the tests to fail.
- Write check commands with the interpreter that has the project's dependencies (the project's
  venv), not the system `python3`, and never with tools that are absent on this Mac.
- A task file must contain facts about framework APIs pi has to call (names, argument order,
  what an object holds). Pi invents them otherwise.
- Tabs: `pi-run.sh` keeps one tab per label, `pi-<model name>` or `pi-<model name>-<NAME>`
  with `-n`. A fresh run interrupts the pi with that label (Escape), exits it with `/quit`
  (Ctrl+C does not exit pi), and as a last resort closes the tab with `rex block close`.
  It never touches tabs with other labels, so a task you reuse a name for replaces only
  its own. Stray tabs are yours to close with `rex block close <label>`.
- How the task reaches pi: the script types "Read <abs task path> and do every item, then
  run its check"; pi opens the file with its read tool. Task files in the scratchpad are
  temporary, so put the goal, the requirements and absolute paths in them.
- Pi runs with the user's permissions in the cwd and nothing sandboxes it. Keep tasks
  scoped to the project dir, and do not hand it destructive or credential-touching work.
- Untested paths (as of the last edit): exit codes 1 and 2 and the Escape-before-`/quit`
  close. The status polling replaced an event waiter and has had only a syntax check.
  Run one deliberately failing task and one with `-t 5` before relying on them.

# Task file template

Write this in the scratchpad. Pi writes the code, so the task describes WHAT and WHY, never HOW:
the goal, what already exists, observable requirements, what must not change and a strict check.
Pi is a small model, so be literal and precise: number everything, use absolute paths, name
exactly the files, functions and strings the rest of the code expects, and give example inputs
with expected outputs. Signatures of existing code are context; do not write the new code.

```markdown
# Task: <one line, what and why>

Working dir: /abs/project/dir   (all paths below are absolute)
Edit only: <list of files>. Do not touch anything else. Do not refactor or rename anything else.

## Goal
<what should be true afterwards and why it matters, 2-4 sentences>

## What already exists (use it, do not rewrite it)
- /abs/path/file.py: `name(arg: type) -> type` does <one line>; call it, do not duplicate it.

## Requirements
1. <file> : <observable behavior, e.g. "`f(x)` returns the sorted unique items of x">
   Example: input `[3, 1, 3]` gives `[1, 3]`.
2. <file> : <next requirement; one behavior per item>

## Already works (do not change)
- <behavior that must stay identical>

## Check (run this last and paste its exact output)
```sh
cd /abs/project/dir
python -m py_compile file.py
# strict: new output must equal the original's
python file.py | sed 's/\x1b\[[0-9;]*m//g' > /tmp/new.txt
diff /tmp/new.txt /abs/scratchpad/expected.txt && echo OK
```
Report the exact output. It must end with OK.
```

Strict-check rule: if existing behavior must not change, save the original output or file
first (the Snapshot step) and have the check compare against it. A check that only greps
for expected strings lets pi say OK while regressing other things.

Do not paste implementation code into the task, even for a small change. If pi gets it wrong,
that is information for the user, and the fix goes through a fix file (see fix-template.md).

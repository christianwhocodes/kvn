<!-- ramani: app/learn/programming/21-subprocess.md -->
⬅️ [Back to Python Notes](README.md)

---

# Python: subprocess

## Contents

- [run() vs Popen()](#run-vs-popen)
- [Running a Command](#running-a-command)
- [Passing Arguments Safely](#passing-arguments-safely)
- [Capturing Output](#capturing-output)
- [text= vs bytes](#text-vs-bytes)
- [Key Parameters](#key-parameters)
- [Handling Errors](#handling-errors)
- [Sending Input](#sending-input)
- [Working Directory and Environment](#working-directory-and-environment)
- [Popen — Asynchronous Execution](#popen--asynchronous-execution)
- [Common Patterns](#common-patterns)
- [References](#references)

---

## run() vs Popen()

|                | `subprocess.run()` | `subprocess.Popen()`            |
| -------------- | ------------------ | ------------------------------- |
| **Behaviour**  | Blocks until done  | Returns immediately             |
| **Complexity** | Simple             | Advanced                        |
| **Use case**   | 95% of tasks       | Background tasks, real-time I/O |
| **Returns**    | `CompletedProcess` | `Popen` object                  |

Start with `run()`. Only reach for `Popen()` when you need a background process or real-time output streaming.

[↑ Back to Contents](#contents)

---

## Running a Command

```py
import subprocess

subprocess.run(["python", "--version"])
```

Use `sys.executable` to refer to the current Python interpreter reliably across platforms:

```py
import subprocess, sys

subprocess.run([sys.executable, "--version"])
```

[↑ Back to Contents](#contents)

---

## Passing Arguments Safely

Always pass commands as a **list**, never as a single shell string.

```py
# ✅ Safe — each argument is a separate element
subprocess.run(["git", "commit", "-m", "Update README"])

# ❌ Dangerous — vulnerable to shell injection
subprocess.run("git commit -m 'Update README'", shell=True)
```

Only use `shell=True` when you genuinely need shell features like pipes (`|`), wildcards (`*`), or redirects (`>`), or when running Windows built-in commands (`dir`, `cd`). Even then, never pass unsanitised user input.

[↑ Back to Contents](#contents)

---

## Capturing Output

By default, output goes to the terminal. To capture it, use `capture_output=True`:

```py
import subprocess

result = subprocess.run(
    ["python", "--version"],
    capture_output=True,
    text=True,
)

print(result.stdout)      # standard output
print(result.stderr)      # standard error
print(result.returncode)  # 0 = success
print(result.args)        # the command that was run
```

`capture_output=True` is shorthand for `stdout=subprocess.PIPE, stderr=subprocess.PIPE`. Use the explicit form when you need finer control, e.g. to merge stderr into stdout:

```py
result = subprocess.run(
    ["command"],
    stdout=subprocess.PIPE,
    stderr=subprocess.STDOUT,  # redirect stderr into stdout
    text=True,
)
```

[↑ Back to Contents](#contents)

---

## text= vs bytes

```py
from subprocess import CompletedProcess, run

# text=True — stdout/stderr are str (recommended for human-readable output)
result: CompletedProcess[str] = run(["echo", "hello"], capture_output=True, text=True, encoding="utf-8")
print(type(result.stdout))  # <class 'str'>

# text=False (default) — stdout/stderr are bytes
result: CompletedProcess[bytes] = run(["echo", "hello"], capture_output=True)
print(type(result.stdout))  # <class 'bytes'>
output = result.stdout.decode("utf-8")  # decode manually if needed
```

Use binary mode when handling binary files or when the encoding is unknown.

[↑ Back to Contents](#contents)

---

## Key Parameters

```py
subprocess.run(
    ["command", "arg1", "arg2"],

    # Output
    capture_output=True,      # capture stdout and stderr
    text=True,                # return str instead of bytes
    encoding="utf-8",         # explicit encoding for text mode

    # Error handling
    check=True,               # raise CalledProcessError on non-zero exit
    timeout=30,               # raise TimeoutExpired after N seconds

    # Input
    input="data\n",           # send string to stdin

    # Environment
    cwd="/path/to/dir",       # run in this directory
    env={**os.environ, "KEY": "value"},  # extend current environment
)
```

[↑ Back to Contents](#contents)

---

## Handling Errors

**Approach 1 — check return code manually** (when non-zero exits are expected):

```py
result = subprocess.run(["git", "diff", "--quiet"], capture_output=True)

if result.returncode == 0:
    print("No changes")
else:
    print(f"Has changes (exit code {result.returncode})")
```

**Approach 2 — `check=True`, fail fast** (when failures should stop execution):

```py
try:
    result = subprocess.run(
        ["git", "status"],
        capture_output=True,
        text=True,
        check=True,
        timeout=30,
    )
    print(result.stdout)

except FileNotFoundError:
    print("Command not found — is git installed?")
except subprocess.CalledProcessError as e:
    print(f"Command failed (exit {e.returncode}): {e.stderr}")
except subprocess.TimeoutExpired:
    print("Command timed out")
```

Exception hierarchy to handle:

```
FileNotFoundError        — command not found
PermissionError          — not executable
subprocess.CalledProcessError  — non-zero exit with check=True
subprocess.TimeoutExpired      — timeout exceeded
OSError                  — other OS-level failure
```

[↑ Back to Contents](#contents)

---

## Sending Input

```py
import subprocess

result = subprocess.run(
    ["python", "-c", "name = input(); print(f'Hello, {name}!')"],
    input="Alice\n",
    capture_output=True,
    text=True,
)
print(result.stdout)  # Hello, Alice!
```

[↑ Back to Contents](#contents)

---

## Working Directory and Environment

```py
import subprocess, os
from pathlib import Path

# Run in a specific directory
result = subprocess.run(
    ["git", "log", "-1"],
    cwd=Path.home() / "projects" / "myapp",
    capture_output=True,
    text=True,
)

# Extend the current environment with extra variables
result = subprocess.run(
    ["command"],
    env={**os.environ, "DEBUG": "1"},
    capture_output=True,
    text=True,
)

# Check if a command exists before running it
from shutil import which
if which("git"):
    subprocess.run(["git", "status"])
else:
    print("git not found in PATH")
```

[↑ Back to Contents](#contents)

---

## Popen — Asynchronous Execution

`Popen` starts a process and returns immediately, letting Python continue while the command runs.

```py
import subprocess
from time import sleep

process = subprocess.Popen(
    ["python", "-m", "http.server", "8000"],
    stdout=subprocess.PIPE,
    stderr=subprocess.PIPE,
    text=True,
)

print(f"Server running with PID {process.pid}")

# Do other work...
sleep(5)

# Graceful shutdown
process.terminate()
try:
    process.wait(timeout=5)
except subprocess.TimeoutExpired:
    process.kill()
    process.wait()  # reap the zombie
```

**Key methods and attributes:**

```py
process.pid            # process ID
process.returncode     # exit code, or None if still running
process.poll()         # non-blocking check — returns exit code or None
process.wait(timeout=5)       # block until done
process.communicate(input="", timeout=30)  # send input, get (stdout, stderr)
process.terminate()    # SIGTERM — ask nicely
process.kill()         # SIGKILL — force stop
```

**Always use `.communicate()` instead of reading streams directly** — reading `stdout` or `stderr` separately can deadlock when the buffer fills:

```py
# ❌ Can deadlock
output = process.stdout.read()
process.wait()

# ✅ Safe
stdout, stderr = process.communicate(timeout=30)
```

**Real-time line-by-line output** (only when you truly need streaming; the subprocess must flush its output):

```py
process = subprocess.Popen(
    ["command"],
    stdout=subprocess.PIPE,
    text=True,
)

for line in process.stdout:
    print(line, end="")

process.wait()
```

[↑ Back to Contents](#contents)

---

## Common Patterns

**Get a value from a command:**

```py
result = subprocess.run(
    ["git", "rev-parse", "HEAD"],
    capture_output=True, text=True, check=True,
)
commit = result.stdout.strip()
```

**Run a sequence, stop on first failure:**

```py
steps = [
    ["git", "add", "."],
    ["git", "commit", "-m", "auto"],
    ["git", "push"],
]
for cmd in steps:
    try:
        subprocess.run(cmd, check=True, capture_output=True, text=True)
    except subprocess.CalledProcessError as e:
        print(f"Failed: {' '.join(cmd)}\n{e.stderr}")
        break
```

**Parse command output:**

```py
result = subprocess.run(["git", "branch"], capture_output=True, text=True, check=True)
branches = [line.strip().lstrip("* ") for line in result.stdout.splitlines() if line.strip()]
```

[↑ Back to Contents](#contents)

---

## References

- https://docs.python.org/3/library/subprocess.html

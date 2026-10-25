<!-- ramani: app/learn/programming/01-intro-to-python.md -->
⬅️ [Back to Python Notes](README.md)

---

# Python: Introduction

## Contents

- [What is Python?](#what-is-python)
- [Installing Python](#installing-python)
- [Using uv](#using-uv)
- [Running Python Code](#running-python-code)
- [The `print()` Function](#the-print-function)
- [Program Flow (How Code Runs)](#program-flow-how-code-runs)
- [References](#references)

---

## What is Python?

Python is a **general-purpose**, **high-level** programming language known for readable syntax.

Common use-cases:

- Scripting and automation
- Web backends
- Data analysis
- CLIs and tooling

[↑ Back to Contents](#contents)

---

## Installing Python

### 1) Install uv

Follow the official install instructions for your OS:

- https://docs.astral.sh/uv/

Verify:

```bash
uv --version
```

### 2) Install a Python version (via uv)

```bash
uv python install 3.15
```

See what uv can manage on your machine:

```bash
uv python list
```

### 3) Create a virtual environment (via uv)

From your project folder:

```bash
uv venv .venv
```

Activate it:

```bash
# Windows PowerShell:
.venv\Scripts\Activate.ps1

# macOS/Linux:
source .venv/bin/activate
```

### 4) Confirm Python

```bash
uv run python --version
```

[↑ Back to Contents](#contents)

---

## Using uv

If you always work with **uv** (Astral’s Python tooling), a handy workflow is to let it manage installs and pip-style operations.

Check the exact commands available on your version:

```bash
uv --help
uv pip --help
```

See installed packages that are outdated:

```bash
uv pip list --outdated
```

Installing dependencies (pip-style):

```bash
uv pip install requests
```


[↑ Back to Contents](#contents)

---

## Running Python Code

### 1) Run a file

Create `hello.py`:

```python
print("Hello, world!")
```

Run it:

```bash
uv run hello.py
```

### 2) Run the interactive REPL

```bash
uv run python
```

You can type Python code directly and see results.

### 3) Run a one-liner

```bash
uv run python -c "print(2 + 2)"
```

[↑ Back to Contents](#contents)

---

## The `print()` Function

`print()` writes text to standard output (your terminal).

```python
print("Hello")
print("A", "B", "C")  # spaces between items by default as the separator
print("A", "B", sep="-")  # custom separator
print("Line 1", end="\n\n")
```

Useful debugging pattern:

```python
value = 42
print(f"value = {value}")
```

[↑ Back to Contents](#contents)

---

## Program Flow (How Code Runs)

Python runs code **top to bottom**, statement by statement.

Key idea: **indentation matters**. Indentation defines blocks.

```python
x = 10

if x > 5:
    print("big")
    print("still inside if")

print("always runs")
```

Common flow structures:

- **Conditionals**: `if`, `elif`, `else`
- **Loops**: `for`, `while`
- **Functions**: `def name(...):`
- **Exceptions**: `try/except`

Entry point pattern:

```python
def main() -> None:
    print("running")


if __name__ == "__main__":
    main()
```

[↑ Back to Contents](#contents)

---

## References

- https://docs.python.org/3/
- https://docs.python.org/3/tutorial/
- https://docs.python.org/3/library/venv.html
- https://docs.astral.sh/uv/

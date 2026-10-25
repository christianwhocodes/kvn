<!-- ramani: app/learn/programming/07-comments-and-docstrings.md -->
⬅️ [Back to Python Notes](README.md)

---

# Python: Comments and Docstrings

## Contents

- [Comments](#comments)
- [Docstrings](#docstrings)
- [Where Docstrings Go](#where-docstrings-go)
- [A Small Docstring Style](#a-small-docstring-style)
- [help() and **doc**](#help-and-__doc__)
- [References](#references)

---

## Comments

Use `#` for comments.

```py
# This is a comment
x = 10  # inline comment
```

Good guidelines:

- Prefer comments that explain **why**, not **what**.
- Keep comments up to date (old comments are worse than no comments).
- Avoid “narrating” obvious code.

Example (why is useful):

```py
# Retry once to handle flaky network errors
response = fetch(url)
```

[↑ Back to Contents](#contents)

---

## Docstrings

A docstring is a string literal used as documentation for a module, function, class, or method.

```py
def add(a: int, b: int) -> int:
    """Return the sum of a and b."""
    return a + b
```

Docstrings are the standard way to document behavior in Python.

[↑ Back to Contents](#contents)

---

## Where Docstrings Go

Docstrings should be the **first statement** inside:

- a module (top of the file)
- a function
- a class
- a method

Module docstring example:

```py
"""Utilities for parsing CLI arguments."""

import argparse
```

Class docstring example:

```py
class User:
    """Represents a user in the system."""

    def __init__(self, name: str) -> None:
        self.name = name
```

[↑ Back to Contents](#contents)

---

## A Small Docstring Style

Keep docstrings short and clear:

- Start with a one-line summary (imperative mood is common)
- Add details only if needed
- Mention arguments/returns if it’s not obvious

```py
def read_text(path: str) -> str:
    """Read a UTF-8 text file and return its contents."""
    with open(path, "r", encoding="utf-8") as f:
        return f.read()
```

[↑ Back to Contents](#contents)

---

## help() and **doc**

You can view docstrings in the REPL:

```py
help(str)
```

Or access them directly:

```py
def add(a: int, b: int) -> int:
    """Return the sum of a and b."""
    return a + b


print(add.__doc__)
```

[↑ Back to Contents](#contents)

---

## References

- https://peps.python.org/pep-0008/
- https://peps.python.org/pep-0257/
- https://docs.python.org/3/tutorial/controlflow.html#documentation-strings

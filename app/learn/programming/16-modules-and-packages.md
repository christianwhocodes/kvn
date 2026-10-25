<!-- ramani: app/learn/programming/16-modules-and-packages.md -->
⬅️ [Back to Python Notes](README.md)

---

# Python: Modules

## Contents

- [What is a Module?](#what-is-a-module)
- [Importing Modules](#importing-modules)
- [Packages](#packages)
- [The `__name__ == "__main__"` Pattern](#the-__name__--__main__-pattern)
- [References](#references)

---

## What is a Module?

A module is a `.py` file.

Example structure:

- `math_utils.py`
- `main.py`

[↑ Back to Contents](#contents)

---

## Importing Modules

```py
import math

print(math.sqrt(9))
```

Import specific names:

```py
from math import sqrt

print(sqrt(9))
```

Alias:

```py
import math as m

print(m.sqrt(9))
```

[↑ Back to Contents](#contents)

---

## Packages

A package is a folder containing Python modules (usually with an `__init__.py`).

Example:

```
myapp/
  __init__.py
  utils.py
```

Then:

```py
from myapp import utils
```

[↑ Back to Contents](#contents)

---

## The `__name__ == "__main__"` Pattern

Use it to make a file runnable as a script but also importable.

```py
def main() -> None:
    print("Hello")


if __name__ == "__main__":
    main()
```

[↑ Back to Contents](#contents)

---

## References

- https://docs.python.org/3/tutorial/modules.html
- https://docs.python.org/3/reference/import.html

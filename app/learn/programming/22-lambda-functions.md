<!-- ramani: app/learn/programming/22-lambda-functions.md -->
⬅️ [Back to Python Notes](README.md)

---

# Python: Lambda Functions

## Contents

- [What is a Lambda?](#what-is-a-lambda)
- [Common Use: key= Functions](#common-use-key-functions)
- [Lambda vs def](#lambda-vs-def)
- [References](#references)

---

## What is a Lambda?

A lambda is a small anonymous function.

```py
square = lambda x: x * x
print(square(5))
```

Lambdas are limited to a single expression (no statements).

[↑ Back to Contents](#contents)

---

## Common Use: key= Functions

```py
users = [
    {"name": "Ada", "age": 12},
    {"name": "Chris", "age": 25},
]

by_age = sorted(users, key=lambda u: u["age"])
print(by_age)
```

[↑ Back to Contents](#contents)

---

## Lambda vs def

Prefer `def` when the function is non-trivial or needs documentation.

```py
def is_even(n: int) -> bool:
    return n % 2 == 0
```

`lambda` is best for short, “inline” behavior.

[↑ Back to Contents](#contents)

---

## References

- https://docs.python.org/3/reference/expressions.html#lambda

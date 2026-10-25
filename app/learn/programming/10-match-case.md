<!-- ramani: app/learn/programming/10-match-case.md -->
⬅️ [Back to Python Notes](README.md)

---

# Python: Conditionals (match / case)

## Contents

- [What is match/case?](#what-is-matchcase)
- [Matching Literals](#matching-literals)
- [OR Patterns](#or-patterns)
- [Wildcard Pattern](#wildcard-pattern)
- [Sequence Patterns (Tuples/Lists)](#sequence-patterns-tupleslists)
- [Guards (if in a case)](#guards-if-in-a-case)
- [References](#references)

---

## What is match/case?

`match/case` is **structural pattern matching** (Python 3.10+). It’s like a “switch”, but more powerful.

[↑ Back to Contents](#contents)

---

## Matching Literals

```py
command = "start"

match command:
    case "start":
        print("starting")
    case "stop":
        print("stopping")
    case _:
        print("unknown")
```

[↑ Back to Contents](#contents)

---

## OR Patterns

```py
status = 404

match status:
    case 200 | 201 | 204:
        print("success")
    case 400 | 401 | 403 | 404:
        print("client error")
    case _:
        print("something else")
```

[↑ Back to Contents](#contents)

---

## Wildcard Pattern

`_` means “anything”. It’s commonly used as the default case.

```py
value = "anything"

match value:
    case _:
        print("default")
```

[↑ Back to Contents](#contents)

---

## Sequence Patterns (Tuples/Lists)

```py
point = (10, 0)

match point:
    case (0, 0):
        print("origin")
    case (x, 0):
        print(f"on x-axis at {x}")
    case (0, y):
        print(f"on y-axis at {y}")
    case (x, y):
        print(f"somewhere: {x}, {y}")
```

[↑ Back to Contents](#contents)

---

## Guards (if in a case)

Guards add an `if` condition to a match.

```py
value = 15

match value:
    case x if x < 0:
        print("negative")
    case x if x == 0:
        print("zero")
    case x if x < 10:
        print("small")
    case _:
        print("big")
```

[↑ Back to Contents](#contents)

---

## References

- https://docs.python.org/3/reference/compound_stmts.html#the-match-statement
- https://peps.python.org/pep-0636/

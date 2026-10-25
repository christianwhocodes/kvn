<!-- ramani: app/learn/programming/14-exceptions.md -->
⬅️ [Back to Python Notes](README.md)

---

# Python: Exceptions (try, except, raise, else)

## Contents

- [Why Exceptions?](#why-exceptions)
- [try / except](#try--except)
- [Catching Multiple Exceptions](#catching-multiple-exceptions)
- [else and finally](#else-and-finally)
- [raise](#raise)
- [Custom Exceptions](#custom-exceptions)
- [References](#references)

---

## Why Exceptions?

Exceptions are how Python reports errors (e.g. invalid input, missing files).

```py
int("abc")  # ValueError
```

[↑ Back to Contents](#contents)

---

## try / except

```py
raw = input("Enter a number: ")

try:
    n = int(raw)
except ValueError:
    print("That was not a valid integer")
else:
    print("You typed", n)
```

[↑ Back to Contents](#contents)

---

## Catching Multiple Exceptions

```py
try:
    value = int(input("Number: "))
    result = 10 / value
except (ValueError, ZeroDivisionError) as e:
    print("Error:", e)
```

[↑ Back to Contents](#contents)

---

## else and finally

- `else` runs if no exception occurred
- `finally` runs no matter what

```py
try:
    f = open("data.txt", "r", encoding="utf-8")
except FileNotFoundError:
    print("Missing file")
else:
    print(f.read())
finally:
    try:
        f.close()
    except Exception:
        pass
```

In real code, prefer `with open(...) as f:` to avoid manual close.

[↑ Back to Contents](#contents)

---

## raise

Use `raise` to throw an exception.

```py
def set_age(age: int) -> None:
    if age < 0:
        raise ValueError("age must be >= 0")
```

[↑ Back to Contents](#contents)

---

## Custom Exceptions

```py
class AppError(Exception):
    pass


def do_work(ok: bool) -> None:
    if not ok:
        raise AppError("Something went wrong")
```

[↑ Back to Contents](#contents)

---

## References

- https://docs.python.org/3/tutorial/errors.html
- https://docs.python.org/3/library/exceptions.html

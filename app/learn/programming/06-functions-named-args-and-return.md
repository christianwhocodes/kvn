<!-- ramani: app/learn/programming/06-functions-named-args-and-return.md -->
⬅️ [Back to Python Notes](README.md)

---

# Python: Functions (Named Notation) & Return Statements

## Contents

- [Keyword (Named) Arguments](#keyword-named-arguments)
- [Mixing Positional and Keyword Arguments](#mixing-positional-and-keyword-arguments)
- [`*args` and `**kwargs`](#args-and-kwargs)
- [Return Statements](#return-statements)
- [Returning Multiple Values](#returning-multiple-values)
- [References](#references)

---

## Keyword (Named) Arguments

You can pass arguments by name (keyword arguments). This can make code clearer.

```py
def greet(name: str, punctuation: str = "!") -> None:
    print(f"Hello, {name}{punctuation}")


greet(name="Ada")
greet(name="Ada", punctuation="!!!")
```

[↑ Back to Contents](#contents)

---

## Mixing Positional and Keyword Arguments

Positional arguments come first.

```py
def add(a: int, b: int, c: int) -> int:
    return a + b + c


print(add(1, 2, c=3))
# add(a=1, 2, 3)  # ❌ SyntaxError: positional after keyword
```

[↑ Back to Contents](#contents)

---

## args and kwargs

Use `*args` to accept extra positional arguments.

```py
def total(*nums: int) -> int:
    return sum(nums)


print(total(1, 2, 3, 4))
```

Use `**kwargs` to accept extra keyword arguments.

```py
def debug(**info: object) -> None:
    for k, v in info.items():
        print(k, "=", v)


debug(user="chris", active=True, score=10)
```

Unpacking when calling:

```py
nums = [1, 2, 3]
print(total(*nums))

options = {"punctuation": "!!!"}
greet("Ada", **options)
```

[↑ Back to Contents](#contents)

---

## Return Statements

`return` ends the function and optionally returns a value.

```py
def square(x: int) -> int:
    return x * x


result = square(5)
print(result)
```

A function with no `return` (or `return` alone) returns `None`.

```py
def say_hi() -> None:
    print("hi")


value = say_hi()
print(value)  # None
```

Early return:

```py
def safe_divide(a: float, b: float) -> float | None:
    if b == 0:
        return None
    return a / b
```

[↑ Back to Contents](#contents)

---

## Returning Multiple Values

Python can return multiple values by returning a tuple.

```py
def min_max(values: list[int]) -> tuple[int, int]:
    return min(values), max(values)


low, high = min_max([3, 1, 9])
print(low, high)
```

[↑ Back to Contents](#contents)

---

## References

- https://docs.python.org/3/tutorial/controlflow.html#keyword-arguments
- https://docs.python.org/3/reference/expressions.html#calls

<!-- ramani: app/learn/programming/05-functions-basics.md -->
⬅️ [Back to Python Notes](README.md)

---

# Python: Functions (Calling, Parameters, Arguments, Defaults)

## Contents

- [Defining and Calling Functions](#defining-and-calling-functions)
- [Parameters vs Arguments](#parameters-vs-arguments)
- [Default Values](#default-values)
- [Variable-length Arguments](#variable-length-arguments)
- [Scope (Local vs Global)](#scope-local-vs-global)
- [References](#references)

---

## Defining and Calling Functions

```python
def greet(name: str) -> None:
    print(f"Hello, {name}!")


greet("Ada")
```

A function can take inputs and optionally return a value.

[↑ Back to Contents](#contents)

---

## Parameters vs Arguments

- **Parameters**: names in the function definition
- **Arguments**: values you pass when calling

```python
def add(a: int, b: int) -> int:  # a, b are parameters
    return a + b


result = add(2, 3)  # 2, 3 are arguments
```

[↑ Back to Contents](#contents)

---

## Default Values

```python
def power(base: int, exponent: int = 2) -> int:
    return base**exponent


print(power(3))  # 9
print(power(3, 3))  # 27
```

Avoid mutable defaults:

```python
# Bad: default list is shared across calls
# def add_item(x, items=[]):
#     items.append(x)
#     return items


def add_item(x: int, items: list[int] | None = None) -> list[int]:
    if items is None:
        items = []
    items.append(x)
    return items
```

[↑ Back to Contents](#contents)

---

## Variable-length Arguments

Use `*args` for extra positional arguments and `**kwargs` for extra keyword arguments.

```python
def total(*nums: int) -> int:
    return sum(nums)


def show(**options: str) -> None:
    print(options)


print(total(1, 2, 3))
show(mode="dev", user="chris")
```

[↑ Back to Contents](#contents)

---

## Scope (Local vs Global)

Variables inside a function are local by default.

```python
x = 10


def f() -> None:
    x = 99
    print(x)  # 99


f()
print(x)  # 10
```

If you truly need to modify a global variable (rare):

```python
count = 0


def inc() -> None:
    global count
    count += 1
```

[↑ Back to Contents](#contents)

---

## References

- https://docs.python.org/3/tutorial/controlflow.html#defining-functions
- https://docs.python.org/3/reference/compound_stmts.html#function

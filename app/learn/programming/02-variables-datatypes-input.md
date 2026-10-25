<!-- ramani: app/learn/programming/02-variables-datatypes-input.md -->
⬅️ [Back to Python Notes](README.md)

---

# Python: Variables, Datatypes, Type Casting & User Input

## Contents

- [Variables](#variables)
- [Common Datatypes](#common-datatypes)
- [Type Casting](#type-casting)
- [User Input](#user-input)
- [References](#references)

---

## Variables

A variable is a **name** that points to a value.

```python
name = "Chris"
age = 21
is_student = True
```

Python is **dynamically typed** (a variable can point to any type), but you can still add type hints:

```python
age: int = 21
```

Reassignment:

```python
x = 10
x = x + 1
```

[↑ Back to Contents](#contents)

---

## Common Datatypes

```python
# Numbers
n: int = 5
pi: float = 3.14159

# Text
s: str = "hello"

# Booleans
flag: bool = False

# Nothing / empty value
nothing: None = None

# Collections
items: list[int] = [1, 2, 3]
coords: tuple[int, int] = (10, 20)
unique: set[str] = {"a", "b"}
config: dict[str, str] = {"mode": "dev"}
```

Check a value’s type:

```python
print(type(pi))
print(isinstance(pi, float))
```

[↑ Back to Contents](#contents)

---

## Type Casting

Casting means converting a value to another type.

```python
x = "123"
num = int(x)  # 123
price = float("9.99")
text = str(42)

print(bool(""))  # False
print(bool("hi"))  # True
```

Be careful: some casts can fail.

```python
int("abc")  # ValueError
```

[↑ Back to Contents](#contents)

---

## User Input

`input()` reads a line from the user and **always returns a string**.

```python
name = input("What is your name? ")
print("Hi", name)
```

Converting input to numbers:

```python
age_str = input("Age? ")

try:
    age = int(age_str)
except ValueError:
    print("Please type a whole number")
else:
    print("Next year you will be", age + 1)
```

Tip: strip whitespace first.

```python
raw = input("Enter something: ")
clean = raw.strip()
```

[↑ Back to Contents](#contents)

---

## References

- https://docs.python.org/3/library/functions.html#input
- https://docs.python.org/3/library/functions.html#int
- https://docs.python.org/3/library/functions.html#isinstance

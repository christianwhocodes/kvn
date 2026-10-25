<!-- ramani: app/learn/programming/03-operators-and-strings.md -->
⬅️ [Back to Python Notes](README.md)

---

# Python: Arithmetic, Operators & Strings

## Contents

- [Arithmetic Operators](#arithmetic-operators)
- [Strings: Basics & Slicing](#strings-basics--slicing)
- [Strings: Find & Replace](#strings-find--replace)
- [String Formatting](#string-formatting)
- [References](#references)

---

## Arithmetic Operators

```python
print(10 + 3)  # 13
print(10 - 3)  # 7
print(10 * 3)  # 30
print(10 / 3)  # 3.333... (always float)
print(10 // 3)  # 3 (floor division)
print(10 % 3)  # 1 (remainder)
print(2**5)  # 32 (power)
```

Augmented assignment:

```python
x = 10
x += 1
x *= 2
```

Operator precedence exists, so use parentheses when in doubt:

```python
result = (2 + 3) * 4
```

[↑ Back to Contents](#contents)

---

## Strings: Basics & Slicing

Strings are sequences of characters.

```python
s = "Python"
print(s[0])  # 'P'
print(s[-1])  # 'n'
```

Slicing: `s[start:stop:step]` (stop is exclusive).

```python
s = "abcdefgh"
print(s[0:3])  # 'abc'
print(s[3:])  # 'defgh'
print(s[:3])  # 'abc'
print(s[::2])  # 'aceg'
print(s[::-1])  # reverse
```

Strings are **immutable**:

```python
s = "hi"
# s[0] = "H"  # TypeError
s = "H" + s[1:]
```

[↑ Back to Contents](#contents)

---

## Strings: Find & Replace

Membership:

```python
"py" in "python"  # True
"z" in "python"  # False
```

Finding:

```python
text = "banana"
print(text.find("na"))  # 2 (first match) or -1 if not found
# text.index("na")       # like find(), but raises ValueError if not found
```

Replacing:

```python
text = "hello world"
print(text.replace("world", "python"))
```

Useful helpers:

```python
s = "  Hello  "
print(s.strip())
print(s.lower())
print(s.upper())
print(s.startswith("  H"))
print(s.endswith("  "))
```

[↑ Back to Contents](#contents)

---

## String Formatting

### f-strings (recommended)

```python
name = "Ada"
age = 12
print(f"{name} is {age} years old")
print(f"pi ≈ {3.14159:.2f}")
```

### `str.format()`

```python
print("{0} + {0} = {1}".format(2, 4))
```

### Old `%` formatting (legacy)

```python
print("%s is %d" % ("Ada", 12))
```

[↑ Back to Contents](#contents)

---

## References

- https://docs.python.org/3/reference/expressions.html
- https://docs.python.org/3/library/string.html

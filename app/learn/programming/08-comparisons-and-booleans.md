<!-- ramani: app/learn/programming/08-comparisons-and-booleans.md -->
⬅️ [Back to Python Notes](README.md)

---

# Python: Comparisons and Booleans

## Contents

- [Comparison Operators](#comparison-operators)
- [Chained Comparisons](#chained-comparisons)
- [Boolean Logic (and/or/not)](#boolean-logic-andornot)
- [Truthiness (What Counts as True/False)](#truthiness-what-counts-as-truefalse)
- [any() and all()](#any-and-all)
- [References](#references)

---

## Comparison Operators

```py
print(5 == 5)  # True
print(5 != 2)  # True
print(5 < 10)  # True
print(5 <= 5)  # True
print(5 > 3)  # True
print(5 >= 6)  # False
```

Equality vs identity:

- `==` compares values
- `is` checks if two names point to the **same object**

```py
a = [1, 2]
b = [1, 2]

print(a == b)  # True
print(a is b)  # False

x = None
print(x is None)  # ✅ preferred way to check None
```

[↑ Back to Contents](#contents)

---

## Chained Comparisons

Python allows chaining comparisons.

```py
x = 7
print(0 < x < 10)  # True
```

This is equivalent to:

```py
0 < x and x < 10
```

[↑ Back to Contents](#contents)

---

## Boolean Logic (and/or/not)

```py
is_admin = True
is_owner = False

print(is_admin and is_owner)
print(is_admin or is_owner)
print(not is_owner)
```

Short-circuiting:

- `and` stops at the first falsy value
- `or` stops at the first truthy value

[↑ Back to Contents](#contents)

---

## Truthiness (What Counts as True/False)

In conditionals, these values are considered **false**:

- `False`
- `None`
- `0`, `0.0`
- empty collections: `""`, `[]`, `{}`, `set()`

Everything else is truthy.

```py
if "":
    print("won't run")

if [1, 2]:
    print("runs")
```

[↑ Back to Contents](#contents)

---

## any() and all()

```py
values = [0, 1, 2]

print(any(values))  # True (at least one truthy)
print(all(values))  # False (not all truthy)
```

Common pattern:

```py
names = ["Ada", "", "Linus"]
print(all(n.strip() for n in names))  # False
```

[↑ Back to Contents](#contents)

---

## References

- https://docs.python.org/3/library/stdtypes.html#comparisons
- https://docs.python.org/3/library/functions.html#any
- https://docs.python.org/3/library/functions.html#all

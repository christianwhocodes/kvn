<!-- ramani: app/learn/programming/12-dictionaries.md -->
⬅️ [Back to Python Notes](README.md)

---

# Python: Dictionaries

## Contents

- [Dictionary Basics](#dictionary-basics)
- [Accessing Values](#accessing-values)
- [Adding and Updating](#adding-and-updating)
- [Common Dictionary Methods](#common-dictionary-methods)
- [Iterating Dictionaries](#iterating-dictionaries)
- [References](#references)

---

## Dictionary Basics

Dictionaries map **keys → values**.

```py
user = {
    "name": "Chris",
    "age": 25,
    "active": True,
}
```

Keys are usually strings, but can be other hashable types (like ints or tuples).

[↑ Back to Contents](#contents)

---

## Accessing Values

```py
user = {"name": "Chris", "age": 25}

print(user["name"])  # Chris
```

If a key might be missing, use `.get()`:

```py
print(user.get("email"))  # None
print(user.get("email", "N/A"))  # N/A
```

[↑ Back to Contents](#contents)

---

## Adding and Updating

```py
user = {"name": "Chris"}

user["age"] = 25
user["name"] = "Christian"  # overwrites
```

Merge / update:

```py
user.update({"active": True, "age": 26})
```

Python 3.9+ also supports `|` for merging:

```py
defaults = {"active": False}
overrides = {"active": True}
merged = defaults | overrides
```

[↑ Back to Contents](#contents)

---

## Common Dictionary Methods

```py
d = {"a": 1, "b": 2}

print(d.keys())
print(d.values())
print(d.items())

value = d.pop("a")  # removes and returns
value2 = d.pop("missing", 0)  # default if missing

d.clear()
```

`setdefault()` is handy for grouping:

```py
groups: dict[str, list[int]] = {}

for n in [1, 2, 3, 4, 5]:
    key = "even" if n % 2 == 0 else "odd"
    groups.setdefault(key, []).append(n)

print(groups)
```

[↑ Back to Contents](#contents)

---

## Iterating Dictionaries

```py
user = {"name": "Chris", "age": 25}

for key in user:
    print(key)  # keys by default

for key, value in user.items():
    print(key, value)
```

[↑ Back to Contents](#contents)

---

## References

- https://docs.python.org/3/tutorial/datastructures.html#dictionaries
- https://docs.python.org/3/library/stdtypes.html#mapping-types-dict

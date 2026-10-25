<!-- ramani: app/learn/programming/23-comprehensions.md -->
⬅️ [Back to Python Notes](README.md)

---

# Python: Comprehensions (List & Dictionary)

## Contents

- [List Comprehensions](#list-comprehensions)
- [Adding Conditions](#adding-conditions)
- [Nested Comprehensions](#nested-comprehensions)
- [Dictionary Comprehensions](#dictionary-comprehensions)
- [When Not to Use Comprehensions](#when-not-to-use-comprehensions)
- [References](#references)

---

## List Comprehensions

A list comprehension builds a list in one expression.

```py
squares = [n * n for n in range(1, 6)]
print(squares)  # [1, 4, 9, 16, 25]
```

Equivalent loop:

```py
squares = []
for n in range(1, 6):
    squares.append(n * n)
```

[↑ Back to Contents](#contents)

---

## Adding Conditions

```py
evens = [n for n in range(10) if n % 2 == 0]
```

[↑ Back to Contents](#contents)

---

## Nested Comprehensions

```py
pairs = [(a, b) for a in [1, 2] for b in ["x", "y"]]
print(pairs)
```

[↑ Back to Contents](#contents)

---

## Dictionary Comprehensions

```py
names = ["Ada", "Linus", "Grace"]
lengths = {name: len(name) for name in names}
print(lengths)
```

Transform keys/values:

```py
prices = {"apple": 10, "banana": 5}
upper = {k.upper(): v for k, v in prices.items()}
```

[↑ Back to Contents](#contents)

---

## When Not to Use Comprehensions

If the logic is complex, a normal `for` loop is usually clearer.

Good rule:

- If you need more than one or two conditions, or multiple statements → use a loop.

[↑ Back to Contents](#contents)

---

## References

- https://docs.python.org/3/tutorial/datastructures.html#list-comprehensions
- https://docs.python.org/3/tutorial/datastructures.html#dictionaries

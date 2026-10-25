<!-- ramani: app/learn/programming/04-lists-tuples-sets.md -->
⬅️ [Back to Python Notes](README.md)

---

# Python: Lists, Split/Join, Tuples & Sets

## Contents

- [Lists (Basics)](#lists-basics)
- [Common List Methods](#common-list-methods)
- [Split and Join](#split-and-join)
- [Tuples](#tuples)
- [Sets](#sets)
- [References](#references)

---

## Lists (Basics)

Lists are ordered, mutable collections.

```python
nums = [10, 20, 30]
print(nums[0])
nums[1] = 999
print(nums)
```

Iterating:

```python
for n in nums:
    print(n)
```

[↑ Back to Contents](#contents)

---

## Common List Methods

```python
items = ["a", "b"]
items.append("c")  # add one
items.extend(["d", "e"])  # add many
items.insert(0, "z")  # insert at index

items.pop()  # remove last and return it
items.pop(0)  # remove at index
items.remove("b")  # remove first matching value

items.sort()  # in-place sort
items.reverse()  # in-place reverse

items.clear()  # empty the list
copy_items = items.copy()  # shallow copy
```

Other useful ones:

```python
values = [1, 2, 2, 3]
print(values.count(2))
print(values.index(3))
```

[↑ Back to Contents](#contents)

---

## Split and Join

Split a string into a list:

```python
text = "a,b,c"
parts = text.split(",")
print(parts)  # ['a', 'b', 'c']
```

Join a list into a string:

```python
words = ["one", "two", "three"]
sentence = " ".join(words)
print(sentence)
```

Tip: `split()` with no argument splits on any whitespace.

```python
"  a   b\n c  ".split()  # ['a', 'b', 'c']
```

[↑ Back to Contents](#contents)

---

## Tuples

Tuples are ordered and **immutable**.

```python
point = (10, 20)
print(point[0])
```

Tuple unpacking:

```python
x, y = point
```

You can return multiple values by returning a tuple:

```python
def min_max(values: list[int]) -> tuple[int, int]:
    return min(values), max(values)
```

[↑ Back to Contents](#contents)

---

## Sets

Sets store **unique** items (no duplicates).

```python
s = {1, 2, 2, 3}
print(s)  # {1, 2, 3}
```

Common methods:

```python
s.add(4)
s.update([5, 6])

s.remove(2)  # raises KeyError if missing
s.discard(99)  # safe if missing
```

Set operations:

```python
a = {1, 2, 3}
b = {3, 4, 5}

print(a | b)  # union
print(a & b)  # intersection
print(a - b)  # difference
```

[↑ Back to Contents](#contents)

---

## References

- https://docs.python.org/3/tutorial/datastructures.html
- https://docs.python.org/3/library/stdtypes.html

<!-- ramani: app/learn/programming/11-loops-and-sorting.md -->
⬅️ [Back to Python Notes](README.md)

---

# Python: While Loops, For Loops, sort() and sorted()

## Contents

- [while Loops](#while-loops)
- [for Loops](#for-loops)
- [range()](#range)
- [break and continue](#break-and-continue)
- [sort() vs sorted()](#sort-vs-sorted)
- [Custom Sorting with key=](#custom-sorting-with-key)
- [References](#references)

---

## while Loops

Use `while` when you don’t know how many iterations you’ll need.

```py
count = 0

while count < 3:
    print(count)
    count += 1
```

Be careful to update the condition, or you may create an infinite loop.

[↑ Back to Contents](#contents)

---

## for Loops

Use `for` to iterate over a sequence.

```py
for ch in "abc":
    print(ch)

for n in [10, 20, 30]:
    print(n)
```

With `enumerate()`:

```py
names = ["Ada", "Linus", "Grace"]
for i, name in enumerate(names, start=1):
    print(i, name)
```

[↑ Back to Contents](#contents)

---

## range()

`range()` generates integers.

```py
for i in range(5):
    print(i)  # 0..4

for i in range(2, 10, 2):
    print(i)  # 2,4,6,8
```

[↑ Back to Contents](#contents)

---

## break and continue

```py
for n in range(10):
    if n == 3:
        continue  # skip this iteration
    if n == 7:
        break  # stop loop
    print(n)
```

[↑ Back to Contents](#contents)

---

## sort() vs sorted()

- `list.sort()` sorts the list **in place** and returns `None`
- `sorted(iterable)` returns a **new list**

```py
nums = [3, 1, 2]

nums.sort()
print(nums)  # [1, 2, 3]

nums2 = [3, 1, 2]
result = sorted(nums2)
print(nums2)  # original unchanged
print(result)  # new sorted list
```

[↑ Back to Contents](#contents)

---

## Custom Sorting with key=

```py
names = ["chris", "Ada", "bob"]
print(sorted(names, key=str.lower))
```

Sorting dictionaries by a field:

```py
users = [
    {"name": "Ada", "age": 12},
    {"name": "Chris", "age": 25},
]

by_age = sorted(users, key=lambda u: u["age"])
print(by_age)
```

[↑ Back to Contents](#contents)

---

## References

- https://docs.python.org/3/tutorial/controlflow.html#for-statements
- https://docs.python.org/3/library/functions.html#sorted
- https://docs.python.org/3/library/stdtypes.html#list.sort

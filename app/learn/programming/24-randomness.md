<!-- ramani: app/learn/programming/24-randomness.md -->
⬅️ [Back to Python Notes](README.md)

---

# Python: Randomness

## Contents

- [random Module Basics](#random-module-basics)
- [Choosing Random Items](#choosing-random-items)
- [Shuffling](#shuffling)
- [Seeding](#seeding)
- [secrets for Security](#secrets-for-security)
- [References](#references)

---

## random Module Basics

```py
import random

print(random.random())  # float in [0.0, 1.0)
print(random.randint(1, 6))  # inclusive 1..6
print(random.uniform(1, 2))  # float between 1 and 2
```

[↑ Back to Contents](#contents)

---

## Choosing Random Items

```py
import random

items = ["a", "b", "c"]
print(random.choice(items))
print(random.sample(items, k=2))  # unique picks
```

[↑ Back to Contents](#contents)

---

## Shuffling

```py
import random

cards = [1, 2, 3, 4, 5]
random.shuffle(cards)  # shuffles in place
print(cards)
```

[↑ Back to Contents](#contents)

---

## Seeding

Seeding makes “random” repeatable (useful in tests).

```py
import random

random.seed(123)
print(random.randint(1, 10))
```

[↑ Back to Contents](#contents)

---

## secrets for Security

For passwords/tokens, use `secrets` instead of `random`.

```py
import secrets

print(secrets.token_hex(16))
```

[↑ Back to Contents](#contents)

---

## References

- https://docs.python.org/3/library/random.html
- https://docs.python.org/3/library/secrets.html

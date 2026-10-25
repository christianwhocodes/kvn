<!-- ramani: app/learn/programming/09-conditionals.md -->
⬅️ [Back to Python Notes](README.md)

---

# Python: Conditionals (if, elif, else)

## Contents

- [Basic if](#basic-if)
- [if / else](#if--else)
- [if / elif / else](#if--elif--else)
- [Combining Conditions](#combining-conditions)
- [Conditional Expression (Ternary)](#conditional-expression-ternary)
- [References](#references)

---

## Basic if

```py
age = 18

if age >= 18:
    print("Adult")
```

[↑ Back to Contents](#contents)

---

## if / else

```py
temperature = 30

if temperature > 25:
    print("Hot")
else:
    print("Not hot")
```

[↑ Back to Contents](#contents)

---

## if / elif / else

```py
score = 78

if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
else:
    grade = "D"

print(grade)
```

[↑ Back to Contents](#contents)

---

## Combining Conditions

```py
age = 20
has_id = True

if age >= 18 and has_id:
    print("Allowed")
```

Membership checks:

```py
role = "admin"
if role in {"admin", "moderator"}:
    print("Elevated access")
```

[↑ Back to Contents](#contents)

---

## Conditional Expression (Ternary)

```py
is_logged_in = False
message = "Welcome" if is_logged_in else "Please log in"
print(message)
```

[↑ Back to Contents](#contents)

---

## References

- https://docs.python.org/3/tutorial/controlflow.html#if-statements

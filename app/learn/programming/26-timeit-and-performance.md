<!-- ramani: app/learn/programming/26-timeit-and-performance.md -->
⬅️ [Back to Python Notes](README.md)

---

# Python: timeit and Performance

## Contents

- [Using timeit in Code](#using-timeit-in-code)
- [Using timeit from the Command Line](#using-timeit-from-the-command-line)
- [perf_counter for Timing](#perf_counter-for-timing)
- [A Few Practical Tips](#a-few-practical-tips)
- [References](#references)

---

## Using timeit in Code

`timeit` runs code many times to get a stable measurement.

```py
import timeit

stmt = "sum(range(1000))"
seconds = timeit.timeit(stmt, number=10_000)
print(seconds)
```

You can also time a function call:

```py
import timeit


def work() -> None:
    sum(range(1000))


seconds = timeit.timeit(work, number=10_000)
print(seconds)
```

[↑ Back to Contents](#contents)

---

## Using timeit from the Command Line

```bash
python -m timeit "sum(range(1000))"
python -m timeit -n 10000 "sum(range(1000))"
```

[↑ Back to Contents](#contents)

---

## perf_counter for Timing

For simple “how long did this take?” measurements:

```py
import time

start = time.perf_counter()
# ... do work ...
end = time.perf_counter()

print(f"Took {end - start:.6f} seconds")
```

[↑ Back to Contents](#contents)

---

## A Few Practical Tips

- Measure real bottlenecks: optimize the code that runs most often.
- Prefer algorithmic improvements (better approach) over micro-optimizations.
- Use built-ins (`sum`, `sorted`, `join`) when possible.
- If needed, profile with `cProfile` to find hot spots.

[↑ Back to Contents](#contents)

---

## References

- https://docs.python.org/3/library/timeit.html
- https://docs.python.org/3/library/time.html#time.perf_counter
- https://docs.python.org/3/library/profile.html

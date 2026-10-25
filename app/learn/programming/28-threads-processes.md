<!-- ramani: app/learn/programming/28-threads-processes.md -->
⬅️ [Back to Python Notes](README.md)

---

# Python: Threads and Processes

## Contents

- [Understanding the Fundamentals](#understanding-the-fundamentals)
- [Free-Threaded Python (3.13+)](#free-threaded-python-313)
- [Threading](#threading)
  - [Basic Pattern](#basic-pattern)
  - [Returning Values from Threads](#returning-values-from-threads)
  - [Scaling with a List of Threads](#scaling-with-a-list-of-threads)
  - [Locks and Race Conditions](#locks-and-race-conditions)
  - [Threading Best Practices](#threading-best-practices)
- [Multiprocessing](#multiprocessing)
  - [Library Choice](#library-choice)
  - [Basic Pattern](#basic-pattern-1)
  - [Memory Isolation](#memory-isolation)
  - [Returning Values from Processes](#returning-values-from-processes)
  - [Process Methods and Attributes](#process-methods-and-attributes)
  - [Multiprocessing Best Practices](#multiprocessing-best-practices)
- [concurrent.futures — The Modern API](#concurrentfutures--the-modern-api)
- [Exception Handling in Concurrent Code](#exception-handling-in-concurrent-code)
- [Signal Handling (Ctrl+C)](#signal-handling-ctrlc)
- [Quick Reference](#quick-reference)
- [References](#references)

---

## Understanding the Fundamentals

Normal Python code runs sequentially — one instruction at a time. Python offers two main approaches to run multiple tasks simultaneously:

- **Threading** — multiple tasks sharing the same memory space
- **Multiprocessing** — multiple independent Python interpreter instances

### Threads vs Processes

```
Single Process
├── Thread 1 ──┐
├── Thread 2 ──┤──→ All threads share the same memory space
└── Thread 3 ──┘──→ Can access the same variables

Multiple Processes
├── Process 1 (isolated memory) ──→ Cannot access Process 2's variables
└── Process 2 (isolated memory) ──→ Cannot access Process 1's variables
```

### The GIL (Global Interpreter Lock)

The GIL prevents multiple threads from executing Python bytecode simultaneously.

- **Impact on threads (default build)**: Can't fully utilise multiple CPU cores for CPU-intensive work
- **Impact on processes**: No GIL — each process has its own interpreter
- **Free-threaded build (3.13+)**: The GIL can be disabled, allowing threads to run truly in parallel on multiple cores — see [Free-Threaded Python](#free-threaded-python-313) below

**Analogy (default build):**

- Threading: one chef rapidly switching between multiple dishes on a single stove
- Multiprocessing: multiple chefs each with their own stove, working truly in parallel
- Free-threaded threading: multiple chefs on the same stove, each with their own burner

### Comparison Table

| Feature                | Threading (default)      | Threading (free-threaded)     | Multiprocessing              |
| ---------------------- | ------------------------ | ----------------------------- | ---------------------------- |
| **Memory**             | Shared                   | Shared                        | Isolated per process         |
| **Data sharing**       | Easy (same variables)    | Easy, but must be thread-safe | Complex (special mechanisms) |
| **True parallelism**   | No (GIL limited)         | Yes (GIL disabled)            | Yes (separate interpreters)  |
| **Best for**           | I/O-bound tasks          | I/O-bound + CPU-bound         | CPU-bound tasks              |
| **Overhead**           | Lightweight              | Lightweight                   | Heavier (full process copy)  |
| **Output behaviour**   | Organised                | Organised                     | Can be interleaved/messy     |
| **Exception handling** | Stays in thread          | Stays in thread               | Stays in process             |
| **Thread safety**      | GIL provides some safety | Must use locks explicitly     | N/A — isolated memory        |
| **Python version**     | All versions             | 3.13+ (opt-in build)          | All versions                 |

### When to Use What

**Default Python (GIL enabled) — use threading for I/O-bound tasks:**

- Network requests (API calls, web scraping)
- File I/O (reading/writing files)
- Database queries
- UI responsiveness

**Default Python (GIL enabled) — use multiprocessing for CPU-bound tasks:**

- Heavy mathematical calculations
- Image/video processing
- Data analysis (NumPy, Pandas)
- Machine learning training
- Encryption/compression

**Free-threaded Python 3.13+ (GIL disabled) — threading works for both:**

- Everything above, using threads instead of processes for CPU-bound work
- Simpler code since you don't need to deal with process memory isolation
- Caveat: third-party C extensions may not be free-threading-ready yet and will re-enable the GIL; verify your dependencies before relying on this

[↑ Back to Contents](#contents)

---

## Free-Threaded Python (3.13+)

Starting with Python 3.13, CPython ships an optional build with the GIL disabled (PEP 703). It became officially supported (no longer experimental) in Python 3.14 via PEP 779, though it is not yet the default build.

### Installing the free-threaded build

```bash
# macOS / Windows — use the official python.org installer
# and check "Free-threaded Python" during installation
# This installs python3.13t alongside the regular python3.13

# Ubuntu (via deadsnakes PPA)
sudo add-apt-repository ppa:deadsnakes
sudo apt-get update
sudo apt-get install python3.14-nogil

# Verify the GIL is disabled
python3.13t -c "import sys; print(sys._is_gil_enabled())"  # False
```

### Checking and controlling the GIL at runtime

```py
import sys

# Check whether the GIL is currently enabled
print(sys._is_gil_enabled())   # False in free-threaded build

# Check whether this build supports disabling the GIL
print(sys._is_gil_enabled.__doc__)
```

```bash
# Re-enable the GIL temporarily for one script (e.g. a dependency isn't ready)
python3.13t -X gil=1 your_script.py

# Or via environment variable
PYTHON_GIL=1 python3.13t your_script.py
```

### CPU-bound work with threads (free-threaded only)

In the default build, threads don't help for CPU-bound work. In the free-threaded build, they can:

```py
# Default build — threads don't speed up CPU-bound work (GIL serialises them)
# Free-threaded build — threads run truly in parallel across CPU cores

from threading import Thread
from time import perf_counter


def cpu_task(n: int, results: dict[int, int]) -> None:
    """CPU-intensive: sum of squares."""
    results[n] = sum(i * i for i in range(n * 1_000_000))


numbers = list(range(1, 5))
results: dict[int, int] = {}

# Sequential
start = perf_counter()
for n in numbers:
    cpu_task(n, results)
print(f"Sequential: {perf_counter() - start:.2f}s")

# Threaded — same speed as sequential on default Python
#           — faster on free-threaded Python
results.clear()
threads = [Thread(target=cpu_task, args=(n, results)) for n in numbers]
start = perf_counter()
for t in threads:
    t.start()
for t in threads:
    t.join()
print(f"Threaded:   {perf_counter() - start:.2f}s")
```

### Thread safety is now your responsibility

In the default build, the GIL incidentally prevents many (not all) data races. In the free-threaded build, it does not — you must use explicit locks for any shared mutable state:

```py
# ❌ Unsafe in free-threaded build — counter can be corrupted
from threading import Thread

counter = 0

def increment() -> None:
    global counter
    for _ in range(100_000):
        counter += 1  # read-modify-write is not atomic without GIL

threads = [Thread(target=increment) for _ in range(10)]
for t in threads:
    t.start()
for t in threads:
    t.join()
# counter will likely be less than 1,000,000


# ✅ Safe in both builds — explicit lock
from threading import Thread, Lock

counter = 0
lock = Lock()

def increment() -> None:
    global counter
    for _ in range(100_000):
        with lock:
            counter += 1

threads = [Thread(target=increment) for _ in range(10)]
for t in threads:
    t.start()
for t in threads:
    t.join()
print(counter)  # 1,000,000 — correct in both builds
```

> **Note:** Some built-in types like `list` and `dict` have internal locks in the free-threaded build and are safe for concurrent append/update operations. But compound operations (read → check → write) are still not atomic — always use a `Lock` when in doubt.

### Performance overhead

| Build              | Single-thread overhead | CPU-bound threading | Status            |
| ------------------ | ---------------------- | ------------------- | ----------------- |
| Default (GIL on)   | Baseline               | No parallelism      | Stable, default   |
| Free-threaded 3.13 | ~40% slower            | True parallelism    | Supported, opt-in |
| Free-threaded 3.14 | ~5–10% slower          | True parallelism    | Supported, opt-in |

The single-thread overhead comes from additional internal locking needed to protect Python objects. The 3.14 figure is where things stand today (June 2026); it is expected to continue improving.

### Caveats

- **Third-party C extensions** may not be free-threading-ready and will silently re-enable the GIL. Check `sys._is_gil_enabled()` at runtime to verify it is actually off.
- **The free-threaded build is not the default.** Most production environments still run the standard GIL-enabled Python. Code written for it runs identically on free-threaded Python — you don't need to change anything, you just get the option of true thread parallelism.
- **Multiprocessing still has its place.** If you need to distribute work across machines, isolate crashes, or support an ecosystem where free-threading-ready packages aren't available, multiprocessing remains the right tool.

[↑ Back to Contents](#contents)

---

## Threading

### Basic Pattern

```py
from threading import Thread
from time import sleep


def long_square(num: int) -> int:
    sleep(1)
    return num**2


# Create thread objects
t1 = Thread(target=long_square, args=(1,))
t2 = Thread(target=long_square, args=(2,))

# Start both threads (they run concurrently)
t1.start()
t2.start()

# Wait for both to finish
t1.join()
t2.join()

# Total time: ~1 second instead of 2
```

**Key thread methods and attributes:**

- `start()` — begins thread execution in the background
- `join()` — blocks the main program until the thread finishes
- `join(timeout=5)` — waits up to N seconds
- `is_alive()` — returns `True` if thread is still running
- `name` — get or set the thread's name (useful for debugging)

### Returning Values from Threads

Threads don't have a built-in way to return values — `t1.start()` always returns `None`. The solution is to pass a **shared mutable container** that all threads write into:

```py
from threading import Thread
from time import sleep


def long_square(num: int, results: dict[int, int]) -> None:
    sleep(1)
    results[num] = num**2  # store result in shared dict


results: dict[int, int] = {}

t1 = Thread(target=long_square, args=(1, results))
t1.start()
t1.join()

print(results)  # {1: 1}
```

This works because threads share the same memory space and can all read and write to the same object.

### Scaling with a List of Threads

Instead of individual variables (`t1`, `t2`, `t3`…), use a list. Always start all threads first, then join:

```py
from threading import Thread
from time import sleep


def long_square(num: int, results: dict[int, int]) -> None:
    sleep(1)
    results[num] = num**2


results: dict[int, int] = {}
threads: list[Thread] = []

# Create and start all threads
for n in range(100):
    t = Thread(target=long_square, args=(n, results))
    threads.append(t)

for t in threads:
    t.start()

# Wait for all threads to finish
for t in threads:
    t.join()

print(f"Computed {len(results)} squares in ~1 second!")
# 100 operations complete in ~1 second (instead of 100 seconds)
```

### Locks and Race Conditions

When multiple threads modify shared data, use a `Lock` to prevent race conditions:

```py
from threading import Thread, Lock

counter = 0
lock = Lock()


def increment() -> None:
    global counter
    for _ in range(100000):
        with lock:  # only one thread can execute this block at a time
            counter += 1


threads = [Thread(target=increment) for _ in range(10)]

for t in threads:
    t.start()
for t in threads:
    t.join()

print(f"Final counter: {counter}")  # 1,000,000 (correct)
# Without lock, result would be unpredictable due to race conditions
```

### Threading Best Practices

1. **Always join your threads** — otherwise the program may exit before they finish
2. **Use shared containers** — dicts, lists, or objects for return values
3. **Separate start and join loops** — start all threads first, then join them all
4. **Always use locks for shared mutable state** — prevents race conditions in both builds; in the free-threaded build this is not optional
5. **Name your threads** — `Thread(name="worker-1", ...)` for easier debugging
6. **Default build**: threading is best for I/O-bound tasks; use multiprocessing for CPU-bound
7. **Free-threaded build**: threading works for both — but verify `sys._is_gil_enabled()` is `False` and that all your dependencies support it

[↑ Back to Contents](#contents)

---

## Multiprocessing

### Library Choice

You have two options:

| Feature                | `multiprocessing` (stdlib) | `multiprocess` (third-party)          |
| ---------------------- | -------------------------- | ------------------------------------- |
| **Installation**       | Built-in                   | `pip install multiprocess`            |
| **API**                | Standard                   | Identical to stdlib                   |
| **Jupyter/IPython**    | Often fails                | Works reliably                        |
| **Interactive shells** | Restricted                 | No restrictions                       |
| **Function location**  | Must be module-level       | Can be anywhere                       |
| **Use when**           | Production scripts         | Development, notebooks, complex cases |

**Common `multiprocessing` limitations:**

- Functions must be defined at module level (not nested inside other functions)
- Lambda functions cannot be pickled
- Issues in Jupyter notebooks and REPL

**Recommendation:** Start with `multiprocessing` for scripts. Switch to `multiprocess` if you encounter pickle errors or work in notebooks.

### Basic Pattern

```py
from multiprocessing import Process
from time import sleep


def long_square(num: int) -> None:
    sleep(1)
    print(f"{num} squared is {num**2}")


if __name__ == "__main__":  # required for multiprocessing
    p1 = Process(target=long_square, args=(1,))
    p1.start()
    p1.join()
```

The `if __name__ == "__main__":` guard is critical:

- **Why** — prevents recursive process spawning when the module is imported
- **When required** — always on Windows, good practice everywhere
- **Without it** — infinite process creation, system crash

### Memory Isolation

Unlike threads, processes do **not** share memory. Passing a dict to a process sends a copy — modifications stay in the child process:

```py
from multiprocessing import Process
from time import sleep


def long_square(num: int, results: dict[int, int]) -> None:
    sleep(1)
    results[num] = num**2


# ❌ This does NOT work — the process modifies its own copy
results: dict[int, int] = {}

if __name__ == "__main__":
    p = Process(target=long_square, args=(1, results))
    p.start()
    p.join()
    print(results)  # {} — unchanged
```

### Returning Values from Processes

#### Option 1: Print directly (simplest)

```py
from multiprocessing import Process
from time import sleep


def long_square(num: int) -> None:
    sleep(1)
    print(f"{num} squared = {num**2}")


if __name__ == "__main__":
    processes: list[Process] = []

    for n in range(10):
        p = Process(target=long_square, args=(n,))
        p.start()
        processes.append(p)

    for p in processes:
        p.join()
```

> Output from multiple processes may be interleaved since they all write to the same terminal simultaneously.

#### Option 2: Write to files

```py
from multiprocessing import Process
from time import sleep


def long_square(num: int, filename: str) -> None:
    sleep(1)
    result = num**2
    with open(filename, "a") as f:
        f.write(f"{num},{result}\n")


if __name__ == "__main__":
    processes = [
        Process(target=long_square, args=(n, "results.csv"))
        for n in range(10)
    ]
    for p in processes:
        p.start()
    for p in processes:
        p.join()
```

#### Option 3: Queue (recommended)

```py
from multiprocessing import Process, Queue
from time import sleep


def long_square(num: int, queue: Queue) -> None:
    sleep(1)
    queue.put((num, num**2))


if __name__ == "__main__":
    queue: Queue = Queue()
    processes: list[Process] = []

    for n in range(10):
        p = Process(target=long_square, args=(n, queue))
        p.start()
        processes.append(p)

    for p in processes:
        p.join()

    results = {}
    while not queue.empty():
        num, squared = queue.get()
        results[num] = squared

    print(results)
```

#### Option 4: Manager (for complex shared data)

```py
from multiprocessing import Process, Manager
from time import sleep


def long_square(num: int, results: dict) -> None:
    """Note: results is a managed dict, not a regular dict."""
    sleep(1)
    results[num] = num**2


if __name__ == "__main__":
    with Manager() as manager:
        results = manager.dict()  # shared dict across processes
        processes: list[Process] = []

        for n in range(10):
            p = Process(target=long_square, args=(n, results))
            p.start()
            processes.append(p)

        for p in processes:
            p.join()

        print(dict(results))  # convert to regular dict for normal use
```

### Process Methods and Attributes

```py
from multiprocessing import Process


def worker(x: int) -> None:
    pass


if __name__ == "__main__":
    p = Process(target=worker, args=(5,))

    p.start()           # start the process
    p.join()            # wait until finished
    p.join(timeout=5)   # wait up to 5 seconds
    p.terminate()       # send SIGTERM (graceful shutdown)
    p.kill()            # send SIGKILL (force kill)

    print(p.pid)        # process ID
    print(p.exitcode)   # exit code (None if still running)
    print(p.is_alive()) # True if process is running
    print(p.name)       # process name
```

### Multiprocessing Best Practices

1. **Always use `if __name__ == "__main__":`** — prevents recursive process spawning
2. **Expect interleaved output** — multiple processes printing simultaneously get mixed up
3. **Plan for data collection** — use `Queue`, `Manager`, files, or just print results
4. **Be aware of pickling** — functions and data must be serialisable
5. **Only worth it for CPU-intensive tasks** — process overhead outweighs benefits for I/O
6. **Always join or terminate** — don't leave zombie processes behind

[↑ Back to Contents](#contents)

---

## concurrent.futures — The Modern API

`concurrent.futures` provides a high-level interface over both threading and multiprocessing. It is the recommended starting point for most tasks because it handles exception propagation automatically.

```py
from concurrent.futures import ThreadPoolExecutor, as_completed
from time import sleep


def risky_operation(x: int) -> int:
    sleep(0.1)
    if x < 0:
        raise ValueError(f"Negative value: {x}")
    return x**2


# ThreadPoolExecutor — for I/O-bound tasks
with ThreadPoolExecutor(max_workers=4) as executor:
    futures = {executor.submit(risky_operation, x): x for x in [-1, 2, -3, 4, 5]}

    for future in as_completed(futures):
        input_value = futures[future]
        try:
            result = future.result()  # raises if the task raised
            print(f"✓ {input_value} -> {result}")
        except ValueError as e:
            print(f"✗ {input_value} -> Error: {e}")
```

```py
from concurrent.futures import ProcessPoolExecutor, as_completed
from time import sleep


def cpu_intensive_task(x: int) -> int:
    sleep(0.1)
    if x == 0:
        raise ZeroDivisionError("Cannot process zero")
    return 100 // x


# ProcessPoolExecutor — for CPU-bound tasks
if __name__ == "__main__":
    with ProcessPoolExecutor(max_workers=4) as executor:
        inputs = [10, 5, 0, 2, 4]
        futures = {executor.submit(cpu_intensive_task, x): x for x in inputs}

        for future in as_completed(futures):
            input_value = futures[future]
            try:
                result = future.result()
                print(f"✓ {input_value} -> {result}")
            except ZeroDivisionError as e:
                print(f"✗ {input_value} -> Error: {e}")
            except Exception as e:
                print(f"✗ {input_value} -> Unexpected error: {e}")
```

### Hybrid approach — I/O inside processes

Sometimes you need both: processes for CPU work, threads for I/O within each process:

```py
from concurrent.futures import ProcessPoolExecutor, ThreadPoolExecutor
from time import sleep


def fetch_data_batch(urls: list[str]) -> list[dict]:
    """Fetch multiple URLs using threading (I/O-bound)."""

    def fetch(url: str) -> dict:
        sleep(0.1)  # simulate network
        return {"url": url, "data": f"content from {url}"}

    with ThreadPoolExecutor(max_workers=10) as executor:
        return list(executor.map(fetch, urls))


def process_batch(batch_id: int, urls: list[str]) -> dict:
    """Process a batch: fetch (I/O) then compute (CPU)."""
    data = fetch_data_batch(urls)
    processed = sum(len(item["data"]) for item in data)
    return {"batch": batch_id, "processed": processed}


if __name__ == "__main__":
    all_urls = [f"https://api.example.com/{i}" for i in range(100)]
    batch_size = 25
    batches = [(i, all_urls[i * batch_size:(i + 1) * batch_size]) for i in range(4)]

    with ProcessPoolExecutor(max_workers=4) as executor:
        futures = {
            executor.submit(process_batch, batch_id, urls): batch_id
            for batch_id, urls in batches
        }
        for future in as_completed(futures):
            result = future.result()
            print(f"Batch {result['batch']}: {result['processed']} items")
```

[↑ Back to Contents](#contents)

---

## Exception Handling in Concurrent Code

Exceptions in a thread or process do **not** automatically propagate to the main program.

```py
from threading import Thread


def failing_worker() -> None:
    raise ValueError("Something went wrong!")


t = Thread(target=failing_worker)
t.start()
t.join()

print("Main program continues...")  # this still runs
```

### Solution 1: Wrapper with exception storage

```py
from threading import Thread


def worker_with_exception_handling(
    func, args: tuple, results: dict, exceptions: dict, thread_id: int
) -> None:
    """Wrapper that catches and stores exceptions."""
    try:
        results[thread_id] = func(*args)
    except Exception as e:
        exceptions[thread_id] = e


def risky_operation(x: int) -> int:
    if x < 0:
        raise ValueError(f"Negative value: {x}")
    return x**2


results: dict = {}
exceptions: dict = {}
threads: list[Thread] = []

for i, num in enumerate([-1, 2, -3, 4]):
    t = Thread(
        target=worker_with_exception_handling,
        args=(risky_operation, (num,), results, exceptions, i),
    )
    threads.append(t)
    t.start()

for t in threads:
    t.join()

if exceptions:
    for thread_id, exc in exceptions.items():
        print(f"Thread {thread_id}: {exc}")
else:
    print(f"All completed: {results}")
```

### Solution 2: concurrent.futures (recommended)

`future.result()` re-raises any exception the task raised — no wrapper needed (see the `concurrent.futures` section above).

### Exception reference

| Exception                           | When It Occurs                   | Module               |
| ----------------------------------- | -------------------------------- | -------------------- |
| `threading.ThreadError`             | Thread-specific errors           | `threading`          |
| `RuntimeError`                      | Thread operations in wrong state | built-in             |
| `multiprocessing.ProcessError`      | Base class for process errors    | `multiprocessing`    |
| `multiprocessing.TimeoutError`      | Operation timed out              | `multiprocessing`    |
| `concurrent.futures.CancelledError` | Future was cancelled             | `concurrent.futures` |
| `concurrent.futures.TimeoutError`   | Future timed out                 | `concurrent.futures` |

[↑ Back to Contents](#contents)

---

## Signal Handling (Ctrl+C)

By default when Ctrl+C is pressed:

- **Main program** — receives `KeyboardInterrupt`
- **Threads** — continue running (not interrupted)
- **Processes** — each receives its own SIGINT

### Threading — graceful shutdown with Event

```py
from threading import Thread, Event
from time import sleep

stop_event = Event()


def worker(worker_id: int) -> None:
    while not stop_event.is_set():
        print(f"Worker {worker_id} working...")
        sleep(1)
    print(f"Worker {worker_id} stopping gracefully")


threads: list[Thread] = []
for i in range(3):
    t = Thread(target=worker, args=(i,))
    t.start()
    threads.append(t)

try:
    while True:
        sleep(0.1)
except KeyboardInterrupt:
    print("\nCtrl+C received. Stopping workers...")
    stop_event.set()  # signal all threads to stop
    for t in threads:
        t.join()
    print("All workers stopped cleanly")
```

### Threading — daemon threads (quick exit)

Daemon threads are killed automatically when the main program exits — no join needed:

```py
from threading import Thread
from time import sleep


def worker() -> None:
    while True:
        print("Working...")
        sleep(1)


t = Thread(target=worker, daemon=True)
t.start()

try:
    sleep(5)
except KeyboardInterrupt:
    print("\nExiting...")
    # daemon thread dies automatically
```

> Daemon threads are killed immediately. Use regular threads with proper shutdown for any important work that must complete.

### Multiprocessing — terminate and kill

```py
from multiprocessing import Process
from time import sleep
import signal
import sys


def worker(worker_id: int) -> None:
    def signal_handler(sig, frame):
        print(f"\nWorker {worker_id} received Ctrl+C, exiting...")
        sys.exit(0)

    signal.signal(signal.SIGINT, signal_handler)

    while True:
        print(f"Worker {worker_id} working...")
        sleep(1)


if __name__ == "__main__":
    processes: list[Process] = []
    for i in range(3):
        p = Process(target=worker, args=(i,))
        p.start()
        processes.append(p)

    try:
        for p in processes:
            p.join()
    except KeyboardInterrupt:
        print("\nMain process received Ctrl+C")
        for p in processes:
            p.terminate()       # send SIGTERM
            p.join(timeout=5)   # wait up to 5 seconds
            if p.is_alive():
                p.kill()        # force kill if still running
        print("All processes terminated")
```

### Multiprocessing — Queue for shutdown signal

```py
from multiprocessing import Process, Queue
from time import sleep


def worker(worker_id: int, shutdown_queue: Queue) -> None:
    while True:
        if not shutdown_queue.empty():
            msg = shutdown_queue.get()
            if msg == "STOP":
                print(f"Worker {worker_id} shutting down")
                break
        print(f"Worker {worker_id} working...")
        sleep(1)


if __name__ == "__main__":
    shutdown_queue: Queue = Queue()
    processes: list[Process] = []

    for i in range(3):
        p = Process(target=worker, args=(i, shutdown_queue))
        p.start()
        processes.append(p)

    try:
        while True:
            sleep(0.1)
    except KeyboardInterrupt:
        print("\nSending shutdown signal...")
        for _ in processes:
            shutdown_queue.put("STOP")
        for p in processes:
            p.join(timeout=5)
        print("All workers stopped")
```

### Signal handling reference

| Scenario               | Recommended approach                          |
| ---------------------- | --------------------------------------------- |
| **Threading**          | `Event()` for shutdown signalling             |
| **Quick exit threads** | `daemon=True`                                 |
| **Multiprocessing**    | `Queue` or `Manager` for communication        |
| **Subprocess**         | `.terminate()` → `.wait(timeout)` → `.kill()` |
| **Production code**    | Always handle `KeyboardInterrupt`             |

[↑ Back to Contents](#contents)

---

## Quick Reference

### Library choice guide

| Task                            | Build               | Library                                   | Why                                       |
| ------------------------------- | ------------------- | ----------------------------------------- | ----------------------------------------- |
| Simple I/O tasks                | Default             | `threading.Thread`                        | Built-in, straightforward                 |
| Complex I/O with error handling | Default             | `concurrent.futures.ThreadPoolExecutor`   | Automatic exception propagation           |
| Simple CPU tasks                | Default             | `multiprocessing.Process`                 | Built-in, works in scripts                |
| CPU tasks in notebooks          | Default             | `multiprocess.Process`                    | No import restrictions                    |
| Complex CPU with error handling | Default             | `concurrent.futures.ProcessPoolExecutor`  | Automatic exception propagation           |
| CPU-bound tasks, simpler code   | Free-threaded 3.13+ | `threading.Thread` / `ThreadPoolExecutor` | True parallelism without process overhead |

### Common mistakes

| Mistake                                      | Why It's Wrong                                    | Correct Approach                                      |
| -------------------------------------------- | ------------------------------------------------- | ----------------------------------------------------- |
| Multiprocessing for API calls                | Overhead outweighs benefits, GIL not a factor     | Use threading or async                                |
| Threading for heavy math (default build)     | GIL prevents parallelism                          | Use multiprocessing, or switch to free-threaded build |
| Assuming free-threaded = GIL-free everywhere | A single non-ready C extension re-enables the GIL | Check `sys._is_gil_enabled()` at runtime              |
| Skipping locks in free-threaded build        | GIL no longer provides accidental safety          | Always use `Lock` for shared mutable state            |
| Not joining threads/processes                | Program may exit early, zombie processes          | Always join or use daemon                             |
| Expecting shared variables in processes      | Processes get copies, not references              | Use Queue, Manager, or files                          |
| Forgetting `if __name__ == "__main__":`      | Recursive spawning on Windows                     | Always include for multiprocessing                    |
| Not handling exceptions                      | Silent failures, hard to debug                    | Wrap workers, use concurrent.futures                  |
| Ignoring Ctrl+C                              | Program can't be stopped cleanly                  | Handle KeyboardInterrupt                              |
| Too many threads/processes                   | Resource exhaustion                               | Use pools (ThreadPoolExecutor, ProcessPoolExecutor)   |

### Threading pattern

```py
from concurrent.futures import ThreadPoolExecutor, as_completed

with ThreadPoolExecutor(max_workers=10) as executor:
    futures = {executor.submit(func, arg): arg for arg in items}

    for future in as_completed(futures):
        try:
            result = future.result()
        except Exception as e:
            arg = futures[future]
            print(f"Failed {arg}: {e}")
```

### Multiprocessing pattern

```py
from concurrent.futures import ProcessPoolExecutor, as_completed

if __name__ == "__main__":
    with ProcessPoolExecutor(max_workers=4) as executor:
        futures = {executor.submit(func, arg): arg for arg in items}

        for future in as_completed(futures):
            try:
                result = future.result()
            except Exception as e:
                arg = futures[future]
                print(f"Failed {arg}: {e}")
```

### Signal handling pattern

```py
from threading import Event
import signal

stop_event = Event()


def signal_handler(sig, frame):
    stop_event.set()


signal.signal(signal.SIGINT, signal_handler)   # Ctrl+C
signal.signal(signal.SIGTERM, signal_handler)  # termination signal

# in worker:
while not stop_event.is_set():
    pass  # do work
```

> **Remember:** Start with `concurrent.futures` for most cases — it's the modern, clean API. Always handle exceptions (they won't propagate automatically), always handle signals, and always use `if __name__ == "__main__":` with multiprocessing.

[↑ Back to Contents](#contents)

---

## References

- https://docs.python.org/3/library/threading.html
- https://docs.python.org/3/library/multiprocessing.html
- https://docs.python.org/3/library/concurrent.futures.html
- https://pypi.org/project/multiprocess/
- https://docs.python.org/3/howto/free-threading-python.html
- https://peps.python.org/pep-0703/
- https://py-free-threading.github.io/

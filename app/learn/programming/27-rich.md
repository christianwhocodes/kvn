<!-- ramani: app/learn/programming/27-rich.md -->
⬅️ [Back to Python Notes](README.md)

---

# Python: rich (Beautiful Terminal Output)

## Contents

- [What is rich?](#what-is-rich)
- [Installation (pip/uv)](#installation-pipuv)
- [Console Printing](#console-printing)
- [Markup](#markup)
- [Tables](#tables)
- [Progress Bars](#progress-bars)
- [Panels](#panels)
- [Status (Spinners)](#status-spinners)
- [Better Tracebacks](#better-tracebacks)
- [CLI Example (argparse + rich)](#cli-example-argparse--rich)
- [References](#references)

---

## What is rich?

`rich` is a Python library for **beautiful terminal formatting**:

- Color and style
- Tables
- Progress bars
- Panels
- Pretty tracebacks

It’s especially useful for CLIs.

[↑ Back to Contents](#contents)

---

## Installation (pip/uv)

With pip:

```bash
python -m pip install rich
```

With uv:

```bash
uv pip install rich
```

[↑ Back to Contents](#contents)

---

## Console Printing

Basic usage:

```py
from rich.console import Console

console = Console()
console.print("Hello, [bold magenta]rich[/]!")
```

`Console.print()` supports styles and richer rendering than plain `print()`.

[↑ Back to Contents](#contents)

---

## Markup

`rich` supports a markup syntax inside strings:

```py
from rich.console import Console

console = Console()
console.print("[green]Success[/green]")
console.print("[bold red]Error:[/] Something went wrong")
```

If you’re printing user-provided text, consider escaping it or avoid markup to prevent accidental formatting.

[↑ Back to Contents](#contents)

---

## Tables

```py
from rich.console import Console
from rich.table import Table

console = Console()

table = Table(title="Scores")
table.add_column("Name", style="cyan")
table.add_column("Score", justify="right")

table.add_row("Ada", "12")
table.add_row("Chris", "25")

console.print(table)
```

[↑ Back to Contents](#contents)

---

## Progress Bars

```py
import time
from rich.progress import track

for _ in track(range(100), description="Working..."):
    time.sleep(0.01)
```

[↑ Back to Contents](#contents)

---

## Panels

```py
from rich.console import Console
from rich.panel import Panel

console = Console()
console.print(Panel.fit("Important message", title="Notice"))
```

[↑ Back to Contents](#contents)

---

## Status (Spinners)

Yes — `rich` includes a **status spinner** that’s perfect for “doing work…” moments in CLIs.

The easiest way is `console.status(...)` as a context manager:

```py
import time
from rich.console import Console

console = Console()

with console.status("Loading...", spinner="dots"):
    time.sleep(1.5)

console.print("[green]Done[/green]")
```

You can also use `rich.status.Status` directly:

```py
import time
from rich.console import Console
from rich.status import Status

console = Console()

status = Status("Working...", console=console, spinner="line")
status.start()
try:
    time.sleep(1)
finally:
    status.stop()
```

[↑ Back to Contents](#contents)

---

## Better Tracebacks

Enable nicer tracebacks globally:

```py
from rich.traceback import install

install(show_locals=True)

# Now exceptions will render with a rich traceback.
```

Or print an exception using the console:

```py
from rich.console import Console

console = Console()

try:
    1 / 0
except Exception:
    console.print_exception(show_locals=True)
```

[↑ Back to Contents](#contents)

---

## CLI Example (argparse + rich)

A minimal pattern for a CLI command is:

- parse args with `argparse`
- use `Console` for output
- use `console.status()` for “working” feedback
- use `console.print_exception()` for helpful errors

```py
import argparse
import time
from rich.console import Console


def main() -> None:
    parser = argparse.ArgumentParser(description="Demo CLI with rich")
    parser.add_argument("name", help="Who to greet")
    args = parser.parse_args()

    console = Console()

    try:
        with console.status("Preparing...", spinner="dots"):
            time.sleep(0.5)
        console.print(f"Hello, [bold cyan]{args.name}[/]!")
    except Exception:
        console.print_exception(show_locals=False)


if __name__ == "__main__":
    main()
```

[↑ Back to Contents](#contents)

---

## References

- https://rich.readthedocs.io/
- https://github.com/Textualize/rich

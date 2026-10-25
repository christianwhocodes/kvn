<!-- ramani: app/learn/programming/20-argparse.md -->
⬅️ [Back to Python Notes](README.md)

---

# Python: argparse

## Contents

- [sys.argv vs argparse](#sysargv-vs-argparse)
- [sys.argv Basics](#sysargv-basics)
- [A Minimal CLI](#a-minimal-cli)
- [Positional Arguments](#positional-arguments)
- [Optional Flags](#optional-flags)
- [Short and Long Names, dest, metavar](#short-and-long-names-dest-metavar)
- [Types, Choices, Defaults](#types-choices-defaults)
- [nargs — Multiple Values](#nargs--multiple-values)
- [Actions](#actions)
- [Required Optional Arguments](#required-optional-arguments)
- [Mutually Exclusive Groups](#mutually-exclusive-groups)
- [Argument Groups](#argument-groups)
- [Subcommands](#subcommands)
- [Custom Type Validators](#custom-type-validators)
- [Post-parse Validation](#post-parse-validation)
- [Namespace Objects and Type Hints](#namespace-objects-and-type-hints)
- [Customising the Parser](#customising-the-parser)
- [References](#references)

---

## sys.argv vs argparse

|                     | `sys.argv`          | `argparse`           |
| ------------------- | ------------------- | -------------------- |
| **Type**            | Raw list of strings | Full-featured parser |
| **Help**            | Manual              | Automatic (`--help`) |
| **Type conversion** | Manual              | Built-in             |
| **Validation**      | Manual              | Built-in             |
| **Error messages**  | Manual              | Automatic            |
| **Subcommands**     | Manual/complex      | Built-in             |

Use `sys.argv` for throwaway scripts with 1–2 simple positional arguments. Use `argparse` for everything else.

[↑ Back to Contents](#contents)

---

## sys.argv Basics

`sys.argv` is a list of strings. `sys.argv[0]` is always the script name; actual arguments start at `sys.argv[1]`. All values are strings — type conversion is manual.

```py
import sys

# python script.py arg1 arg2 arg3
# sys.argv = ['script.py', 'arg1', 'arg2', 'arg3']

program = sys.argv[0]       # 'script.py'
args    = sys.argv[1:]      # ['arg1', 'arg2', 'arg3']
count   = len(sys.argv) - 1 # 3
```

**Single required argument:**

```py
import sys

if len(sys.argv) != 2:
    print("Usage: python backup.py <directory>")
    sys.exit(1)

directory = sys.argv[1]
print(f"Backing up: {directory}")
```

**Optional argument with a default:**

```py
name = sys.argv[1] if len(sys.argv) > 1 else "World"
print(f"Hello, {name}!")
```

**Variable number of arguments:**

```py
if len(sys.argv) < 2:
    print("Usage: python sum.py <n1> <n2> ...")
    sys.exit(1)

try:
    total = sum(float(n) for n in sys.argv[1:])
    print(f"Sum: {total}")
except ValueError:
    print("Error: all arguments must be numbers")
    sys.exit(1)
```

[↑ Back to Contents](#contents)

---

## A Minimal CLI

```py
import argparse


def main() -> None:
    parser = argparse.ArgumentParser(description="Demo CLI")
    parser.add_argument("name", help="Name to greet")

    args = parser.parse_args()
    print(f"Hello, {args.name}!")


if __name__ == "__main__":
    main()
```

```bash
python app.py Chris        # Hello, Chris!
python app.py --help       # auto-generated help
```

[↑ Back to Contents](#contents)

---

## Positional Arguments

Positional arguments are required by default and matched by position.

```py
parser.add_argument("input",  help="input file path")
parser.add_argument("output", help="output file path")
```

```bash
python script.py data.csv results.json
# args.input  = 'data.csv'
# args.output = 'results.json'
```

[↑ Back to Contents](#contents)

---

## Optional Flags

```py
parser.add_argument("--verbose", action="store_true", help="enable verbose output")
```

```bash
python script.py --verbose   # args.verbose = True
python script.py             # args.verbose = False
```

[↑ Back to Contents](#contents)

---

## Short and Long Names, dest, metavar

```py
# Short form -o, long form --output, stored as args.output_file
parser.add_argument(
    "--output", "-o",
    dest="output_file",   # attribute name on args namespace
    metavar="FILE",       # placeholder shown in help
    help="output file path",
)

# Access via dest name
print(args.output_file)
```

Use `%(default)s` in help text to show the default value automatically:

```py
parser.add_argument("--threads", type=int, default=4,
                    help="worker threads (default: %(default)s)")
```

[↑ Back to Contents](#contents)

---

## Types, Choices, Defaults

```py
from pathlib import Path

parser.add_argument("--count",  type=int,   default=1)
parser.add_argument("--ratio",  type=float, default=0.5)
parser.add_argument("--path",   type=Path)

parser.add_argument("--mode",   choices=["dev", "prod"],          default="dev")
parser.add_argument("--format", choices=["json", "xml", "yaml"],  default="json")
parser.add_argument("--level",  choices=[1, 2, 3, 4, 5], type=int)
```

> **Caution:** Never use `type=bool` — `bool("False")` is `True`. Use `action="store_true"` for boolean flags instead.

[↑ Back to Contents](#contents)

---

## nargs — Multiple Values

```py
# One or more (list, at least one required)
parser.add_argument("files", nargs="+", help="files to process")

# Zero or more (list, may be empty)
parser.add_argument("--exclude", nargs="*", default=[])

# Exactly N values (list of length N)
parser.add_argument("--coordinates", nargs=2, type=float, metavar=("X", "Y"))

# Optional single value (? — value or const/default)
parser.add_argument("--config", nargs="?", const="default.conf", default="default.conf")
```

| `nargs` | Behaviour                                 |
| ------- | ----------------------------------------- |
| `N`     | Exactly N arguments → list                |
| `?`     | 0 or 1 argument → single value or `const` |
| `*`     | 0 or more → list                          |
| `+`     | 1 or more → list                          |

```bash
python script.py a.txt b.txt c.txt --exclude *.tmp *.log
# args.files   = ['a.txt', 'b.txt', 'c.txt']
# args.exclude = ['*.tmp', '*.log']
```

[↑ Back to Contents](#contents)

---

## Actions

```py
parser.add_argument("--verbose",  action="store_true")              # True when present
parser.add_argument("--no-color", action="store_false", dest="color")  # False when present
parser.add_argument("--debug",    action="store_const", const=42)

# Count repeated flags: -v, -vv, -vvv
parser.add_argument("-v", "--verbose", action="count", default=0)

# Collect repeated option into a list: --include x --include y
parser.add_argument("--include", action="append")

# Print version string and exit
parser.add_argument("--version", action="version", version="%(prog)s 2.0")
```

Verbosity levels using `count`:

```py
args = parser.parse_args()

if args.verbose == 0:
    print("normal output")
elif args.verbose == 1:
    print("verbose output")
elif args.verbose >= 2:
    print("debug output")
```

```bash
python script.py -vvv   # args.verbose = 3
```

[↑ Back to Contents](#contents)

---

## Required Optional Arguments

```py
parser.add_argument("--config", required=True, help="config file (required)")
```

```bash
python script.py
# error: the following arguments are required: --config
```

[↑ Back to Contents](#contents)

---

## Mutually Exclusive Groups

```py
group = parser.add_mutually_exclusive_group(required=True)
group.add_argument("--encrypt", action="store_true")
group.add_argument("--decrypt", action="store_true")
```

```bash
python script.py --encrypt --decrypt
# error: argument --decrypt: not allowed with argument --encrypt
```

[↑ Back to Contents](#contents)

---

## Argument Groups

Group arguments in the `--help` output for readability:

```py
parser = argparse.ArgumentParser(description="Database tool")

io_group = parser.add_argument_group("input/output options")
io_group.add_argument("--input",  help="input file")
io_group.add_argument("--output", help="output file")

db_group = parser.add_argument_group("database options")
db_group.add_argument("--host",     default="localhost")
db_group.add_argument("--port",     type=int, default=5432)
db_group.add_argument("--database", required=True)

log_group = parser.add_argument_group("logging options")
log_group.add_argument("-v", "--verbose", action="count", default=0)
log_group.add_argument("--log-file", help="log file path")
```

[↑ Back to Contents](#contents)

---

## Subcommands

Build tools with sub-commands (like `git commit`, `git push`):

```py
import argparse

parser = argparse.ArgumentParser(prog="mytool")
subparsers = parser.add_subparsers(dest="command", help="available commands")

# 'init' sub-command
init_parser = subparsers.add_parser("init", help="initialise repository")
init_parser.add_argument("--bare", action="store_true")

# 'commit' sub-command
commit_parser = subparsers.add_parser("commit", help="record changes")
commit_parser.add_argument("-m", "--message", required=True)

# 'clone' sub-command
clone_parser = subparsers.add_parser("clone", help="clone a repository")
clone_parser.add_argument("url")
clone_parser.add_argument("directory", nargs="?")

args = parser.parse_args()

if args.command == "init":
    print(f"Init (bare={args.bare})")
elif args.command == "commit":
    print(f"Commit: {args.message}")
elif args.command == "clone":
    print(f"Clone {args.url}")
else:
    parser.print_help()
```

```bash
python mytool.py commit -m "Initial commit"
python mytool.py clone https://github.com/user/repo.git myproject
python mytool.py --help
```

[↑ Back to Contents](#contents)

---

## Custom Type Validators

Pass any callable as `type=`. Raise `argparse.ArgumentTypeError` to report invalid values:

```py
import argparse, re
from pathlib import Path


def positive_int(value: str) -> int:
    try:
        n = int(value)
        if n <= 0:
            raise argparse.ArgumentTypeError(f"{value} must be a positive integer")
        return n
    except ValueError:
        raise argparse.ArgumentTypeError(f"{value} is not an integer")


def existing_file(value: str) -> Path:
    path = Path(value)
    if not path.is_file():
        raise argparse.ArgumentTypeError(f"File not found: {value}")
    return path


def valid_email(value: str) -> str:
    if not re.match(r"^[\w.+-]+@[\w.-]+\.[a-zA-Z]{2,}$", value):
        raise argparse.ArgumentTypeError(f"Invalid email: {value}")
    return value


parser = argparse.ArgumentParser()
parser.add_argument("--threads", type=positive_int)
parser.add_argument("--input",   type=existing_file)
parser.add_argument("--email",   type=valid_email)
```

You can also use a factory function to parametrise validation:

```py
def range_float(lo: float, hi: float):  # returns Callable[[str], float]
    def validate(value: str) -> float:
        try:
            f = float(value)
        except ValueError:
            raise argparse.ArgumentTypeError(f"{value} must be a number")
        if not lo <= f <= hi:
            raise argparse.ArgumentTypeError(f"{value} must be between {lo} and {hi}")
        return f
    return validate

parser.add_argument("--probability", type=range_float(0.0, 1.0))
```

[↑ Back to Contents](#contents)

---

## Post-parse Validation

For cross-argument constraints, validate after `parse_args()` and call `parser.error()` to get consistent formatting:

```py
from pathlib import Path
import argparse, sys

parser = argparse.ArgumentParser()
parser.add_argument("--input",     type=Path)
parser.add_argument("--output",    type=Path)
parser.add_argument("--overwrite", action="store_true")

args = parser.parse_args()

if args.input and not args.input.exists():
    parser.error(f"input file not found: {args.input}")

if args.output and args.output.exists() and not args.overwrite:
    parser.error(f"output file exists: {args.output}. Use --overwrite to replace.")

if args.input and args.output and args.input.resolve() == args.output.resolve():
    parser.error("input and output must be different files")
```

[↑ Back to Contents](#contents)

---

## Namespace Objects and Type Hints

`parse_args()` returns an `argparse.Namespace` object. Access arguments as attributes:

```py
import argparse

parser = argparse.ArgumentParser()
parser.add_argument("--name")
parser.add_argument("--age", type=int)

args = parser.parse_args(["--name", "Alice", "--age", "30"])

print(args.name)   # 'Alice'
print(args.age)    # 30

# Convert to dict
print(vars(args))  # {'name': 'Alice', 'age': 30}

# Provide a pre-populated namespace (useful for merging config + CLI)
defaults = argparse.Namespace(name="Bob", age=25)
args = parser.parse_args(["--age", "30"], namespace=defaults)
print(args.name)   # 'Bob'   (from namespace)
print(args.age)    # 30      (from command-line)
```

Use `argparse.Namespace` and `argparse.ArgumentParser` as type hints in function signatures:

```py
import argparse
from pathlib import Path


def setup_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(description="My tool")
    parser.add_argument("--input", type=Path)
    parser.add_argument("--verbose", action="store_true")
    return parser


def validate_args(args: argparse.Namespace) -> None:
    if args.input and not args.input.exists():
        raise SystemExit(f"Error: {args.input} not found")


def run(args: argparse.Namespace) -> int:
    validate_args(args)
    print(f"Processing {args.input}")
    return 0


if __name__ == "__main__":
    args = setup_parser().parse_args()
    raise SystemExit(run(args))
```

[↑ Back to Contents](#contents)

---

## Customising the Parser

```py
parser = argparse.ArgumentParser(
    prog="myapp",
    description="What the program does",
    epilog="""
Examples:
  %(prog)s --input data.csv --output results.json
  %(prog)s -i data.csv -o results.json --verbose
    """,
    formatter_class=argparse.RawDescriptionHelpFormatter,  # preserve epilog formatting
    allow_abbrev=False,   # require full option names
    exit_on_error=False,  # raise exception instead of sys.exit on error (Python 3.9+)
)
```

[↑ Back to Contents](#contents)

---

## References

- https://docs.python.org/3/library/argparse.html

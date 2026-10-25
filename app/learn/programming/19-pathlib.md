<!-- ramani: app/learn/programming/19-pathlib.md -->
⬅️ [Back to Python Notes](README.md)

---

# Python: pathlib

## Contents

- [Why pathlib](#why-pathlib)
- [Creating Paths](#creating-paths)
- [Path Properties](#path-properties)
- [Modifying Paths](#modifying-paths)
- [Absolute, Relative, and Resolved Paths](#absolute-relative-and-resolved-paths)
- [Checking Files and Folders](#checking-files-and-folders)
- [File Metadata](#file-metadata)
- [Reading and Writing](#reading-and-writing)
- [Directory Operations](#directory-operations)
- [Listing and Traversal](#listing-and-traversal)
- [Glob and rglob](#glob-and-rglob)
- [Copying, Moving, and Deleting](#copying-moving-and-deleting)
- [References](#references)

---

## Why pathlib

`pathlib` provides an object-oriented API for paths that is more readable and safer than string manipulation with `os.path`.

```py
# os.path — clunky
import os
path = os.path.join("folder", "subfolder", "file.txt")
directory = os.path.dirname(path)
filename = os.path.basename(path)

# pathlib — clean and intuitive
from pathlib import Path
path = Path("folder") / "subfolder" / "file.txt"
directory = path.parent
filename = path.name
```

Path objects are **immutable** — operations always return a new Path object.

[↑ Back to Contents](#contents)

---

## Creating Paths

```py
from pathlib import Path

# From string
p = Path("folder/file.txt")

# Joining with / operator (preferred)
p = Path("folder") / "subfolder" / "file.txt"

# From multiple arguments
p = Path("folder", "subfolder", "file.txt")

# Current working directory and home
cwd  = Path.cwd()
home = Path.home()

# Common home subdirectories
docs      = Path.home() / "Documents"
downloads = Path.home() / "Downloads"

# Expand ~ in paths
config = Path("~/.config/myapp/settings.json").expanduser()
# combine with resolve() to also normalise .. and symlinks
clean = Path("~/projects/../documents/file.txt").expanduser().resolve()
```

[↑ Back to Contents](#contents)

---

## Path Properties

```py
from pathlib import Path

p = Path("/home/user/documents/report.txt")

p.name     # 'report.txt'   — filename with extension
p.stem     # 'report'       — filename without extension
p.suffix   # '.txt'         — last extension
p.suffixes # ['.txt']       — all extensions
p.parent   # /home/user/documents
p.parts    # ('/', 'home', 'user', 'documents', 'report.txt')
p.root     # '/'
p.anchor   # '/'  (includes drive letter on Windows: 'C:\\')
```

For files with multiple extensions (e.g. `.tar.gz`):

```py
p = Path("archive.tar.gz")
p.suffix    # '.gz'
p.suffixes  # ['.tar', '.gz']
p.stem      # 'archive.tar'

# Strip all extensions
base = Path(p.stem).stem   # 'archive'
```

[↑ Back to Contents](#contents)

---

## Modifying Paths

Path methods return new objects — they never mutate the original.

```py
from pathlib import Path

p = Path("folder/document.txt")

p.with_name("report.txt")  # folder/report.txt
p.with_suffix(".md")        # folder/document.md
p.with_suffix("")           # folder/document  (removes extension)
p.with_stem("article")      # folder/article.txt  (Python 3.9+)
```

[↑ Back to Contents](#contents)

---

## Absolute, Relative, and Resolved Paths

```py
from pathlib import Path

p = Path("folder/file.txt")

p.resolve()        # absolute path, resolves symlinks and removes . / ..
p.absolute()       # absolute path, does NOT resolve symlinks
p.is_absolute()    # True / False

# Make a path relative to a base
base = Path("/home/user/projects")
full = Path("/home/user/projects/myapp/src/main.py")
full.relative_to(base)           # myapp/src/main.py

# Check if a path is inside another (Python 3.9+)
full.is_relative_to(base)        # True

# Walk up through all parents
for parent in Path("a/b/c/file.txt").parents:
    print(parent)  # a/b/c  →  a/b  →  a  →  .
```

[↑ Back to Contents](#contents)

---

## Checking Files and Folders

```py
from pathlib import Path

p = Path("data/input.txt")

p.exists()     # True if anything exists at this path
p.is_file()    # True if a regular file
p.is_dir()     # True if a directory
p.is_symlink() # True if a symbolic link
```

Create directories:

```py
Path("output").mkdir()                          # single directory
Path("parent/child/grandchild").mkdir(parents=True, exist_ok=True)
```

[↑ Back to Contents](#contents)

---

## File Metadata

```py
from pathlib import Path
from datetime import datetime

p = Path("document.txt")

if p.exists():
    s = p.stat()
    print(s.st_size)                              # size in bytes
    print(datetime.fromtimestamp(s.st_mtime))     # last modified
    print(datetime.fromtimestamp(s.st_atime))     # last accessed
    print(oct(s.st_mode))                         # permissions

    # Change permissions (Unix)
    p.chmod(0o644)   # rw-r--r--
```

[↑ Back to Contents](#contents)

---

## Reading and Writing

`read_text` / `write_text` are concise alternatives to `open()` for simple cases.

```py
from pathlib import Path

p = Path("notes.txt")

# Write (overwrites)
p.write_text("Hello\n", encoding="utf-8")

# Read entire file
text = p.read_text(encoding="utf-8")

# Read as lines
lines = p.read_text(encoding="utf-8").splitlines()

# Binary
p.write_bytes(b"\x89PNG\r\n\x1a\n")
data = p.read_bytes()
```

For append mode or other open() flags, use `path.open()`:

```py
with p.open("a", encoding="utf-8") as f:
    f.write("Appended line\n")
```

Create parent directories before writing to a nested path:

```py
nested = Path("parent/child/file.txt")
nested.parent.mkdir(parents=True, exist_ok=True)
nested.write_text("content", encoding="utf-8")
```

[↑ Back to Contents](#contents)

---

## Directory Operations

```py
from pathlib import Path
import shutil

# List immediate contents
for item in Path(".").iterdir():
    print(item)

# Separate files and directories
files = [f for f in Path(".").iterdir() if f.is_file()]
dirs  = [d for d in Path(".").iterdir() if d.is_dir()]

# Sort by modification time
recent = sorted(files, key=lambda f: f.stat().st_mtime, reverse=True)
```

[↑ Back to Contents](#contents)

---

## Listing and Traversal

`glob()` matches within the current directory only; `rglob()` recurses into subdirectories.

```py
from pathlib import Path

root = Path(".")

# Non-recursive — current directory only
for p in root.glob("*.md"):
    print(p)

# Recursive — all subdirectories
for p in root.rglob("*.py"):
    print(p)

# Common patterns
root.glob("test_*.py")          # files starting with test_
root.glob("[0-9]*.txt")         # files starting with a digit
root.rglob("__init__.py")       # all __init__.py files in tree
root.rglob("src/*.py")          # .py files inside any src/ directory

# Files only (rglob("*") includes directories too)
all_files = [f for f in root.rglob("*") if f.is_file()]

# Exclude hidden files
visible = [f for f in root.rglob("*") if f.is_file() and not f.name.startswith(".")]
```

`path.match()` tests whether a path matches a pattern:

```py
p = Path("folder/subfolder/test_file.py")
p.match("*.py")             # True
p.match("test_*.py")        # True
p.match("folder/*/test_*.py")  # True
```

[↑ Back to Contents](#contents)

---

## Copying, Moving, and Deleting

pathlib handles renaming/moving natively; copying still requires `shutil`.

```py
from pathlib import Path
import shutil

src = Path("source.txt")
dst = Path("destination.txt")

# Copy (requires shutil)
shutil.copy2(src, dst)                  # content + metadata
shutil.copy2(src, Path("backup/"))      # copy into directory

# Rename / move (same filesystem)
src.rename(dst)                         # fails if dst exists
src.replace(dst)                        # overwrites dst

# Delete
src.unlink()                            # delete a file
src.unlink(missing_ok=True)             # ignore if already gone (Python 3.8+)
Path("empty_dir").rmdir()              # delete empty directory
shutil.rmtree(Path("full_dir"))         # ⚠️ delete directory and all contents
```

Symbolic links:

```py
Path("link.txt").symlink_to(Path("original.txt"))
Path("link.txt").is_symlink()           # True
Path("link.txt").readlink()             # Python 3.9+
Path("link.txt").resolve()              # absolute path of the target
Path("link.txt").unlink()              # removes the link, not the target
```

Temporary directories (use as context managers so they clean up automatically):

```py
import tempfile

with tempfile.TemporaryDirectory() as tmpdir:
    tmp = Path(tmpdir) / "work.txt"
    tmp.write_text("temporary data")
# directory and everything in it is deleted here
```

[↑ Back to Contents](#contents)

---

## References

- https://docs.python.org/3/library/pathlib.html

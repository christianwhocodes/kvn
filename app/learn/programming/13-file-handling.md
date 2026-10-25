<!-- ramani: app/learn/programming/13-file-handling.md -->
⬅️ [Back to Python Notes](README.md)

---

# Python: File Handling

## Contents

- [Text vs Binary Files](#text-vs-binary-files)
- [File Modes](#file-modes)
- [Opening Files with with](#opening-files-with-with)
- [Reading Files](#reading-files)
- [Writing Files](#writing-files)
- [Append Mode](#append-mode)
- [Working with Encodings](#working-with-encodings)
- [File Management with shutil](#file-management-with-shutil)
- [Error Handling](#error-handling)
- [Common Patterns](#common-patterns)
- [References](#references)

---

## Text vs Binary Files

**Text files** contain human-readable characters, use encoding (usually UTF-8), and have OS-dependent line endings (`\n` on Unix, `\r\n` on Windows). Examples: `.txt`, `.py`, `.csv`, `.json`.

**Binary files** contain raw bytes with no encoding or decoding. Examples: `.jpg`, `.pdf`, `.zip`, `.mp3`.

```py
# Text file — read() returns str
with open("text.txt", "r", encoding="utf-8") as f:
    content = f.read()

# Binary file — read() returns bytes
with open("image.jpg", "rb") as f:
    content = f.read()
```

[↑ Back to Contents](#contents)

---

## File Modes

| Mode | Read | Write | Creates if missing   | Overwrites | Position |
| ---- | ---- | ----- | -------------------- | ---------- | -------- |
| `r`  | ✅   | ❌    | ❌                   | ❌         | Start    |
| `w`  | ❌   | ✅    | ✅                   | ✅         | Start    |
| `a`  | ❌   | ✅    | ✅                   | ❌         | End      |
| `x`  | ❌   | ✅    | ✅ (fails if exists) | ❌         | Start    |
| `r+` | ✅   | ✅    | ❌                   | ❌         | Start    |
| `w+` | ✅   | ✅    | ✅                   | ✅         | Start    |
| `a+` | ✅   | ✅    | ✅                   | ❌         | End      |

Add `b` for binary mode: `rb`, `wb`, `ab`, `rb+`, etc.

```py
# Exclusive create — raises FileExistsError if file already exists
try:
    with open("new.txt", "x", encoding="utf-8") as f:
        f.write("Only written if new\n")
except FileExistsError:
    print("File already exists")
```

[↑ Back to Contents](#contents)

---

## Opening Files with with

Always use a context manager — the file is closed automatically even if an exception occurs.

```py
with open("notes.txt", "r", encoding="utf-8") as f:
    data = f.read()
# f.closed is True here
```

You can open multiple files in one `with` statement:

```py
with open("input.txt", "r", encoding="utf-8") as infile, \
     open("output.txt", "w", encoding="utf-8") as outfile:
    outfile.write(infile.read().upper())
```

[↑ Back to Contents](#contents)

---

## Reading Files

Read entire file as a string:

```py
with open("notes.txt", "r", encoding="utf-8") as f:
    text = f.read()
```

Read a fixed number of characters:

```py
with open("notes.txt", "r", encoding="utf-8") as f:
    chunk = f.read(100)  # first 100 characters
```

Iterate line by line (most memory-efficient, preferred for large files):

```py
with open("notes.txt", "r", encoding="utf-8") as f:
    for line in f:
        print(line.rstrip("\n"))
```

Read all lines into a list:

```py
with open("notes.txt", "r", encoding="utf-8") as f:
    lines = f.readlines()  # each element includes the \n

clean = [line.rstrip("\n") for line in lines]
```

Read one line at a time with `readline()`:

```py
with open("notes.txt", "r", encoding="utf-8") as f:
    first = f.readline()   # includes \n
    second = f.readline()  # '' when EOF
```

### File position

```py
with open("notes.txt", "r", encoding="utf-8") as f:
    f.read(10)
    print(f.tell())   # 10
    f.seek(0)         # back to start
    f.seek(5, 1)      # 5 forward from current
    f.seek(-10, 2)    # 10 before end
```

### Reading CSV and JSON

```py
import csv, json

# CSV — row as list
with open("data.csv", "r", encoding="utf-8", newline="") as f:
    for row in csv.reader(f):
        print(row)

# CSV — row as dict
with open("data.csv", "r", encoding="utf-8", newline="") as f:
    for row in csv.DictReader(f):
        print(row["name"], row["age"])

# JSON
with open("data.json", "r", encoding="utf-8") as f:
    data = json.load(f)
```

> Use `newline=""` when opening CSV files so the csv module handles line endings correctly.

[↑ Back to Contents](#contents)

---

## Writing Files

`write()` does **not** add newlines automatically:

```py
# ❌ Produces "Line 1Line 2"
with open("out.txt", "w", encoding="utf-8") as f:
    f.write("Line 1")
    f.write("Line 2")

# ✅ Correct
with open("out.txt", "w", encoding="utf-8") as f:
    f.write("Line 1\n")
    f.write("Line 2\n")
```

`writelines()` also does not add newlines — include them in the strings:

```py
lines = ["one", "two", "three"]
with open("out.txt", "w", encoding="utf-8") as f:
    f.writelines(line + "\n" for line in lines)
```

`print()` to a file adds newlines automatically and converts objects to strings:

```py
with open("out.txt", "w", encoding="utf-8") as f:
    print("Hello", file=f)
    print("multiple", "values", file=f)  # separated by space
```

### Writing CSV and JSON

```py
import csv, json

# CSV rows
data = [["Name", "Age"], ["Alice", 30], ["Bob", 25]]
with open("out.csv", "w", encoding="utf-8", newline="") as f:
    csv.writer(f).writerows(data)

# CSV dicts
rows = [{"name": "Alice", "age": 30}, {"name": "Bob", "age": 25}]
with open("out.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.DictWriter(f, fieldnames=["name", "age"])
    writer.writeheader()
    writer.writerows(rows)

# JSON (indent for human-readable output)
with open("data.json", "w", encoding="utf-8") as f:
    json.dump({"key": "value"}, f, indent=2)
```

### Flushing

Writes are buffered in memory until the context exits. Call `flush()` to force an immediate disk write — useful for logs or real-time monitoring:

```py
with open("log.txt", "w", encoding="utf-8") as f:
    f.write("Starting...\n")
    f.flush()  # written to disk now
```

[↑ Back to Contents](#contents)

---

## Append Mode

Append adds to the end of the file and creates it if it doesn't exist:

```py
with open("log.txt", "a", encoding="utf-8") as f:
    f.write("new entry\n")
```

[↑ Back to Contents](#contents)

---

## Working with Encodings

Always specify `encoding="utf-8"` explicitly — omitting it uses a platform-dependent default (e.g. `cp1252` on Windows).

```py
# ❌ Platform-dependent
with open("data.txt", "r") as f:
    content = f.read()

# ✅ Explicit
with open("data.txt", "r", encoding="utf-8") as f:
    content = f.read()
```

Handle encoding errors with the `errors` parameter:

```py
# Skip invalid characters
with open("data.txt", "r", encoding="utf-8", errors="ignore") as f:
    content = f.read()

# Replace invalid characters with \ufffd (the replacement character)
with open("data.txt", "r", encoding="utf-8", errors="replace") as f:
    content = f.read()

# Raise UnicodeDecodeError on any invalid byte (default)
with open("data.txt", "r", encoding="utf-8", errors="strict") as f:
    content = f.read()
```

For binary files, no encoding is needed:

```py
with open("image.png", "rb") as f:
    data = f.read()
```

[↑ Back to Contents](#contents)

---

## File Management with shutil

`shutil` provides high-level file and directory operations.

### Copying

```py
import shutil

shutil.copy("src.txt", "dst.txt")       # content + permissions
shutil.copy2("src.txt", "dst.txt")      # content + permissions + timestamps (use for backups)
shutil.copyfile("src.txt", "dst.txt")   # content only

# Copy entire directory tree
shutil.copytree("src_dir", "dst_dir")

# Copy tree, skipping certain files
shutil.copytree(
    "src_dir", "dst_dir",
    ignore=shutil.ignore_patterns("*.tmp", ".DS_Store"),
)
```

### Moving and renaming

```py
shutil.move("old.txt", "new.txt")       # rename
shutil.move("file.txt", "folder/")      # move into directory
shutil.move("file.txt", "folder/new.txt")  # move and rename
```

### Deleting

```py
import os

os.remove("file.txt")           # delete a file
os.rmdir("empty_folder")        # delete an empty directory

shutil.rmtree("folder")         # ⚠️ permanently deletes directory and all contents
shutil.rmtree("folder", ignore_errors=True)  # same, but silently ignores errors
```

### Disk usage

```py
usage = shutil.disk_usage("/")
print(f"Free: {usage.free / (1024**3):.2f} GB")
```

### Archives

```py
# Create
shutil.make_archive("backup", "zip", "folder_to_archive")   # → backup.zip
shutil.make_archive("backup", "gztar", "folder")            # → backup.tar.gz

# Extract
shutil.unpack_archive("backup.zip", "extracted_folder")
```

Supported formats: `zip`, `tar`, `gztar`, `bztar`, `xztar`.

[↑ Back to Contents](#contents)

---

## Error Handling

Common exceptions:

| Exception            | Cause                                      |
| -------------------- | ------------------------------------------ |
| `FileNotFoundError`  | File doesn't exist                         |
| `PermissionError`    | No access rights                           |
| `FileExistsError`    | File already exists (e.g. `x` mode)        |
| `IsADirectoryError`  | Expected a file, got a directory           |
| `UnicodeDecodeError` | Wrong encoding                             |
| `OSError`            | General OS-level failure (disk full, etc.) |

```py
try:
    with open("file.txt", "r", encoding="utf-8") as f:
        content = f.read()
except FileNotFoundError:
    print("File not found")
except PermissionError:
    print("Permission denied")
except Exception as e:
    print(f"Unexpected error: {e}")
```

[↑ Back to Contents](#contents)

---

## Common Patterns

**Process a large file without loading it all into memory:**

```py
with open("huge.txt", "r", encoding="utf-8") as f:
    for line in f:
        process(line)
```

**Safe atomic write** — write to a temp file first, then replace, so a crash mid-write never corrupts the original:

```py
import os, tempfile, shutil

def safe_write(filename: str, content: str) -> None:
    dir_name = os.path.dirname(filename) or "."
    with tempfile.NamedTemporaryFile(
        mode="w", encoding="utf-8", dir=dir_name, delete=False
    ) as tmp:
        tmp.write(content)
        tmp_path = tmp.name
    try:
        shutil.move(tmp_path, filename)
    except Exception:
        os.remove(tmp_path)
        raise

safe_write("important.txt", "critical data")
```

**Create a file only if it doesn't already exist:**

```py
# Option A: explicit check
import os
if not os.path.exists("log.txt"):
    open("log.txt", "w").close()

# Option B: 'a' mode creates the file automatically
with open("log.txt", "a", encoding="utf-8") as f:
    f.write("entry\n")
```

[↑ Back to Contents](#contents)

---

## References

- https://docs.python.org/3/tutorial/inputoutput.html#reading-and-writing-files
- https://docs.python.org/3/library/functions.html#open
- https://docs.python.org/3/library/shutil.html

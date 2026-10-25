<!-- ramani: app/learn/programming/18-zip-and-unzip.md -->
⬅️ [Back to Python Notes](README.md)

---

# Python: Zip / Unzip

## Contents

- [Creating a Zip File](#creating-a-zip-file)
- [Listing Zip Contents](#listing-zip-contents)
- [Extracting (Unzipping)](#extracting-unzipping)
- [Reading a File Inside a Zip](#reading-a-file-inside-a-zip)
- [References](#references)

---

## Creating a Zip File

Use the standard library `zipfile` module.

```py
from zipfile import ZipFile

files = ["a.txt", "b.txt"]

with ZipFile("archive.zip", "w") as z:
    for path in files:
        z.write(path)
```

If you want compression:

```py
from zipfile import ZIP_DEFLATED, ZipFile

with ZipFile("archive.zip", "w", compression=ZIP_DEFLATED) as z:
    z.write("a.txt")
```

[↑ Back to Contents](#contents)

---

## Listing Zip Contents

```py
from zipfile import ZipFile

with ZipFile("archive.zip", "r") as z:
    print(z.namelist())
```

[↑ Back to Contents](#contents)

---

## Extracting (Unzipping)

```py
from zipfile import ZipFile

with ZipFile("archive.zip", "r") as z:
    z.extractall("output_folder")
```

Note: when unzipping files from untrusted sources, be cautious about path traversal (files with names like `../../something`).

[↑ Back to Contents](#contents)

---

## Reading a File Inside a Zip

```py
from zipfile import ZipFile

with ZipFile("archive.zip", "r") as z:
    with z.open("a.txt") as f:
        content = f.read().decode("utf-8")
        print(content)
```

[↑ Back to Contents](#contents)

---

## References

- https://docs.python.org/3/library/zipfile.html

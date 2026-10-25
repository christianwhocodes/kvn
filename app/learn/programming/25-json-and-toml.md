<!-- ramani: app/learn/programming/25-json-and-toml.md -->
⬅️ [Back to Python Notes](README.md)

---

# Python: Handling JSON, Handling TOML

## Contents

- [Reading and Writing JSON](#reading-and-writing-json)
- [Common JSON Options](#common-json-options)
- [Reading TOML with tomllib](#reading-toml-with-tomllib)
- [Writing TOML](#writing-toml)
- [References](#references)

---

## Reading and Writing JSON

```py
import json

# Read
with open("data.json", "r", encoding="utf-8") as f:
    data = json.load(f)

# Write
with open("out.json", "w", encoding="utf-8") as f:
    json.dump(data, f)
```

[↑ Back to Contents](#contents)

---

## Common JSON Options

Pretty printing:

```py
import json

data = {"name": "Chris", "age": 25}

text = json.dumps(data, indent=2)
print(text)
```

Keep Unicode characters readable:

```py
json.dumps({"greet": "こんにちは"}, ensure_ascii=False)
```

[↑ Back to Contents](#contents)

---

## Reading TOML with tomllib

Python 3.11+ includes `tomllib` for reading TOML.

```py
import tomllib

with open("pyproject.toml", "rb") as f:
    data = tomllib.load(f)

print(data["project"]["name"])
```

Note: `tomllib` expects **bytes**, so the file must be opened with `"rb"`.

[↑ Back to Contents](#contents)

---

## Writing TOML

The standard library **does not** include a TOML writer.

Simple options:

- Generate TOML manually for very small configs
- Use a third-party library (e.g. `tomlkit`) if you need robust TOML writing

[↑ Back to Contents](#contents)

---

## References

- https://docs.python.org/3/library/json.html
- https://docs.python.org/3/library/tomllib.html

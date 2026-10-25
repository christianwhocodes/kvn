<!-- ramani: app/learn/programming/17-dates-and-times.md -->
⬅️ [Back to Python Notes](README.md)

---

# Python: Dates and Times

## Contents

- [Core Concepts](#core-concepts)
- [datetime, date, time](#datetime-date-time)
- [Timedelta (Durations)](#timedelta-durations)
- [Unix Timestamps](#unix-timestamps)
- [Formatting with strftime](#formatting-with-strftime)
- [Parsing with strptime](#parsing-with-strptime)
- [ISO 8601 (Recommended)](#iso-8601-recommended)
- [Timezones (zoneinfo)](#timezones-zoneinfo)
- [Naive vs Aware Datetimes](#naive-vs-aware-datetimes)
- [CLI Example: Parse a Date](#cli-example-parse-a-date)
- [References](#references)

---

## Core Concepts

You’ll usually work with:

- **A point in time** → `datetime`
- **A calendar date** → `date`
- **A clock time** → `time`
- **A duration** → `timedelta`
- **A timezone** → `tzinfo` (use `zoneinfo.ZoneInfo`)

Rule of thumb:

- Store and communicate times in **UTC** when possible.
- Prefer **timezone-aware** datetimes for real-world times.
- Prefer **ISO 8601 strings** for APIs/config/logs.

[↑ Back to Contents](#contents)

---

## datetime, date, time

```py
from datetime import date, datetime, time

print(date.today())
print(datetime.now())
print(time(hour=9, minute=30))
```

Creating specific values:

```py
from datetime import date, datetime

birthday = date(2000, 1, 1)
meeting = datetime(2026, 6, 5, 14, 0, 0)
```

[↑ Back to Contents](#contents)

---

## Timedelta (Durations)

```py
from datetime import datetime, timedelta

now = datetime.now()

in_one_hour = now + timedelta(hours=1)
three_days_ago = now - timedelta(days=3)

print(in_one_hour)
print(three_days_ago)
```

You can also compare datetimes:

```py
from datetime import datetime

start = datetime.now()
end = datetime.now()
print(end >= start)
```

[↑ Back to Contents](#contents)

---

## Unix Timestamps

A Unix timestamp is seconds since 1970-01-01T00:00:00Z (UTC).

```py
from datetime import datetime, timezone

now_utc = datetime.now(timezone.utc)
print(now_utc.timestamp())

# Convert timestamp back to datetime (UTC)
ts = now_utc.timestamp()
back = datetime.fromtimestamp(ts, tz=timezone.utc)
print(back)
```

[↑ Back to Contents](#contents)

---

## Formatting with strftime

`strftime()` converts a date/datetime into a string.

```py
from datetime import datetime

dt = datetime(2026, 6, 5, 14, 30)

print(dt.strftime("%Y-%m-%d"))
print(dt.strftime("%Y-%m-%d %H:%M"))
```

Common codes:

- `%Y` year (4-digit)
- `%m` month (01-12)
- `%d` day (01-31)
- `%H` hour (00-23)
- `%M` minute (00-59)
- `%S` second (00-59)

[↑ Back to Contents](#contents)

---

## Parsing with strptime

`strptime()` converts a string into a datetime.

```py
from datetime import datetime

text = "2026-06-05 14:30"
dt = datetime.strptime(text, "%Y-%m-%d %H:%M")
print(dt)
```

Note: `strptime()` returns a **naive** datetime unless the format includes timezone info.

[↑ Back to Contents](#contents)

---

## ISO 8601 (Recommended)

ISO 8601 is a standard format like:

- `2026-06-05` (date)
- `2026-06-05T14:30:00` (datetime)
- `2026-06-05T14:30:00+00:00` (datetime with offset)

Python supports ISO parsing/formatting:

```py
from datetime import datetime, timezone

# Create a UTC datetime
now = datetime.now(timezone.utc)

# ISO string
text = now.isoformat()
print(text)

# Parse ISO (Python 3.11+ handles many common forms)
parsed = datetime.fromisoformat(text)
print(parsed)
```

If you want a very common UTC “Z” suffix (`...Z`), you can format it yourself:

```py
from datetime import datetime, timezone

dt = datetime.now(timezone.utc)
print(dt.isoformat().replace("+00:00", "Z"))
```

[↑ Back to Contents](#contents)

---

## Timezones (zoneinfo)

Use `zoneinfo` (Python 3.9+) for IANA timezones like `Africa/Johannesburg`.

```py
from datetime import datetime
from zoneinfo import ZoneInfo

za = ZoneInfo("Africa/Johannesburg")
now_za = datetime.now(za)
print(now_za)

utc = ZoneInfo("UTC")
now_utc = now_za.astimezone(utc)
print(now_utc)
```

[↑ Back to Contents](#contents)

---

## Naive vs Aware Datetimes

- **Naive** datetime: `tzinfo` is `None` → timezone is unknown
- **Aware** datetime: has `tzinfo` → unambiguous

```py
from datetime import datetime, timezone

naive = datetime.now()
aware = datetime.now(timezone.utc)

print(naive.tzinfo)  # None
print(aware.tzinfo)  # UTC
```

Avoid mixing naive and aware datetimes:

```py
# naive < aware  # TypeError in many cases
```

When in doubt for “real world” times, use timezone-aware and convert to UTC.

[↑ Back to Contents](#contents)

---

## CLI Example: Parse a Date

A simple pattern for CLIs is to accept an ISO date string and parse it.

```py
import argparse
from datetime import date


def main() -> None:
    parser = argparse.ArgumentParser(description="Parse an ISO date")
    parser.add_argument("date", help="Date in YYYY-MM-DD")
    args = parser.parse_args()

    try:
        d = date.fromisoformat(args.date)
    except ValueError:
        raise SystemExit("Invalid date. Use YYYY-MM-DD")

    print("Parsed date:", d)


if __name__ == "__main__":
    main()
```

[↑ Back to Contents](#contents)

---

## References

- https://docs.python.org/3/library/datetime.html
- https://docs.python.org/3/library/zoneinfo.html

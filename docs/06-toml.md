# TOML

TOML (Tom's Obvious, Minimal Language) is a text-based configuration file format designed to be easy to read and write, with unambiguous semantics and a straightforward mapping to data structures such as dictionaries. It was created in 2013 by Tom Preston-Werner (co-founder of GitHub) and is commonly used as an alternative to YAML, JSON, and INI for configuration files.

Here is a sample TOML file:

```toml
# Application configuration
title = "My App"
version = "1.2.0"
debug = false

[server]
host = "localhost"
port = 8080
ssl = true

[database]
server = "192.168.1.1"
ports = [5432, 5433]
enabled = true

[owner]
name = "Jane"
email = "jane@example.com"
```

Common applications include:

- Python project configuration (`pyproject.toml`)
- Rust package management (`Cargo.toml`) and toolchain configuration (`rust-toolchain.toml`)
- Hugo static site generator (`hugo.toml`)
- Ruff Python linter (`ruff.toml`)

## TOML Standard

| Version        | Year | Description                                                                                      |
|----------------|------|--------------------------------------------------------------------------------------------------|
| **TOML 0.5.0** | 2018 | Last numbered release before the 1.0 release candidates; required homogeneous arrays             |
| **TOML 1.0.0** | 2021 | First stable 1.0 release; allows mixed-type arrays                                               |
| **TOML 1.1.0** | 2025 | Multi-line inline tables, trailing commas in inline tables, `\xHH` and `\e` escape sequences, optional seconds in time values |

## Data Types

TOML supports the following scalar (single-value) types. Collection types (arrays, tables) are covered in later sections.

- **String** — a sequence of characters enclosed in double quotes (basic strings) or single quotes (literal strings). Basic strings support escape sequences such as `\n` and `\t`, while literal strings preserve backslashes without escape processing:

  ```toml
  name = "Jane"                  # basic string
  greeting = "Hello\nWorld"      # escape sequences processed

  path = 'C:\Users\docs\new'    # literal string, backslashes preserved
  regex = '\d+\.\d+'            # no double-escaping needed
  ```

  Literal strings are particularly useful for Windows paths and regular expressions.

- **Integer** — whole numbers, with optional underscores for readability:

  ```toml
  age = 28
  large_number = 1_000_000
  hex = 0xDEADBEEF
  ```

- **Float** — decimal numbers or scientific notation. TOML also supports `inf`, `-inf`, and `nan`:

  ```toml
  score = 9.5
  scientific = 1.2e-4
  positive_inf = inf
  negative_inf = -inf
  not_a_number = nan
  ```

- **Boolean** — `true` or `false` (always lowercase):

  ```toml
  enabled = true
  debug = false
  ```

- **Date and Time** — TOML natively supports four temporal types using syntax based on RFC 3339:

  ```toml
  created = 1979-05-27T07:32:00Z          # offset date-time
  updated = 1979-05-27T07:32:00           # local date-time
  birthday = 1979-05-27                   # local date
  alarm = 07:32:00                        # local time
  ```

  Since TOML 1.1, seconds can be omitted and default to zero (e.g., `07:32`).

### No Null Value

TOML does not support `null` or `None`. Every key must have an assigned value — leaving a key without a value (e.g., `foo =`) is a syntax error. To represent an optional or missing value, omit the key entirely from the file.

## Comments

Comments start with `#` and continue to the end of the line, except when `#` appears inside a string:

```toml
# This is a full-line comment
title = "My App"   # This is an inline comment
color = "#FF0000"  # The first # is part of the string
```

## Multi-line Strings

TOML supports multi-line strings using triple quotes:

- **Basic multi-line** (`"""`) — supports escape sequences:

  ```toml
  description = """
  This is a long
  description that spans
  multiple lines."""
  ```

- **Literal multi-line** (`'''`) — no escape processing, backslashes are preserved as written:

  ```toml
  message = '''
  This is a literal string.
  Backslashes such as \n and \t
  are preserved as written.'''
  ```

For both styles, the first newline immediately after the opening triple-quote delimiter is trimmed.

## Arrays

An array is an ordered list of values enclosed in square brackets, separated by commas:

```toml
numbers = [1, 2, 3]
fruits = ["apple", "banana", "cherry"]
empty = []
```

Since TOML 1.0, arrays can contain values of **mixed types**:

```toml
mixed = [1, "two", 3.0, true]
```

Arrays can also be nested:

```toml
matrix = [[1, 2], [3, 4], [5, 6]]
```

Trailing commas and multi-line formatting are allowed:

```toml
colors = [
    "red",
    "green",
    "blue",
]
```

## Tables

A table is a collection of key-value pairs grouped under a named header using square brackets. Tables organize related configuration into logical sections:

```toml
[database]
server = "192.168.1.1"
ports = [5432, 5433]
enabled = true
```

A standard table cannot be defined more than once at the same path. Nested tables use dot notation in the header:

```toml
[owner]
name = "Jane"

[owner.contact]
email = "jane@example.com"
phone = "123-456-7890"
```

This creates a `contact` subtable inside the `owner` table.

### Dotted Keys

TOML supports dotted keys to define nested structures without explicit table headers:

```toml
server.host = "localhost"
server.port = 8080
server.ssl = true
```

This is equivalent to:

```toml
[server]
host = "localhost"
port = 8080
ssl = true
```

### Inline Tables

For compact table definitions, TOML supports inline tables using curly braces. In TOML 1.0, inline tables are generally written on a single line without trailing commas. TOML 1.1 allows multi-line inline tables and trailing commas.

Compatible with TOML 1.0 and 1.1:

```toml
point = {x = 1, y = 2}
```

Requires TOML 1.1:

```toml
point = {
    x = 1,
    y = 2,
}
```

Inline tables are self-contained — additional keys cannot be added outside the definition:

```toml
point = {x = 1, y = 2}
# point.z = 3             # Invalid
```

## Array of Tables

An array of tables defines a list of table entries using double square brackets `[[table_name]]`. Each block represents one item in the array:

```toml
[[products]]
name = "Hammer"
price = 10.99

[[products]]
name = "Nail"
price = 0.10
```

This maps to a list of dictionaries in most languages:

```python
{"products": [{"name": "Hammer", "price": 10.99}, {"name": "Nail", "price": 0.10}]}
```

A nested table inside an array of tables is also supported. Declare the array with double brackets, then define a subtable with single brackets:

```toml
[[servers]]
name = "web-server"
ip = "192.168.1.10"

  [servers.config]
  port = 8080
  ssl = true

[[servers]]
name = "db-server"
ip = "192.168.1.20"

  [servers.config]
  port = 5432
  ssl = false
```

## Working with TOML in Python

Since Python 3.11, the built-in `tomllib` module can read TOML files. Python 3.11 through 3.14 support TOML 1.0, while Python 3.15 introduced support for TOML 1.1. The built-in module does not support writing; for that, install a third-party package.

**Built-in** (included with Python 3.11+):

| Library      | Read | Write | Preserves comments/formatting |
|--------------|------|-------|-------------------------------|
| `tomllib`    | Yes  | No    | No                            |

**Third-party** (installed separately):

| Library      | Read | Write | Preserves comments/formatting |
|--------------|------|-------|-------------------------------|
| `tomli`      | Yes  | No    | No (same API as `tomllib`, for Python < 3.11) |
| `tomli-w`    | No   | Yes   | No                            |
| `tomlkit`    | Yes  | Yes   | Yes (useful for editing existing TOML files)  |

### Reading TOML (Python 3.11+)

```python
import tomllib

with open("config.toml", "rb") as f:
    data = tomllib.load(f)

print(data["server"]["host"])
print(data["database"]["ports"])
```

> **Note:** `tomllib.load()` requires the file to be opened in **binary mode** (`"rb"`), not text mode.

To parse a TOML string:

```python
toml_string = '''
[server]
host = "localhost"
port = 8080
'''

data = tomllib.loads(toml_string)
print(data["server"]["port"])
```

### Writing TOML

Install the `tomli-w` package:

```bash
pip install tomli-w
```

```python
import tomli_w

config = {
    "server": {
        "host": "localhost",
        "port": 8080,
    },
    "database": {
        "enabled": True,
    },
}

toml_string = tomli_w.dumps(config)
print(toml_string)

with open("output.toml", "wb") as f:
    tomli_w.dump(config, f)
```

### For Python < 3.11

Use the third-party `tomli` package, which provides the same API as `tomllib`:

```bash
pip install tomli
```

```python
import tomli

with open("config.toml", "rb") as f:
    data = tomli.load(f)
```

## TOML vs YAML vs JSON

| Feature              | TOML                              | YAML                              | JSON                     |
|----------------------|-----------------------------------|------------------------------------|--------------------------|
| Comments             | Yes (`#`)                         | Yes (`#`)                          | No                       |
| Null value           | No                                | Yes (`null`, `~`)                  | Yes (`null`)             |
| Native date/time     | Yes (RFC 3339)                    | Schema/parser-dependent            | No (use strings)         |
| Multi-line strings   | Yes (`"""`, `'''`)                | Yes (`\|`, `>`)                    | No                       |
| String delimiters    | Single or double quotes           | Quoted or unquoted                 | Double quotes only       |
| Nested structures    | Tables, dotted keys, inline tables| Indentation or flow syntax         | Braces and brackets      |
| Mixed-type arrays    | Yes (since 1.0)                   | Yes                                | Yes                      |
| Trailing commas      | Arrays; inline tables since 1.1   | Flow collections                   | No                       |
| Indentation significant | No                             | Yes (block style)                  | No                       |
| Infinity and NaN     | Yes                               | Yes (schema-dependent)             | No                       |
| Designed for         | Configuration files               | Configuration and data             | Data interchange         |

---

[← Previous: YAML](05-yaml.md) | [Next: CSV →](07-csv.md)

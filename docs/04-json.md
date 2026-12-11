# JSON

JSON (JavaScript Object Notation) is a lightweight, text-based format for representing and exchanging data. Despite the name, JSON is language-independent and supported by virtually every programming language.

A JSON document is built from a small set of building blocks — strings, numbers, Booleans, null, arrays (ordered lists), and objects (key-value pairs). These can be nested to represent complex data structures, as shown in the example below.

Here is a sample JSON file:

```json
{
    "firstName": "Jane",
    "lastName": "Doe",
    "age": 28,
    "score": 9.5,
    "balance": -150,
    "hasChildren": true,
    "hobbies": ["running", "swimming", "singing"],
    "address": {
        "city": "Portland",
        "state": "OR"
    },
    "children": [
        {
            "firstName": "Alex",
            "age": 5
        },
        {
            "firstName": "Bob",
            "age": 7
        }
    ],
    "marriageDate": null
}
```

Common applications include:

- Sending and receiving data between web servers and clients (REST APIs, AJAX requests)
- Public web service APIs (GitHub, Twitter, OpenWeather)
- Configuration and metadata files (npm `package.json`, Composer `composer.json`, TypeScript `tsconfig.json`)

## JSON Standard

JSON was popularized by Douglas Crockford in the early 2000s and is now defined by two standards:

| Standard     | Year                | Description                                                                    |
|--------------|---------------------|--------------------------------------------------------------------------------|
| **ECMA-404** | 2013 (revised 2017) | Defines the JSON data interchange syntax                                       |
| **RFC 8259** | 2017                | Defines JSON syntax and provides interoperability guidance; supersedes RFC 7159 |

## Data Types

JSON supports six data types:

- **String** — a sequence of zero or more Unicode characters, enclosed in double quotes. Supports backslash escaping (e.g., `\"`, `\n`, `\\`).

  ```json
  "hello"
  "line one\nline two"
  ""
  ```

- **Number** — a decimal number that may be negative, include a fractional part, or use exponential notation. JSON defines a single number type, although programming languages may distinguish between integers and floating-point numbers during deserialization. Special values such as `NaN` and `Infinity` are not permitted.

  ```json
  28
  -10
  3.14
  1.0e10
  ```

- **Boolean** — either `true` or `false`.

  ```json
  true
  false
  ```

- **Array** — an ordered list of zero or more values of any type, enclosed in square brackets and separated by commas.

  ```json
  ["apple", "banana", "cherry"]
  [1, "mixed", true, null]
  []
  ```

- **Object** — an unordered collection of key-value pairs, enclosed in curly braces. Keys must be strings and should be unique within the object. Pairs are separated by commas, and each key is followed by a colon and its value.

  ```json
  {"name": "Alice", "age": 30}
  {}
  ```

- **null** — represents the explicit absence of a value, written as `null`. It is distinct from an empty string (`""`), an empty array (`[]`), or an omitted key.

  ```json
  null
  ```

## Limitations as a Configuration Format

JSON is widely used for configuration because most languages include JSON support in their standard library and developers are already familiar with the syntax. However, JSON was designed as a data interchange format, and it has several drawbacks when used for configuration:

- **No comments** — JSON does not support comments. This makes it difficult to document what options do, why a value was chosen, or to temporarily disable a setting. A common workaround is to use a key like `"_comment"`, but this is not standardized and cannot appear more than once per object without duplicate keys.

    ```json
    {
        "name": "example",
        "_comment": "comment for above line",
        "//": "This is as close to a comment as you are going to get",
    }
    ```

- **No multi-line strings** — strings cannot span multiple lines. Long values like descriptions or certificates must be placed on a single line with `\n` for newlines, reducing readability.

- **No trailing commas** — adding a new entry at the end of an object or array requires also editing the previous line to add a comma, which creates noisier version-control diffs.

- **Verbose syntax** — keys must always be quoted, and curly braces and commas are required even when the structure is obvious. This adds visual clutter compared to formats like YAML or TOML that are designed for human editing.

Several extensions to JSON have been developed to address these limitations. **JSONC** (JSON with Comments), used by Visual Studio Code, supports comments and trailing commas. **JSON5** additionally allows unquoted keys, single-quoted strings, and multi-line strings. These extensions are not part of the standard JSON format, and standard JSON parsers will reject them.

Formats such as YAML and TOML address many of these limitations natively and are often preferred for configuration files.

## Working with JSON in Python

Python's built-in `json` module handles both serialization (Python → JSON) and deserialization (JSON → Python). The following table shows the type mapping in both directions:

| Python → JSON         | JSON → Python                   |
|-----------------------|---------------------------------|
| `str` → String       | String → `str`                  |
| `int` → Number       | Number (integer) → `int`        |
| `float` → Number     | Number (fractional/exponent) → `float` |
| `True` → `true`      | `true` → `True`                 |
| `False` → `false`    | `false` → `False`               |
| `dict` → Object      | Object → `dict`                 |
| `list`, `tuple` → Array | Array → `list`               |
| `None` → `null`      | `null` → `None`                 |

### Serialization (Python to JSON)

Use `json.dumps()` to convert a Python object to a JSON string:

```python
import json

person = {
    "firstName": "Jane",
    "lastName": "Doe",
    "age": 28,
    "score": 9.5,
    "balance": -150,
    "hasChildren": True,
    "hobbies": ["running", "swimming", "singing"],
    "address": {
        "city": "Portland",
        "state": "OR",
    },
    "children": [
        {"firstName": "Alex", "age": 5},
        {"firstName": "Bob", "age": 7},
    ],
    "favoriteFruits": ("apple", "orange"),
    "marriageDate": None,
}

json_string = json.dumps(person)
print(json_string)
```

Note that `"hobbies"` is a Python list and `"favoriteFruits"` is a Python tuple — both produce a JSON array. When deserializing back, JSON arrays always become Python lists, so the tuple type is not preserved.

To produce formatted output, use the `indent` parameter:

```python
print(json.dumps(person, indent=4))
```

To write directly to a file, use `json.dump()`:

```python
with open("person.json", "w", encoding="utf-8") as f:
    json.dump(person, f, indent=4)
```

### Deserialization (JSON to Python)

Use `json.loads()` to convert a JSON string to a Python object:

```python
json_string = '{"firstName": "Jane", "age": 28, "hasChildren": true}'

data = json.loads(json_string)
print(data["firstName"])
```

To read from a file, use `json.load()`:

```python
with open("person.json", "r", encoding="utf-8") as f:
    data = json.load(f)
```

The following table summarizes the four main functions (the `s` in `dumps` and `loads` stands for **string**):

| Function       | Input                              | Result                              |
|----------------|------------------------------------|-------------------------------------|
| `json.dumps()` | Python object                      | Returns a JSON string               |
| `json.dump()`  | Python object + writable file      | Writes JSON to the file             |
| `json.loads()` | JSON string (or `bytes`)           | Returns a Python object             |
| `json.load()`  | Readable file                      | Returns a Python object             |


### Serializing Unsupported Types

The type mapping table above lists the types that `json.dumps()` handles automatically. Any type not in that table raises a `TypeError`:

```python
from datetime import datetime

data = {"created": datetime(2026, 12, 11)}
json.dumps(data)  # TypeError: Object of type datetime is not JSON serializable
```

To handle unsupported types, pass a `default` function that converts them to a JSON-compatible type:

```python
import json
from datetime import datetime

def custom_serializer(obj):
    if isinstance(obj, datetime):
        return obj.isoformat()
    raise TypeError(f"Object of type {type(obj).__name__} is not JSON serializable")

data = {"created": datetime(2026, 12, 11, 10, 30)}
print(json.dumps(data, default=custom_serializer))
# {"created": "2026-12-11T10:30:00"}
```

The `default` function is called only for objects that the encoder cannot handle on its own. If you encounter a type you do not know how to convert, raise `TypeError` to produce a clear error rather than silently losing data.

> **Note:** Python's `json` module serializes `float("nan")` and `float("inf")` by default, producing `NaN` and `Infinity` — which are not valid standard JSON. Use `json.dumps(data, allow_nan=False)` to raise a `ValueError` for these values instead.

## `jq` Command-Line Tool

[`jq`](https://jqlang.github.io/jq/) is a popular command-line tool for parsing, filtering, and transforming JSON data in the terminal.

```bash
# Pretty-print a JSON file
jq . sample.json

# Select a single field
jq '.name' sample.json        # "Alice"

# Pipe JSON directly from another command
echo '{"name": "Alice"}' | jq '.name'
```

For the full query language, filters, and built-in functions, see the [jq Manual](https://jqlang.github.io/jq/manual/).

---

[← Previous: XML](03-xml.md) | [Next: YAML →](05-yaml.md)

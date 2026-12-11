# INI Files

An INI file is one of the simplest configuration file formats. It organizes settings into named sections, each containing key-value pairs. The format has no formal specification — INI is better understood as a family of closely related formats rather than a single standard. Despite this, its conventions are widely understood and supported across operating systems and programming languages.

Here is a sample INI file:

```ini
; This is a comment
[General]
app_name = MyApp
version = 1.2.3

[Database]
host = localhost
port = 5432
user = admin
password = secret
timeout = 30.5

[Logging]
enabled = true
level = DEBUG
file = logs/app.log
```

INI files are commonly found in:

- Windows system settings (`desktop.ini`)
- PHP configuration (`php.ini`)
- Python packaging (`setup.cfg`, though modern projects increasingly use `pyproject.toml`)

Several tools use **INI-style** formats that follow the same section-and-key-value structure but add features not found in traditional INI, such as subsections or multi-valued keys:

- Git configuration (`.gitconfig`) — supports named subsections like `[remote "origin"]`
- MySQL configuration (`my.cnf`) — supports `!include` directives for splitting configs across files

> **Security note:** INI files are plain text and do not protect sensitive values. Avoid storing passwords, API keys, or other secrets in configuration files committed to source control. Use a secrets management system or environment variables instead.

## Terminology

- **Section** — a named group enclosed in square brackets (e.g., `[General]`, `[Database]`). All key-value pairs below a section header belong to that section.

- **Key** — the name of a setting within a section (e.g., `app_name`, `host`, `level`).

- **Value** — the data assigned to a key (e.g., `MyApp`, `5432`, `DEBUG`). Traditional INI syntax does not define native data types — values are typically interpreted as strings unless the parser or application performs type conversion.

- **Key-value pair** — a single setting written as `key = value`.

- **Comment** — a line starting with `;` or `#` that is ignored by the parser. The semicolon (`;`) is the traditional comment character; support for `#` varies by parser.

## Limitations

INI files are well suited for simple, section-based configurations but have several constraints.

- **No standard type system**

  Traditional INI syntax does not define native data types such as integers, booleans, or floating-point numbers. The value `5432` is stored as the string `"5432"`, and the application must convert it to an integer. Some parsers (such as PHP's `parse_ini_file()`) recognize types automatically, but this behavior is not universal.

- **No native hierarchical structures**

  Traditional INI files provide a single level of grouping through sections. Unlike JSON, YAML, or TOML, they do not support arbitrarily nested data structures. For example, the following hierarchy has no standard INI representation:

  ```text
  database
    host = localhost
    credentials
      user = admin
      password = secret
  ```

  Some INI dialects provide extensions. Git, for example, supports named subsections:

  ```ini
  [remote "origin"]
  url = https://github.com/example/project.git

  [remote "backup"]
  url = https://github.com/example/backup.git
  ```

  Other workarounds include dot-separated keys (`database.credentials.user = admin`), but these are conventions, not standard features.

- **No formal specification**

  There is no single standard for INI syntax. Different parsers handle whitespace, quoting, comments (`#` vs. `;`), duplicate keys, and special characters in different ways. This can cause the same file to be interpreted differently by different tools.

- **No standard list syntax**

  Traditional INI files do not define a native list or array syntax. Applications may represent lists using comma-separated values (`ports = 5432,5433`), repeated keys, or parser-specific extensions, but these conventions are not universally supported.

- **Limited suitability for complex configurations**

  As configurations require more hierarchical structures, collections, and typed values, formats such as TOML, YAML, and JSON generally provide more expressive representations.

## Reading an INI File in Python

Python provides the built-in `configparser` module for working with INI files.

```python
import configparser

config = configparser.ConfigParser()
config.read("config.ini")
```

Note that `config.read()` silently ignores files that cannot be opened. For a required configuration file, open the file explicitly and pass it to `config.read_file()` — the `open()` call raises a `FileNotFoundError` if the file is missing:

```python
with open("config.ini", "r", encoding="utf-8") as f:
    config.read_file(f)
```

All values are returned as strings by default. Access them using dictionary-style syntax with the section name as the first key and the setting name as the second:

```python
# String values (default)
app_name = config["General"]["app_name"]
db_host = config["Database"]["host"]

print(f"App Name: {app_name}")
print(f"Database Host: {db_host}")
```

`configparser` provides helper methods for type conversion:

| Method            | Returns |
|-------------------|---------|
| `get(key)`        | `str`   |
| `getint(key)`     | `int`   |
| `getfloat(key)`   | `float` |
| `getboolean(key)` | `bool`  |

`getboolean()` recognizes the following values (case-insensitive):

| True values | False values |
|-------------|--------------|
| `true`, `yes`, `on`, `1` | `false`, `no`, `off`, `0` |

Any other value raises a `ValueError`.

Here is a complete example that reads string values, performs type conversions, and provides a fallback for a potentially missing key:

```python
# String values (default)
app_name = config["General"]["app_name"]
db_host = config["Database"]["host"]

# Type-converted values
db_port = config["Database"].getint("port")                   # int
db_timeout = config["Database"].getfloat("timeout")           # float
log_enabled = config["Logging"].getboolean("enabled")         # bool

# With a fallback if the key is missing
log_level = config["Logging"].get("level", fallback="INFO")

print(f"App Name: {app_name}")
print(f"Database Host: {db_host}")
print(f"Database Port: {db_port}")
print(f"Database Timeout: {db_timeout}")
print(f"Logging Enabled: {log_enabled}")
print(f"Log Level: {log_level}")
```

## Writing an INI File in Python

```python
import configparser

config = configparser.ConfigParser()

config["General"] = {
    "app_name": "MyApp",
    "version": "1.2.3",
}

config["Database"] = {
    "host": "localhost",
    "port": "5432",
    "user": "admin",
    "password": "secret",
    "timeout": "30.5",
}

config["Logging"] = {
    "enabled": "true",
    "level": "DEBUG",
    "file": "logs/app.log",
}

with open("config.ini", "w", encoding="utf-8") as f:
    config.write(f)
```

This produces an INI-style configuration file that can be read back with `config.read()`.

Two behaviors to be aware of:

- Opening the file with `"w"` replaces its entire contents. If you read a file and write it back with fewer sections, the omitted sections are lost.
- `configparser.write()` does not preserve comments from the original file. Any comments in the source INI file are discarded when the file is rewritten.

---

[← Previous: Introduction](01-introduction.md) | [Next: XML →](03-xml.md)

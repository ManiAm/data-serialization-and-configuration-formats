# YAML

YAML (YAML Ain't Markup Language) is a human-readable data serialization format commonly used for configuration files and data exchange. Its block-style syntax uses indentation to represent hierarchical structure, making it visually clean and easy to read. YAML also supports a compact, JSON-like syntax using brackets and braces.

YAML was originally proposed by Clark Evans in 2001 and developed together with Ingy döt Net and Oren Ben-Kiki. The name was initially an acronym for "Yet Another Markup Language," but was later changed to the recursive "YAML Ain't Markup Language" to emphasize that YAML is for data, not document markup.

Here is a sample YAML file:

```yaml
firstName: Jane
lastName: Doe
age: 28
score: 9.5
balance: -150
hasChildren: true
hobbies:
  - running
  - swimming
  - singing
address:
  city: Portland
  state: OR
children:
  - firstName: Alex
    age: 5
  - firstName: Bob
    age: 7
favoriteFruits:
  - apple
  - orange
marriageDate: null
```

Notice how the same data from the [JSON chapter](04-json.md) is represented without curly braces, square brackets, or quotation marks around keys — YAML uses indentation and dashes instead.

Common applications include:

- Configuration files for DevOps tools (Ansible, Kubernetes, Docker Compose, GitHub Actions)
- Application configuration (Spring Boot `application.yml`, Ruby on Rails `database.yml`)
- Data serialization and exchange between systems

## YAML Versions

| Version        | Year | Description                                                                           |
|----------------|------|---------------------------------------------------------------------------------------|
| **YAML 1.0**   | 2004 | First formal specification                                                            |
| **YAML 1.1**   | 2005 | Broader implicit type resolution, including Boolean values such as `yes`, `no`, `on`, `off` |
| **YAML 1.2**   | 2009 | Improved JSON compatibility and simplified implicit type resolution                   |
| **YAML 1.2.2** | 2021 | Further specification corrections and clarifications                                  |

> **Note:** YAML 1.2 is the current major specification version, with YAML 1.2.2 being its latest revision. Some parsers, including PyYAML, retain YAML 1.1-style implicit type resolution, which can cause subtle differences in how values are interpreted — see the Boolean caveat below.

## Data Types

YAML supports the following scalar (single-value) types:

- **String** — text values. Can be unquoted, double-quoted (supports escape sequences like `\n`), or single-quoted (preserves backslashes literally; embed a single quote by doubling it as `''`):

  ```yaml
  name: Jane                 # unquoted
  city: "New York"           # double-quoted
  state: 'OR'                # single-quoted
  message: 'It''s a test'    # becomes: It's a test
  path: 'C:\new\test'        # backslashes preserved
  ```

- **Number** — integers, floating-point, negative numbers, and scientific notation. YAML also supports special values for infinity and NaN:

  ```yaml
  age: 28                    # integer
  score: 9.5                 # floating-point
  balance: -150              # negative number
  scientific: 1.2e-4         # scientific notation
  positive_inf: .inf         # positive infinity
  negative_inf: -.inf        # negative infinity
  not_a_number: .NaN         # not a number
  ```

- **Boolean** — `true` or `false`:

  ```yaml
  active: true
  archived: false
  ```

- **Null** — represents the absence of a value. Can be explicit (`null`) or implicit (empty value):

  ```yaml
  address: null              # explicit null
  notes:                     # implicit null (empty value)
  ```

### Quoting and Type Interpretation

YAML automatically interprets unquoted values based on their content. This can lead to surprises:

| YAML Value   | Interpreted As         |
|--------------|------------------------|
| `1234`       | Integer                |
| `3.14`       | Float                  |
| `3.5.3`      | String                 |
| `true`       | Boolean                |
| `null`       | Null                   |
| `2024-01-15` | Date (in some parsers) |

When in doubt, wrap the value in quotes to ensure it is treated as a string.

### Boolean Caveat

In YAML 1.1, values such as `Yes`, `No`, `On`, `Off`, `y`, and `n` can be interpreted as Booleans. In the YAML 1.2 Core schema, only `true` and `false` (including `True`, `TRUE`, `False`, `FALSE`) are Booleans.

Some parsers, including PyYAML, retain many YAML 1.1-style Boolean conversions. This can cause unexpected results:

```yaml
# YAML 1.1 (PyYAML default)
country: NO                # interpreted as Boolean false, not the string "NO"

# Safe alternative
country: "NO"              # always a string
```

## Comments

YAML supports comments using `#`. A comment begins with `#` at the start of a line or following whitespace, provided it is outside a quoted string. Comments are ignored by the parser:

```yaml
# Full-line comment
name: Jane          # inline comment
color: "#FF0000"    # the hash inside quotes is part of the string
tag: hello#world    # the hash without preceding space is part of the string
```

JSON does not support comments — this is one of the key advantages of YAML for configuration files.

## Multi-line Strings

YAML supports two styles of multi-line strings:

- **Literal block** (`|`) — preserves newlines exactly as written:

```yaml
message: |
  Line one
  Line two
  Line three
```

Result: `"Line one\nLine two\nLine three\n"`

- **Folded block** (`>`) — folds newlines into spaces, creating a single paragraph:

```yaml
description: >
  This is a long
  description that will
  be folded into one line

  Blank lines create
  paragraph breaks
```

Result: `"This is a long description that will be folded into one line\nBlank lines create paragraph breaks\n"`

The trailing newline behavior can be controlled with a **chomping indicator**:

| Indicator    | Behavior                                                |
|--------------|---------------------------------------------------------|
| `\|` or `>`  | Preserves the final newline, removes trailing blank lines |
| `\|-` or `>-`| Removes the final newline and trailing blank lines       |
| `\|+` or `>+`| Preserves the final newline and trailing blank lines     |

## Mappings (Key-Value Pairs)

A mapping (also called a dictionary or object) is a collection of key-value pairs. Each key is followed by a colon and a space. Two important rules apply:

- **Indentation must use spaces, not tabs.** Two spaces is a common convention, but any consistent number of spaces is valid.
- **Mapping keys must be unique.** Unlike JSON, YAML also allows non-string keys (e.g., integers).

```yaml
person:
  name: Alice
  age: 28
  city: New York
```

Mappings can be nested to represent hierarchical data:

```yaml
person:
  name: Alice
  age: 28
  address:
    street: 123 Main St
    city: New York
    zip: "10001"
```

## Lists (Sequences)

A list (also called a sequence or array) is defined using a dash (`-`) followed by a space:

```yaml
hobbies:
  - running
  - swimming
  - singing
```

Lists can contain mappings:

```yaml
employees:
  - name: Alice
    role: Engineer
  - name: Bob
    role: Manager
```

## Compact (Flow) Format

YAML also supports a compact syntax called **flow style**, which uses square brackets for sequences and curly braces for mappings. This syntax resembles JSON but is more flexible, allowing unquoted strings, comments, and trailing commas:

```yaml
hobbies: [running, swimming, singing]
address: {city: Portland, state: OR}
```

This is useful for short values but reduces readability for complex structures.

## Node Anchors and Aliases

YAML provides two mechanisms for reusing content:

### Anchors and Aliases

An **anchor** (`&`) assigns a name to a node. An **alias** (`*`) references a previously anchored node:

```yaml
defaults: &defaults
  host: localhost
  port: 5432

development: *defaults
production: *defaults
```

Both `development` and `production` reference the same anchored mapping.

### Merge Keys

The **merge key** (`<<`) incorporates key-value pairs from another mapping while allowing individual values to be overridden:

```yaml
defaults: &defaults
  host: localhost
  port: 5432

development:
  <<: *defaults
  database: dev_db

production:
  <<: *defaults
  host: db.example.com
  database: prod_db
```

In the resolved data, `development` inherits `host` and `port` from `defaults`, while `production` overrides `host` with its own value.

| Feature          | YAML 1.1       | YAML 1.2          | PyYAML    |
|------------------|----------------|--------------------|-----------|
| Anchors (`&`)    | Supported      | Supported          | Supported |
| Aliases (`*`)    | Supported      | Supported          | Supported |
| Merge keys (`<<`)| Defined        | Not standardized   | Supported |

## Document Markers

A YAML file can contain multiple documents separated by `---` (start) and optionally `...` (end):

```yaml
---
- Mark McGwire
- Sammy Sosa
- Ken Griffey
...

---
- Chicago Cubs
- St Louis Cardinals
...
```

The `---` marker is optional for the first document and is commonly used in Kubernetes manifests where multiple resources are defined in a single file. The `...` end marker is optional and rarely used in practice.

## YAML vs JSON

YAML 1.2 was designed so that every valid JSON document is also valid YAML. The key differences are:

| Feature            | YAML                                     | JSON                             |
|--------------------|------------------------------------------|----------------------------------|
| Comments           | Supported (`#`)                          | Not supported                    |
| Quoting keys       | Generally optional                       | Required (double quotes)         |
| Key types          | String and non-string keys               | String keys only                 |
| Multi-line strings | Block scalar syntax (`\|`, `>`)          | Escaped newlines (`\n`)          |
| Trailing commas    | Allowed in flow style                    | Not allowed                      |
| Basic data types   | Strings, numbers, Booleans, null         | Strings, numbers, Booleans, null |
| Additional types   | Supported through tags and schemas       | No native type extensions        |
| Anchors and aliases| Supported                                | Not supported                    |
| Multiple documents | Supported in one stream                  | Not supported natively           |
| Readability        | Designed for human editing               | Designed for data interchange    |
| Parsing complexity | More complex                             | Simpler                          |
| Common usage       | Configuration files                      | APIs and data exchange           |

## Working with YAML in Python

Python's `PyYAML` library provides YAML parsing and serialization. Install it with:

```bash
pip install pyyaml
```

### Serialization (Python to YAML)

Use `yaml.safe_dump()` to convert a Python object to a YAML string:

```python
import yaml

person = {
    "name": "Jane",
    "age": 28,
    "hobbies": ["running", "swimming"],
}

yaml_string = yaml.safe_dump(person, default_flow_style=False, sort_keys=False)
print(yaml_string)
```

`sort_keys=False` preserves the dictionary's insertion order rather than sorting keys alphabetically.

To write to a file:

```python
with open("output.yml", "w", encoding="utf-8") as f:
    yaml.safe_dump(person, f, default_flow_style=False, sort_keys=False)
```

### Deserialization (YAML to Python)

Use `yaml.safe_load()` to parse a YAML string into a Python object:

```python
yaml_string = """
name: Jane
age: 28
hobbies:
  - running
  - swimming
address:
  city: Portland
  state: OR
"""

data = yaml.safe_load(yaml_string)
print(data["name"])
print(data["address"]["city"])
```

To read from a file:

```python
with open("config.yml", "r", encoding="utf-8") as f:
    data = yaml.safe_load(f)
```

The following table summarizes the main functions:

| Function              | Purpose                                       |
|-----------------------|-----------------------------------------------|
| `yaml.safe_dump()`    | Serialize an object using standard YAML tags  |
| `yaml.safe_dump_all()`| Serialize multiple objects as YAML documents  |
| `yaml.safe_load()`    | Deserialize one YAML document                 |
| `yaml.safe_load_all()`| Deserialize multiple YAML documents           |

### Loading Multiple Documents

Use `yaml.safe_load_all()` to parse a YAML string containing multiple documents:

```python
yaml_string = """
---
- Mark McGwire
- Sammy Sosa
...

---
- Chicago Cubs
- St Louis Cardinals
...
"""

for doc in yaml.safe_load_all(yaml_string):
    print(doc)
```

### Security

> **Warning:** Always use `yaml.safe_load()` when parsing untrusted YAML input. Unsafe PyYAML loaders can construct arbitrary Python objects and potentially execute system commands during deserialization.

Since PyYAML 6.0, `yaml.load()` requires an explicit `Loader` argument:

| Loader           | Behavior                                                                |
|------------------|-------------------------------------------------------------------------|
| `SafeLoader`     | Standard YAML types only — no arbitrary Python object construction      |
| `FullLoader`     | Additional types with restricted unsafe object construction             |
| `UnsafeLoader`   | Permits arbitrary Python object construction and potential code execution|

For ordinary configuration files and data exchange, `yaml.safe_load()` is the recommended choice. It rejects dangerous YAML tags like the following, which would execute a system command with an unsafe loader:

```yaml
!!python/object/apply:os.system
args: ['ls /']
```

`yaml.safe_load()` constructs only basic Python types (dicts, lists, strings, numbers, Booleans, None) as well as dates, timestamps, and sets from supported YAML tags.

## Linting with `yamllint`

`yamllint` is a linter that checks YAML files for syntax errors and style issues such as indentation, line length, and duplicate keys.

Install it with:

```bash
pip install yamllint
```

Run it from the command line:

```bash
yamllint config.yml
```

Or use it programmatically in Python:

```python
from yamllint import linter
from yamllint.config import YamlLintConfig

yaml_string = """
name: John
age: 34
name: Alex
"""

config = YamlLintConfig("rules: {key-duplicates: enable}")
errors = list(linter.run(yaml_string, config))

for error in errors:
    print(error)
```

This detects the duplicate key `name` and reports it as an error.

### Available Rules

`yamllint` supports the following commonly used rules, each of which can be enabled, disabled, or configured:

| Rule                       | Description                                      |
|----------------------------|--------------------------------------------------|
| `braces`                   | Controls spacing inside curly braces             |
| `brackets`                 | Controls spacing inside square brackets          |
| `colons`                   | Controls spacing around colons                   |
| `commas`                   | Controls spacing around commas                   |
| `comments`                 | Controls comment formatting and spacing          |
| `comments-indentation`     | Requires comments to match content indentation   |
| `document-end`             | Requires or forbids `...` document end markers   |
| `document-start`           | Requires or forbids `---` document start markers |
| `empty-lines`              | Limits consecutive blank lines                   |
| `empty-values`             | Forbids empty values                             |
| `hyphens`                  | Controls spacing after list dashes               |
| `indentation`              | Enforces consistent indentation                  |
| `key-duplicates`           | Forbids duplicate keys in mappings               |
| `key-ordering`             | Enforces alphabetical key ordering               |
| `line-length`              | Limits maximum line length                       |
| `new-line-at-end-of-file`  | Requires a newline at end of file                |
| `new-lines`                | Enforces consistent line ending style            |
| `octal-values`             | Forbids old-style octal values (e.g., `0777`)    |
| `quoted-strings`           | Enforces or forbids string quoting               |
| `trailing-spaces`          | Forbids trailing whitespace                      |
| `truthy`                   | Forbids truthy values that aren't `true`/`false` |
| `anchors`                  | Checks for anchor and alias issues               |
| `float-values`             | Checks floating-point number formatting           |

---

[← Previous: JSON](04-json.md) | [Next: TOML →](06-toml.md)

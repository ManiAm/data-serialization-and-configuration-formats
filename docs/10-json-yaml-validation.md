# JSON and YAML Validation

A JSON or YAML file can be **syntactically valid** (correct format) but still contain **incorrect data** — missing fields, wrong types, or unexpected values. For example, both of these are syntactically valid JSON:

```json
{"name": "Alice", "age": 30}
{"name": 123, "age": "unknown"}
```

A parser accepts both, but only the first makes sense for a person record. **Validation** checks whether data conforms to rules beyond basic syntax. Those rules are defined in a **schema** — a document that describes the expected structure, data types, required fields, and value constraints.

## Validation Approaches

Validation in Python happens in two steps:

1. **Parse** — load the JSON or YAML file into Python objects (`json.load()` or `yaml.safe_load()`). This checks syntax. If the file is malformed, the parser raises an error and stops here.

2. **Validate** — check the resulting Python objects (dicts, lists, etc.) against a set of rules defined in a schema. If the data violates any rule, the validator reports an error.

<img src="../pics/validation.png" alt="Validation flow: JSON or YAML file is parsed into Python objects, then validated against a schema" width="500">

Because validators work on Python objects, they can validate data from **both** JSON and YAML files. The approaches differ in where the schema rules are defined:

| Approach              | Schema defined in      | Libraries                                       |
|-----------------------|------------------------|-------------------------------------------------|
| **JSON Schema**       | JSON (or YAML) file    | `jsonschema`                                    |
| **YAML-based schema** | YAML file              | `pykwalify`                                     |
| **Python-native**     | Python code            | `pydantic`, `voluptuous`, `schema`, `cerberus`  |

Each approach is demonstrated below using the same validation rules: a `name` field (string, required) and an `age` field (non-negative integer, required).

## JSON Schema

[JSON Schema](https://json-schema.org/) is the most widely adopted standard for describing and validating the structure of JSON data. Because validators operate on Python objects, JSON Schema can also validate YAML data — as long as the parsed result uses only JSON-compatible types (strings, numbers, Booleans, nulls, lists, and dicts). YAML-only constructs such as non-string keys, custom tags, and sets are outside the scope of JSON Schema.

A JSON Schema can define:

- Required fields and their data types
- Allowed values (enums, patterns, ranges)
- Nested object and array structures
- Conditional rules and dependencies

### JSON Schema Versions

| Version | Year | Identifier                                     |
|---------|------|-------------------------------------------------|
| Draft 4 | 2013 | `http://json-schema.org/draft-04/schema#`       |
| Draft 6 | 2017 | `http://json-schema.org/draft-06/schema#`       |
| Draft 7 | 2018 | `http://json-schema.org/draft-07/schema#`       |
| 2019-09 | 2019 | `https://json-schema.org/draft/2019-09/schema`  |
| 2020-12 | 2020 | `https://json-schema.org/draft/2020-12/schema`  |

### Validating with `jsonschema`

The [`jsonschema`](https://python-jsonschema.readthedocs.io/) library validates Python objects against a JSON Schema. The example below defines a schema inline as a Python dictionary and validates two inputs:

```python
import jsonschema

schema = {
    "$schema": "https://json-schema.org/draft/2020-12/schema",
    "type": "object",
    "properties": {
        "name": {"type": "string"},
        "age": {"type": "integer", "minimum": 0},
    },
    "required": ["name", "age"],
    "additionalProperties": False,
}

jsonschema.validate(instance={"name": "Alice", "age": 30}, schema=schema)  # Passes

jsonschema.validate(instance={"name": 123}, schema=schema)
# ValidationError: 123 is not of type 'string'
```

> **Note:** Without `"additionalProperties": false`, JSON Schema allows any extra fields beyond those listed in `properties`. Include it when you want a strictly defined structure.

The same schema can be stored in a JSON file and used to validate YAML data:

```python
import json
import yaml
import jsonschema

with open("data.yaml", "r") as f:
    data = yaml.safe_load(f)

with open("schema.json", "r") as f:
    schema = json.load(f)

jsonschema.validate(instance=data, schema=schema)
```

## YAML-Based Schema (`pykwalify`)

[`pykwalify`](https://pykwalify.readthedocs.io/) uses YAML files to define validation rules, keeping the schema in the same format as the data. This can be convenient for YAML-heavy projects where non-developers need to maintain schemas.

Schema file (`schema.yaml`):

```yaml
type: map
mapping:
  name:
    type: str
    required: true
  age:
    type: int
    required: true
    range:
      min: 0
```

```python
from pykwalify.core import Core

c = Core(
    source_data={"name": "Alice", "age": 30},
    schema_files=["schema.yaml"],
)
c.validate()  # Passes
```

## Python-Native Validation

These libraries define validation rules using Python code or data structures, making them flexible and easy to integrate into Python applications. Their schemas are generally Python-specific, although some libraries (such as Pydantic) can export their models as JSON Schema for use by other tools and languages.

### `pydantic`

[`pydantic`](https://docs.pydantic.dev/) uses Python type hints and classes to define validation models. It is widely used in modern Python projects (e.g., FastAPI):

```python
from pydantic import BaseModel, Field

class Person(BaseModel):
    name: str
    age: int = Field(ge=0)

person = Person(name="Alice", age=30)  # Passes
person = Person(name="Alice", age="thirty")
# ValidationError: Input should be a valid integer
```

Unlike JSON Schema, Pydantic automatically converts compatible input values into the expected Python type. For example, `Person(name="Alice", age="30")` succeeds — the string `"30"` is coerced to the integer `30`. To disable this, enable strict mode:

```python
from pydantic import BaseModel, ConfigDict, Field

class Person(BaseModel):
    model_config = ConfigDict(strict=True)

    name: str
    age: int = Field(ge=0)

Person(name="Alice", age=30)    # Passes
Person(name="Alice", age="30")  # ValidationError: Input should be a valid integer
```

### `voluptuous`

[`voluptuous`](https://github.com/alecthomas/voluptuous) defines schemas using a declarative Python syntax with composable validators:

```python
from voluptuous import Schema, Required, All, Range

schema = Schema({
    Required("name"): str,
    Required("age"): All(int, Range(min=0)),
})

schema({"name": "Alice", "age": 30})  # Passes
```

### `schema`

[`schema`](https://github.com/keleshev/schema) is a minimal library for validating Python data structures using basic types, callables, and combinators:

```python
from schema import Schema, And

schema = Schema({
    "name": str,
    "age": And(int, lambda age: age >= 0),
})

schema.validate({"name": "Alice", "age": 30})  # Passes
```

### `cerberus`

[`cerberus`](https://docs.python-cerberus.org/) defines schemas as dictionaries of field rules and returns detailed error reports on failure:

```python
from cerberus import Validator

schema = {
    "name": {"type": "string", "required": True},
    "age": {"type": "integer", "required": True, "min": 0},
}

v = Validator(schema)
if v.validate({"name": "Alice", "age": 30}):
    print("Valid")
else:
    print("Errors:", v.errors)
```

## Choosing a Validation Approach

| Consideration                   | JSON Schema                | pykwalify             | Python-native                     |
|---------------------------------|----------------------------|-----------------------|-----------------------------------|
| Schema definition               | JSON or YAML file          | YAML file             | Python code or data structures    |
| Cross-language support           | Extensive                  | Limited               | Possible through schema export    |
| Non-developers can edit schemas  | Yes                        | Yes                   | Depends on library                |
| Advanced conditional validation  | Yes                        | Limited               | Yes                               |
| Automatic type coercion          | No                         | No                    | Depends on library (Pydantic yes) |
| Unknown fields by default        | Allowed                    | Rejected              | Varies by library                 |
| Best for                         | APIs, portable schemas     | YAML-centric configs  | Python applications               |

---

[← Previous: Protocol Buffers (Protobuf)](09-protocol-buffers.md)

# Pickle

Pickle is Python's built-in module for converting Python objects into a byte stream (**pickling**) and reconstructing them back into objects (**unpickling**). The conventional file extension is `.pkl`.

## What Makes Pickle Different

Unlike text-based formats such as JSON or CSV, Pickle can serialize a wide range of Python objects — including instances of custom classes, nested data structures, and references to functions — while preserving their Python-specific types, shared references, and circular relationships.

## What Cannot Be Pickled

Not every Python object is picklable. Common examples that **cannot** be pickled include:

- Lambda functions
- Generator objects
- Open file handles
- Sockets
- Thread locks

Pickle stores a reference to a function's name and module, not its source code, so the function must be importable when unpickling.

## When to Use Pickle

Pickle is useful when you need to save and restore Python-specific data:

- **Caching** — storing the result of an expensive computation so it can be reloaded later without recomputing.
- **Object persistence** — saving trained machine learning models, game state, or application sessions to disk.
- **Inter-process communication** — passing Python objects between processes using `multiprocessing`.

## When Not to Use Pickle

- The data needs to be read by non-Python programs — use JSON, CSV, or Protocol Buffers instead.
- The data comes from an untrusted source — see the [Security Warning](#security-warning) below.
- You need a human-readable format — use JSON or YAML instead.

## Security Warning

> **Only unpickle data from trusted sources that has not been tampered with.** Pickle can execute arbitrary code during deserialization. A malicious pickle payload can run any Python code on your machine, including deleting files, installing malware, or exfiltrating data.

This is not a theoretical risk — it is a well-known attack vector. The Python documentation includes this warning prominently.

Deserialization safety comparison:

| Format | Suitable for untrusted data? | Notes                                                        |
|--------|------------------------------|--------------------------------------------------------------|
| JSON   | Yes, with precautions        | Standard decoding does not execute embedded Python code      |
| CSV    | Yes, with precautions        | Standard parsing treats fields as data                       |
| YAML   | Yes, with a safe loader      | Use `yaml.safe_load()` to prevent arbitrary object construction |
| Pickle | **No**                       | Deserialization can execute arbitrary code                    |

Although JSON, CSV, and safely loaded YAML do not execute arbitrary Python code during parsing, applications should still validate untrusted data and enforce appropriate input size and resource limits.

## Basic Usage

### Serializing

Use `pickle.dumps()` to serialize to bytes, or `pickle.dump()` to write directly to a file:

```python
import pickle

data = {
    "name": "Alice",
    "scores": [95, 87, 92],
    "active": True,
}

# Serialize to bytes
raw = pickle.dumps(data)
print(type(raw))  # <class 'bytes'>

# Serialize to a file
with open("data.pkl", "wb") as f:
    pickle.dump(data, f)
```

### Deserializing

Use `pickle.loads()` to deserialize from bytes, or `pickle.load()` to read from a file:

```python
import pickle

# Deserialize from bytes
restored = pickle.loads(raw)
print(restored)  # {'name': 'Alice', 'scores': [95, 87, 92], 'active': True}

# Deserialize from a file
with open("data.pkl", "rb") as f:
    restored = pickle.load(f)
```

The following table summarizes the core functions in the `pickle` module:

| Function         | Operation   | Input / Output                    |
|------------------|-------------|-----------------------------------|
| `pickle.dumps()` | Serialize   | Returns `bytes`                   |
| `pickle.dump()`  | Serialize   | Writes to a binary file-like object |
| `pickle.loads()` | Deserialize | Reads from a `bytes`-like object  |
| `pickle.load()`  | Deserialize | Reads from a binary file-like object |

## Preserving Python Types

One of Pickle's key strengths is that it preserves Python-specific types that JSON either cannot serialize directly or cannot reconstruct in their original form:

```python
import pickle
import json
from datetime import datetime
from collections import OrderedDict

data = {
    "timestamp": datetime(2026, 12, 11, 10, 30),
    "values": (10, 20, 30),                      # tuple
    "mapping": OrderedDict(a=1, b=2),             # OrderedDict
    "raw": b"\x00\xff",                           # bytes
    "numbers": {1, 2, 3},                         # set
}

# Pickle preserves all types
pickled = pickle.dumps(data)
restored = pickle.loads(pickled)
print(type(restored["values"]))      # <class 'tuple'>   ← preserved
print(type(restored["timestamp"]))   # <class 'datetime'> ← preserved
print(type(restored["numbers"]))     # <class 'set'>      ← preserved

# JSON raises TypeError for datetime, bytes, and set.
# Tuples and OrderedDicts can be serialized, but lose their original type
# (tuple → list, OrderedDict → dict).
json.dumps(data)  # TypeError: Object of type datetime is not JSON serializable
```

## Preserving Shared References

Pickle preserves shared references within an object hierarchy. If multiple variables refer to the same object before pickling, the corresponding references within the restored hierarchy continue to point to the same reconstructed object:

<img src="../pics/pickle-shared-references.png" alt="Pickle preserves one shared object while JSON creates two separate copies" width="550">

```python
import pickle
import json

shared = [1, 2, 3]
data = {"a": shared, "b": shared}

print(data["a"] is data["b"])  # True

# Pickle preserves the shared reference
restored = pickle.loads(pickle.dumps(data))
print(restored["a"] is restored["b"])  # True

# JSON creates two independent lists
restored = json.loads(json.dumps(data))
print(restored["a"] is restored["b"])  # False
```

Pickle also supports circular references, which standard JSON serialization cannot represent.

## Pickling Custom Classes

Pickle can serialize instances of user-defined classes, as long as the class definition is available when unpickling:

```python
import pickle

class Employee:
    def __init__(self, name, role, salary):
        self.name = name
        self.role = role
        self.salary = salary

    def __repr__(self):
        return f"Employee({self.name!r}, {self.role!r}, {self.salary})"

emp = Employee("Bob", "Engineer", 95000)

# Serialize
with open("employee.pkl", "wb") as f:
    pickle.dump(emp, f)

# Deserialize
with open("employee.pkl", "rb") as f:
    restored_emp = pickle.load(f)

print(restored_emp)         # Employee('Bob', 'Engineer', 95000)
print(type(restored_emp))   # <class '__main__.Employee'>
```

Pickle stores a reference to the class and the instance's state, not the class's source code or method implementations. During unpickling, Python resolves the class reference, creates an instance, and restores its saved state. The `__init__()` method is normally not called during unpickling.

<img src="../pics/pickle-class-serialization.png" alt="Pickle stores class reference and instance state, not class implementation" width="550">

The class definition (`Employee`) must be importable when you unpickle. If the class has been renamed, moved, or deleted, unpickling will fail with an `AttributeError` or `ModuleNotFoundError`. Changes to the class implementation can also affect compatibility with previously pickled objects.

## Pickle Protocols

Pickle supports multiple protocols, each identified by a version number. Higher protocol versions are more efficient but may not be readable by older Python versions.

| Protocol | Introduced | Key Features                                                   |
|----------|------------|----------------------------------------------------------------|
| 0        | Python 1.x | Original text-oriented format                                  |
| 1        | Python 1.x | Original binary format                                         |
| 2        | Python 2.3 | More efficient serialization of new-style classes              |
| 3        | Python 3.0 | Explicit support for `bytes`; incompatible with Python 2       |
| 4        | Python 3.4 | Large objects, additional object types, encoding optimizations  |
| 5        | Python 3.8 | Out-of-band buffers and improved in-band serialization         |

By default, `pickle.dump()` and `pickle.dumps()` use `DEFAULT_PROTOCOL`, which is protocol 4 in Python 3.8–3.13 and protocol 5 starting with Python 3.14. The default protocol may be lower than `HIGHEST_PROTOCOL`. You can specify a protocol explicitly:

```python
import pickle

data = {"key": "value"}

# Use a specific protocol
raw = pickle.dumps(data, protocol=4)

# Check the default protocol
print(pickle.DEFAULT_PROTOCOL)    # 5 in Python 3.14+
print(pickle.HIGHEST_PROTOCOL)    # 5 in Python 3.8+
```

Protocol 0 uses a text-oriented representation that is relatively human-readable. Protocols 1 through 5 use binary encodings. Regardless of protocol, Pickle always produces a byte stream:

```python
import pickle

data = {"name": "Alice", "age": 30}

# Protocol 0: text-oriented, relatively human-readable
print(pickle.dumps(data, protocol=0))
# b'(dp0\nVname\np1\nVAlice\np2\nsVage\np3\nI30\ns.'

# Protocol 5: binary (default in Python 3.14+)
print(pickle.dumps(data, protocol=5))
# b'\x80\x05\x95\x1c\x00\x00\x00...'
```

## Pickle vs. JSON

| Aspect              | Pickle                                     | JSON                                       |
|---------------------|--------------------------------------------|--------------------------------------------|
| Language support    | Python-specific                            | Nearly all programming languages           |
| Data types          | Wide range of Python objects               | Limited standardized data types            |
| Encoding            | Byte stream, usually binary                | Text                                       |
| Human-readable      | Generally no                               | Yes                                        |
| Shared references   | Preserved                                  | Not preserved                              |
| Circular references | Supported                                  | Not directly supported                     |
| Custom classes      | Supported with limitations                 | Requires custom conversion                 |
| Security            | Unsafe with untrusted data                 | Suitable for untrusted data with precautions |
| Serialized size     | Data- and protocol-dependent               | Data- and encoding-dependent               |
| Serialization speed | Workload-dependent                         | Workload-dependent                         |
| Long-term portability | Dependent on Python and class compatibility | High                                     |
| Interoperability    | Primarily Python-to-Python                 | Cross-language                             |

**Rule of thumb:** Use JSON when data needs to be shared across languages or with untrusted sources. Use Pickle when you need to save and restore complex Python objects within a trusted Python environment.

## The `shelve` Module

Python's `shelve` module provides a dictionary-like interface on top of Pickle, allowing you to store and retrieve Python objects by key:

```python
import shelve

# Store objects
with shelve.open("mydata") as db:
    db["user"] = {"name": "Alice", "age": 30}
    db["scores"] = [95, 87, 92]

# Retrieve objects
with shelve.open("mydata") as db:
    print(db["user"])     # {'name': 'Alice', 'age': 30}
    print(db["scores"])   # [95, 87, 92]
```

`shelve` creates one or more files on disk (the exact filenames depend on the platform). It uses Pickle internally, so the same security warnings apply — do not open shelve databases from untrusted sources.

The `shelve` module is useful for simple, local, dictionary-like persistence. It does not support concurrent reading and writing, and is not a replacement for a full database when concurrent access, transactions, or cross-language compatibility are required.

---

[← Previous: CSV](07-csv.md) | [Next: Protocol Buffers (Protobuf) →](09-protocol-buffers.md)

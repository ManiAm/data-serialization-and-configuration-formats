# Protocol Buffers (Protobuf)

Protocol Buffers (often called **Protobuf**) is a language-neutral, platform-neutral mechanism for serializing structured data, developed by Google and released as open source. The workflow has three steps:

1. **Define** your data structure in a schema file (`.proto`).
2. **Generate** language-specific code using the Protobuf compiler (`protoc`).
3. **Use** the generated classes to serialize data into compact binary and deserialize it back.

<img src="../pics/protobuf-flow.png" alt="Protobuf workflow" width="900">

Two important properties to keep in mind:

- **Protobuf is not self-describing.** Unlike JSON, the binary data does not contain field names or type information — only field numbers, wire types, and encoded values. A receiver needs the corresponding `.proto` schema to correctly interpret the data.

- **Protobuf is not encryption.** Binary encoding does not make data confidential. Sensitive information must be protected using encryption, access controls, and secure transport (e.g., TLS).

Common applications include:

- Communication between microservices (often paired with [gRPC](https://grpc.io/))
- Efficient data storage and retrieval
- Inter-process communication
- Data exchange between systems written in different languages

## Messages

A **message** is the basic building block of Protobuf — think of it like a class or struct that describes what data looks like:

```protobuf
message Person {
  string name = 1;
  int32 id = 2;
  string email = 3;
}
```

Each field has three parts:

```text
string name = 1;
  │      │    └── Number: unique ID used in the binary encoding
  │      └─────── Name: the identifier used in code
  └────────────── Type: the data type (string, int32, bool, etc.)
```

The **field number** (not the name) is what Protobuf uses to identify fields in the binary format. This is why field numbers must stay the same even when the schema evolves — changing them would break existing data.

The number of bytes used to encode the field tag depends on the field number:

- **1–15** → encoded in a single byte — use these for frequently populated fields.
- **16–2047** → encoded in two bytes.
- **19000–19999** → reserved for Protobuf internals; cannot be used.

## Supported Data Types

### Scalar Types

| Category             | Type         | Description                        | Example                      |
|----------------------|--------------|------------------------------------|------------------------------|
| **Integer (varint)** | `int32`      | 32-bit signed integer              | `int32 age = 1;`            |
|                      | `int64`      | 64-bit signed integer              | `int64 timestamp = 2;`      |
|                      | `uint32`     | 32-bit unsigned integer            | `uint32 id = 3;`            |
|                      | `uint64`     | 64-bit unsigned integer            | `uint64 big_number = 4;`    |
| **Integer (ZigZag)** | `sint32`     | 32-bit signed (efficient for negatives) | `sint32 delta = 5;`    |
|                      | `sint64`     | 64-bit signed (efficient for negatives) | `sint64 change = 6;`   |
| **Integer (fixed)**  | `fixed32`    | 32-bit fixed-size unsigned         | `fixed32 checksum = 7;`     |
|                      | `fixed64`    | 64-bit fixed-size unsigned         | `fixed64 hash = 8;`         |
|                      | `sfixed32`   | 32-bit fixed-size signed           | `sfixed32 temperature = 9;` |
|                      | `sfixed64`   | 64-bit fixed-size signed           | `sfixed64 balance = 10;`    |
| **Floating-point**   | `float`      | 32-bit IEEE 754                    | `float weight = 11;`        |
|                      | `double`     | 64-bit IEEE 754                    | `double height = 12;`       |
| **Boolean**          | `bool`       | `true` or `false`                  | `bool is_active = 13;`      |
| **Text**             | `string`     | UTF-8 encoded text                 | `string name = 14;`         |
| **Binary**           | `bytes`      | Raw byte sequence                  | `bytes data = 15;`          |

### Composite Types

| Construct    | Description                                          | Example                                                     |
|--------------|------------------------------------------------------|-------------------------------------------------------------|
| `message`    | A structured type containing other fields            | `message Address { string city = 1; }`                      |
| `enum`       | Named set of integer constants                       | `enum Status { ACTIVE = 0; INACTIVE = 1; }`                |
| `repeated`   | An ordered collection of values                      | `repeated string tags = 17;`                                |
| `map<K, V>`  | An unordered key-value mapping                       | `map<string, int32> scores = 18;`                           |
| `oneof`      | Mutually exclusive fields; at most one can be set    | `oneof contact { string email = 19; string phone = 20; }`  |

### Variable-length Encoding

Variable-length encoding, commonly called `varint` encoding, is a technique used by Protocol Buffers to store integers using a variable number of bytes instead of a fixed-size representation. In this scheme, smaller numbers use fewer bytes, while larger numbers use more bytes. This approach improves storage and transmission efficiency because many real-world datasets contain a large number of small values, such as counters, identifiers, or status flags.

Varint encoding works by splitting an integer into 7-bit groups and storing each group in a byte. The most significant bit (MSB) of each byte is used as a continuation flag that indicates whether more bytes follow. If the MSB is set to 1, it means additional bytes are part of the number. If it is 0, the current byte is the final one. This design allows integers to be encoded using as few bytes as necessary. For example, a value between 0 and 127 requires only one byte, while larger numbers may require several bytes.

<img src="../pics/protobuf-varint-encoding.jpg" alt="Varint encoding of the decimal value 300: the bits are split into 7-bit groups, continuation bits are added, and the result is stored as the bytes [172, 2]" width="450">

However, varint encoding has some limitations. Since the number of bytes used depends on the value, decoding requires additional logic to determine where the integer ends, which can slightly increase parsing complexity. In addition, very large numbers may require more bytes than a fixed-size representation would use. For example, a large 64-bit integer encoded as a varint can take up to 10 bytes, whereas a fixed-size 64-bit integer always requires 8 bytes. Because of this behavior, Protocol Buffers provides both variable-length types (such as `int32` and `int64`) and fixed-size types (`fixed32`, `fixed64`) so developers can choose the most efficient encoding for their data patterns.

| Encoding                    | Types                                                              |
|-----------------------------|---------------------------------------------------------------------|
| **Standard varint**         | `int32`, `int64`, `uint32`, `uint64`, `bool`, `enum`               |
| **ZigZag followed by varint** | `sint32`, `sint64`                                               |
| **Fixed-size (32 bits)**    | `fixed32`, `sfixed32`, `float`                                     |
| **Fixed-size (64 bits)**    | `fixed64`, `sfixed64`, `double`                                    |
| **Length-delimited**        | `string`, `bytes`, embedded messages, packed repeated scalar fields |

### ZigZag Encoding

In Protocol Buffers, the types `sint32` and `sint64` represent signed integers that use a special encoding designed to efficiently handle negative numbers. The "s" in `sint` stands for signed, but more specifically it indicates that the value is encoded using **ZigZag** encoding, which improves the efficiency of representing negative integers in the binary format.

While varints are very efficient for small positive numbers, they are inefficient for negative numbers because negative values require the maximum number of bytes when encoded directly. The `sint` types solve this problem by applying ZigZag encoding before serialization. ZigZag transforms signed integers into unsigned integers in a way that keeps small positive and small negative numbers close to zero. As a result, both small positive and small negative values can be encoded using fewer bytes.

For example, with ZigZag encoding, the numbers 0, -1, 1, -2, 2 are mapped to 0, 1, 2, 3, 4. This transformation ensures that values near zero, whether positive or negative, are encoded efficiently.

Why does this matter? Without ZigZag, negative values encoded as `int32` or `int64` are sign-extended to 64 bits and always require 10 bytes — even for small negatives like `-1`. With `sint32`, the value `-1` maps to `1` and requires only one byte.

However, ZigZag is not always more efficient for positive values. For example, positive `100` requires one byte with `int32` but two bytes with `sint32` (because ZigZag maps it to `200`). Use `sint32`/`sint64` when values frequently become negative.

### No 8-bit or 16-bit Integer Types

Protobuf does not include `int8` or `int16` types. Because varint encoding already uses fewer bytes for smaller values, the encoded value of an `int32` holding `5` requires only one byte (excluding the field tag). Adding narrower integer types would not reduce the binary encoding size.

This also simplifies cross-language code generation — not all languages support 8-bit or 16-bit integers in a portable way. If your application logically requires a smaller range, use `int32` or `uint32` and enforce the valid range in application logic.

## Nested Messages

Protocol Buffers allows messages to be nested inside other messages, enabling hierarchical data models and better organization of related structures. Nested messages behave like normal message types but are scoped within the parent message. This approach helps avoid naming conflicts and keeps logically related structures grouped together.

```protobuf
message Person {
    string name = 1;
    int32 age = 2;

    // Nested message
    message Address {
        string street = 1;
        string city = 2;
        string country = 3;
    }

    Address address = 3; // Using the nested message
}
```

In this example, `Address` is defined inside `Person` and used as the type of the `address` field. This keeps related data grouped together and avoids naming conflicts.

## Default Values and Field Presence

In proto3, fields that have not been set return type-specific default values:

| Type            | Default value        |
|-----------------|----------------------|
| Integer         | `0`                  |
| Floating-point  | `0.0`                |
| Boolean         | `false`              |
| String          | `""`                 |
| Bytes           | Empty byte sequence  |
| Enum            | Zero-valued member   |
| Repeated / Map  | Empty collection     |
| Message         | Unset                |

For scalar fields, Protobuf cannot distinguish between an unset field and one explicitly assigned its default value. The `optional` keyword enables explicit presence tracking:

```protobuf
message Person {
    int32 age = 1;
    optional int32 salary = 2;
}
```

```python
person = person_pb2.Person()

print(person.age)                 # 0 (default — was it set or not? Unknown)
print(person.salary)              # 0 (default)
print(person.HasField("salary"))  # False — not yet set

person.salary = 0
print(person.HasField("salary"))  # True — explicitly set to 0
```

This distinction is important in APIs where an unset value may have a different meaning from an explicitly assigned zero (e.g., partial updates, configuration systems).

## Example `.proto` File

The following file brings together messages, enums, nested messages, maps, `repeated` fields, and `oneof`. Create a file named `person.proto`:

```protobuf
syntax = "proto3";

package tutorial;

message Person {
    string name = 1;
    string email = 2;
    int32 id = 3;
    double salary = 4;
    bool employed = 5;

    enum Gender {
        GENDER_UNSPECIFIED = 0;
        GENDER_MALE = 1;
        GENDER_FEMALE = 2;
        GENDER_OTHER = 3;
    }
    Gender gender = 6;

    bytes random = 7;
    map<string, string> body_map = 8;
    repeated int32 money = 9;

    message Car {
        string brand = 1;
        string model = 2;
    }
    Car person_car = 10;

    message CreditCard {
        string card_number = 1;
        string cardholder_name = 2;
        string expiry_date = 3;
        string cvv = 4;
    }

    message Paypal {
        string email = 1;
    }

    message BankTransfer {
        string bank_account_number = 1;
        string bank_name = 2;
        string sort_code = 3;
    }

    message Payment {
        oneof payment_method {
            CreditCard credit_card = 1;
            Paypal paypal = 2;
            BankTransfer bank_transfer = 3;
        }
    }
    Payment my_payment = 11;
}
```

> **Note:** In proto3, the zero-valued enum member is the default. If a field is not set, it returns the zero value — in this case, `GENDER_UNSPECIFIED`. Google recommends using an `UNSPECIFIED` or `UNKNOWN` value for the first enum member to avoid unintended defaults.

## Visualizing `.proto` Files

Protocol Buffers does not provide built-in visualization tools for schema files. However, several third-party utilities can generate diagrams or documentation from `.proto` definitions. One such tool is [Protodot](https://github.com/seamia/protodot), which converts `.proto` files into Graphviz `.dot` format. These files can then be rendered as diagrams to visualize message relationships and structures.

Protodot requires [Graphviz](https://graphviz.org/) to render diagrams:

```bash
sudo apt install graphviz
./protodot -src person.proto -output output.dot
dot -Tpng output.dot -o person.png
```

This generates a graphical representation of the message schema.

<img src="../pics/pb_person.jpg" alt="Diagram of the Person message: its fields, the Gender enum, a nested Car, and a Payment oneof for credit card, PayPal, or bank transfer" width="800">

## Protocol Buffers Compiler (`protoc`)

The Protocol Buffers compiler, commonly called `protoc`, converts `.proto` schema files into source code for a target programming language. The generated code provides classes or data structures that allow applications to:

- Construct message objects
- Serialize them into binary format
- Deserialize binary data back into structured objects

`protoc` is maintained in the official [Protocol Buffers repository](https://github.com/protocolbuffers/protobuf). Precompiled binaries can be downloaded from the [releases page](https://github.com/protocolbuffers/protobuf/releases/latest). Protocol Buffers uses a shared release number, while language-specific runtime libraries may have different major version numbers. For example, Protobuf release 34.0 includes `protoc` version 34.0 and Python runtime version 7.34.0. Developers should ensure that generated code and runtime libraries are compatible.

Install `protoc` version 34.0 on Ubuntu:

```bash
wget https://github.com/protocolbuffers/protobuf/releases/download/v34.0/protoc-34.0-linux-x86_64.zip
unzip protoc-34.0-linux-x86_64.zip -d $HOME/.local/
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

Check the version:

```bash
protoc --version
```

```text
libprotoc 34.0
```

## Compiling `.proto` Files

To generate source code from a `.proto` file, the `protoc` compiler is invoked with language-specific options.

```bash
mkdir generated_python
protoc -I=. --python_out=./generated_python ./person.proto
```

This command reads the schema file and generates a Python module (`person_pb2.py`) that provides message classes. These classes use the Protobuf runtime library to serialize and deserialize data. Similar commands can generate code for many supported languages, including C++, Java, Go, C#, and others.

To generate code for C++:

```bash
mkdir generated_cpp
protoc -I=. --cpp_out=./generated_cpp ./person.proto
```

To generate code for Java:

```bash
mkdir generated_java
protoc -I=. --java_out=./generated_java ./person.proto
```

## Generated Code Header

The generated `person_pb2.py` file begins with a header inserted by `protoc`:

```python
# -*- coding: utf-8 -*-
# Generated by the protocol buffer compiler.  DO NOT EDIT!
# NO CHECKED-IN PROTOBUF GENCODE
# source: person.proto
# Protobuf Python Version: 7.34.0
"""Generated protocol buffer code."""
```

Key points:

- **Do not edit** — always modify the `.proto` file and regenerate. Manual changes will be overwritten.
- **source** — identifies which `.proto` file produced this code.
- **Protobuf Python Version** — the runtime checks this at import time. If your installed `protobuf` package is older than the version shown here, import will fail with a `VersionError`.

## Use the Generated Code in Python

Create `use_person.py` to demonstrate creating, serializing, and deserializing a Protobuf message:

```python
import os
import sys

sys.path.append(os.path.abspath("./generated_python"))
import person_pb2


def populate_person():
    car = person_pb2.Person.Car(brand="Toyota", model="Camry")

    person = person_pb2.Person(
        name="John Doe",
        email="john.doe@example.com",
        id=12345,
        salary=50000.00,
        employed=True,
        gender=person_pb2.Person.GENDER_MALE,
        random=b"\x01\x02\x03\x04",
        body_map={"height": "6 feet", "weight": "180 pounds"},
        money=[100, 500, 1000],
        person_car=car,
    )

    person.my_payment.credit_card.card_number = "4111111111111111"
    person.my_payment.credit_card.cardholder_name = "John Doe"
    person.my_payment.credit_card.expiry_date = "12/25"
    person.my_payment.credit_card.cvv = "***"

    return person


def main():
    person = populate_person()

    # Serialize to bytes
    serialized = person.SerializeToString()

    # Deserialize from bytes
    restored = person_pb2.Person()
    restored.ParseFromString(serialized)
    print("From bytes:", restored.name, restored.email)

    # Serialize to a file
    with open("person.bin", "wb") as f:
        f.write(serialized)

    # Deserialize from a file
    with open("person.bin", "rb") as f:
        from_file = person_pb2.Person()
        from_file.ParseFromString(f.read())
    print("From file:", from_file.name, from_file.email)


if __name__ == "__main__":
    main()
```

You can invoke the program with:

```bash
python3 use_person.py
```

You might get the following error message:

```text
google.protobuf.runtime_version.VersionError:
  Detected incompatible Protobuf Gencode/Runtime versions
  when loading person.proto: gencode 7.34.0 runtime 6.33.5.
  Runtime version cannot be older than the linked gencode version.
  See Protobuf version guarantees at
  https://protobuf.dev/support/cross-version-runtime-guarantee.
```

This means the generated code (version 7.34.0) is newer than the installed Python `protobuf` runtime package (version 6.33.5). Installing `protoc` alone is not enough — you also need a compatible Python runtime package. Upgrade the runtime to match:

```bash
python3 -m pip install --upgrade "protobuf==7.34.0"
```

## Versioning and Backward Compatibility

One of the strengths of Protocol Buffers is that message schemas can evolve over time without breaking compatibility with previously serialized data. This is achieved by maintaining stable field numbers and following a few simple rules when modifying the schema.

Suppose the original version of a message is defined as follows:

```protobuf
message Person {
  string name = 1;
  int32 id = 2;
}
```

A program using this schema might serialize the following message:

```text
name = "Alice"
id = 100
```

The serialized binary data contains the field numbers (1 and 2) along with the encoded values.

Later, the schema evolves to include an email address:

```protobuf
message Person {
  string name = 1;
  int32 id = 2;
  string email = 3;
}
```

This change is both backward and forward compatible at the binary level. Older applications can read newer messages, treating the `email` field as an unknown field (which is preserved during re-serialization in proto3). Newer applications can read older messages, using the default value (an empty string `""`) for the missing `email` field.

Example message in Version 2:

```text
name = "Alice"
id = 100
email = "alice@example.com"
```

If a field is no longer needed, it should not be removed without reserving its field number. For example:

```protobuf
message Person {
  reserved 2;
  reserved "id";

  string name = 1;
  string email = 3;
}
```

The `reserved` statement prevents field number 2 and the name `"id"` from being reused in the future. Reserving both the number and the name avoids accidental reuse of either, which could cause older serialized data to be misinterpreted.

## Protobuf vs. JSON

| Aspect                | Protobuf                                      | JSON                                            |
|-----------------------|-----------------------------------------------|-------------------------------------------------|
| Format                | Binary                                        | Text                                            |
| Schema                | Required (`.proto` file)                      | Optional (JSON Schema)                          |
| Self-describing       | No (requires schema to interpret)             | Partially (field names are in the data)         |
| Human-readable        | No                                            | Yes                                             |
| Language support      | Code generation for many languages            | Native support in nearly all languages          |
| Data types            | Rich (integers, floats, enums, bytes, maps)   | Six types (string, number, bool, null, array, object) |
| Binary data           | Native `bytes` type                           | Typically Base64-encoded strings                |
| Schema evolution      | Built-in via stable field numbers             | Application-dependent                           |
| Serialized size       | Typically smaller                             | Typically larger                                |
| Browser support       | Requires a library                            | Native JavaScript support                       |
| Best for              | RPC, microservices, high-throughput systems    | Web APIs, configuration, human-editable data    |

---

[← Previous: Pickle](08-pickle.md) | [Next: JSON and YAML Validation →](10-json-yaml-validation.md)

# Introduction

Programs need a way to save data to disk, exchange data over a network, and load settings at startup.

- **Serialization formats** define how structured data is represented for storage and transmission.
- **Configuration file formats** define how application and system settings are expressed in files.

Some formats are used exclusively for serialization — for example, Protocol Buffers for gRPC services and Avro for Kafka event streams. Others are designed exclusively for configuration — for example, INI for system settings and TOML for project manifests like `pyproject.toml`. A few formats serve both purposes: JSON powers REST APIs and also configures projects through `package.json`, YAML is a full data serialization language yet equally common in Kubernetes manifests, and XML transports data via SOAP while also storing Maven build configurations.

<img src="../pics/formats.png" alt="Venn diagram grouping formats by typical purpose: serialization-only formats (CSV, Pickle, Protocol Buffers, BSON, Avro, MessagePack, CBOR) on the left, dual-purpose formats (XML, JSON, YAML) in the center, and configuration-only formats (INI, TOML, HOCON, Dhall) on the right" width="600">

This guide introduces both categories, explains their differences, and explores the most commonly used formats.

## What Is Data Serialization?

Data serialization converts structured data — such as objects, lists, and dictionaries — into a text or binary representation that can be stored or transmitted. The reverse process, **deserialization**, reconstructs a corresponding data structure from that representation. Depending on the format, some language-specific types and object properties may not be preserved.

Serialization is commonly used for:

- **Data persistence** — saving application state to files or databases for later retrieval.
- **Network communication** — exchanging structured data between services through APIs and RPCs.
- **Inter-process communication** — exchanging data between separate processes on the same machine.
- **Caching** — storing serialized data in local or distributed caches for faster access.

> **Security note:** Never deserialize data from an untrusted source using formats that can execute code. Unpickling malicious Pickle data can run arbitrary code. YAML can also introduce risks when parsed with unsafe loaders. Prefer safe deserialization APIs whenever possible.

### Serialization Formats at a Glance

The table below lists widely used serialization formats. Formats marked with **†** are also commonly used for configuration files and appear again in the next section.

| Format               | Introduced       | Type                          | Human-Readable | Description                                                     | Common Uses                                                      |
|----------------------|------------------|-------------------------------|----------------|-----------------------------------------------------------------|------------------------------------------------------------------|
| **CSV**              | 1970s or earlier | Delimited text                | Yes            | Text-based representation of tabular data                       | Spreadsheets, database exports, data exchange                    |
| **Pickle**           | 1990s            | Binary (Python-specific)          | No ‡         | Python object serialization format                              | Object persistence, caching, inter-process communication         |
| **XML** †            | 1996             | Tag-based markup              | Yes            | Hierarchical, extensible markup supporting schema validation    | SOAP web services, RSS/Atom feeds, document interchange          |
| **JSON** †           | 2001             | Structured text               | Yes            | Lightweight format supporting objects, arrays, and primitives   | REST APIs, web applications, NoSQL databases, data interchange   |
| **YAML** †           | 2001             | Structured text               | Yes            | Human-readable data serialization language                      | Structured data exchange, inter-service messaging, log files     |
| **Protocol Buffers** | 2008             | Binary                        | No             | Compact, schema-defined, language-neutral serialization (Google)| gRPC APIs, high-performance services, distributed systems        |
| **MessagePack**      | 2008             | Binary                        | No             | Compact binary representation of structured data                | Messaging, real-time applications, distributed systems           |
| **BSON**             | 2009             | Binary                        | No             | JSON-like documents with additional data types (dates, binary)  | MongoDB document storage, binary data interchange                |
| **Avro**             | 2009             | Binary / JSON                 | No ‡           | Schema-defined serialization supporting schema evolution        | Apache Kafka, Hadoop, distributed data pipelines                 |
| **CBOR**             | 2013             | Binary                        | No             | Compact, extensible binary representation for constrained devices | IoT devices, CoAP, Web Authentication (WebAuthn)               |

> **†** Dual-purpose format — also commonly used for configuration files.
>
> **‡** Pickle's earliest protocol (Protocol 0) produces human-readable text, but all modern protocols are binary. Avro supports both binary and JSON encodings, although binary is the typical choice.

## What Is a Configuration File Format?

A configuration file format defines how application and system settings are structured and stored. These files are typically **human-readable** so that developers and operators can view and edit them by hand, while still being easy for programs to parse.

### Configuration Formats at a Glance

Formats marked with **†** also appear in the serialization table above because they are widely used as general-purpose data serialization formats.

| Format               | Introduced           | Type                          | Human-Readable | Description                                                        | Common Uses                                                      |
|----------------------|----------------------|-------------------------------|----------------|--------------------------------------------------------------------|------------------------------------------------------------------|
| **S-expression**     | 1958                 | Parentheses-based             | Yes            | Nested parenthesized expressions; originates from Lisp             | Emacs configuration, Lisp-based application settings             |
| **INI**              | 1980s (popularized)  | Section-based key-value pairs | Yes            | Flat sections with simple key-value entries                        | Windows/Linux system settings, application preferences           |
| **XML** †            | 1996                 | Tag-based markup              | Yes            | Hierarchical, extensible markup supporting schema validation       | Maven POM files, Spring configs, `web.xml`, application settings |
| **JSON** †           | 2001                 | Structured text               | Yes            | Lightweight format supporting objects, arrays, and primitives      | `package.json`, VS Code settings, ESLint, application configs    |
| **YAML** †           | 2001                 | Structured text               | Yes            | Human-readable data serialization language                         | Kubernetes manifests, Ansible playbooks, CI/CD pipelines         |
| **HOCON**            | Early 2010s          | Extended JSON syntax          | Yes            | Adds comments, substitutions, and includes to JSON                 | Akka, Play Framework, JVM-based application configs              |
| **TOML**             | 2013                 | Typed key-value pairs         | Yes            | Typed key-value pairs with hierarchical table support              | `pyproject.toml`, Rust `Cargo.toml`, application settings        |
| **Dhall**            | 2016                 | Functional configuration language | Yes        | Statically typed, programmable configuration language              | Infrastructure-as-Code, cloud automation, config generation      |

> **†** Dual-purpose format — also widely used as a general-purpose data serialization format.

## What This Series Covers

The remaining chapters walk through the most common formats one at a time, with syntax examples, practical tips, and working code:

1. **Configuration formats** — INI, XML, JSON, YAML, and TOML.
2. **Validation** — checking JSON and YAML data against schemas.
3. **Data serialization** — CSV, Pickle, and Protocol Buffers with Python examples.

---

[Next: INI Files →](02-ini-files.md)

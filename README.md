# Data Serialization and Configuration Formats

A walkthrough of how structured data is turned into a form that can be stored or sent, and how configuration files — INI, XML, JSON, YAML, and TOML — record settings that people can read and edit. Also covers data serialization with CSV, Pickle, and Protocol Buffers.

## Overview

| # | Topic | Description |
| --- | --- | --- |
| 01 | [Introduction](docs/01-introduction.md) | Serialization formats and configuration file formats, side by side |

## Configuration Formats

| # | Topic | Description |
| --- | --- | --- |
| 02 | [INI Files](docs/02-ini-files.md) | Sections, keys, comments, limitations, and Python's `configparser` |
| 03 | [XML](docs/03-xml.md) | Elements, schema validation, XPath, namespaces, XSLT, XHTML, and XQuery |
| 04 | [JSON](docs/04-json.md) | Data types, JSON as configuration, Python's `json` module, and `jq` |
| 05 | [YAML](docs/05-yaml.md) | Scalars, collections, anchors, PyYAML, and linting |
| 06 | [TOML](docs/06-toml.md) | Types, arrays, tables, and arrays of tables |

## Data Serialization

| # | Topic | Description |
| --- | --- | --- |
| 07 | [CSV](docs/07-csv.md) | Structure, quoting rules, limitations, Python's `csv` module, and dialects |
| 08 | [Pickle](docs/08-pickle.md) | Pickling and unpickling, security risks, protocols, and the `shelve` module |
| 09 | [Protocol Buffers (Protobuf)](docs/09-protocol-buffers.md) | Messages, field types, `protoc`, and a Python serialize/deserialize example |

## Validation

| # | Topic | Description |
| --- | --- | --- |
| 10 | [JSON and YAML Validation](docs/10-json-yaml-validation.md) | Python libraries and schemas for checking JSON and YAML data |

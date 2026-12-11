# CSV

CSV (Comma-Separated Values) is a plain-text format for representing tabular data — think of it as a simple text version of a spreadsheet. CSV has been in use since at least the 1970s and remains one of the most widely supported data exchange formats. Nearly every spreadsheet application, database tool, and programming language can read and write CSV files.

Here is a sample CSV file:

```csv
name,age,city,employed
Alice,30,New York,true
Bob,25,San Francisco,false
Charlie,35,Chicago,true
```

Common applications include:

- Exporting and importing data from spreadsheets (Excel, Google Sheets)
- Database exports and bulk data loading
- Data exchange between systems with different technologies
- Log files and simple data collection

## Standard

The common conventions for CSV are documented in [RFC 4180](https://www.rfc-editor.org/rfc/rfc4180) (2005), which also registers the `text/csv` media type. It is an informational RFC rather than a formal Internet Standard, and many tools implement their own variations.

## Structure

Each line is a **record** (row), and within a record, **fields** (columns) are separated by commas. The first row is optionally a **header row** that names each column. Every row after it is a **data row** containing values in the same column order. All rows should have the same number of fields.

```text
name,age,city,employed     ← header row (optional)
Alice,30,New York,true     ← data row (4 fields)
Bob,25,San Francisco,false ← data row (4 fields)
```

## Quoting Rules

Values that contain commas, newlines, or double quotes must be enclosed in double quotes. A double quote inside a quoted field is escaped by doubling it.

```csv
name,description,price
"Widget, Large","A ""premium"" widget",19.99
"Gadget",Simple gadget,9.99
```

In the example above:

- `"Widget, Large"` is quoted because the value contains a comma.
- `"A ""premium"" widget"` escapes the inner quotes by doubling them.
- `Simple gadget` does not need quoting because it contains no special characters.

## Limitations

CSV is simple but has significant constraints:

- **No native data types** — CSV stores fields as text and does not define types such as integers, booleans, or null. For example, `42` and `"42"` normally parse to the same string. The consuming application must determine how to interpret each value.

- **No nesting** — CSV represents flat, tabular data only. Hierarchical structures like objects within objects cannot be expressed.

- **No strict standard** — RFC 4180 documents common conventions, but many tools implement their own variations (different delimiters, quoting rules, or line endings).

- **No comments** — there is no standard way to add comments to a CSV file.

- **No native null representation** — an empty field may represent an empty string, a missing value, or null, depending on the consuming application. This ambiguity can cause information loss during serialization and deserialization.

- **Encoding ambiguity** — CSV has no built-in mechanism for declaring its character encoding. Encoding must be determined through external metadata, conventions, or application settings. UTF-8 is recommended for interoperability.

Because of these limitations, CSV is best suited for simple tabular data exchange rather than complex or hierarchical data.

## Reading CSV in Python

Python provides a built-in `csv` module for reading and writing CSV files.

### `csv.reader`

`csv.reader` returns each row as a list of strings:

```python
import csv

with open("people.csv", "r", newline="", encoding="utf-8") as f:
    reader = csv.reader(f)
    header = next(reader)  # Read the header row
    for row in reader:
        print(row)  # Each row is a list: ['Alice', '30', 'New York', 'true']
```

The `newline=""` argument allows the `csv` module to manage newline handling itself. It ensures embedded line breaks in quoted fields are handled correctly when reading, and prevents extra blank lines when writing on Windows. Use it for both reading and writing.

### `csv.DictReader`

`csv.DictReader` returns each row as a dictionary, using the header row as keys:

```python
import csv

with open("people.csv", "r", newline="", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row["name"], row["age"])  # Access values by column name
```

`DictReader` is often preferred because it makes code more readable — you access values by column name (`row["age"]`) instead of by positional index (`row[1]`).

## Writing CSV in Python

### `csv.writer`

```python
import csv

rows = [
    ["name", "age", "city"],
    ["Alice", 30, "New York"],
    ["Bob", 25, "San Francisco"],
]

with open("output.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.writer(f)
    writer.writerows(rows)
```

### `csv.DictWriter`

```python
import csv

people = [
    {"name": "Alice", "age": 30, "city": "New York"},
    {"name": "Bob", "age": 25, "city": "San Francisco"},
]

with open("output.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.DictWriter(f, fieldnames=["name", "age", "city"])
    writer.writeheader()
    writer.writerows(people)
```

The following table summarizes the main reading and writing interfaces in the `csv` module:

| Interface        | Kind     | Operation | Row representation |
|------------------|----------|-----------|--------------------|
| `csv.reader`     | Function | Read      | List of strings    |
| `csv.DictReader` | Class    | Read      | Dictionary         |
| `csv.writer`     | Function | Write     | Sequence           |
| `csv.DictWriter` | Class    | Write     | Dictionary         |

> **Note:** By default, CSV field values are read as strings. Convert them explicitly if you need other types (e.g., `int(row["age"])`). Be careful with booleans — `bool("false")` evaluates to `True` in Python because any non-empty string is truthy. Use `row["employed"].lower() == "true"` instead.

## Dialects and Delimiters

Standard CSV uses commas as field delimiters, but related delimited-text formats and CSV dialects may use other characters. Python's `csv` module supports these through the `dialect` parameter or individual keyword arguments:

```python
import csv

# Read a tab-separated file
with open("data.tsv", "r", newline="", encoding="utf-8") as f:
    reader = csv.reader(f, delimiter="\t")
    for row in reader:
        print(row)
```

Common delimiter variants:

| Format               | Delimiter | File Extension | Example                  |
|----------------------|-----------|----------------|--------------------------|
| Comma-separated (CSV)| `,`       | `.csv`         | `Alice,30,New York`      |
| Tab-separated (TSV)  | `\t`      | `.tsv`         | `Alice	30	New York`  |
| Pipe-separated (PSV) | `\|`      | `.psv`         | `Alice\|30\|New York`    |
| Semicolon-separated  | `;`       | `.csv`         | `Alice;30;New York`      |

Semicolon-separated files are common in regions where the comma is used as a decimal separator (e.g., much of Europe).

---

[← Previous: TOML](06-toml.md) | [Next: Pickle →](08-pickle.md)

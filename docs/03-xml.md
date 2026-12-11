# XML

XML (Extensible Markup Language) is a text-based markup language used to represent, store, and exchange structured data and documents. It uses named tags to define elements, which can be nested to form a hierarchical tree structure.

Here is a sample XML file:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<company>
    <employee id="101">
        <name>John Doe</name>
        <position>Software Engineer</position>
        <salary>80000</salary>  <!-- sample comment -->
    </employee>
    <employee id="102">
        <name>Jane Smith</name>
        <position>Project Manager</position>
        <salary>95000</salary>
    </employee>
</company>
```

Common applications include:

- **SOAP** (Simple Object Access Protocol) web services
- **RSS** and **Atom** feeds for syndicating content
- **XMPP** (Extensible Messaging and Presence Protocol) for instant messaging
- Configuration files for build tools (Maven), application frameworks (Spring), application servers (Tomcat), and databases

## XML Versions

| XML Version    | Year  | Description                                                                                              |
|----------------|-------|----------------------------------------------------------------------------------------------------------|
| **XML 1.0**    | 1998  | The first and most widely used XML standard, defining a general-purpose markup language.                 |
| **XML 1.1**    | 2004  | An updated version with support for additional Unicode characters and improved handling of line endings. |

The XML declaration is an optional but recommended line at the beginning of a document:

```xml
<?xml version="1.0" encoding="UTF-8"?>
```

It specifies the XML version and the character encoding used in the file. When the declaration is present, the `version` attribute is required, while `encoding` and `standalone` are optional. If the declaration is omitted entirely, the parser assumes XML 1.0 with UTF-8 encoding.

## Terminology

The diagram below shows the parts of an XML element:

<img src="../pics/xml_element_new.png" alt="Parts of an XML element: start tag, element type name, attribute name and value, element content, and end tag" width="600">

- **Element** — the main building block of XML. An element consists of a start tag, optional content, and an end tag, or a single empty-element tag (e.g., `<br/>`).

- **Start tag** — the opening tag that begins an element (e.g., `<title lang="en">`).

- **End tag** — the closing tag that ends an element (e.g., `</title>`).

- **Element content** — the data between the start and end tags (e.g., `DCMI Home Page` in `<title lang="en">DCMI Home Page</title>`).

- **Type name** — the name that identifies the element (e.g., `title` in `<title lang="en">`).

- **Attribute** — additional information attached to a start tag as a name-value pair. The **attribute name** is the identifier (e.g., `lang`) and the **attribute value** is the quoted string (e.g., `"en"`).

The following terms are not shown in the diagram but are commonly used in XML:

- **Self-closing tag** — an element with no content, written with a trailing slash (e.g., `<image src="logo.png"/>`). No separate closing tag is needed.

- **Nested element** — an element contained inside another element, forming a hierarchical tree structure.

- **Comment** — explanatory text that is not part of the document's character data. Depending on the parser and its configuration, comments may be preserved or discarded. Written as `<!-- comment here -->`.

## Working with XML in Python

To read and manipulate XML in Python, you use a **parser** — a library that reads raw XML text and converts it into a data structure your code can work with. Parsers differ in **how** they represent the document in memory. This is called the **parsing model**:

- **Tree-based** — the parser reads the entire XML document and builds a tree of objects in memory. You can then navigate up, down, and across the tree, search for elements, or modify the structure. This is the easiest model to work with, but it loads the whole document into memory at once.

- **DOM-based** — a specific type of tree-based parsing that follows the W3C DOM (Document Object Model) standard. It provides a standardized API for navigating and modifying the tree. The trade-off is a heavier memory footprint compared to other tree-based parsers.

- **Event-driven (SAX)** — the parser reads the document as a stream and fires events (e.g., "start tag found", "text found", "end tag found") as it encounters each part. Your code reacts to these events one at a time. This uses very little memory — ideal for large files — but you cannot go back or modify the document.

**Built-in libraries** (included with Python):

| Library                     | Parsing Model | Features                                          |
|-----------------------------|---------------|---------------------------------------------------|
| `xml.etree.ElementTree`     | Tree-based    | Lightweight, simple API, limited XPath support    |
| `xml.dom.minidom`           | DOM-based     | Standard DOM interface, pretty printing           |
| `xml.sax`                   | Event-driven  | Low memory usage, suitable for large XML files    |

**Third-party libraries** (installed separately):

| Library                     | Parsing Model | Features                                                                          |
|-----------------------------|---------------|-----------------------------------------------------------------------------------|
| `lxml`                      | Tree-based    | Full XPath 1.0, XSLT 1.0, and schema validation                                   |
| `BeautifulSoup (bs4)`       | Tree-based    | Convenient navigation and extraction from HTML and XML; uses an underlying parser |

Here is a simple example using `xml.etree.ElementTree`, a built-in tree-based parser:

```python
import xml.etree.ElementTree as ET

# Load XML file
tree = ET.parse("example.xml")
root = tree.getroot()

# Print root tag
print(root.tag)

# Iterate through child elements
for child in root:
    print(child.tag, child.attrib)

# Access employee names
for employee in root.findall("employee"):
    print(employee.findtext("name"))
```

Using the sample company XML from above, this produces:

```text
company
employee {'id': '101'}
employee {'id': '102'}
John Doe
Jane Smith
```

## Pretty Printing XML

Raw XML often lacks consistent indentation, making deeply nested structures hard to read. Pretty printing adds proper indentation and line breaks so the hierarchy is clear and easier to debug. Python libraries such as `minidom`, `lxml`, and `BeautifulSoup` all provide built-in methods for formatting XML.

```python
from xml.dom.minidom import parseString

xml_str = '<root><item key="1">Value1</item></root>'
dom = parseString(xml_str)

# Pretty print XML
print(dom.toprettyxml(indent="  "))
```

Output is:

```xml
<?xml version="1.0" ?>
<root>
  <item key="1">Value1</item>
</root>
```

Since Python 3.9, `ElementTree` also supports pretty printing through `ET.indent()`:

```python
import xml.etree.ElementTree as ET

xml_str = '<root><item key="1">Value1</item></root>'
root = ET.fromstring(xml_str)

ET.indent(root, space="  ")
print(ET.tostring(root, encoding="unicode"))
```

## XML Schema (XSD) and Validation

Before discussing schemas, it helps to understand the two levels of XML correctness:

| Concept | Meaning |
|---------|---------|
| **Well-formed XML** | Follows XML syntax rules (properly nested tags, quoted attributes, etc.) |
| **Schema-valid XML** | Is well-formed **and** satisfies the constraints defined by a schema |

A document can be well-formed but still not schema-valid. The diagram below shows how these levels are nested — every schema-valid document is well-formed, but not every well-formed document is schema-valid:

<img src="../pics/xml-types.png" alt="Nested relationship: Documents contain Well-formed XML, which contains Schema-valid XML" width="500">

An **XML Schema (XSD)** is a separate file that defines the allowed structure, data types, and constraints for an XML document. A validator checks the XML document against the schema and reports success or errors:

<img src="../pics/xml_schema_validation.jpg" alt="An XML document and an XML schema file checked by an XML Schema validator, which reports success or an error" width="400">

| Version            | Year | Description                                                                                           |
|--------------------|------|-------------------------------------------------------------------------------------------------------|
| **XML Schema 1.0** | 2001 | Standard for defining the structure, content, and semantics of XML documents.                         |
| **XML Schema 1.1** | 2012 | Enhanced version with better validation rules and support for conditional structures.                 |

### xmllint

`xmllint` is a command-line utility provided by `libxml2` for parsing, formatting, inspecting, and validating XML documents. It supports XSD 1.0 validation.

To install it on Ubuntu:

```bash
sudo apt install libxml2-utils
```

Consider this XML saved in `example.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Person>
    <Name>John Doe</Name>
    <Age>30</Age>
    <Email>john@example.com</Email>
</Person>
```

And the corresponding XML Schema saved in `schema.xsd`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
    <xs:element name="Person">
        <xs:complexType>
            <xs:sequence>
                <xs:element name="Name" type="xs:string"/>
                <xs:element name="Age" type="xs:int"/>
                <xs:element name="Email" type="xs:string"/>
            </xs:sequence>
        </xs:complexType>
    </xs:element>
</xs:schema>
```

Understanding the XSD:

- The root element is `<xs:schema>`, which defines the schema namespace.
- The `Person` element is defined as a complex type since it contains multiple child elements.
- The child elements (`Name`, `Age`, and `Email`) are defined inside `<xs:sequence>`, ensuring they appear in the specified order.
- Each child element has a data type (`xs:string` or `xs:int`).

To validate the XML against the schema:

```bash
xmllint --noout --schema schema.xsd example.xml
```

```text
example.xml validates
```

The following table summarizes common XSD components:

| **XSD Component** | **Description**                                                                    | **Example**                                               |
|-------------------|------------------------------------------------------------------------------------|-----------------------------------------------------------|
| `xs:schema`       | Root element of an XSD document, containing schema declarations and definitions.   | `<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">` |
| `xs:element`      | Declares an element that can appear in an XML document.                            | `<xs:element name="Name" type="xs:string"/>`              |
| `xs:complexType`  | Defines a type that can contain child elements, attributes, or both.               | `<xs:complexType>...</xs:complexType>`                    |
| `xs:sequence`     | Specifies that child elements must appear in a particular order.                   | `<xs:sequence>...</xs:sequence>`                          |
| `xs:attribute`    | Declares an attribute on an element.                                               | `<xs:attribute name="id" type="xs:int"/>`                 |
| `xs:restriction`  | Derives a type by restricting an existing type.                                    | `<xs:restriction base="xs:int">`                          |
| `xs:enumeration`  | Restricts a value to a specified set of permitted values.                          | `<xs:enumeration value="Male"/>`                          |

## XPath (XML Path Language)

XPath is a query language for selecting nodes from XML documents based on their structure, attributes, or values. Its syntax resembles file paths, and it is used in XSLT, XQuery, and DOM parsing to navigate XML hierarchies.

| Version        | Year | Description                                                      |
|----------------|------|------------------------------------------------------------------|
| **XPath 1.0**  | 1999 | Basic node selection, predicates, functions, and axes            |
| **XPath 2.0**  | 2007 | Stronger typing, sequences, and additional functions             |
| **XPath 3.0**  | 2014 | Higher-order functions and enhanced expressions                  |
| **XPath 3.1**  | 2017 | Maps, arrays, and support for JSON-oriented data processing      |

> **Note:** Python's `lxml` implements XPath 1.0 with extensions. It does not support XPath 2.0 or later.

### Generate XPath

The Python `lxml` module can generate XPath expressions for every element in a document. Install it with:

```bash
pip3 install lxml
```

For example, consider the following XML file and save it in `example.xml`:

```xml
<library>
    <book category="fiction">
        <title>Harry Potter</title>
        <author>J.K. Rowling</author>
    </book>
    <book category="science">
        <title>Brief History of Time</title>
        <author>Stephen Hawking</author>
    </book>
</library>
```

Then use the following Python script:

```python
from lxml import etree

# Load XML file
tree = etree.parse("example.xml")
root = tree.getroot()

def generate_xpaths(element, tree):
    """ Recursively generates and prints XPath for all elements in the XML tree. """

    print(tree.getpath(element))  # Print XPath of current element
    
    # Iterate through all child elements
    for child in element:
        generate_xpaths(child, tree)

# Start recursion from the root element
generate_xpaths(root, tree)
```

The output is:

```
/library
/library/book[1]
/library/book[1]/title
/library/book[1]/author
/library/book[2]
/library/book[2]/title
/library/book[2]/author
```

Each line represents the XPath of an element, showing the hierarchical structure of the document.

<img src="../pics/XPath-print.png" alt="segment" width="800">

### XPath Syntax

XPath uses a path-like syntax similar to file system paths. The following symbols are the building blocks of every expression:

| Syntax              | Meaning                                  | Example |
|---------------------|------------------------------------------|---------|
| `/` (at start)      | Starts from the document root            | `/library` |
| `/` (between steps) | Moves one level down                     | `/library/book` |
| `//`                | Searches all descendants at any depth    | `//title` |
| `.`                 | Current node                             | `.` |
| `..`                | Parent node                              | `..` |
| `@`                 | Selects an attribute                     | `@category` |
| `*`                 | Wildcard — matches any element           | `/library/*` |
| `[ ]`               | Predicate — filters nodes by a condition | `book[1]` |

### XPath Examples

The following examples use the same `library` XML from the previous section. They are grouped from simple to advanced.

<img src="../pics/XPath-examples.png" alt="segment" width="1000">

**Basic selection** — navigating the tree:

| XPath Expression                    | Result                                                               |
|-------------------------------------|----------------------------------------------------------------------|
| `/library/book/title`               | All `<title>` elements inside any `<book>` under `<library>`         |
| `/library/book[1]/title`            | The `<title>` of the first `<book>` in `<library>`                   |
| `/library/book[last()]/author`      | The `<author>` of the last `<book>` in `<library>`                   |
| `//book[@category='fiction']/title` | The `<title>` of `<book>` elements where `category="fiction"`        |

**Filtering with predicates** — narrowing results by conditions:

| XPath Expression                       | Result                                                              |
|----------------------------------------|---------------------------------------------------------------------|
| `//book[title='Brief History of Time']`| The `<book>` where `<title>` matches the given text                 |
| `//book[position()=2]`                 | The second `<book>` element                                         |
| `//book[title and author]`             | `<book>` elements that have both a `<title>` and an `<author>`      |
| `//book[not(author='J.K. Rowling')]`   | All `<book>` elements except those by J.K. Rowling                  |

**Functions** — using built-in XPath functions:

| XPath Expression                              | Result                                                     |
|-----------------------------------------------|------------------------------------------------------------|
| `//title[contains(text(), 'History')]`        | `<title>` elements containing "History" in their text      |
| `//book[starts-with(title, 'Brief')]`         | `<book>` elements where `<title>` starts with "Brief"      |
| `//book[count(*)=2]`                          | `<book>` elements that have exactly two child elements     |

**Axes** — navigating relative to a node:

| XPath Expression                               | Result                                                               |
|------------------------------------------------|----------------------------------------------------------------------|
| `//book[1]/following-sibling::book`            | All `<book>` elements that come after the first `<book>`             |
| `//book[2]/preceding-sibling::book`            | All `<book>` elements before the second `<book>`                     |
| `//book[author='J.K. Rowling']/parent::library`| The `<library>` element that contains a `<book>` by J.K. Rowling     |

> **Note:** `//book[1]` selects every `<book>` that is the first `<book>` child of its parent — not necessarily the first `<book>` in the whole document. To select the first `<book>` in the entire document, use `(//book)[1]`.

To evaluate XPath expressions interactively, you can use an online tester such as [xpather.com](http://xpather.com/).

## XML Namespace

When an XML document combines data from different sources, elements can share the same name but mean different things. For example, both HTML and SVG have an element called `<title>` — one is a page title, the other is a graphic label. Without a way to tell them apart, the parser cannot know which is which.

An **XML Namespace** solves this by giving each group of elements a unique identity. A namespace is declared with the `xmlns` attribute and assigned a **prefix** — a short label you place before the element name:

```xml
<document xmlns:html="http://www.w3.org/1999/xhtml"
          xmlns:svg="http://www.w3.org/2000/svg">

    <html:body>
        <html:title>Webpage Title</html:title>
        <html:p>This is a paragraph inside an HTML body.</html:p>
    </html:body>

    <svg:svg width="100" height="100">
        <svg:title>Graphic Title</svg:title>
        <svg:circle cx="50" cy="50" r="40" stroke="black" stroke-width="3" fill="red"/>
    </svg:svg>

</document>
```

Now `<html:title>` and `<svg:title>` are distinct elements, even though both use the local name `title`.

The namespace URI (e.g., `http://www.w3.org/1999/xhtml`) is just a unique identifier — it does not need to point to an actual web page. The prefix (`html`, `svg`) is simply an alias for that URI. Two different prefixes can refer to the same namespace, and the document would mean the same thing.

### Default Namespace

If all elements in a section belong to the same namespace, you can declare a **default namespace** without a prefix. It applies to the declaring element and all its children:

```xml
<library xmlns="https://example.com/books">
    <book id="101">
        <title>XML Fundamentals</title>
    </book>
</library>
```

Here, `<library>`, `<book>`, and `<title>` all belong to the `https://example.com/books` namespace — no prefix needed.

## Related XML Technologies

The XML ecosystem includes several technologies built on top of XML. These are beyond the scope of data serialization and configuration, but are covered in the [Appendix: Related XML Technologies](appendix-xml-technologies.md):

| Technology | Purpose |
|------------|---------|
| **XSLT**   | Transforms XML documents into HTML, plain text, or other XML structures |
| **XHTML**  | An XML-based representation of HTML (primarily historical) |
| **XQuery** | A query language for extracting and transforming XML data, similar to SQL |

## XML Security Considerations

XML processing can introduce vulnerabilities when applications parse untrusted documents.

| Vulnerability                 | Description |
|-------------------------------|-------------|
| **XML External Entity (XXE)** | External entity resolution used to access unintended resources such as local files |
| **Entity expansion attack**   | Excessive entity expansion (e.g., "billion laughs") that consumes CPU or memory |
| **XPath injection**           | Untrusted input alters an XPath query's intended behavior |

> **Security note:** When parsing untrusted XML in Python, disable external entity resolution and DTD processing. Python's `defusedxml` library provides safe alternatives to the standard XML parsers. The Python documentation covers these risks in detail.

---

[← Previous: INI Files](02-ini-files.md) | [Next: JSON →](04-json.md)

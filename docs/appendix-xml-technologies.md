# Appendix: Related XML Technologies

This appendix covers XML ecosystem technologies that are related to XML but go beyond its use as a data serialization and configuration format. They are referenced from [XML (Doc 03)](03-xml.md).

---

## XSLT (Extensible Stylesheet Language Transformations)

XSLT is a language for transforming XML documents into different formats such as HTML, plain text, or other XML structures. Developers define transformation rules in an XSLT stylesheet that specify how elements in the source XML should be matched and restructured using XPath expressions. XSLT is widely used in data integration, web development, and document processing.

| Version        | Year | Description                                                                         |
|----------------|------|-------------------------------------------------------------------------------------|
| **XSLT 1.0**   | 1999 | XML transformations using XPath 1.0                                                 |
| **XSLT 2.0**   | 2007 | Grouping, stronger typing, additional functions, and multiple output documents      |
| **XSLT 3.0**   | 2017 | Streaming capabilities, modular packages, maps, and improved error handling         |

> **Note:** Python's `lxml` supports XSLT 1.0 with extensions. XSLT can produce XML, HTML, plain text, and (in 3.0) JSON.

<img src="../pics/xslt.gif" alt="An XML source and an XSLT stylesheet fed into an XSLT processor, which produces XHTML or another XML document" width="500">

---

## XHTML (Extensible Hypertext Markup Language)

XHTML (Extensible Hypertext Markup Language) is an XML-based representation of HTML. XHTML documents follow XML syntax rules, including properly nested elements, case-sensitive names, and quoted attribute values. Unlike ordinary HTML, documents processed as XHTML must be well-formed XML — a single syntax error can prevent rendering.

XHTML is primarily of historical importance. Most modern websites use HTML syntax served with the `text/html` media type. However, understanding XHTML helps illustrate the differences between XML's strict syntax and HTML's more lenient parsing.

| Version        | Year        | Description                                                                                     |
|----------------|-------------|-------------------------------------------------------------------------------------------------|
| **XHTML 1.0**  | 2000            | Reformulation of HTML 4.01 in XML, ensuring stricter syntax for web pages.                      |
| **XHTML 1.1**  | 2001            | Modularized version of XHTML 1.0, aimed at improving extensibility and mobile compatibility.    |
| **XHTML 2.0**  | (Abandoned)     | A proposed overhaul of XHTML that was later discontinued in favor of HTML5.                     |

Consider this simple HTML page:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Simple HTML Page</title>
</head>
<body>
    <h1>Welcome to My Page</h1>
    <p>This is a simple HTML page.</p>
    <img src="image.jpg" alt="An image">
    <br>
    <a href="https://example.com">Visit Example</a>
</body>
</html>
```

It is well-formed as regular HTML, but it has some issues if you intend to make it XHTML-compliant.

XHTML is stricter and follows XML rules. Here are the problems:

- Unclosed `<br>` and `<img>` tags:

  In XHTML, all self-closing tags must end with a slash (`/`) before `>`.

  Issue:

  ```html
  <br>
  <img src="image.jpg" alt="An image">
  ```

  Fix:

  ```html
  <br />
  <img src="image.jpg" alt="An image" />
  ```

- Missing XML Declaration (Optional)

  XHTML documents may begin with an XML declaration to specify the version and encoding:

  ```xml
  <?xml version="1.0" encoding="UTF-8"?>
  ```

  Note that the XML declaration does not determine how a browser parses the document — the HTTP media type (`application/xhtml+xml` vs. `text/html`) controls that.

- Missing `xmlns` Attribute in `<html>` Tag

  XHTML requires the `<html>` tag to include the XHTML namespace:

  ```html
  <html xmlns="http://www.w3.org/1999/xhtml">
  ```

- Lowercase Element and Attribute Names (Required)

  XHTML requires all element and attribute names to be lowercase. XML is case-sensitive, so `<Body>` and `<body>` are different elements. The HTML code above already uses lowercase.

- All Attribute Values Must Be Quoted

  In HTML, sometimes attributes can be unquoted (checked, disabled).

  However, in XHTML all attributes must be enclosed in double quotes (`"`) or single quotes (`'`).

The XHTML-compatible version looks like this:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
    "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
    <title>Simple XHTML Page</title>
</head>
<body>
    <h1>Welcome to My Page</h1>

    <p>This is a simple XHTML page.</p>

    <p>
        <img src="image.jpg" alt="An image" />
        <br />
        <a href="https://example.com">Visit Example</a>
    </p>
</body>
</html>
```

Note that XHTML 1.0 Strict requires inline elements (`<img>`, `<br>`, `<a>`) to be placed inside block-level elements such as `<p>`, not directly inside `<body>`.

---

## XQuery

XQuery is a query language for extracting, filtering, and transforming XML data, similar to how SQL queries relational databases. It incorporates XPath expressions and adds capabilities for variable bindings, iteration, filtering, sorting, grouping, and construction of new XML elements.

| Version         | Year | Description                                                  |
|-----------------|------|--------------------------------------------------------------|
| **XQuery 1.0**  | 2007 | Querying and transforming XML documents                      |
| **XQuery 3.0**  | 2014 | Higher-order functions and enhanced query capabilities       |
| **XQuery 3.1**  | 2017 | Maps, arrays, and JSON processing capabilities               |

The example below uses a **FLWOR** expression (For, Let, Where, Order by, Return) to retrieve all book titles where the price is greater than 20:

```xquery
for $book in doc("books.xml")/bookstore/book
where $book/price > 20
return $book/title
```

---

[← Back to XML](03-xml.md)

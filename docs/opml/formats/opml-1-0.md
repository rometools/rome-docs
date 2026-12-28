# OPML 1.0

OPML 1.0 is the first version of the format. A document consists of a head with general
information, for example title and owner, and a body with nested outlines. Apart from a
few predefined attributes, the attributes of the outlines can be chosen freely.

## Overview

| Property      | Value |
| ------------- | ----- |
| Feed type     | `opml_1.0` |
| Published     | September 2000 |
| Specification | [OPML 1.0](https://web.archive.org/web/20070102220531/http://www.opml.org/spec) |

## Elements

The specification requires the following:

| Element        | Required                      |
| -------------- | ----------------------------- |
| `opml/head`    | Yes                           |
| `opml/body`    | Yes                           |
| `body/outline` | Yes, at least one             |

## Notes

- The properties `docs` and `ownerId` of `Opml` as well as `created` and `categories` of
  `Outline` are omitted, because they were introduced with OPML 2.0.

## Example

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<opml version="1.0">
  <head>
    <title>Example outline</title>
    <dateCreated>Mon, 05 Jan 2026 09:00:00 GMT</dateCreated>
    <ownerName>Jane Doe</ownerName>
    <ownerEmail>jane@example.org</ownerEmail>
  </head>
  <body>
    <outline text="Shopping list">
      <outline text="Apples" />
      <outline text="Bread" />
    </outline>
  </body>
</opml>
```

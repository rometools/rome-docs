# OPML 2.0

OPML 2.0 is the last version of the format. In contrast to the previous versions, it
specifies how lists of feeds are structured. Further development is only intended with
namespaces and new types of outlines.

## Overview

| Property      | Value |
| ------------- | ----- |
| Feed type     | `opml_2.0` |
| Published     | 2007 |
| Specification | [OPML 2.0](https://opml.org/spec2.opml) |

## Changes since OPML 1.0

- The attribute `text` is required for all outlines.
- Outlines of the type `rss` describe a feed and require the attribute `xmlUrl`.
- Outlines of the type `include` include other OPML documents.
- Outlines can contain the new attributes `created` and `category`.
- The head can contain the new elements `ownerId` and `docs`.
- The format can be extended with elements and attributes from other namespaces.

## Elements

The specification requires the following:

| Element           | Required                                    |
| ----------------- | ------------------------------------------- |
| `opml/head`       | Yes                                         |
| `opml/body`       | Yes                                         |
| `body/outline`    | Yes, at least one                           |
| `outline/@text`   | Yes                                         |
| `outline/@type`   | For feeds (`rss`), links and inclusions |
| `outline/@xmlUrl` | For outlines of the type `rss`              |
| `outline/@url`    | For outlines of the type `link` or `include` |

## Example

ROME reads the element `ownerId`, but doesn't write it, see
[Known issues](../../help/known-issues.md#opml-2-0).

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<opml version="2.0">
  <head>
    <title>Example feeds</title>
    <dateCreated>Mon, 05 Jan 2026 09:00:00 GMT</dateCreated>
    <ownerName>Jane Doe</ownerName>
    <ownerId>https://example.org/jane</ownerId>
    <docs>https://opml.org/spec2.opml</docs>
  </head>
  <body>
    <outline text="News">
      <outline text="Example feed" type="rss" xmlUrl="https://example.org/feed.xml" htmlUrl="https://example.org/" category="/News/Technology" created="Mon, 05 Jan 2026 09:00:00 GMT" />
    </outline>
    <outline text="Example website" type="link" url="https://example.org/" />
  </body>
</opml>
```

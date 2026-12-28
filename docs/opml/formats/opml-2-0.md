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

## Examples

The comments show whether an element or attribute is required for a valid document and how to set
it with `Opml` and `Outline`.

### Minimal

The example contains the required elements and the title of the document.

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<opml version="2.0">
  <!-- Required (1) -->
  <head>
    <!-- Optional: Opml.setTitle -->
    <title>My feeds</title>
  </head>
  <!-- Required -->
  <body>
    <!-- Required (min. 1 outline): Opml.setOutlines -->
    <!-- Required attribute text: Outline.setText -->
    <!-- Required attribute type for feeds: Outline.setType (2) -->
    <!-- Required attribute xmlUrl for feeds: Outline.setAttributes (3) -->
    <outline text="Example feed" type="rss" xmlUrl="https://example.org/feed.xml" />
  </body>
</opml>
```

1.  ROME only writes the element if it contains at least one other element. Always set the title.
2.  Always `rss`, even if the feed is in Atom format.
3.  URL of the feed. The constructor of `Outline` with a title and two URLs sets `type`, `title`,
    `xmlUrl` and `htmlUrl`, but not `text`, see [Write OPML](../write-opml.md).

### Complete

The example contains all elements and attributes of the format.

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<opml version="2.0">
  <!-- Required (1) -->
  <head>
    <!-- Optional: Opml.setTitle -->
    <title>My feeds</title>
    <!-- Optional: Opml.setCreated -->
    <dateCreated>Mon, 05 Jan 2026 09:00:00 GMT</dateCreated>
    <!-- Optional: Opml.setModified -->
    <dateModified>Tue, 06 Jan 2026 09:00:00 GMT</dateModified>
    <!-- Optional: Opml.setOwnerName -->
    <ownerName>Jane Doe</ownerName>
    <!-- Optional: Opml.setOwnerEmail -->
    <ownerEmail>jane@example.org</ownerEmail>
    <!-- Optional, not written by ROME (2) -->
    <ownerId>https://example.org/jane</ownerId>
    <!-- Optional: Opml.setDocs (3) -->
    <docs>https://opml.org/spec2.opml</docs>
    <!-- Optional: Opml.setExpansionState (4) -->
    <expansionState>1,3</expansionState>
    <!-- Optional: Opml.setVerticalScrollState (5) -->
    <vertScrollState>1</vertScrollState>
    <!-- Optional: Opml.setWindowTop (6) -->
    <windowTop>100</windowTop>
    <!-- Optional: Opml.setWindowLeft -->
    <windowLeft>100</windowLeft>
    <!-- Optional: Opml.setWindowBottom -->
    <windowBottom>700</windowBottom>
    <!-- Optional: Opml.setWindowRight -->
    <windowRight>500</windowRight>
  </head>
  <!-- Required -->
  <body>
    <!-- Required (min. 1 outline): Opml.setOutlines -->
    <!-- Required attribute text: Outline.setText -->
    <!-- Optional attribute created: Outline.setCreated -->
    <!-- Optional attribute category: Outline.setCategories (7) -->
    <!-- Optional attribute isComment: Outline.setComment (8) -->
    <!-- Optional attribute isBreakpoint: Outline.setBreakpoint (9) -->
    <outline text="News" created="Mon, 05 Jan 2026 09:00:00 GMT"
             category="/News/Technology,example" isComment="true" isBreakpoint="true">

      <!-- Optional: Outline.setChildren -->

      <!-- Feed -->
      <!-- Required attribute text: Outline.setText -->
      <!-- Required attribute type: Outline.setType (10) -->
      <!-- Required attribute xmlUrl: Outline.setAttributes (11) -->
      <!-- Optional attribute title: Outline.setTitle (12) -->
      <!-- Optional attributes htmlUrl, description, language and version:
           Outline.setAttributes (13) -->
      <outline text="Example feed" type="rss" xmlUrl="https://example.org/feed.xml"
               title="Example feed" htmlUrl="https://example.org/"
               description="News from example.org" language="en" version="RSS" />

      <!-- Link -->
      <!-- Required attribute text: Outline.setText -->
      <!-- Required attribute type: Outline.setType -->
      <!-- Required attribute url: Outline.setAttributes (14) -->
      <outline text="Example website" type="link" url="https://example.org/" />

      <!-- Inclusion of another OPML document -->
      <!-- Required attribute text: Outline.setText -->
      <!-- Required attribute type: Outline.setType -->
      <!-- Required attribute url: Outline.setAttributes (15) -->
      <outline text="More feeds" type="include" url="https://example.org/more.opml" />
    </outline>
  </body>
</opml>
```

1.  ROME only writes the element if it contains at least one other element. Always set the title.
2.  URL of a page with information about the owner. ROME only reads the element, see
    [Known issues](../../help/known-issues.md#opml-2-0).
3.  URL of the format's specification.
4.  Numbers of the lines that are expanded.
5.  Number of the line that is displayed at the top of the window.
6.  Position of the window in pixels.
7.  An outline can have multiple categories. Levels are separated by slashes. Categories without a
    slash are tags.
8.  Specifies whether the outline is commented out. ROME doesn't read the attribute correctly, see
    [Known issues](../../help/known-issues.md#opml).
9.  Specifies whether a breakpoint is set, for example in a script. ROME doesn't read the attribute
    correctly either.
10. Always `rss`, even if the feed is in Atom format.
11. URL of the feed. Pass a list of `Attribute` objects.
12. Title of the feed. It should always be set and is usually the same as `text`.
13. Website, description, language and format of the feed. `version` is `RSS1` for RSS 1.0 and `RSS`
    for RSS 0.91, 0.92 and 2.0.
14. URL of a website. If it ends with `.opml`, the document is included.
15. URL of the OPML document.

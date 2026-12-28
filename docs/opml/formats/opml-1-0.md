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

## Examples

The comments show whether an element or attribute is required for a valid document and how to set
it with `Opml` and `Outline`.

### Minimal

The example only contains the required elements and the text of the outline.

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<opml version="1.0">
  <!-- Required (1) -->
  <head>
    <!-- Optional: Opml.setTitle -->
    <title>Example outline</title>
  </head>
  <!-- Required -->
  <body>
    <!-- Required (min. 1 outline): Opml.setOutlines -->
    <!-- Optional attribute text: Outline.setText -->
    <outline text="Shopping list" />
  </body>
</opml>
```

1.  ROME only writes the element if it contains at least one other element. Always set the title.

### Complete

The example contains all elements and attributes of the format. Don't set `docs` and `ownerId` of
`Opml` or `created` and `categories` of `Outline`. They were introduced with OPML 2.0, and ROME
omits them.

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<opml version="1.0">
  <!-- Required (1) -->
  <head>
    <!-- Optional: Opml.setTitle -->
    <title>Example outline</title>
    <!-- Optional: Opml.setCreated -->
    <dateCreated>Mon, 05 Jan 2026 09:00:00 GMT</dateCreated>
    <!-- Optional: Opml.setModified -->
    <dateModified>Tue, 06 Jan 2026 09:00:00 GMT</dateModified>
    <!-- Optional: Opml.setOwnerName -->
    <ownerName>Jane Doe</ownerName>
    <!-- Optional: Opml.setOwnerEmail -->
    <ownerEmail>jane@example.org</ownerEmail>
    <!-- Optional: Opml.setExpansionState (2) -->
    <expansionState>1,3</expansionState>
    <!-- Optional: Opml.setVerticalScrollState (3) -->
    <vertScrollState>1</vertScrollState>
    <!-- Optional: Opml.setWindowTop (4) -->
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
    <!-- Optional attribute text: Outline.setText -->
    <outline text="Shopping list">
      <!-- Optional: Outline.setChildren -->
      <!-- Optional attribute type: Outline.setType (5) -->
      <!-- Optional attribute isComment: Outline.setComment (6) -->
      <!-- Optional attribute isBreakpoint: Outline.setBreakpoint (7) -->
      <!-- Other optional attributes: Outline.setAttributes (8) -->
      <outline text="Apples" type="product" isComment="true" isBreakpoint="true"
               amount="5" />
    </outline>
  </body>
</opml>
```

1.  ROME only writes the element if it contains at least one other element. Always set the title.
2.  Numbers of the lines that are expanded.
3.  Number of the line that is displayed at the top of the window.
4.  Position of the window in pixels.
5.  Specifies how the other attributes are interpreted.
6.  Specifies whether the outline is commented out. ROME doesn't read the attribute correctly, see
    [Known issues](../../help/known-issues.md#opml).
7.  Specifies whether a breakpoint is set, for example in a script. ROME doesn't read the attribute
    correctly either.
8.  The names can be chosen freely. Pass a list of `Attribute` objects.

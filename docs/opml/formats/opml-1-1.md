# OPML 1.1

OPML 1.1 was announced by UserLand to notify applications about changes to a document. A
complete specification was never published. According to its developer, documents should
be treated like [OPML 1.0](opml-1-0.md).

## Overview

| Property      | Value |
| ------------- | ----- |
| Feed type     | `opml_1.1` (read only) |
| Published     | December 2001 (announcement) |
| Specification | [OPML 1.1](https://opml.org/history/aboutOpml11.opml) |

## Changes since OPML 1.0

- The head can contain the new element `cloud`, which allows clients to be notified about
  updates.

## Notes

- The element `cloud` is ignored when reading.

## Example

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<opml version="1.1">
  <head>
    <title>Example outline</title>
    <dateCreated>Mon, 05 Jan 2026 09:00:00 GMT</dateCreated>
    <ownerName>Jane Doe</ownerName>
    <ownerEmail>jane@example.org</ownerEmail>
    <cloud domain="rpc.example.org" port="80" path="/RPC2" registerProcedure="notify" protocol="xml-rpc" />
  </head>
  <body>
    <outline text="Shopping list">
      <outline text="Apples" />
      <outline text="Bread" />
    </outline>
  </body>
</opml>
```

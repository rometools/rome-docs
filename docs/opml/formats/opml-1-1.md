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

## Example

ROME can only read the format. To write a document, use OPML 1.0 or 2.0, see
[Known issues](../../help/known-issues.md#opml-1-1).

Apart from `cloud`, the elements are the same as in [OPML 1.0](opml-1-0.md#complete).

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<opml version="1.1">
  <!-- Required -->
  <head>
    <!-- Optional: Opml.getTitle -->
    <title>Example outline</title>
    <!-- Optional, ignored by ROME (1) -->
    <cloud domain="rpc.example.org" port="80" path="/RPC2" registerProcedure="notify"
           protocol="xml-rpc" />
  </head>
  <!-- Required -->
  <body>
    <!-- Required (min. 1 outline): Opml.getOutlines -->
    <!-- Optional attribute text: Outline.getText -->
    <outline text="Shopping list" />
  </body>
</opml>
```

1.  Service that notifies clients about updates.

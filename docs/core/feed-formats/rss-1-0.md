# RSS 1.0

RSS 1.0 was developed by the independent RSS-DEV Working Group. It returns to RDF and
moves additional functionality to modules, so that the format can be extended without
changing its core. Despite its version number, it is not a predecessor of RSS 2.0, but a
separate branch based on RSS 0.90.

## Overview

| Property      | Value |
| ------------- | ----- |
| Feed type     | `rss_1.0` |
| Published     | December 2000 |
| Specification | [RSS 1.0](https://web.resource.org/rss/1.0/spec) |

## Changes since RSS 0.90

- The format can be extended with modules based on XML namespaces, for example
  [Dublin Core](../../modules/dublin-core.md) and [Content](../../modules/content.md).
- Entries can contain a description.
- The channel lists its entries in the new element `items`.
- Channel and entries are identified by the attribute `rdf:about`.
- The limit of 15 entries is only a recommendation.

## Examples

The comments show whether an element is required for a valid feed and how to set it.

### Minimal

The example only contains the required elements.

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
         xmlns="http://purl.org/rss/1.0/">
  <!-- Required attribute rdf:about: SyndFeed.setUri (1) -->
  <channel rdf:about="https://example.org/feed.xml">
    <!-- Required: SyndFeed.setTitle -->
    <title>Example feed</title>
    <!-- Required: SyndFeed.setLink -->
    <link>https://example.org/</link>
    <!-- Required: SyndFeed.setDescription -->
    <description>News from example.org</description>
    <!-- Required, written by ROME (2) -->
    <items>
      <rdf:Seq>
        <rdf:li rdf:resource="https://example.org/first-post" />
      </rdf:Seq>
    </items>
  </channel>
  <!-- Required (min. 1 item): SyndFeed.setEntries -->
  <!-- Required attribute rdf:about: SyndEntry.setUri (3) -->
  <item rdf:about="https://example.org/first-post">
    <!-- Required: SyndEntry.setTitle -->
    <title>First post</title>
    <!-- Required: SyndEntry.setLink -->
    <link>https://example.org/first-post</link>
  </item>
</rdf:RDF>
```

1.  Unique identifier of the feed, usually the URL of the website or the feed. If it isn't set,
    ROME uses the link of the feed.
2.  The identifiers are taken from `SyndEntry.setUri`.
3.  Unique identifier of the entry, usually its link. Always set it, because otherwise ROME writes
    `rdf:li` without the identifier.

### Complete

In addition to the elements of the format, the example contains the elements of the modules
[Dublin Core](../../modules/dublin-core.md) and [Content](../../modules/content.md) that can be set
with `SyndFeed` and `SyndEntry`.

The format also has the optional elements `image` and `textinput`. Don't use them, because ROME
writes them without the required attributes `rdf:about` and `rdf:resource`, and `textinput` also with
the wrong name `textInput`.

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
         xmlns="http://purl.org/rss/1.0/"
         xmlns:content="http://purl.org/rss/1.0/modules/content/"
         xmlns:dc="http://purl.org/dc/elements/1.1/">
  <!-- Required attribute rdf:about: SyndFeed.setUri (1) -->
  <channel rdf:about="https://example.org/feed.xml">
    <!-- Required: SyndFeed.setTitle -->
    <title>Example feed</title>
    <!-- Required: SyndFeed.setLink -->
    <link>https://example.org/</link>
    <!-- Required: SyndFeed.setDescription -->
    <description>News from example.org</description>
    <!-- Required, written by ROME (2) -->
    <items>
      <rdf:Seq>
        <rdf:li rdf:resource="https://example.org/first-post" />
      </rdf:Seq>
    </items>
    <!-- Optional: SyndFeed.setLanguage -->
    <dc:language>en</dc:language>
    <!-- Optional: SyndFeed.setCopyright -->
    <dc:rights>Copyright 2026 Jane Doe</dc:rights>
    <!-- Optional: SyndFeed.setPublishedDate -->
    <dc:date>2026-01-05T09:00:00Z</dc:date>
    <!-- Optional: SyndFeed.setAuthor -->
    <dc:creator>Jane Doe</dc:creator>
  </channel>
  <!-- Required (min. 1 item): SyndFeed.setEntries -->
  <!-- Required attribute rdf:about: SyndEntry.setUri (3) -->
  <item rdf:about="https://example.org/first-post">
    <!-- Required: SyndEntry.setTitle -->
    <title>First post</title>
    <!-- Required: SyndEntry.setLink -->
    <link>https://example.org/first-post</link>
    <!-- Optional: SyndEntry.setDescription (4) -->
    <description>This is my first post.</description>
    <!-- Optional: SyndEntry.setContents (5) -->
    <content:encoded>&lt;p&gt;This is the full text.&lt;/p&gt;</content:encoded>
    <!-- Optional: SyndEntry.setPublishedDate -->
    <dc:date>2026-01-05T09:00:00Z</dc:date>
    <!-- Optional: SyndEntry.setAuthor -->
    <dc:creator>Jane Doe</dc:creator>
  </item>
</rdf:RDF>
```

1.  Unique identifier of the feed, usually the URL of the website or the feed. If it isn't set,
    ROME uses the link of the feed.
2.  The identifiers are taken from `SyndEntry.setUri`.
3.  Unique identifier of the entry, usually its link. Always set it, because otherwise ROME writes
    `rdf:li` without the identifier.
4.  Summary of the entry.
5.  Full text of the entry, see [Content](../../modules/content.md).

# Atom 0.3

Atom was started in 2003 as an alternative to RSS that addresses its shortcomings and is
developed by an open community. Atom 0.3 is a draft, but was widely used, for example by
Google. It was replaced by [Atom 1.0](atom-1-0.md).

## Overview

| Property      | Value |
| ------------- | ----- |
| Feed type     | `atom_0.3` |
| Published     | December 2003 (draft) |
| Specification | [Atom 0.3](https://web.archive.org/web/2005/http://www.mnot.net/drafts/draft-nottingham-atom-format-02.html) |

## Examples

The comments show whether an element is required for a valid feed and how to set it.

### Minimal

The example only contains the required elements. Entries are optional.

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<feed xmlns="http://purl.org/atom/ns#" version="0.3">
  <!-- Required: SyndFeed.setTitle -->
  <title>Example feed</title>
  <!-- Required: SyndFeed.setLinks (1) -->
  <link rel="alternate" type="text/html" href="https://example.org/" />
  <!-- Required: SyndFeed.setPublishedDate (2) -->
  <modified>2026-01-05T09:00:00Z</modified>
  <!-- Optional: SyndFeed.setEntries -->
  <entry>
    <!-- Required: SyndEntry.setTitle -->
    <title>First post</title>
    <!-- Required: SyndEntry.setLinks (3) -->
    <link rel="alternate" type="text/html" href="https://example.org/first-post" />
    <!-- Required: SyndEntry.setPublishedDate -->
    <issued>2026-01-05T09:00:00Z</issued>
    <!-- Required: SyndEntry.setPublishedDate (4) -->
    <modified>2026-01-05T09:00:00Z</modified>
    <!-- Required (max. 1 item): SyndEntry.setAuthors (5) -->
    <author>
      <!-- Required: SyndPerson.setName -->
      <name>Jane Doe</name>
    </author>
  </entry>
</feed>
```

1.  The attributes `rel`, `type` and `href` are required. Pass a `SyndLink` and set them with
    `setRel`, `setType` and `setHref`. `setLink` isn't sufficient, because ROME then writes no
    `type`.
2.  Date of the last change.
3.  The attributes `rel`, `type` and `href` are required. Pass a `SyndLink` and set them with
    `setRel`, `setType` and `setHref`. `setLink` isn't sufficient, because ROME then writes no
    `type`.
4.  Date of the last change. ROME always writes the publication date. To set another date, use
    `Entry.setModified`, see [Format-specific data](../write-feeds.md#format-specific-data).
5.  Always set the author, even if the feed has one. Otherwise, ROME writes an empty name. ROME
    only writes the first author.

### Complete

The example contains all elements of the format.

Attached files set with `SyndEntry.setEnclosures` are written as `link` with `rel="enclosure"`, which
isn't part of the format.

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<feed xmlns="http://purl.org/atom/ns#" version="0.3">
  <!-- Required: SyndFeed.setTitle -->
  <title>Example feed</title>
  <!-- Required: SyndFeed.setLinks (1) -->
  <link rel="alternate" type="text/html" href="https://example.org/" />
  <!-- Required: SyndFeed.setPublishedDate (2) -->
  <modified>2026-01-05T09:00:00Z</modified>
  <!-- Optional (max. 1 item): SyndFeed.setAuthors (3) -->
  <author>
    <!-- Required: SyndPerson.setName -->
    <name>Jane Doe</name>
    <!-- Optional: SyndPerson.setUri -->
    <url>https://example.org/jane</url>
    <!-- Optional: SyndPerson.setEmail -->
    <email>jane@example.org</email>
  </author>
  <!-- Optional: SyndFeed.setUri (4) -->
  <id>https://example.org/</id>
  <!-- Optional: SyndFeed.setDescription -->
  <tagline>News from example.org</tagline>
  <!-- Optional: SyndFeed.setCopyright -->
  <copyright>Copyright 2026 Jane Doe</copyright>

  <!-- The following elements are not available in SyndFeed (5) -->

  <!-- Optional: Feed.setContributors (6) -->
  <contributor>
    <!-- Required: SyndPerson.setName -->
    <name>John Doe</name>
    <!-- Optional: SyndPerson.setUri -->
    <url>https://example.org/john</url>
    <!-- Optional: SyndPerson.setEmail -->
    <email>john@example.org</email>
  </contributor>
  <!-- Optional: Feed.setGenerator (7) -->
  <generator url="https://example.org/cms" version="1.0">Example CMS</generator>
  <!-- Optional: Feed.setInfo (8) -->
  <info type="text/plain" mode="escaped">This is an Atom feed.</info>

  <!-- Optional: SyndFeed.setEntries -->
  <entry>
    <!-- Required: SyndEntry.setTitle -->
    <title>First post</title>
    <!-- Required: SyndEntry.setLinks (9) -->
    <link rel="alternate" type="text/html" href="https://example.org/first-post" />
    <!-- Required: SyndEntry.setPublishedDate -->
    <issued>2026-01-05T09:00:00Z</issued>
    <!-- Required: SyndEntry.setPublishedDate (10) -->
    <modified>2026-01-05T09:00:00Z</modified>
    <!-- Required (max. 1 item): SyndEntry.setAuthors (11) -->
    <author>
      <!-- Required: SyndPerson.setName -->
      <name>Jane Doe</name>
      <!-- Optional: SyndPerson.setUri -->
      <url>https://example.org/jane</url>
      <!-- Optional: SyndPerson.setEmail -->
      <email>jane@example.org</email>
    </author>
    <!-- Optional: SyndEntry.setUri (12) -->
    <id>https://example.org/first-post</id>
    <!-- Optional: SyndEntry.setDescription (13) -->
    <summary type="text/plain" mode="escaped">This is my first post.</summary>
    <!-- Optional: SyndEntry.setContents (14) -->
    <content type="text/html" mode="escaped">My &lt;b&gt;first&lt;/b&gt; post.</content>

    <!-- The following elements are not available in SyndEntry (15) -->

    <!-- Optional: Entry.setContributors (16) -->
    <contributor>
      <!-- Required: SyndPerson.setName -->
      <name>John Doe</name>
      <!-- Optional: SyndPerson.setUri -->
      <url>https://example.org/john</url>
      <!-- Optional: SyndPerson.setEmail -->
      <email>john@example.org</email>
    </contributor>
    <!-- Optional: Entry.setCreated (17) -->
    <created>2026-01-05T09:00:00Z</created>
  </entry>
</feed>
```

1.  The attributes `rel`, `type` and `href` are required. Pass a `SyndLink` and set them with
    `setRel`, `setType` and `setHref`. `setLink` isn't sufficient, because ROME then writes no
    `type`.
2.  Date of the last change.
3.  Required if the feed has no entries. ROME only writes the first author.
4.  Unique, permanent identifier of the feed. It must be a URI.
5.  To set them, convert the `SyndFeed` to a `Feed`, see [Format-specific
    data](../write-feeds.md#format-specific-data).
6.  A feed can have multiple contributors.
7.  Software that created the feed. The attributes `url` and `version` are optional.
8.  Explanation of the format for people who open the feed in a browser.
9.  The attributes `rel`, `type` and `href` are required. Pass a `SyndLink` and set them with
    `setRel`, `setType` and `setHref`. `setLink` isn't sufficient, because ROME then writes no
    `type`.
10. Date of the last change. ROME always writes the publication date. To set another date, use
    `Entry.setModified`, see [Format-specific data](../write-feeds.md#format-specific-data).
11. Always set the author, even if the feed has one. Otherwise, ROME writes an empty name. ROME
    only writes the first author.
12. Unique, permanent identifier of the entry. It must be a URI. It isn't explicitly required, but
    recommended.
13. Summary of the entry. Set the type with `SyndContent.setType`, `text/html` for HTML and
    `text/plain` for plain text.
14. Full text of the entry. Set the type with `SyndContent.setType` and the mode with
    `SyndContent.setMode("escaped")`. Without a mode, ROME throws an `IllegalArgumentException`.
15. To set them, convert the `SyndFeed` to a `Feed`, see [Format-specific
    data](../write-feeds.md#format-specific-data).
16. An entry can have multiple contributors.
17. Date on which the entry was created.

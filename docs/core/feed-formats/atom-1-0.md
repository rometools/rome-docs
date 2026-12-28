# Atom 1.0

Atom 1.0 is the first final version of Atom. It was standardized by the IETF as RFC 4287
and defines more precisely than RSS which elements are required and how their content is
interpreted.

## Overview

| Property      | Value |
| ------------- | ----- |
| Feed type     | `atom_1.0` |
| Published     | December 2005 |
| Specification | [RFC 4287](https://www.rfc-editor.org/rfc/rfc4287) |

## Changes since Atom 0.3

- The namespace changed to `http://www.w3.org/2005/Atom`.
- Several elements were renamed: `tagline` to `subtitle`, `modified` to `updated`,
  `issued` to `published` and `copyright` to `rights`.
- `category`, `icon`, `logo` and `source` were added, `created` and `info` were removed.
- The ID is required for feeds and entries.
- The attribute `mode` was removed. The attribute `type` specifies whether a text contains
  plain text, HTML or XHTML.

## Examples

The comments show whether an element is required for a valid feed and how to set it.

### Minimal

The example only contains the required elements. Entries are optional.

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<feed xmlns="http://www.w3.org/2005/Atom">
  <!-- Required: SyndFeed.setUri (1) -->
  <id>https://example.org/</id>
  <!-- Required: SyndFeed.setTitle -->
  <title>Example feed</title>
  <!-- Required: SyndFeed.setPublishedDate (2) -->
  <updated>2026-01-05T09:00:00Z</updated>
  <!-- Optional: SyndFeed.setEntries -->
  <entry>
    <!-- Required: SyndEntry.setUri (3) -->
    <id>https://example.org/first-post</id>
    <!-- Required: SyndEntry.setTitle -->
    <title>First post</title>
    <!-- Required: SyndEntry.setUpdatedDate (4) -->
    <updated>2026-01-05T09:00:00Z</updated>
    <!-- Required: SyndEntry.setLink (5) -->
    <link rel="alternate" href="https://example.org/first-post" />
    <!-- Required: SyndEntry.setAuthors (6) -->
    <author>
      <!-- Required: SyndPerson.setName -->
      <name>Jane Doe</name>
    </author>
  </entry>
</feed>
```

1.  Unique, permanent identifier of the feed. It must be a URI.
2.  Date of the last change.
3.  Unique, permanent identifier of the entry. It must be a URI.
4.  Date of the last change. If it isn't set, ROME writes the publication date.
5.  Not required if the entry has a full text.
6.  Always set the author, even if the feed has one. Otherwise, ROME writes an empty name. An
    entry can have multiple authors.

### Complete

The example contains all elements of the format.

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<feed xmlns="http://www.w3.org/2005/Atom">
  <!-- Required: SyndFeed.setUri (1) -->
  <id>https://example.org/</id>
  <!-- Required: SyndFeed.setTitle -->
  <title>Example feed</title>
  <!-- Required: SyndFeed.setPublishedDate (2) -->
  <updated>2026-01-05T09:00:00Z</updated>
  <!-- Optional: SyndFeed.setAuthors (3) -->
  <author>
    <!-- Required: SyndPerson.setName -->
    <name>Jane Doe</name>
    <!-- Optional: SyndPerson.setUri -->
    <uri>https://example.org/jane</uri>
    <!-- Optional: SyndPerson.setEmail -->
    <email>jane@example.org</email>
  </author>
  <!-- Optional: SyndFeed.setLinks (4) -->
  <link rel="alternate" href="https://example.org/" />
  <!-- Optional: SyndFeed.setLinks (5) -->
  <link rel="self" href="https://example.org/feed.xml" />
  <!-- Optional: SyndFeed.setDescription -->
  <subtitle>News from example.org</subtitle>
  <!-- Optional: SyndFeed.setCopyright -->
  <rights>Copyright 2026 Jane Doe</rights>
  <!-- Optional: SyndFeed.setIcon (6) -->
  <icon>https://example.org/icon.png</icon>
  <!-- Optional: SyndFeed.setImage (7) -->
  <logo>https://example.org/logo.png</logo>
  <!-- Optional: SyndFeed.setCategories (8) -->
  <category term="news" scheme="https://example.org/categories" />
  <!-- Optional: SyndFeed.setContributors (9) -->
  <contributor>
    <!-- Required: SyndPerson.setName -->
    <name>John Doe</name>
    <!-- Optional: SyndPerson.setUri -->
    <uri>https://example.org/john</uri>
    <!-- Optional: SyndPerson.setEmail -->
    <email>john@example.org</email>
  </contributor>
  <!-- Optional: Feed.setGenerator (10) -->
  <generator uri="https://example.org/cms" version="1.0">Example CMS</generator>

  <!-- Optional: SyndFeed.setEntries -->
  <entry>
    <!-- Required: SyndEntry.setUri (11) -->
    <id>https://example.org/first-post</id>
    <!-- Required: SyndEntry.setTitle -->
    <title>First post</title>
    <!-- Required: SyndEntry.setUpdatedDate (12) -->
    <updated>2026-01-05T09:00:00Z</updated>
    <!-- Required: SyndEntry.setLink (13) -->
    <link rel="alternate" href="https://example.org/first-post" />
    <!-- Required: SyndEntry.setAuthors (14) -->
    <author>
      <!-- Required: SyndPerson.setName -->
      <name>Jane Doe</name>
      <!-- Optional: SyndPerson.setUri -->
      <uri>https://example.org/jane</uri>
      <!-- Optional: SyndPerson.setEmail -->
      <email>jane@example.org</email>
    </author>
    <!-- Optional: SyndEntry.setContents (15) -->
    <content type="html">This is my &lt;b&gt;first&lt;/b&gt; post.</content>
    <!-- Optional: SyndEntry.setDescription (16) -->
    <summary type="text">This is my first post.</summary>
    <!-- Optional: SyndEntry.setPublishedDate -->
    <published>2026-01-05T09:00:00Z</published>
    <!-- Optional: SyndEntry.setContributors (17) -->
    <contributor>
      <!-- Required: SyndPerson.setName -->
      <name>John Doe</name>
      <!-- Optional: SyndPerson.setUri -->
      <uri>https://example.org/john</uri>
      <!-- Optional: SyndPerson.setEmail -->
      <email>john@example.org</email>
    </contributor>
    <!-- Optional: SyndEntry.setCategories (18) -->
    <category term="news" label="News" scheme="https://example.org/categories" />
    <!-- Optional: SyndEntry.setEnclosures (19) -->
    <link rel="enclosure" type="audio/mpeg" href="https://example.org/first-post.mp3"
          length="1048576" />
    <!-- Optional: SyndEntry.setSource (20) -->
    <source>
      <id>https://example.com/</id>
      <title>Other feed</title>
      <updated>2026-01-05T09:00:00Z</updated>
    </source>
    <!-- Optional: Entry.setRights (21) -->
    <rights>Copyright 2026 Jane Doe</rights>
  </entry>
</feed>
```

1.  Unique, permanent identifier of the feed. It must be a URI.
2.  Date of the last change.
3.  Required if the feed has no entries. A feed can have multiple authors.
4.  Website that belongs to the feed. If it is the only link, `SyndFeed.setLink` is sufficient.
5.  URL of the feed itself. The specification recommends setting it.
6.  Small, square image. Set the URL with `SyndImage.setUrl`.
7.  Large image, twice as wide as high. Set the URL with `SyndImage.setUrl`.
8.  A feed can have multiple categories. The attribute `term` is required and set with
    `SyndCategory.setName`. `scheme` is optional and set with `SyndCategory.setTaxonomyUri`. ROME
    doesn't write the attribute `label` for the feed.
9.  A feed can have multiple contributors.
10. Software that created the feed. The attributes `uri` and `version` are optional. The element
    is not available in `SyndFeed`. To set it, convert the `SyndFeed` to a `Feed`, see
    [Format-specific data](../write-feeds.md#format-specific-data).
11. Unique, permanent identifier of the entry. It must be a URI.
12. Date of the last change. If it isn't set, ROME writes the publication date.
13. Not required if the entry has a full text.
14. Always set the author, even if the feed has one. Otherwise, ROME writes an empty name. An
    entry can have multiple authors.
15. Full text of the entry. Required if the entry has no link. Set the type with
    `SyndContent.setType`, `text/html` for HTML and `text/plain` for plain text.
16. Summary of the entry. Set the type with `SyndContent.setType`, `text/html` for HTML and
    `text/plain` for plain text.
17. An entry can have multiple contributors.
18. An entry can have multiple categories. The attribute `term` is required and set with
    `SyndCategory.setName`. `label` and `scheme` are optional and set with `SyndCategory.setLabel`
    and `SyndCategory.setTaxonomyUri`.
19. Attached file. The attribute `href` is required and set with `SyndEnclosure.setUrl`.
20. Feed that the entry was taken from. Pass a `SyndFeed` and set at least the identifier, the
    title and the date.
21. The element is not available in `SyndEntry`. To set it, convert the `SyndFeed` to a `Feed`,
    see [Format-specific data](../write-feeds.md#format-specific-data).

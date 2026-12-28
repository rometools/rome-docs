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

## Elements

The specification requires the following:

| Element         | Required                                     |
| --------------- | -------------------------------------------- |
| `feed/id`       | Yes                                          |
| `feed/title`    | Yes                                          |
| `feed/updated`  | Yes                                          |
| `feed/author`   | Unless all entries have an author            |
| `entry/id`      | Yes                                          |
| `entry/title`   | Yes                                          |
| `entry/updated` | Yes                                          |
| `entry/author`  | Unless the feed has an author                |
| `entry/link`    | With `rel="alternate"` if there is no content |

## Entry data

ROME writes the data of a `SyndEntry` to the following elements:

| Data                         | Method             | Element |
| ---------------------------- | ------------------ | ------- |
| Unique, permanent identifier | `setUri`           | `id` |
| Title                        | `setTitle`         | `title` |
| Link                         | `setLink`          | `link` with `rel="alternate"` |
| Summary                      | `setDescription`   | `summary` |
| Full text                    | `setContents`      | `content` |
| Publication date             | `setPublishedDate` | `published` |
| Date of the last change      | `setUpdatedDate`   | `updated`, defaults to the publication date |
| Authors                      | `setAuthors`       | `author` |
| Categories                   | `setCategories`    | `category` |
| Attached files               | `setEnclosures`    | `link` with `rel="enclosure"` |

For summaries and full texts, set the type `text/html` for HTML and `text/plain` for plain
text.

## Notes

- When using `SyndFeed`, set the ID with `setUri` and the date with
  `setPublishedDate`.

## Example

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<feed xmlns="http://www.w3.org/2005/Atom">
  <id>https://example.org/</id>
  <title>Example feed</title>
  <subtitle>News from example.org</subtitle>
  <link rel="alternate" href="https://example.org/" />
  <link rel="self" href="https://example.org/feed.xml" />
  <updated>2026-01-05T09:00:00Z</updated>
  <author>
    <name>Jane Doe</name>
  </author>
  <entry>
    <id>https://example.org/first-post</id>
    <title>First post</title>
    <link rel="alternate" href="https://example.org/first-post" />
    <category term="news" label="News" />
    <published>2026-01-05T09:00:00Z</published>
    <updated>2026-01-05T09:00:00Z</updated>
    <content type="html">This is my &lt;b&gt;first&lt;/b&gt; post.</content>
  </entry>
</feed>
```

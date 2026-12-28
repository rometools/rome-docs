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

## Elements

The specification requires the following:

| Element                 | Required                               |
| ----------------------- | -------------------------------------- |
| `feed/title`            | Yes                                    |
| `feed/link`             | Yes, with `rel="alternate"`            |
| `feed/modified`         | Yes                                    |
| `feed/author`           | Unless all entries have an author      |
| `entry/title`           | Yes                                    |
| `entry/link`            | Yes, with `rel="alternate"`            |
| `entry/issued`          | Yes                                    |
| `entry/modified`        | Yes                                    |
| `entry/author`          | Unless the feed has an author          |

## Entry data

ROME writes the data of a `SyndEntry` to the following elements:

| Data                         | Method             | Element |
| ---------------------------- | ------------------ | ------- |
| Unique, permanent identifier | `setUri`           | `id` |
| Title                        | `setTitle`         | `title` |
| Link                         | `setLink`          | `link` with `rel="alternate"` |
| Summary                      | `setDescription`   | `summary` |
| Full text                    | `setContents`      | `content` |
| Publication date             | `setPublishedDate` | `issued` and `modified` |
| Authors                      | `setAuthors`       | `author`, only the first author |
| Attached files               | `setEnclosures`    | `link` with `rel="enclosure"`, without length |

For summaries and full texts, set the type `text/html` for HTML and `text/plain` for plain
text. The mode is also required, for example `setMode("escaped")`. Without it, ROME throws an
`IllegalArgumentException`.

## Notes

- The specification describes `entry/id` but doesn't explicitly require it. Setting it
  is recommended because it identifies the entry permanently.

## Example

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<feed xmlns="http://purl.org/atom/ns#" version="0.3">
  <title>Example feed</title>
  <link rel="alternate" type="text/html" href="https://example.org/" />
  <tagline>News from example.org</tagline>
  <modified>2026-01-05T09:00:00Z</modified>
  <author>
    <name>Jane Doe</name>
  </author>
  <entry>
    <title>First post</title>
    <link rel="alternate" type="text/html" href="https://example.org/first-post" />
    <id>https://example.org/first-post</id>
    <issued>2026-01-05T09:00:00Z</issued>
    <modified>2026-01-05T09:00:00Z</modified>
    <content type="text/html" mode="escaped">This is my &lt;b&gt;first&lt;/b&gt; post.</content>
  </entry>
</feed>
```

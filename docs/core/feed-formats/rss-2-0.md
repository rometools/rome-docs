# RSS 2.0

RSS 2.0 was published by UserLand as the successor of RSS 0.92 and its drafts. RSS now
stands for *Really Simple Syndication*. The specification has been frozen since 2003, so
that new functionality is only added with modules. It is maintained by the RSS Advisory
Board.

## Overview

| Property      | Value |
| ------------- | ----- |
| Feed type     | `rss_2.0` |
| Published     | September 2002 |
| Specification | [RSS 2.0](https://www.rssboard.org/rss-specification) |

## Changes since RSS 0.92

- The format can be extended with modules based on XML namespaces.
- Entries can contain the new elements `guid`, `pubDate`, `author` and `comments`.
- The channel can contain the new elements `category`, `generator` and `ttl`.
- RSS 0.91 and 0.92 feeds are also valid RSS 2.0 feeds.

## Elements

The elements `image` and `textInput` are optional. Their required elements only apply if
they are used.

| Element                 | Required |
| ----------------------- | -------- |
| `channel/title`         | Yes      |
| `channel/link`          | Yes      |
| `channel/description`   | Yes      |
| `image/title`           | Yes      |
| `image/url`             | Yes      |
| `textInput/title`       | Yes      |
| `textInput/description` | Yes      |
| `textInput/name`        | Yes      |
| `textInput/link`        | Yes      |

## Entry data

ROME writes the data of a `SyndEntry` to the following elements:

| Data                         | Method             | Element |
| ---------------------------- | ------------------ | ------- |
| Unique, permanent identifier | `setUri`           | `guid` |
| Title                        | `setTitle`         | `title` |
| Link                         | `setLink`          | `link` |
| Summary                      | `setDescription`   | `description` |
| Full text                    | `setContents`      | `content:encoded` |
| Publication date             | `setPublishedDate` | `pubDate` |
| Author (name)                | `setAuthor`        | `dc:creator` |
| Author (email address)       | `setAuthors`       | `author`, only the first author, see [Known issues](../../help/known-issues.md#rss-2-0) |
| Categories                   | `setCategories`    | `category` |
| Attached files               | `setEnclosures`    | `enclosure` |

## Notes

- The specification also requires `image/link` as well as a title or a description for
  each entry.

## Example

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<rss version="2.0">
  <channel>
    <title>Example feed</title>
    <link>https://example.org/</link>
    <description>News from example.org</description>
    <language>en</language>
    <pubDate>Mon, 05 Jan 2026 09:00:00 GMT</pubDate>
    <ttl>60</ttl>
    <item>
      <title>First post</title>
      <link>https://example.org/first-post</link>
      <description>This is my &lt;b&gt;first&lt;/b&gt; post.</description>
      <author>jane@example.org (Jane Doe)</author>
      <category>News</category>
      <comments>https://example.org/first-post#comments</comments>
      <enclosure url="https://example.org/first-post.mp3" length="1048576" type="audio/mpeg" />
      <guid>https://example.org/first-post</guid>
      <pubDate>Mon, 05 Jan 2026 09:00:00 GMT</pubDate>
    </item>
  </channel>
</rss>
```

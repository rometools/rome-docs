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

## Elements

The elements `image` and `textinput` are optional. Their required elements only apply if
they are used.

| Element                 | Required |
| ----------------------- | -------- |
| `channel/title`         | Yes      |
| `channel/link`          | Yes      |
| `channel/description`   | Yes      |
| `item/title`            | Yes      |
| `item/link`             | Yes      |
| `image/title`           | Yes      |
| `image/url`             | Yes      |
| `image/link`            | Yes      |
| `textinput/title`       | Yes      |
| `textinput/description` | Yes      |
| `textinput/name`        | Yes      |
| `textinput/link`        | Yes      |

## Entry data

ROME writes the data of a `SyndEntry` to the following elements:

| Data                         | Method             | Element |
| ---------------------------- | ------------------ | ------- |
| Unique, permanent identifier | `setUri`           | `rdf:about` |
| Title                        | `setTitle`         | `title` |
| Link                         | `setLink`          | `link` |
| Summary                      | `setDescription`   | `description` |
| Full text                    | `setContents`      | `content:encoded` |
| Publication date             | `setPublishedDate` | `dc:date` |
| Author                       | `setAuthor`        | `dc:creator` |

## Notes

- The specification also requires the attribute `rdf:about` for the channel. Set it
  with `SyndFeed.setUri` or `Channel.setUri`.
- When using `SyndFeed`, dates and authors are written with the
  [Dublin Core](../../modules/dublin-core.md) module.

## Example

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#" xmlns="http://purl.org/rss/1.0/" xmlns:dc="http://purl.org/dc/elements/1.1/">
  <channel rdf:about="https://example.org/feed.xml">
    <title>Example feed</title>
    <link>https://example.org/</link>
    <description>News from example.org</description>
    <items>
      <rdf:Seq>
        <rdf:li rdf:resource="https://example.org/first-post" />
        <rdf:li rdf:resource="https://example.org/second-post" />
      </rdf:Seq>
    </items>
  </channel>
  <item rdf:about="https://example.org/first-post">
    <title>First post</title>
    <link>https://example.org/first-post</link>
    <description>This is my first post.</description>
    <dc:creator>Jane Doe</dc:creator>
    <dc:date>2026-01-05T09:00:00Z</dc:date>
  </item>
  <item rdf:about="https://example.org/second-post">
    <title>Second post</title>
    <link>https://example.org/second-post</link>
  </item>
</rdf:RDF>
```

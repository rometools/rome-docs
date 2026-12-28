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

## Examples

The comments show whether an element is required for a valid feed and how to set it.

### Minimal

The example only contains the required elements. Entries are optional.

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<rss version="2.0">
  <channel>
    <!-- Required: SyndFeed.setTitle -->
    <title>Example feed</title>
    <!-- Required: SyndFeed.setLink -->
    <link>https://example.org/</link>
    <!-- Required: SyndFeed.setDescription -->
    <description>News from example.org</description>
    <!-- Optional: SyndFeed.setEntries -->
    <item>
      <!-- Required: SyndEntry.setTitle (1) -->
      <title>First post</title>
    </item>
  </channel>
</rss>
```

1.  Alternatively, set a description with `SyndEntry.setDescription`. Each entry needs at least one
    of the two.

### Complete

The example contains all elements of the format. The elements within `image`, `textInput` and `item`
are only required if the parent element is used.

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<rss version="2.0" xmlns:content="http://purl.org/rss/1.0/modules/content/">
  <channel>
    <!-- Required: SyndFeed.setTitle -->
    <title>Example feed</title>
    <!-- Required: SyndFeed.setLink -->
    <link>https://example.org/</link>
    <!-- Required: SyndFeed.setDescription -->
    <description>News from example.org</description>
    <!-- Optional: SyndFeed.setLanguage -->
    <language>en</language>
    <!-- Optional: SyndFeed.setCopyright -->
    <copyright>Copyright 2026 Jane Doe</copyright>
    <!-- Optional: SyndFeed.setPublishedDate (1) -->
    <pubDate>Mon, 05 Jan 2026 09:00:00 GMT</pubDate>
    <!-- Optional: SyndFeed.setDocs (2) -->
    <docs>https://www.rssboard.org/rss-specification</docs>
    <!-- Optional: SyndFeed.setManagingEditor (3) -->
    <managingEditor>jane@example.org (Jane Doe)</managingEditor>
    <!-- Optional: SyndFeed.setWebMaster (4) -->
    <webMaster>john@example.org (John Doe)</webMaster>
    <!-- Optional: SyndFeed.setGenerator (5) -->
    <generator>Example CMS</generator>
    <!-- Optional: SyndFeed.setCategories (6) -->
    <category domain="https://example.org/categories">News</category>
    <!-- Optional: SyndFeed.setImage -->
    <image>
      <!-- Required: SyndImage.setTitle -->
      <title>Example feed</title>
      <!-- Required: SyndImage.setUrl -->
      <url>https://example.org/logo.png</url>
      <!-- Required: SyndImage.setLink -->
      <link>https://example.org/</link>
      <!-- Optional (max. 144): SyndImage.setWidth -->
      <width>88</width>
      <!-- Optional (max. 400): SyndImage.setHeight -->
      <height>31</height>
      <!-- Optional: SyndImage.setDescription -->
      <description>Logo of example.org</description>
    </image>

    <!-- The following elements are not available in SyndFeed (7) -->

    <!-- Optional: Channel.setLastBuildDate (8) -->
    <lastBuildDate>Mon, 05 Jan 2026 09:00:00 GMT</lastBuildDate>
    <!-- Optional: Channel.setTtl (9) -->
    <ttl>60</ttl>
    <!-- Optional: Channel.setRating (10) -->
    <rating>(PICS-1.1 "https://example.org/ratings" labels ratings (l 0))</rating>
    <!-- Optional: Channel.setCloud (11) -->
    <cloud domain="example.org" port="80" path="/RPC2" registerProcedure="notify"
           protocol="xml-rpc" />
    <!-- Optional (0 to 23): Channel.setSkipHours (12) -->
    <skipHours>
      <hour>0</hour>
    </skipHours>
    <!-- Optional: Channel.setSkipDays (13) -->
    <skipDays>
      <day>Sunday</day>
    </skipDays>
    <!-- Optional: Channel.setTextInput (14) -->
    <textInput>
      <!-- Required: TextInput.setTitle -->
      <title>Search</title>
      <!-- Required: TextInput.setDescription -->
      <description>Search example.org</description>
      <!-- Required: TextInput.setName -->
      <name>q</name>
      <!-- Required: TextInput.setLink -->
      <link>https://example.org/search</link>
    </textInput>

    <!-- Optional: SyndFeed.setEntries -->
    <item>
      <!-- Required: SyndEntry.setTitle (15) -->
      <title>First post</title>
      <!-- Optional: SyndEntry.setLink -->
      <link>https://example.org/first-post</link>
      <!-- Optional: SyndEntry.setDescription (16) -->
      <description>This is my &lt;b&gt;first&lt;/b&gt; post.</description>
      <!-- Optional: SyndEntry.setContents (17) -->
      <content:encoded>&lt;p&gt;This is the full text.&lt;/p&gt;</content:encoded>
      <!-- Optional: SyndEntry.setSource (18) -->
      <source url="https://example.com/feed.xml">Other feed</source>
      <!-- Optional: SyndEntry.setEnclosures (19) -->
      <enclosure url="https://example.org/first-post.mp3" length="1048576"
                 type="audio/mpeg" />
      <!-- Optional: SyndEntry.setCategories (20) -->
      <category>News</category>
      <!-- Optional: SyndEntry.setPublishedDate (21) -->
      <pubDate>Mon, 05 Jan 2026 09:00:00 GMT</pubDate>
      <!-- Optional: SyndEntry.setAuthors (22) -->
      <author>jane@example.org</author>
      <!-- Optional: SyndEntry.setComments (23) -->
      <comments>https://example.org/first-post#comments</comments>
      <!-- Optional: SyndEntry.setUri (24) -->
      <guid isPermaLink="false">first-post</guid>
    </item>
  </channel>
</rss>
```

1.  ROME also writes the date as `dc:date`, see [Dublin Core](../../modules/dublin-core.md).
2.  URL of the format's specification.
3.  Email address of the person responsible for the content. If `SyndFeed.setAuthors` is used, ROME
    writes the name of the first author instead.
4.  Email address of the person responsible for technical issues.
5.  Software that created the feed.
6.  A feed can have multiple categories. The attribute `domain` is optional and set with
    `SyndCategory.setTaxonomyUri`.
7.  To set them, convert the `SyndFeed` to a `Channel`, see
    [Format-specific data](../write-feeds.md#format-specific-data).
8.  Date of the last change.
9.  Number of minutes that the feed may be cached.
10. PICS rating of the content.
11. Service that notifies subscribers about updates.
12. Hours in GMT in which the feed doesn't need to be read.
13. Days on which the feed doesn't need to be read. ROME writes them in lower case, for example
    `sunday`.
14. Input field, for example for a search.
15. Not required if the entry has a description.
16. Summary of the entry. Required if the entry has no title.
17. Full text of the entry. The element isn't part of RSS 2.0, but widely used, see
    [Content](../../modules/content.md).
18. Feed that the entry was taken from. Pass a `SyndFeed` and set the required attribute `url` with
    `SyndFeed.setUri` and the text with `SyndFeed.setTitle`.
19. Attached file. All attributes are required.
20. An entry can have multiple categories.
21. ROME also writes the date as `dc:date`, see [Dublin Core](../../modules/dublin-core.md).
22. Email address of the first author, set with `SyndPerson.setEmail`. To write a name, use
    `SyndEntry.setAuthor`, which ROME writes as `dc:creator`. See also
    [Known issues](../../help/known-issues.md#rss-2-0).
23. URL of the page with the comments.
24. Unique, permanent identifier. Without it, ROME writes the link as permalink. See also
    [Known issues](../../help/known-issues.md#permalinks-are-written-as-ispermalink-false).

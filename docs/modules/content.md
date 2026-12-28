# Content

The Content module adds the full content of an entry to RSS feeds, usually as HTML
in the element `content:encoded`.

The module was developed in 2000 for RSS 1.0, whose core only supports a short
description of an entry. The element `content:encoded` was added in 2002 and is also
widely used in RSS 2.0.

!!! tip "Not required for entries"

    ROME reads and writes `content:encoded` in entries without this module. Use `getContents` and
    `setContents` of `SyndEntry`. The module is only required for the content of the feed itself
    and for the element `content:items` of RSS 1.0.

## Overview

| Property      | Value |
| ------------- | ----- |
| Namespace     | `http://purl.org/rss/1.0/modules/content/` |
| Package       | `com.rometools.modules.content` |
| Specification | [RSS 1.0 Content module](https://web.resource.org/rss/1.0/modules/content/) |

## Feed formats

|       | RSS 0.9x | RSS 1.0 | RSS 2.0 | Atom 0.3 | Atom 1.0 |
| ----- | -------- | ------- | ------- | -------- | -------- |
| Read  | No       | Yes     | Yes     | No       | No       |
| Write | No       | Yes     | Yes     | No       | No       |

## Installation

{% set artifact = "rome-modules" %}
{% include "installation.md" %}

## Example

=== "Read"

    ``` java
    import com.rometools.modules.content.ContentModule;
    import com.rometools.rome.feed.synd.SyndEntry;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.io.SyndFeedInput;
    import com.rometools.rome.io.XmlReader;

    import java.io.File;

    public class ReadContent {

        public static void main(String[] args) throws Exception {
            try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
                SyndFeed feed = new SyndFeedInput().build(reader);

                for (SyndEntry entry : feed.getEntries()) {
                    // null if the entry does not use the module
                    ContentModule content = (ContentModule) entry.getModule(ContentModule.URI);
                    if (content != null) {
                        for (String encoded : content.getEncodeds()) {
                            System.out.println(encoded);
                        }
                    }
                }
            }
        }

    }
    ```

=== "Write"

    ``` java
    import com.rometools.modules.content.ContentModule;
    import com.rometools.modules.content.ContentModuleImpl;
    import com.rometools.rome.feed.synd.SyndEntry;
    import com.rometools.rome.feed.synd.SyndEntryImpl;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.feed.synd.SyndFeedImpl;
    import com.rometools.rome.io.SyndFeedOutput;

    import java.io.Writer;
    import java.nio.file.Files;
    import java.nio.file.Paths;
    import java.util.Collections;
    import java.util.Date;

    public class WriteContent {

        public static void main(String[] args) throws Exception {
            ContentModule content = new ContentModuleImpl();
            // the HTML does not have to be escaped
            content.setEncodeds(Collections.singletonList("<p>This is my <b>first</b> post.</p>"));

            SyndEntry entry = new SyndEntryImpl();
            entry.setUri("https://example.org/first-post");
            entry.setTitle("First post");
            entry.setLink("https://example.org/first-post");
            entry.setPublishedDate(new Date());
            entry.getModules().add(content);

            SyndFeed feed = new SyndFeedImpl();
            feed.setFeedType("rss_2.0");
            feed.setTitle("Example feed");
            feed.setLink("https://example.org/");
            feed.setDescription("News from example.org");
            feed.setPublishedDate(new Date());
            feed.setEntries(Collections.singletonList(entry));

            try (Writer writer = Files.newBufferedWriter(Paths.get("feed.xml"))) {
                new SyndFeedOutput().output(feed, writer);
            }
        }

    }
    ```

=== "XML"

    ``` xml
    <?xml version="1.0" encoding="UTF-8"?>
    <rss xmlns:content="http://purl.org/rss/1.0/modules/content/" version="2.0">
      <channel>
        <title>Example feed</title>
        <link>https://example.org/</link>
        <description>News from example.org</description>
        <pubDate>Mon, 05 Jan 2026 09:00:00 GMT</pubDate>
        <item>
          <title>First post</title>
          <link>https://example.org/first-post</link>
          <pubDate>Mon, 05 Jan 2026 09:00:00 GMT</pubDate>
          <guid isPermaLink="false">https://example.org/first-post</guid>
          <content:encoded><![CDATA[<p>This is my <b>first</b> post.</p>]]></content:encoded>
        </item>
      </channel>
    </rss>
    ```

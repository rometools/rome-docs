# Simple Sharing Extensions

The Simple Sharing Extensions module contains the information that is necessary to
synchronize entries between multiple feeds, for example ID and version.

The format was initially developed by Ray Ozzie at Microsoft and published in 2005.
Multiple applications can subscribe to each other's feeds and exchange changes in
both directions. It was later renamed to FeedSync.

## Overview

| Property      | Value |
| ------------- | ----- |
| Namespace     | `http://www.microsoft.com/schemas/rss/sse` |
| Package       | `com.rometools.modules.sse` |
| Specification | [Simple Sharing Extensions](https://web.archive.org/web/20081226160445/http://msdn.microsoft.com/en-us/xml/bb190613.aspx) |

## Feed formats

|       | RSS 0.9x | RSS 1.0 | RSS 2.0 | Atom 0.3 | Atom 1.0 |
| ----- | -------- | ------- | ------- | -------- | -------- |
| Read  | No       | No      | Manual  | No       | No       |
| Write | No       | No      | Manual  | No       | No       |

## Installation

{% set artifact = "rome-modules" %}
{% include "installation.md" %}

## Registration

This module is not registered in ROME by default. To use it, create the following
file in your project:

``` properties title="src/main/resources/rome.properties"
rss_2.0.feed.ModuleParser.classes=com.rometools.modules.sse.SSE091Parser
rss_2.0.feed.ModuleGenerator.classes=com.rometools.modules.sse.SSE091Generator
rss_2.0.item.ModuleParser.classes=com.rometools.modules.sse.SSE091Parser
rss_2.0.item.ModuleGenerator.classes=com.rometools.modules.sse.SSE091Generator
```

The entries for `feed` are only required for information about the feed itself, which is stored in
the class `Sharing`. The class `Sync` contains the information about an entry.

## Example

=== "Read"

    ``` java
    import com.rometools.modules.sse.modules.SSEModule;
    import com.rometools.modules.sse.modules.Sync;
    import com.rometools.rome.feed.synd.SyndEntry;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.io.SyndFeedInput;
    import com.rometools.rome.io.XmlReader;

    import java.io.File;

    public class ReadSimpleSharing {

        public static void main(String[] args) throws Exception {
            try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
                SyndFeed feed = new SyndFeedInput().build(reader);

                for (SyndEntry entry : feed.getEntries()) {
                    // null if the entry does not use the module
                    Sync sync = (Sync) entry.getModule(SSEModule.SSE_SCHEMA_URI);
                    if (sync != null) {
                        System.out.println(sync.getId());
                        System.out.println(sync.getVersion());
                    }
                }
            }
        }

    }
    ```

=== "Write"

    ``` java
    import com.rometools.modules.sse.modules.Sync;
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

    public class WriteSimpleSharing {

        public static void main(String[] args) throws Exception {
            Sync sync = new Sync();
            sync.setId("first-post");
            sync.setVersion(1);

            SyndEntry entry = new SyndEntryImpl();
            entry.setUri("https://example.org/first-post");
            entry.setTitle("First post");
            entry.setLink("https://example.org/first-post");
            entry.setPublishedDate(new Date());
            entry.getModules().add(sync);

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
    <rss xmlns:sx="http://www.microsoft.com/schemas/rss/sse" version="2.0">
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
          <sx:sync version="1" id="first-post" />
        </item>
      </channel>
    </rss>
    ```

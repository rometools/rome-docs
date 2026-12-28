# FeedBurner

The FeedBurner module contains the original links of entries whose links were
replaced by the service FeedBurner.

FeedBurner was founded in 2004 to help publishers manage and monetize their feeds. It
was acquired by Google in 2007.

## Overview

| Property      | Value |
| ------------- | ----- |
| Namespace     | `http://rssnamespace.org/feedburner/ext/1.0` |
| Package       | `com.rometools.modules.feedburner` |
| Specification | – |

## Feed formats

|       | RSS 0.9x | RSS 1.0 | RSS 2.0 | Atom 0.3 | Atom 1.0 |
| ----- | -------- | ------- | ------- | -------- | -------- |
| Read  | No       | No      | Manual  | No       | Manual   |
| Write | No       | No      | Manual  | No       | Manual   |

## Installation

{% set artifact = "rome-modules" %}
{% include "installation.md" %}

## Registration

This module is not registered in ROME by default. To use it, create the following
file in your project:

``` properties title="src/main/resources/rome.properties"
rss_2.0.item.ModuleParser.classes=com.rometools.modules.feedburner.io.FeedBurnerModuleParser
rss_2.0.item.ModuleGenerator.classes=com.rometools.modules.feedburner.io.FeedBurnerModuleGenerator
atom_1.0.item.ModuleParser.classes=com.rometools.modules.feedburner.io.FeedBurnerModuleParser
atom_1.0.item.ModuleGenerator.classes=com.rometools.modules.feedburner.io.FeedBurnerModuleGenerator
```

## Example

=== "Read"

    ``` java
    import com.rometools.modules.feedburner.FeedBurner;
    import com.rometools.rome.feed.synd.SyndEntry;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.io.SyndFeedInput;
    import com.rometools.rome.io.XmlReader;

    import java.io.File;

    public class ReadFeedBurner {

        public static void main(String[] args) throws Exception {
            try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
                SyndFeed feed = new SyndFeedInput().build(reader);

                for (SyndEntry entry : feed.getEntries()) {
                    // null if the entry does not use the module
                    FeedBurner feedBurner = (FeedBurner) entry.getModule(FeedBurner.URI);
                    if (feedBurner != null) {
                        System.out.println(feedBurner.getOrigLink());
                    }
                }
            }
        }

    }
    ```

=== "Write"

    ``` java
    import com.rometools.modules.feedburner.FeedBurner;
    import com.rometools.modules.feedburner.FeedBurnerImpl;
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

    public class WriteFeedBurner {

        public static void main(String[] args) throws Exception {
            FeedBurner feedBurner = new FeedBurnerImpl();
            // the link that was replaced by FeedBurner
            feedBurner.setOrigLink("https://example.org/original-link");

            SyndEntry entry = new SyndEntryImpl();
            entry.setUri("https://example.org/first-post");
            entry.setTitle("First post");
            entry.setLink("https://example.org/first-post");
            entry.setPublishedDate(new Date());
            entry.getModules().add(feedBurner);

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
    <rss xmlns:feedburner="http://rssnamespace.org/feedburner/ext/1.0" version="2.0">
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
          <feedburner:origLink>https://example.org/original-link</feedburner:origLink>
        </item>
      </channel>
    </rss>
    ```

# FeedPress

The FeedPress module contains settings for feeds that are hosted by
[FeedPress](https://feedpress.com), for example the ID of the newsletter or podcast.

FeedPress is a service for hosting and analyzing feeds. Its namespace has been
documented since 2014.

## Overview

| Property      | Value                                                                                              |
| ------------- | -------------------------------------------------------------------------------------------------- |
| Namespace     | `https://feed.press/xmlns`                                                                         |
| Package       | `com.rometools.modules.feedpress.modules`                                                          |
| Specification | [FeedPress XML Namespace](https://web.archive.org/web/20211230060838/https://feedpress.com/xmlns/) |

## Feed formats

|       | RSS 0.9x | RSS 1.0 | RSS 2.0 | Atom 0.3 | Atom 1.0 |
| ----- | -------- | ------- | ------- | -------- | -------- |
| Read  | No       | No      | Yes     | No       | Yes      |
| Write | No       | No      | Yes     | No       | Yes      |

## Installation

{% set artifact = "rome-modules" %}
{% include "installation.md" %}

## Example

=== "Read"

    ``` java
    import com.rometools.modules.feedpress.modules.FeedpressModule;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.io.SyndFeedInput;
    import com.rometools.rome.io.XmlReader;

    import java.io.File;

    public class ReadFeedPress {

        public static void main(String[] args) throws Exception {
            try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
                SyndFeed feed = new SyndFeedInput().build(reader);

                // null if the feed does not use the module
                FeedpressModule feedPress = (FeedpressModule) feed.getModule(FeedpressModule.URI);
                if (feedPress != null) {
                    System.out.println(feedPress.getNewsletterId());
                    System.out.println(feedPress.getLocale());
                }
            }
        }

    }
    ```

=== "Write"

    ``` java
    import com.rometools.modules.feedpress.modules.FeedpressModule;
    import com.rometools.modules.feedpress.modules.FeedpressModuleImpl;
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

    public class WriteFeedPress {

        public static void main(String[] args) throws Exception {
            FeedpressModule feedPress = new FeedpressModuleImpl();
            feedPress.setNewsletterId("example-newsletter");
            feedPress.setLocale("en");

            SyndEntry entry = new SyndEntryImpl();
            entry.setUri("https://example.org/first-post");
            entry.setTitle("First post");
            entry.setLink("https://example.org/first-post");
            entry.setPublishedDate(new Date());

            SyndFeed feed = new SyndFeedImpl();
            feed.setFeedType("rss_2.0");
            feed.setTitle("Example feed");
            feed.setLink("https://example.org/");
            feed.setDescription("News from example.org");
            feed.setPublishedDate(new Date());
            feed.setEntries(Collections.singletonList(entry));
            feed.getModules().add(feedPress);

            try (Writer writer = Files.newBufferedWriter(Paths.get("feed.xml"))) {
                new SyndFeedOutput().output(feed, writer);
            }
        }

    }
    ```

=== "XML"

    ``` xml
    <?xml version="1.0" encoding="UTF-8"?>
    <rss xmlns:feedpress="https://feed.press/xmlns" version="2.0">
      <channel>
        <title>Example feed</title>
        <link>https://example.org/</link>
        <description>News from example.org</description>
        <pubDate>Mon, 05 Jan 2026 09:00:00 GMT</pubDate>
        <feedpress:newsletterId>example-newsletter</feedpress:newsletterId>
        <feedpress:locale>en</feedpress:locale>
        <item>
          <title>First post</title>
          <link>https://example.org/first-post</link>
          <pubDate>Mon, 05 Jan 2026 09:00:00 GMT</pubDate>
          <guid isPermaLink="false">https://example.org/first-post</guid>
        </item>
      </channel>
    </rss>
    ```

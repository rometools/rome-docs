# fyyd

The fyyd module contains the token that is used to verify the ownership of a
podcast in the podcast directory [fyyd](https://fyyd.de/).

fyyd is a podcast directory and search engine from Germany. The owners of a podcast
can claim it there by adding the token to their feed.

## Overview

| Property      | Value |
| ------------- | ----- |
| Namespace     | `https://fyyd.de/fyyd-ns/` |
| Package       | `com.rometools.modules.fyyd.modules` |
| Specification | – |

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
    import com.rometools.modules.fyyd.modules.FyydModule;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.io.SyndFeedInput;
    import com.rometools.rome.io.XmlReader;

    import java.io.File;

    public class ReadFyyd {

        public static void main(String[] args) throws Exception {
            try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
                SyndFeed feed = new SyndFeedInput().build(reader);

                // null if the feed does not use the module
                FyydModule fyyd = (FyydModule) feed.getModule(FyydModule.URI);
                if (fyyd != null) {
                    System.out.println(fyyd.getVerify());
                }
            }
        }

    }
    ```

=== "Write"

    ``` java
    import com.rometools.modules.fyyd.modules.FyydModule;
    import com.rometools.modules.fyyd.modules.FyydModuleImpl;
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

    public class WriteFyyd {

        public static void main(String[] args) throws Exception {
            FyydModule fyyd = new FyydModuleImpl();
            // the token from fyyd that verifies the ownership of the podcast
            fyyd.setVerify("example-token");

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
            feed.getModules().add(fyyd);

            try (Writer writer = Files.newBufferedWriter(Paths.get("feed.xml"))) {
                new SyndFeedOutput().output(feed, writer);
            }
        }

    }
    ```

=== "XML"

    ``` xml
    <?xml version="1.0" encoding="UTF-8"?>
    <rss xmlns:fyyd="https://fyyd.de/fyyd-ns/" version="2.0">
      <channel>
        <title>Example feed</title>
        <link>https://example.org/</link>
        <description>News from example.org</description>
        <pubDate>Mon, 05 Jan 2026 09:00:00 GMT</pubDate>
        <fyyd:verify>example-token</fyyd:verify>
        <item>
          <title>First post</title>
          <link>https://example.org/first-post</link>
          <pubDate>Mon, 05 Jan 2026 09:00:00 GMT</pubDate>
          <guid isPermaLink="false">https://example.org/first-post</guid>
        </item>
      </channel>
    </rss>
    ```

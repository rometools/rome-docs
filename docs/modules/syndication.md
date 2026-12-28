# Syndication

The Syndication module specifies how often a feed is updated.

The module was published together with RSS 1.0 in December 2000. Feed readers can use
the information to decide how often they retrieve the feed.

## Overview

| Property      | Value |
| ------------- | ----- |
| Namespace     | `http://purl.org/rss/1.0/modules/syndication/` |
| Package       | `com.rometools.rome.feed.module` |
| Specification | [RSS 1.0 Syndication module](https://web.resource.org/rss/1.0/modules/syndication/) |

## Feed formats

|       | RSS 0.9x | RSS 1.0 | RSS 2.0 | Atom 0.3 | Atom 1.0 |
| ----- | -------- | ------- | ------- | -------- | -------- |
| Read  | No       | Yes     | Manual  | Yes      | Yes      |
| Write | No       | Yes     | Manual  | Yes      | Yes      |

## Installation

{% set artifact = "rome" %}
{% include "installation.md" %}

## Registration

This module is not registered for RSS 2.0 by default. To use it with RSS 2.0, create the
following file in your project:

``` properties title="src/main/resources/rome.properties"
rss_2.0.feed.ModuleParser.classes=com.rometools.rome.io.impl.SyModuleParser
rss_2.0.feed.ModuleGenerator.classes=com.rometools.rome.io.impl.SyModuleGenerator
```

## Example

=== "Read"

    ``` java
    import com.rometools.rome.feed.module.SyModule;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.io.SyndFeedInput;
    import com.rometools.rome.io.XmlReader;

    import java.io.File;

    public class ReadSyndication {

        public static void main(String[] args) throws Exception {
            try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
                SyndFeed feed = new SyndFeedInput().build(reader);

                // null if the feed does not use the module
                SyModule syndication = (SyModule) feed.getModule(SyModule.URI);
                if (syndication != null) {
                    System.out.println(syndication.getUpdatePeriod());
                    System.out.println(syndication.getUpdateFrequency());
                }
            }
        }

    }
    ```

=== "Write"

    ``` java
    import com.rometools.rome.feed.module.SyModule;
    import com.rometools.rome.feed.module.SyModuleImpl;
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

    public class WriteSyndication {

        public static void main(String[] args) throws Exception {
            SyModule syndication = new SyModuleImpl();
            // the feed is updated twice a day
            syndication.setUpdatePeriod(SyModule.DAILY);
            syndication.setUpdateFrequency(2);
            syndication.setUpdateBase(new Date());

            SyndEntry entry = new SyndEntryImpl();
            entry.setUri("https://example.org/first-post");
            entry.setTitle("First post");
            entry.setLink("https://example.org/first-post");
            entry.setAuthor("Jane Doe");
            entry.setPublishedDate(new Date());

            SyndFeed feed = new SyndFeedImpl();
            // the module is not registered for RSS 2.0 by default
            feed.setFeedType("atom_1.0");
            feed.setUri("https://example.org/");
            feed.setTitle("Example feed");
            feed.setLink("https://example.org/");
            feed.setDescription("News from example.org");
            feed.setPublishedDate(new Date());
            feed.setEntries(Collections.singletonList(entry));
            feed.getModules().add(syndication);

            try (Writer writer = Files.newBufferedWriter(Paths.get("feed.xml"))) {
                new SyndFeedOutput().output(feed, writer);
            }
        }

    }
    ```

=== "XML"

    ``` xml
    <?xml version="1.0" encoding="UTF-8"?>
    <feed xmlns="http://www.w3.org/2005/Atom" xmlns:sy="http://purl.org/rss/1.0/modules/syndication/">
      <title>Example feed</title>
      <link rel="alternate" href="https://example.org/" />
      <subtitle>News from example.org</subtitle>
      <id>https://example.org/</id>
      <updated>2026-01-05T09:00:00Z</updated>
      <sy:updatePeriod>daily</sy:updatePeriod>
      <sy:updateFrequency>2</sy:updateFrequency>
      <sy:updateBase>2026-01-05T09:00:00Z</sy:updateBase>
      <entry>
        <title>First post</title>
        <link rel="alternate" href="https://example.org/first-post" />
        <author>
          <name>Jane Doe</name>
        </author>
        <id>https://example.org/first-post</id>
        <updated>2026-01-05T09:00:00Z</updated>
        <published>2026-01-05T09:00:00Z</published>
      </entry>
    </feed>
    ```

In this example, the feed is updated twice a day.

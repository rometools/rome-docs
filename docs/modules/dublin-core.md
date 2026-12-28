# Dublin Core

The Dublin Core module adds general metadata such as publisher, language or rights
to feeds and entries.

Dublin Core goes back to a workshop in Dublin, Ohio, in 1995. The goal was to
describe documents on the web with a small set of uniform elements. In 2000, its 15
elements were adopted as a module for RSS 1.0.

## Overview

| Property      | Value |
| ------------- | ----- |
| Namespace     | `http://purl.org/dc/elements/1.1/` |
| Package       | `com.rometools.rome.feed.module` |
| Specification | [RSS 1.0 Dublin Core module](https://web.resource.org/rss/1.0/modules/dc/)<br>[Dublin Core Metadata Element Set](https://www.dublincore.org/specifications/dublin-core/dces/) |

## Feed formats

|       | RSS 0.9x | RSS 1.0 | RSS 2.0 | Atom 0.3 | Atom 1.0 |
| ----- | -------- | ------- | ------- | -------- | -------- |
| Read  | No       | Yes     | Yes     | Yes      | Yes      |
| Write | No       | Yes     | Yes     | Yes      | Yes      |

## Installation

{% set artifact = "rome" %}
{% include "installation.md" %}

## Example

=== "Read"

    ``` java
    import com.rometools.rome.feed.module.DCModule;
    import com.rometools.rome.feed.synd.SyndEntry;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.io.SyndFeedInput;
    import com.rometools.rome.io.XmlReader;

    import java.io.File;

    public class ReadDublinCore {

        public static void main(String[] args) throws Exception {
            try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
                SyndFeed feed = new SyndFeedInput().build(reader);

                for (SyndEntry entry : feed.getEntries()) {
                    DCModule dublinCore = (DCModule) entry.getModule(DCModule.URI);
                    if (dublinCore != null) {
                        System.out.println(dublinCore.getPublisher());
                        System.out.println(dublinCore.getRights());
                    }
                }
            }
        }

    }
    ```

=== "Write"

    ``` java
    import com.rometools.rome.feed.module.DCModule;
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

    public class WriteDublinCore {

        public static void main(String[] args) throws Exception {
            SyndEntry entry = new SyndEntryImpl();
            entry.setUri("https://example.org/first-post");
            entry.setTitle("First post");
            entry.setLink("https://example.org/first-post");
            entry.setPublishedDate(new Date());

            // the module always exists, so it does not have to be added
            DCModule dublinCore = (DCModule) entry.getModule(DCModule.URI);
            dublinCore.setPublisher("Example Publisher");
            dublinCore.setRights("Copyright Jane Doe");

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
    <rss xmlns:dc="http://purl.org/dc/elements/1.1/" version="2.0">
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
          <dc:publisher>Example Publisher</dc:publisher>
          <dc:date>2026-01-05T09:00:00Z</dc:date>
          <dc:rights>Copyright Jane Doe</dc:rights>
        </item>
      </channel>
    </rss>
    ```

!!! note "Existing module"

    `SyndFeed` and `SyndEntry` store some of their own values in this module, for
    example the publication date. It therefore always exists, so change the existing
    module instead of adding a new one.

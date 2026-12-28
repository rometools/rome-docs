# Creative Commons

The Creative Commons module specifies the licenses under which a feed or its
entries are published.

Creative Commons licenses allow authors to permit certain uses of their work in
advance, for example sharing it with attribution. The namespace for RSS 2.0 and Atom
was introduced by UserLand. RSS 1.0 has its own module, which was drafted in 2002.

## Overview

| Property      | Value |
| ------------- | ----- |
| Namespace     | `http://backend.userland.com/creativeCommonsRssModule` |
| Package       | `com.rometools.modules.cc` |
| Specification | [Creative Commons for RSS and Atom](https://www.rssboard.org/creative-commons)<br>[Creative Commons for RSS 1.0](https://web.resource.org/rss/1.0/modules/cc/) |

## Feed formats

|       | RSS 0.9x | RSS 1.0 | RSS 2.0 | Atom 0.3 | Atom 1.0 |
| ----- | -------- | ------- | ------- | -------- | -------- |
| Read  | No       | Yes     | Yes     | No       | No       |
| Write | No       | No      | Yes     | Yes      | Yes      |

## Installation

{% set artifact = "rome-modules" %}
{% include "installation.md" %}

## Example

=== "Read"

    ``` java
    import com.rometools.modules.cc.CreativeCommons;
    import com.rometools.modules.cc.types.License;
    import com.rometools.rome.feed.synd.SyndEntry;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.io.SyndFeedInput;
    import com.rometools.rome.io.XmlReader;

    import java.io.File;

    public class ReadCreativeCommons {

        public static void main(String[] args) throws Exception {
            try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
                SyndFeed feed = new SyndFeedInput().build(reader);

                for (SyndEntry entry : feed.getEntries()) {
                    // null if the entry does not use the module
                    CreativeCommons creativeCommons = (CreativeCommons) entry.getModule(CreativeCommons.URI);
                    if (creativeCommons != null) {
                        for (License license : creativeCommons.getLicenses()) {
                            System.out.println(license.getValue());
                        }
                    }
                }
            }
        }

    }
    ```

=== "Write"

    ``` java
    import com.rometools.modules.cc.CreativeCommons;
    import com.rometools.modules.cc.CreativeCommonsImpl;
    import com.rometools.modules.cc.types.License;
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

    public class WriteCreativeCommons {

        public static void main(String[] args) throws Exception {
            License license = License.findByValue("https://creativecommons.org/licenses/by/4.0/");

            CreativeCommons creativeCommons = new CreativeCommonsImpl();
            creativeCommons.setLicenses(new License[] {license});

            SyndEntry entry = new SyndEntryImpl();
            entry.setUri("https://example.org/first-post");
            entry.setTitle("First post");
            entry.setLink("https://example.org/first-post");
            entry.setPublishedDate(new Date());
            entry.getModules().add(creativeCommons);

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
    <rss xmlns:creativeCommons="http://backend.userland.com/creativeCommonsRssModule" version="2.0">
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
          <creativeCommons:license>https://creativecommons.org/licenses/by/4.0/</creativeCommons:license>
        </item>
      </channel>
    </rss>
    ```

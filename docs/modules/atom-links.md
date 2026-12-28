# Atom Links

The Atom Links module adds elements from Atom to RSS feeds. It is mostly used to
specify the URL of the feed itself with a `self` link. Besides links, it supports
authors and contributors.

RSS has no element for the URL of the feed itself. As RSS 2.0 allows elements from
other namespaces, the elements of Atom can be used instead of defining new ones.

## Overview

| Property      | Value |
| ------------- | ----- |
| Namespace     | `http://www.w3.org/2005/Atom` |
| Package       | `com.rometools.modules.atom.modules` |
| Specification | [RFC 4287](https://www.rfc-editor.org/rfc/rfc4287) |

## Feed formats

|       | RSS 0.9x | RSS 1.0 | RSS 2.0 | Atom 0.3 | Atom 1.0 |
| ----- | -------- | ------- | ------- | -------- | -------- |
| Read  | No       | No      | Yes     | No       | No       |
| Write | No       | No      | Yes     | No       | No       |

## Installation

{% set artifact = "rome-modules" %}
{% include "installation.md" %}

## Example

=== "Read"

    ``` java
    import com.rometools.modules.atom.modules.AtomLinkModule;
    import com.rometools.rome.feed.atom.Link;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.io.SyndFeedInput;
    import com.rometools.rome.io.XmlReader;

    import java.io.File;

    public class ReadAtomLinks {

        public static void main(String[] args) throws Exception {
            try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
                SyndFeed feed = new SyndFeedInput().build(reader);

                // null if the feed does not use the module
                AtomLinkModule atom = (AtomLinkModule) feed.getModule(AtomLinkModule.URI);
                if (atom != null) {
                    for (Link link : atom.getLinks()) {
                        System.out.println(link.getRel() + ": " + link.getHref());
                    }
                }
            }
        }

    }
    ```

=== "Write"

    ``` java
    import com.rometools.modules.atom.modules.AtomLinkModule;
    import com.rometools.modules.atom.modules.AtomLinkModuleImpl;
    import com.rometools.rome.feed.atom.Link;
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

    public class WriteAtomLinks {

        public static void main(String[] args) throws Exception {
            Link link = new Link();
            // the address of the feed itself
            link.setRel("self");
            link.setType("application/rss+xml");
            link.setHref("https://example.org/feed.xml");

            AtomLinkModule atom = new AtomLinkModuleImpl();
            atom.setLinks(Collections.singletonList(link));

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
            feed.getModules().add(atom);

            try (Writer writer = Files.newBufferedWriter(Paths.get("feed.xml"))) {
                new SyndFeedOutput().output(feed, writer);
            }
        }

    }
    ```

=== "XML"

    ``` xml
    <?xml version="1.0" encoding="UTF-8"?>
    <rss xmlns:atom="http://www.w3.org/2005/Atom" version="2.0">
      <channel>
        <title>Example feed</title>
        <link>https://example.org/</link>
        <description>News from example.org</description>
        <pubDate>Mon, 05 Jan 2026 09:00:00 GMT</pubDate>
        <atom:link href="https://example.org/feed.xml" type="application/rss+xml" rel="self" />
        <item>
          <title>First post</title>
          <link>https://example.org/first-post</link>
          <pubDate>Mon, 05 Jan 2026 09:00:00 GMT</pubDate>
          <guid isPermaLink="false">https://example.org/first-post</guid>
        </item>
      </channel>
    </rss>
    ```

# Threading

The Threading module marks an entry as a reply to another entry, for example in
comment feeds. It is defined in [RFC 4685](https://www.rfc-editor.org/rfc/rfc4685).

The specification was published in September 2006, because Atom itself has no
elements for threaded discussions.

## Overview

| Property      | Value |
| ------------- | ----- |
| Namespace     | `http://purl.org/syndication/thread/1.0` |
| Package       | `com.rometools.modules.thr` |
| Specification | [RFC 4685](https://www.rfc-editor.org/rfc/rfc4685) |

## Feed formats

|       | RSS 0.9x | RSS 1.0 | RSS 2.0 | Atom 0.3 | Atom 1.0 |
| ----- | -------- | ------- | ------- | -------- | -------- |
| Read  | No       | No      | No      | No       | Yes      |
| Write | No       | No      | No      | No       | Yes      |

## Installation

{% set artifact = "rome-modules" %}
{% include "installation.md" %}

## Example

=== "Read"

    ``` java
    import com.rometools.modules.thr.ThreadingModule;
    import com.rometools.rome.feed.synd.SyndEntry;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.io.SyndFeedInput;
    import com.rometools.rome.io.XmlReader;

    import java.io.File;

    public class ReadThreading {

        public static void main(String[] args) throws Exception {
            try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
                SyndFeed feed = new SyndFeedInput().build(reader);

                for (SyndEntry entry : feed.getEntries()) {
                    // null if the entry does not use the module
                    ThreadingModule thread = (ThreadingModule) entry.getModule(ThreadingModule.URI);
                    if (thread != null) {
                        System.out.println(thread.getRef());
                        System.out.println(thread.getHref());
                    }
                }
            }
        }

    }
    ```

=== "Write"

    ``` java
    import com.rometools.modules.thr.ThreadingModule;
    import com.rometools.modules.thr.ThreadingModuleImpl;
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

    public class WriteThreading {

        public static void main(String[] args) throws Exception {
            ThreadingModule thread = new ThreadingModuleImpl();
            // ID and address of the entry that this entry replies to
            thread.setRef("https://example.org/original-post");
            thread.setHref("https://example.org/original-post");
            thread.setType("text/html");

            SyndEntry entry = new SyndEntryImpl();
            entry.setUri("https://example.org/first-post");
            entry.setTitle("First post");
            entry.setLink("https://example.org/first-post");
            entry.setAuthor("Jane Doe");
            entry.setPublishedDate(new Date());
            entry.getModules().add(thread);

            SyndFeed feed = new SyndFeedImpl();
            feed.setFeedType("atom_1.0");
            feed.setUri("https://example.org/");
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
    <feed xmlns="http://www.w3.org/2005/Atom" xmlns:thr="http://purl.org/syndication/thread/1.0">
      <title>Example feed</title>
      <link rel="alternate" href="https://example.org/" />
      <subtitle>News from example.org</subtitle>
      <id>https://example.org/</id>
      <updated>2026-01-05T09:00:00Z</updated>
      <entry>
        <title>First post</title>
        <link rel="alternate" href="https://example.org/first-post" />
        <author>
          <name>Jane Doe</name>
        </author>
        <id>https://example.org/first-post</id>
        <updated>2026-01-05T09:00:00Z</updated>
        <published>2026-01-05T09:00:00Z</published>
        <thr:in-reply-to href="https://example.org/original-post" ref="https://example.org/original-post" type="text/html" />
      </entry>
    </feed>
    ```

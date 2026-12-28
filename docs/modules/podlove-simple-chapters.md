# Podlove Simple Chapters

The Podlove Simple Chapters module adds chapter marks to podcast episodes.

Chapter marks can also be stored in media files, but each file format has its own way
to do so. The format of the Podlove project stores them in the feed instead. This
way, podcast apps can display them regardless of the file format and before the file
has been downloaded.

## Overview

| Property      | Value |
| ------------- | ----- |
| Namespace     | `http://podlove.org/simple-chapters` |
| Package       | `com.rometools.modules.psc` |
| Specification | [Podlove Simple Chapters](https://podlove.org/simple-chapters/) |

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
    import com.rometools.modules.psc.modules.PodloveSimpleChapterModule;
    import com.rometools.modules.psc.types.SimpleChapter;
    import com.rometools.rome.feed.synd.SyndEntry;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.io.SyndFeedInput;
    import com.rometools.rome.io.XmlReader;

    import java.io.File;

    public class ReadChapters {

        public static void main(String[] args) throws Exception {
            try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
                SyndFeed feed = new SyndFeedInput().build(reader);

                for (SyndEntry entry : feed.getEntries()) {
                    // null if the entry does not use the module
                    PodloveSimpleChapterModule chapters = (PodloveSimpleChapterModule) entry.getModule(PodloveSimpleChapterModule.URI);
                    if (chapters != null) {
                        for (SimpleChapter chapter : chapters.getChapters()) {
                            System.out.println(chapter.getStart() + " " + chapter.getTitle());
                        }
                    }
                }
            }
        }

    }
    ```

=== "Write"

    ``` java
    import com.rometools.modules.psc.modules.PodloveSimpleChapterModule;
    import com.rometools.modules.psc.modules.PodloveSimpleChapterModuleImpl;
    import com.rometools.modules.psc.types.SimpleChapter;
    import com.rometools.rome.feed.synd.SyndEntry;
    import com.rometools.rome.feed.synd.SyndEntryImpl;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.feed.synd.SyndFeedImpl;
    import com.rometools.rome.io.SyndFeedOutput;

    import java.io.Writer;
    import java.nio.file.Files;
    import java.nio.file.Paths;
    import java.util.Arrays;
    import java.util.Collections;
    import java.util.Date;

    public class WriteChapters {

        public static void main(String[] args) throws Exception {
            SimpleChapter intro = new SimpleChapter();
            // hours:minutes:seconds.milliseconds
            intro.setStart("00:00:00.000");
            intro.setTitle("Intro");

            SimpleChapter interview = new SimpleChapter();
            interview.setStart("00:02:30.000");
            interview.setTitle("Interview");

            PodloveSimpleChapterModule chapters = new PodloveSimpleChapterModuleImpl();
            chapters.setChapters(Arrays.asList(intro, interview));

            SyndEntry entry = new SyndEntryImpl();
            entry.setUri("https://example.org/first-post");
            entry.setTitle("First post");
            entry.setLink("https://example.org/first-post");
            entry.setPublishedDate(new Date());
            entry.getModules().add(chapters);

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
    <rss xmlns:psc="http://podlove.org/simple-chapters" version="2.0">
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
          <psc:chapters version="1.2">
            <psc:chapter start="00:00:00.000" title="Intro" />
            <psc:chapter start="00:02:30.000" title="Interview" />
          </psc:chapters>
        </item>
      </channel>
    </rss>
    ```

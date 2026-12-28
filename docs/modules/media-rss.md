# Media RSS

The Media RSS module describes images, audio and video files in more detail than
the enclosures of RSS and Atom, for example with title, size and thumbnails.

The format was developed by Yahoo in 2004 and is also used to submit media files to
search engines. Since 2009, it has been maintained by the RSS Advisory Board.

## Overview

| Property      | Value |
| ------------- | ----- |
| Namespace     | `http://search.yahoo.com/mrss/` |
| Package       | `com.rometools.modules.mediarss` |
| Specification | [Media RSS](https://www.rssboard.org/media-rss) |

## Feed formats

|       | RSS 0.9x | RSS 1.0 | RSS 2.0 | Atom 0.3 | Atom 1.0 |
| ----- | -------- | ------- | ------- | -------- | -------- |
| Read  | No       | No      | Yes     | Yes      | Yes      |
| Write | No       | No      | Yes     | Yes      | Yes      |

## Installation

{% set artifact = "rome-modules" %}
{% include "installation.md" %}

## Example

=== "Read"

    ``` java
    import com.rometools.modules.mediarss.MediaEntryModule;
    import com.rometools.modules.mediarss.MediaModule;
    import com.rometools.modules.mediarss.types.MediaContent;
    import com.rometools.rome.feed.synd.SyndEntry;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.io.SyndFeedInput;
    import com.rometools.rome.io.XmlReader;

    import java.io.File;

    public class ReadMediaRss {

        public static void main(String[] args) throws Exception {
            try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
                SyndFeed feed = new SyndFeedInput().build(reader);

                for (SyndEntry entry : feed.getEntries()) {
                    // null if the entry does not use the module
                    MediaEntryModule media = (MediaEntryModule) entry.getModule(MediaModule.URI);
                    if (media != null) {
                        for (MediaContent content : media.getMediaContents()) {
                            System.out.println(content.getReference());
                            System.out.println(content.getType());
                            System.out.println(content.getMetadata().getTitle());
                        }
                    }
                }
            }
        }

    }
    ```

=== "Write"

    ``` java
    import com.rometools.modules.mediarss.MediaEntryModuleImpl;
    import com.rometools.modules.mediarss.types.MediaContent;
    import com.rometools.modules.mediarss.types.Metadata;
    import com.rometools.modules.mediarss.types.Thumbnail;
    import com.rometools.modules.mediarss.types.UrlReference;
    import com.rometools.rome.feed.synd.SyndEntry;
    import com.rometools.rome.feed.synd.SyndEntryImpl;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.feed.synd.SyndFeedImpl;
    import com.rometools.rome.io.SyndFeedOutput;

    import java.io.Writer;
    import java.net.URI;
    import java.nio.file.Files;
    import java.nio.file.Paths;
    import java.util.Collections;
    import java.util.Date;

    public class WriteMediaRss {

        public static void main(String[] args) throws Exception {
            Metadata metadata = new Metadata();
            metadata.setTitle("Example video");
            metadata.setThumbnail(new Thumbnail[] {
                new Thumbnail(URI.create("https://example.org/thumbnail.jpg"))
            });

            MediaContent content = new MediaContent(new UrlReference(URI.create("https://example.org/video.mp4")));
            content.setType("video/mp4");
            content.setWidth(1920);
            content.setHeight(1080);
            content.setMetadata(metadata);

            MediaEntryModuleImpl media = new MediaEntryModuleImpl();
            media.setMediaContents(new MediaContent[] {content});

            SyndEntry entry = new SyndEntryImpl();
            entry.setUri("https://example.org/first-post");
            entry.setTitle("First post");
            entry.setLink("https://example.org/first-post");
            entry.setPublishedDate(new Date());
            entry.getModules().add(media);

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
    <rss xmlns:media="http://search.yahoo.com/mrss/" version="2.0">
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
          <media:content height="1080" type="video/mp4" width="1920" url="https://example.org/video.mp4">
            <media:title>Example video</media:title>
            <media:thumbnail url="https://example.org/thumbnail.jpg" />
          </media:content>
        </item>
      </channel>
    </rss>
    ```

!!! note "Groups"

    Many feeds combine several versions of the same file, for example different video sizes, in
    the element `media:group`. `getMediaContents` doesn't return them. Read them with
    `getMediaGroups` and call `getContents` for each group.

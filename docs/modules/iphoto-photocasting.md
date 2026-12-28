# iPhoto Photocasting

The iPhoto Photocasting module describes the photos of albums that were published
with Apple iPhoto.

Photocasting was introduced with iPhoto 6 in January 2006. It allowed users to
publish photo albums as a feed, which others could subscribe to. Apple didn't
document the format.

!!! warning "Discontinued service"

    Apple has discontinued iPhoto and its photocasting feature. To publish photos, use
    [Media RSS](media-rss.md) instead. Photocasting feeds aren't valid, because some of
    their elements don't have a namespace.

## Overview

| Property      | Value |
| ------------- | ----- |
| Namespace     | `http://www.apple.com/ilife/wallpapers` |
| Package       | `com.rometools.modules.photocast` |
| Specification | – |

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
    import com.rometools.modules.photocast.PhotocastModule;
    import com.rometools.rome.feed.synd.SyndEntry;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.io.SyndFeedInput;
    import com.rometools.rome.io.XmlReader;

    import java.io.File;

    public class ReadPhotocast {

        public static void main(String[] args) throws Exception {
            try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
                SyndFeed feed = new SyndFeedInput().build(reader);

                for (SyndEntry entry : feed.getEntries()) {
                    // null if the entry does not use the module
                    PhotocastModule photo = (PhotocastModule) entry.getModule(PhotocastModule.URI);
                    if (photo != null) {
                        System.out.println(photo.getThumbnailUrl());
                        System.out.println(photo.getMetadata().getComments());
                    }
                }
            }
        }

    }
    ```

=== "Write"

    ``` java
    import com.rometools.modules.photocast.PhotocastModule;
    import com.rometools.modules.photocast.PhotocastModuleImpl;
    import com.rometools.modules.photocast.types.Metadata;
    import com.rometools.modules.photocast.types.PhotoDate;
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

    public class WritePhotocast {

        public static void main(String[] args) throws Exception {
            PhotocastModule photo = new PhotocastModuleImpl();
            photo.setPhotoDate(new Date());
            photo.setCropDate(new Date());
            photo.setImageUrl(new URI("https://example.org/photo.jpg").toURL());
            photo.setThumbnailUrl(new URI("https://example.org/thumbnail.jpg").toURL());
            photo.setMetadata(new Metadata(new PhotoDate(), "My first photo"));

            SyndEntry entry = new SyndEntryImpl();
            entry.setUri("https://example.org/first-post");
            entry.setTitle("First post");
            entry.setLink("https://example.org/first-post");
            entry.setPublishedDate(new Date());
            entry.getModules().add(photo);

            SyndFeed feed = new SyndFeedImpl();
            feed.setFeedType("rss_2.0");
            feed.setTitle("Example feed");
            feed.setLink("https://example.org/");
            feed.setDescription("News from example.org");
            feed.setPublishedDate(new Date());
            feed.setEntries(Collections.singletonList(entry));
            // writes the version of the format to the feed
            feed.getModules().add(new PhotocastModuleImpl());

            try (Writer writer = Files.newBufferedWriter(Paths.get("feed.xml"))) {
                new SyndFeedOutput().output(feed, writer);
            }
        }

    }
    ```

=== "XML"

    ``` xml
    <?xml version="1.0" encoding="UTF-8"?>
    <rss xmlns:apple-wallpapers="http://www.apple.com/ilife/wallpapers" version="2.0">
      <channel>
        <title>Example feed</title>
        <link>https://example.org/</link>
        <description>News from example.org</description>
        <pubDate>Mon, 05 Jan 2026 09:00:00 GMT</pubDate>
        <apple-wallpapers:feedVersion>0.9</apple-wallpapers:feedVersion>
        <item>
          <title>First post</title>
          <link>https://example.org/first-post</link>
          <pubDate>Mon, 05 Jan 2026 09:00:00 GMT</pubDate>
          <guid isPermaLink="false">https://example.org/first-post</guid>
          <apple-wallpapers:photoDate>2026-01-05T09:00:00</apple-wallpapers:photoDate>
          <apple-wallpapers:cropDate>2026-01-05 09:00:00 +0000</apple-wallpapers:cropDate>
          <apple-wallpapers:thumbnail>https://example.org/thumbnail.jpg</apple-wallpapers:thumbnail>
          <apple-wallpapers:image>https://example.org/photo.jpg</apple-wallpapers:image>
          <apple-wallpapers:metadata>
            <PhotoDate>9502.1666667</PhotoDate>
            <Comments>My first photo</Comments>
          </apple-wallpapers:metadata>
        </item>
      </channel>
    </rss>
    ```

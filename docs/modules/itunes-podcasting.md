# iTunes Podcasting

The iTunes module adds podcast information to feeds and episodes, for example
author, episode number and duration. It is used by Apple Podcasts and many other
podcast directories.

Apple introduced the format in June 2005 with iTunes 4.9, which added support for
podcasts and a podcast directory.

## Overview

| Property      | Value |
| ------------- | ----- |
| Namespace     | `http://www.itunes.com/dtds/podcast-1.0.dtd` |
| Package       | `com.rometools.modules.itunes` |
| Specification | [Podcast RSS feed requirements](https://podcasters.apple.com/support/823-podcast-requirements) |

## Feed formats

|       | RSS 0.9x | RSS 1.0 | RSS 2.0 | Atom 0.3 | Atom 1.0 |
| ----- | -------- | ------- | ------- | -------- | -------- |
| Read  | No       | No      | Yes     | No       | No       |
| Write | No       | No      | Yes     | No       | No       |

## Installation

{% set artifact = "rome-modules" %}
{% include "installation.md" %}

## Example

The written feed contains all elements that Apple Podcasts requires, see
[A Podcaster's Guide to RSS](https://help.apple.com/itc/podcasts_connect/#/itcb54353390).

=== "Read"

    ``` java
    import com.rometools.modules.itunes.EntryInformation;
    import com.rometools.modules.itunes.FeedInformation;
    import com.rometools.modules.itunes.ITunes;
    import com.rometools.rome.feed.synd.SyndEntry;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.io.SyndFeedInput;
    import com.rometools.rome.io.XmlReader;

    import java.io.File;

    public class ReadPodcast {

        public static void main(String[] args) throws Exception {
            try (XmlReader reader = new XmlReader(new File("podcast.xml"))) {
                SyndFeed feed = new SyndFeedInput().build(reader);

                System.out.println(feed.getTitle());

                // null if the feed does not use the module
                FeedInformation podcast = (FeedInformation) feed.getModule(ITunes.URI);
                if (podcast != null) {
                    System.out.println(podcast.getAuthor());
                }

                for (SyndEntry entry : feed.getEntries()) {
                    System.out.println(entry.getTitle());

                    // null if the entry does not use the module
                    EntryInformation episode = (EntryInformation) entry.getModule(ITunes.URI);
                    if (episode != null) {
                        System.out.println(episode.getEpisode());
                        System.out.println(episode.getDuration());
                    }
                }
            }
        }

    }
    ```

=== "Write"

    ``` java
    import com.rometools.modules.itunes.EntryInformation;
    import com.rometools.modules.itunes.EntryInformationImpl;
    import com.rometools.modules.itunes.FeedInformation;
    import com.rometools.modules.itunes.FeedInformationImpl;
    import com.rometools.modules.itunes.types.Category;
    import com.rometools.modules.itunes.types.Duration;
    import com.rometools.rome.feed.synd.SyndEnclosure;
    import com.rometools.rome.feed.synd.SyndEnclosureImpl;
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

    public class WritePodcast {

        public static void main(String[] args) throws Exception {
            // data of the episode, added to the entry
            EntryInformation episode = new EntryInformationImpl();
            episode.setEpisode(1);
            episode.setDuration(new Duration("00:30:00"));

            SyndEnclosure audio = new SyndEnclosureImpl();
            audio.setUrl("https://example.org/episode-1.mp3");
            audio.setType("audio/mpeg");
            // size in bytes
            audio.setLength(28800000);

            SyndEntry entry = new SyndEntryImpl();
            entry.setTitle("First episode");
            entry.setLink("https://example.org/episode-1");
            entry.setPublishedDate(new Date());
            entry.setEnclosures(Collections.singletonList(audio));
            entry.getModules().add(episode);

            // data of the podcast, added to the feed
            FeedInformation podcast = new FeedInformationImpl();
            podcast.setAuthor("Jane Doe");
            podcast.setOwnerName("Jane Doe");
            podcast.setOwnerEmailAddress("jane@example.org");
            // JPEG or PNG, 1400 x 1400 to 3000 x 3000 pixels
            podcast.setImageUri("https://example.org/podcast.png");
            podcast.setCategories(Collections.singletonList(new Category("Technology")));
            podcast.setExplicit(false);

            SyndFeed feed = new SyndFeedImpl();
            feed.setFeedType("rss_2.0");
            feed.setTitle("Example podcast");
            feed.setLink("https://example.org/");
            feed.setDescription("A podcast from example.org");
            feed.setLanguage("en");
            feed.setEntries(Collections.singletonList(entry));
            feed.getModules().add(podcast);

            try (Writer writer = Files.newBufferedWriter(Paths.get("podcast.xml"))) {
                new SyndFeedOutput().output(feed, writer);
            }
        }

    }
    ```

=== "XML"

    ``` xml
    <?xml version="1.0" encoding="UTF-8"?>
    <rss xmlns:itunes="http://www.itunes.com/dtds/podcast-1.0.dtd" version="2.0">
      <channel>
        <title>Example podcast</title>
        <link>https://example.org/</link>
        <description>A podcast from example.org</description>
        <language>en</language>
        <itunes:owner>
          <itunes:email>jane@example.org</itunes:email>
          <itunes:name>Jane Doe</itunes:name>
        </itunes:owner>
        <itunes:category text="Technology" />
        <itunes:author>Jane Doe</itunes:author>
        <itunes:explicit>false</itunes:explicit>
        <itunes:image href="https://example.org/podcast.png" />
        <item>
          <title>First episode</title>
          <link>https://example.org/episode-1</link>
          <enclosure url="https://example.org/episode-1.mp3" length="28800000" type="audio/mpeg" />
          <pubDate>Mon, 05 Jan 2026 09:00:00 GMT</pubDate>
          <guid>https://example.org/episode-1</guid>
          <itunes:duration>00:30:00</itunes:duration>
          <itunes:episode>1</itunes:episode>
        </item>
      </channel>
    </rss>
    ```

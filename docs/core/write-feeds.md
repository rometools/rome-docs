---
icon: lucide/square-pen
---

# Write feeds

To write a feed, add entries to a `SyndFeed`, select the desired format with `setFeedType` and
write it with `SyndFeedOutput`. The methods for further data and the required elements of all
formats are listed under [Feed formats](feed-formats/index.md).

=== "RSS 2.0"

    ``` java
    import com.rometools.rome.feed.synd.SyndCategory;
    import com.rometools.rome.feed.synd.SyndCategoryImpl;
    import com.rometools.rome.feed.synd.SyndContent;
    import com.rometools.rome.feed.synd.SyndContentImpl;
    import com.rometools.rome.feed.synd.SyndEnclosure;
    import com.rometools.rome.feed.synd.SyndEnclosureImpl;
    import com.rometools.rome.feed.synd.SyndEntry;
    import com.rometools.rome.feed.synd.SyndEntryImpl;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.feed.synd.SyndFeedImpl;
    import com.rometools.rome.io.SyndFeedOutput;

    public class WriteRssFeed {

        public static void main(String[] args) throws Exception {
            SyndContent description = new SyndContentImpl();
            description.setType("text/html");
            description.setValue("<p>This is my <em>first</em> post.</p>");

            SyndCategory category = new SyndCategoryImpl();
            category.setName("News");

            SyndEnclosure enclosure = new SyndEnclosureImpl();
            enclosure.setUrl("https://example.org/first-post.mp3");
            enclosure.setType("audio/mpeg");
            enclosure.setLength(1048576);

            SyndEntry entry = new SyndEntryImpl();
            entry.setTitle("First post");
            entry.setLink("https://example.org/first-post");
            entry.setDescription(description);
            // written as dc:creator, because the RSS element author only contains an email address
            entry.setAuthor("Jane Doe");
            entry.getCategories().add(category);
            entry.getEnclosures().add(enclosure);

            SyndFeed feed = new SyndFeedImpl();
            feed.setFeedType("rss_2.0");
            // RSS requires a title, a link and a description of the feed
            feed.setTitle("Example feed");
            feed.setLink("https://example.org/");
            feed.setDescription("News from example.org");
            feed.getEntries().add(entry);

            System.out.println(new SyndFeedOutput().outputString(feed));
        }

    }
    ```

=== "Atom 1.0"

    ``` java
    import com.rometools.rome.feed.synd.SyndCategory;
    import com.rometools.rome.feed.synd.SyndCategoryImpl;
    import com.rometools.rome.feed.synd.SyndContent;
    import com.rometools.rome.feed.synd.SyndContentImpl;
    import com.rometools.rome.feed.synd.SyndEnclosure;
    import com.rometools.rome.feed.synd.SyndEnclosureImpl;
    import com.rometools.rome.feed.synd.SyndEntry;
    import com.rometools.rome.feed.synd.SyndEntryImpl;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.feed.synd.SyndFeedImpl;
    import com.rometools.rome.feed.synd.SyndPerson;
    import com.rometools.rome.feed.synd.SyndPersonImpl;
    import com.rometools.rome.io.SyndFeedOutput;

    import java.util.Date;

    public class WriteAtomFeed {

        public static void main(String[] args) throws Exception {
            SyndContent description = new SyndContentImpl();
            description.setType("text/html");
            description.setValue("<p>This is my <em>first</em> post.</p>");

            SyndPerson author = new SyndPersonImpl();
            author.setName("Jane Doe");
            author.setEmail("jane.doe@example.org");

            SyndCategory category = new SyndCategoryImpl();
            category.setName("News");

            SyndEnclosure enclosure = new SyndEnclosureImpl();
            enclosure.setUrl("https://example.org/first-post.mp3");
            enclosure.setType("audio/mpeg");
            enclosure.setLength(1048576);

            SyndEntry entry = new SyndEntryImpl();
            // Atom requires an ID, a title, a date and an author for each entry
            entry.setUri("https://example.org/first-post");
            entry.setTitle("First post");
            entry.setLink("https://example.org/first-post");
            entry.setUpdatedDate(new Date());
            entry.setDescription(description);
            entry.getAuthors().add(author);
            entry.getCategories().add(category);
            entry.getEnclosures().add(enclosure);

            SyndFeed feed = new SyndFeedImpl();
            feed.setFeedType("atom_1.0");
            // Atom requires an ID, a title and a date of the feed
            feed.setUri("https://example.org/");
            feed.setTitle("Example feed");
            feed.setPublishedDate(new Date());
            feed.getEntries().add(entry);

            System.out.println(new SyndFeedOutput().outputString(feed));
        }

    }
    ```

## Format-specific data

`SyndFeed` doesn't contain all elements of the formats, for example `ttl` of RSS 2.0 or
`rights` of Atom entries. To write them, either use `createWireFeed` or create the feed directly
in the model of the format. In both cases, write it with `WireFeedOutput`.

With `createWireFeed`, you convert a `SyndFeed` to the model of the format selected with
`setFeedType` and then add the missing data.

If you don't need the common model, create a `Channel` for RSS feeds or a `Feed` for Atom feeds
instead.

=== "createWireFeed"

    ``` java
    import com.rometools.rome.feed.rss.Channel;
    import com.rometools.rome.feed.synd.SyndEntry;
    import com.rometools.rome.feed.synd.SyndEntryImpl;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.feed.synd.SyndFeedImpl;
    import com.rometools.rome.io.WireFeedOutput;

    public class WriteFeedWithTtl {

        public static void main(String[] args) throws Exception {
            SyndEntry entry = new SyndEntryImpl();
            entry.setTitle("First post");
            entry.setLink("https://example.org/first-post");

            SyndFeed feed = new SyndFeedImpl();
            feed.setFeedType("rss_2.0");
            feed.setTitle("Example feed");
            feed.setLink("https://example.org/");
            feed.setDescription("News from example.org");
            feed.getEntries().add(entry);

            // convert the feed to the RSS model to set elements that SyndFeed does not support
            Channel channel = (Channel) feed.createWireFeed();
            channel.setTtl(60);

            System.out.println(new WireFeedOutput().outputString(channel));
        }

    }
    ```

=== "Channel (RSS)"

    ``` java
    import com.rometools.rome.feed.rss.Channel;
    import com.rometools.rome.feed.rss.Item;
    import com.rometools.rome.io.WireFeedOutput;

    public class WriteWireFeed {

        public static void main(String[] args) throws Exception {
            Item item = new Item();
            item.setTitle("First post");
            item.setLink("https://example.org/first-post");

            Channel channel = new Channel("rss_2.0");
            channel.setTitle("Example feed");
            channel.setLink("https://example.org/");
            channel.setDescription("News from example.org");
            channel.setTtl(60);
            channel.getItems().add(item);

            System.out.println(new WireFeedOutput().outputString(channel));
        }

    }
    ```

=== "Feed (Atom)"

    ``` java
    import com.rometools.rome.feed.atom.Entry;
    import com.rometools.rome.feed.atom.Feed;
    import com.rometools.rome.feed.atom.Link;
    import com.rometools.rome.feed.atom.Person;
    import com.rometools.rome.io.WireFeedOutput;

    import java.util.Date;

    public class WriteAtomWireFeed {

        public static void main(String[] args) throws Exception {
            Person author = new Person();
            author.setName("Jane Doe");

            Link link = new Link();
            link.setHref("https://example.org/first-post");

            Entry entry = new Entry();
            entry.setId("https://example.org/first-post");
            entry.setTitle("First post");
            entry.setUpdated(new Date());
            entry.setRights("Copyright 2026 Jane Doe");
            entry.getAuthors().add(author);
            entry.getAlternateLinks().add(link);

            Feed feed = new Feed("atom_1.0");
            feed.setId("https://example.org/");
            feed.setTitle("Example feed");
            feed.setUpdated(new Date());
            feed.getEntries().add(entry);

            System.out.println(new WireFeedOutput().outputString(feed));
        }

    }
    ```

## Output options

`SyndFeedOutput` and `WireFeedOutput` can write a feed in the following ways:

| Method         | Output                 | Typical use case |
| -------------- | ---------------------- | ---------------- |
| `output`       | `java.io.Writer`       | The feed is written to a file or an HTTP response. ROME doesn't close the `Writer`. |
| `output`       | `java.io.File`         | The feed is written to a local file. Prefer a `Writer`, because ROME ignores the declared encoding when writing to a `File`, see [Known issues](../help/known-issues.md#general). |
| `outputString` | `java.lang.String`     | The feed is returned by a web framework such as Spring, stored in a database or logged. |
| `outputW3CDom` | `org.w3c.dom.Document` | The feed is processed further with the XML tools of the JDK. |
| `outputJDom`   | `org.jdom2.Document`   | The feed is modified with JDOM before writing it. |

The output can be configured with the following options:

| Option        | Default | Description |
| ------------- | ------- | ----------- |
| `setFeedType` | None    | Method of the feed that selects the format, for example `atom_1.0` or `rss_2.0`. Required, see [Feed formats](feed-formats/index.md#overview) for all feed types. |
| `setEncoding` | `UTF-8` | Method of the feed that sets the encoding declared in the XML header, for example `ISO-8859-1`. |
| `prettyPrint` | `true`  | Last argument of `output` and `outputString`, for example `outputString(feed, false)`. Formats the XML with line breaks and indentation. `false` also affects whitespace in contents, see [Known issues](../help/known-issues.md#whitespace-in-contents-is-removed-without-formatting). |

When you write to a `Writer`, make sure that it uses the declared encoding, for example
`Files.newBufferedWriter(path, StandardCharsets.UTF_8)` or
`new OutputStreamWriter(outputStream, StandardCharsets.UTF_8)`.

If a web application returns the feed, set the `Content-Type` of the response to the format and
the declared encoding, for example `application/rss+xml; charset=UTF-8` or
`application/atom+xml; charset=UTF-8`.

## Error handling

The following exceptions can occur when writing a feed:

| Exception                  | Cause |
| -------------------------- | ----- |
| `IOException`              | The file or `Writer` can't be written. |
| `FeedException`            | The feed violates the constraints of its format, for example because a required element is missing. |
| `IllegalArgumentException` | The feed type is missing or unknown, or a text contains characters that aren't allowed in XML, see [FAQ](../help/faq.md#invalid-characters). |

`IllegalArgumentException` is unchecked, so the compiler doesn't remind you to handle it.

ROME only checks the constraints of RSS feeds. They are listed under
[Feed formats](feed-formats/index.md).

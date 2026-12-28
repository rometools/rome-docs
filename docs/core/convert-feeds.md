---
icon: lucide/arrow-left-right
---

# Convert feeds

!!! danger "Don't republish feed content unchecked"

    Feeds can contain malicious HTML or JavaScript, which ROME copies to the converted feed.
    Before publishing feeds from other sources, sanitize their content, for example with
    [jsoup](https://jsoup.org/cookbook/cleaning-html/safelist-sanitizer) or a similar tool.

Converting a feed combines [reading](read-feeds.md) and [writing](write-feeds.md) a feed. All
information on these two pages, such as the input and output options, also applies here.

To convert a feed, read it with `SyndFeedInput`, change its format with
`setFeedType` and write it with `SyndFeedOutput`:

``` java
import com.rometools.rome.feed.synd.SyndFeed;
import com.rometools.rome.io.SyndFeedInput;
import com.rometools.rome.io.SyndFeedOutput;
import com.rometools.rome.io.XmlReader;

import java.io.File;
import java.io.Writer;
import java.nio.file.Files;
import java.nio.file.Paths;

public class ConvertFeed {

    public static void main(String[] args) throws Exception {
        try (XmlReader reader = new XmlReader(new File("rss.xml"))) {
            SyndFeed feed = new SyndFeedInput().build(reader);
            feed.setFeedType("atom_1.0");

            try (Writer writer = Files.newBufferedWriter(Paths.get("atom.xml"))) {
                new SyndFeedOutput().output(feed, writer);
            }
        }
    }

}
```

## Missing elements

Some elements are required in one format but optional in the other. Add missing values before
writing the feed. The required elements of each format are listed under
[Feed formats](feed-formats/index.md).

The following elements are often missing:

- **Atom to RSS:** The description of the feed, which ROME reports with a `FeedException`, and the
  publication date of the entries. Many Atom entries only contain the date of the last change,
  which isn't written to RSS, see
  [FAQ](../help/faq.md#date-missing-after-converting-atom-to-rss).
- **RSS to Atom:** The ID and the date of the feed as well as the IDs, links, dates and authors of
  the entries. ROME doesn't check Atom feeds and writes an invalid feed without an error.

=== "Atom to RSS"

    ``` java
    import com.rometools.rome.feed.synd.SyndEntry;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.io.SyndFeedInput;
    import com.rometools.rome.io.SyndFeedOutput;
    import com.rometools.rome.io.XmlReader;

    import java.io.File;

    public class ConvertAtomToRss {

        public static void main(String[] args) throws Exception {
            try (XmlReader reader = new XmlReader(new File("atom.xml"))) {
                SyndFeed feed = new SyndFeedInput().build(reader);
                feed.setFeedType("rss_2.0");

                // RSS requires a description of the feed
                if (feed.getDescription() == null) {
                    feed.setDescription(feed.getTitle());
                }

                // Atom entries often only have an updated date, which RSS does not support
                for (SyndEntry entry : feed.getEntries()) {
                    if (entry.getPublishedDate() == null) {
                        entry.setPublishedDate(entry.getUpdatedDate());
                    }
                }

                System.out.println(new SyndFeedOutput().outputString(feed));
            }
        }

    }
    ```

=== "RSS to Atom"

    ``` java
    import com.rometools.rome.feed.synd.SyndEntry;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.io.SyndFeedInput;
    import com.rometools.rome.io.SyndFeedOutput;
    import com.rometools.rome.io.XmlReader;

    import java.io.File;
    import java.nio.charset.StandardCharsets;
    import java.util.Date;
    import java.util.UUID;

    public class ConvertRssToAtom {

        public static void main(String[] args) throws Exception {
            try (XmlReader reader = new XmlReader(new File("rss.xml"))) {
                SyndFeed feed = new SyndFeedInput().build(reader);
                feed.setFeedType("atom_1.0");

                // Atom requires an ID and a date of the feed
                if (feed.getUri() == null) {
                    feed.setUri(feed.getLink());
                }
                if (feed.getPublishedDate() == null) {
                    feed.setPublishedDate(new Date());
                }

                // Atom requires an ID, a link, a date and an author for each entry
                for (SyndEntry entry : feed.getEntries()) {
                    if (entry.getUri() == null) {
                        // the same text always results in the same ID
                        String text = entry.getDescription() == null
                                ? entry.getTitle() : entry.getDescription().getValue();
                        byte[] bytes = text.getBytes(StandardCharsets.UTF_8);
                        entry.setUri("urn:uuid:" + UUID.nameUUIDFromBytes(bytes));
                    }
                    if (entry.getLink() == null) {
                        entry.setLink(feed.getLink());
                    }
                    if (entry.getPublishedDate() == null) {
                        entry.setPublishedDate(feed.getPublishedDate());
                    }
                    if (entry.getAuthor().isEmpty()) {
                        entry.setAuthor(feed.getTitle());
                    }
                }

                System.out.println(new SyndFeedOutput().outputString(feed));
            }
        }

    }
    ```

## Loss of information

Elements that `SyndFeed` or the target format doesn't support are lost during the conversion.
Typical examples are:

- **RSS elements without equivalent in `SyndFeed`:** for example `ttl`, `cloud`, `textInput`,
  `rating` and `skipHours`.
- **Dates:** RSS has no date of the last change for entries. See
  [Date handling](advanced/date-handling.md#mapping-between-formats-and-syndfeed) for all dates.
- **Identifiers:** Most RSS versions have no identifier for the feed, and older versions have none
  for entries. See [URI mapping](advanced/uri-mapping.md).
- **Modules:** The data of a module is only written if the module supports the target format. See
  [Modules](../modules/index.md).

When converting Atom feeds, the link and the categories of the feed are also affected by bugs, see
[Known issues](../help/known-issues.md#atom-1-0).

## Error handling

When converting a feed, the exceptions described under
[Read feeds](read-feeds.md#error-handling) and
[Write feeds](write-feeds.md#error-handling) can occur. The following are typical:

| Exception                  | Cause |
| -------------------------- | ----- |
| `ParsingFeedException`     | The source feed isn't valid XML. |
| `FeedException`            | The target format requires an element that is missing in the source feed, or its limits for lengths or the number of entries are exceeded. |
| `IllegalArgumentException` | The source document isn't a supported feed, or the target format is unknown. |

`ParsingFeedException` is a subclass of `FeedException`. To distinguish between errors in the
source feed and in the target feed, catch it first.

When converting to Atom, missing elements don't cause an exception, because ROME only checks
the constraints of RSS feeds.

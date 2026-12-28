---
icon: lucide/layers
---

# Aggregate feeds

!!! danger "Don't republish feed content unchecked"

    Feeds can contain malicious HTML or JavaScript, which ROME copies to the aggregated feed.
    Before publishing feeds from other sources, sanitize their content, for example with
    [jsoup](https://jsoup.org/cookbook/cleaning-html/safelist-sanitizer) or a similar tool.

    If you process feeds from arbitrary sources, also follow the recommendations under
    [XML security](advanced/xml-security.md#further-recommendations).

Aggregating feeds combines [reading](read-feeds.md) several feeds and [writing](write-feeds.md) a
new feed with their entries. The feeds can have different formats, so the information under
[Convert feeds](convert-feeds.md) also applies here.

The following example combines the entries of two feeds, newest first:

``` java
import com.rometools.rome.feed.synd.SyndEntry;
import com.rometools.rome.feed.synd.SyndFeed;
import com.rometools.rome.feed.synd.SyndFeedImpl;
import com.rometools.rome.io.SyndFeedInput;
import com.rometools.rome.io.SyndFeedOutput;
import com.rometools.rome.io.XmlReader;

import java.io.File;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Comparator;
import java.util.List;

public class AggregateFeeds {

    public static void main(String[] args) throws Exception {
        List<SyndEntry> entries = new ArrayList<>();

        for (String file : Arrays.asList("feed1.xml", "feed2.xml")) {
            try (XmlReader reader = new XmlReader(new File(file))) {
                SyndFeed source = new SyndFeedInput().build(reader);

                // RSS expects a URL as source of the entries
                source.setUri(source.getLink());

                for (SyndEntry sourceEntry : source.getEntries()) {
                    // copy the entry, because it must not refer to the feed that contains it
                    SyndEntry entry = (SyndEntry) sourceEntry.clone();
                    entry.setSource(source);

                    // Atom entries often only have an updated date, which RSS does not support
                    if (entry.getPublishedDate() == null) {
                        entry.setPublishedDate(entry.getUpdatedDate());
                    }

                    entries.add(entry);
                }
            }
        }

        // newest entries first, entries without date last
        entries.sort(Comparator.comparing(SyndEntry::getPublishedDate,
                Comparator.nullsLast(Comparator.reverseOrder())));

        SyndFeed feed = new SyndFeedImpl();
        feed.setFeedType("rss_2.0");
        feed.setTitle("Aggregated feed");
        feed.setLink("https://example.org/");
        feed.setDescription("News from several feeds");
        feed.setEntries(entries);

        System.out.println(new SyndFeedOutput().outputString(feed));
    }

}
```

## Copy entries

Copy the entries with `clone` before you change them or add them to another feed. Otherwise, both
feeds share the same objects, and a change to an entry affects both feeds.

## Source of entries

`setSource` specifies which feed an entry comes from. ROME writes this information as `source` in
RSS 2.0 and Atom 1.0.

- **RSS 2.0:** The title and the URI of the feed are written. Because RSS expects a URL, the example
  sets the URI to the link of the feed.
- **Atom 1.0:** The metadata of the feed is written, including its ID. To keep the original ID, only
  call `setUri` if the feed has no URI.

Only set the source on copied entries. Otherwise, the feed and its entries refer to each other, see
[Known issues](../help/known-issues.md#feeds).

## Duplicates

The same entry can appear in several feeds. To detect duplicates, compare the entries by
`getUri`. See [URI mapping](advanced/uri-mapping.md) for how ROME determines the URI.

## Missing authors

Atom requires an author for each entry, unless the feed has one. If only the source feed has an
author, copy it to its entries. Otherwise, ROME writes an author with an empty name. Use
`setAuthors` with the `getAuthors` of Atom feeds and `setAuthor` with the `getAuthor` of RSS feeds.

## Modules

ROME only processes the data of most extensions, for example iTunes or Media RSS, if
`rome-modules` is part of the project. Whether the data is written also depends on the format of the
aggregated feed. See [Modules](../modules/index.md) for the supported formats of each module.

## Error handling

The exceptions described under [Convert feeds](convert-feeds.md#error-handling) can also occur when
aggregating feeds. Handle them separately for each source feed, so that a single broken feed
doesn't prevent the aggregated feed from being written.

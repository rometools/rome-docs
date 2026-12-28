# Simple List Extensions

The Simple List Extensions module marks a feed as a list and defines by which
elements its entries can be grouped and sorted.

The format was published by Microsoft in 2005. Normally, a feed only contains the
latest entries. A list, for example a wish list or a ranking, always contains all
entries, so feed readers have to handle it differently.

## Overview

| Property      | Value |
| ------------- | ----- |
| Namespace     | `http://www.microsoft.com/schemas/rss/core/2005` |
| Package       | `com.rometools.modules.sle` |
| Specification | [Simple List Extensions](https://web.archive.org/web/20090104070452/http://msdn.microsoft.com/en-us/xml/bb190612.aspx) |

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
    import com.rometools.modules.sle.SimpleListExtension;
    import com.rometools.modules.sle.types.Group;
    import com.rometools.modules.sle.types.Sort;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.io.SyndFeedInput;
    import com.rometools.rome.io.XmlReader;

    import java.io.File;

    public class ReadSimpleList {

        public static void main(String[] args) throws Exception {
            try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
                SyndFeed feed = new SyndFeedInput().build(reader);

                // null if the feed does not use the module
                SimpleListExtension list = (SimpleListExtension) feed.getModule(SimpleListExtension.URI);
                if (list != null) {
                    for (Group group : list.getGroupFields()) {
                        System.out.println("Group by " + group.getLabel());
                    }
                    for (Sort sort : list.getSortFields()) {
                        System.out.println("Sort by " + sort.getLabel());
                    }
                }
            }
        }

    }
    ```

=== "Write"

    ``` java
    import com.rometools.modules.sle.SimpleListExtension;
    import com.rometools.modules.sle.SimpleListExtensionImpl;
    import com.rometools.modules.sle.types.Group;
    import com.rometools.modules.sle.types.Sort;
    import com.rometools.rome.feed.synd.SyndEntry;
    import com.rometools.rome.feed.synd.SyndEntryImpl;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.feed.synd.SyndFeedImpl;
    import com.rometools.rome.io.SyndFeedOutput;
    import org.jdom2.Namespace;

    import java.io.Writer;
    import java.nio.file.Files;
    import java.nio.file.Paths;
    import java.util.Collections;
    import java.util.Date;

    public class WriteSimpleList {

        public static void main(String[] args) throws Exception {
            // entries can be grouped by author
            Group author = new Group(Namespace.NO_NAMESPACE, "author", "Author");
            // entries can be sorted by title, which is not the default order
            Sort title = new Sort(Namespace.NO_NAMESPACE, "title", Sort.TEXT_TYPE, "Title", false);

            SimpleListExtension list = new SimpleListExtensionImpl();
            // the feed always contains all entries
            list.setTreatAs("list");
            list.setGroupFields(new Group[] {author});
            list.setSortFields(new Sort[] {title});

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
            feed.getModules().add(list);

            try (Writer writer = Files.newBufferedWriter(Paths.get("feed.xml"))) {
                new SyndFeedOutput().output(feed, writer);
            }
        }

    }
    ```

=== "XML"

    ``` xml
    <?xml version="1.0" encoding="UTF-8"?>
    <rss xmlns:cf="http://www.microsoft.com/schemas/rss/core/2005" version="2.0">
      <channel>
        <title>Example feed</title>
        <link>https://example.org/</link>
        <description>News from example.org</description>
        <pubDate>Mon, 05 Jan 2026 09:00:00 GMT</pubDate>
        <cf:treatAs>list</cf:treatAs>
        <cf:listinfo>
          <cf:group element="author" label="Author" />
          <cf:sort element="title" label="Title" data-type="text" />
        </cf:listinfo>
        <item>
          <title>First post</title>
          <link>https://example.org/first-post</link>
          <pubDate>Mon, 05 Jan 2026 09:00:00 GMT</pubDate>
          <guid isPermaLink="false">https://example.org/first-post</guid>
        </item>
      </channel>
    </rss>
    ```

## Sort and group entries

`SleUtility` sorts and groups entries by the fields defined in the feed. The methods return a new
list, so the order of the feed doesn't change:

``` java
import com.rometools.modules.sle.SimpleListExtension;
import com.rometools.modules.sle.SleUtility;
import com.rometools.modules.sle.types.Sort;
import com.rometools.rome.feed.synd.SyndEntry;
import com.rometools.rome.feed.synd.SyndFeed;
import com.rometools.rome.io.SyndFeedInput;
import com.rometools.rome.io.XmlReader;

import java.io.File;
import java.util.List;

public class SortSimpleList {

    public static void main(String[] args) throws Exception {
        try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
            SyndFeed feed = new SyndFeedInput().build(reader);

            // null if the feed does not use the module
            SimpleListExtension list = (SimpleListExtension) feed.getModule(SimpleListExtension.URI);
            if (list != null) {
                for (Sort sort : list.getSortFields()) {
                    System.out.println("Sorted by " + sort.getLabel());

                    // true sorts in ascending order
                    List<SyndEntry> entries = SleUtility.sort(feed.getEntries(), sort, true);
                    for (SyndEntry entry : entries) {
                        System.out.println(entry.getTitle());
                    }
                }
            }
        }
    }

}
```

To group entries, use `SleUtility.group` or `SleUtility.sortAndGroup`.

!!! warning "Changed entries"

    ROME sorts and groups by the values that the entries had when the feed was read. If you change
    entries, call `SleUtility.initializeForSorting(feed)` before sorting or grouping them.

# OpenSearch

The OpenSearch module describes search results that are published as a feed, for
example the total number of results and the current page.

OpenSearch was developed by the Amazon subsidiary A9 and introduced in March 2005.
The idea was that websites and search engines publish their search results in a
uniform format.

## Overview

| Property      | Value |
| ------------- | ----- |
| Namespace     | `http://a9.com/-/spec/opensearch/1.1/` |
| Package       | `com.rometools.modules.opensearch` |
| Specification | [OpenSearch 1.1 Draft 6](https://github.com/dewitt/opensearch/blob/master/opensearch-1-1-draft-6.md) |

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
    import com.rometools.modules.opensearch.OpenSearchModule;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.io.SyndFeedInput;
    import com.rometools.rome.io.XmlReader;

    import java.io.File;

    public class ReadOpenSearch {

        public static void main(String[] args) throws Exception {
            try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
                SyndFeed feed = new SyndFeedInput().build(reader);

                // null if the feed does not use the module
                OpenSearchModule search = (OpenSearchModule) feed.getModule(OpenSearchModule.URI);
                if (search != null) {
                    System.out.println(search.getTotalResults());
                    System.out.println(search.getStartIndex());
                    System.out.println(search.getItemsPerPage());
                }
            }
        }

    }
    ```

=== "Write"

    ``` java
    import com.rometools.modules.opensearch.OpenSearchModule;
    import com.rometools.modules.opensearch.impl.OpenSearchModuleImpl;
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

    public class WriteOpenSearch {

        public static void main(String[] args) throws Exception {
            OpenSearchModule search = new OpenSearchModuleImpl();
            // the first 10 of 100 results
            search.setTotalResults(100);
            search.setStartIndex(1);
            search.setItemsPerPage(10);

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
            feed.getModules().add(search);

            try (Writer writer = Files.newBufferedWriter(Paths.get("feed.xml"))) {
                new SyndFeedOutput().output(feed, writer);
            }
        }

    }
    ```

=== "XML"

    ``` xml
    <?xml version="1.0" encoding="UTF-8"?>
    <rss xmlns:opensearch="http://a9.com/-/spec/opensearch/1.1/" version="2.0">
      <channel>
        <title>Example feed</title>
        <link>https://example.org/</link>
        <description>News from example.org</description>
        <pubDate>Mon, 05 Jan 2026 09:00:00 GMT</pubDate>
        <opensearch:itemsPerPage>10</opensearch:itemsPerPage>
        <opensearch:totalResults>100</opensearch:totalResults>
        <opensearch:startIndex>1</opensearch:startIndex>
        <item>
          <title>First post</title>
          <link>https://example.org/first-post</link>
          <pubDate>Mon, 05 Jan 2026 09:00:00 GMT</pubDate>
          <guid isPermaLink="false">https://example.org/first-post</guid>
        </item>
      </channel>
    </rss>
    ```

!!! note "Search query"

    To add the search query, create an `OSQuery`, for example with `setSearchTerms`, and add it
    with `addQuery`. Set the role as well, usually `setRole("request")`. Without a role, writing
    the feed fails with a `RequiredAttributeMissingException`.

!!! note "Description document"

    To refer to the OpenSearch description document of the search engine, create a `Link` from the
    package `com.rometools.rome.feed.atom`, set its address with `setHref` and its type with
    `setType("application/opensearchdescription+xml")`, and add it with `setLink`.

# Google Base

The Google Base module describes products and other items, for example with price,
brand and condition. The service Google Base has been discontinued, but its format is
still used for product data in
[Google Merchant Center](https://support.google.com/merchants/answer/14987622).

Google Base was launched in 2005 as a database to which users could add structured
content. It was replaced by Google Merchant Center in 2010.

!!! warning "Newer attributes are not supported"

    The module only supports the attributes of Google Base. Attributes that were added for
    Google Merchant Center, for example `availability` and `gtin`, are ignored when reading and
    can't be written.

## Overview

| Property      | Value |
| ------------- | ----- |
| Namespace     | `http://base.google.com/ns/1.0` |
| Package       | `com.rometools.modules.base` |
| Specification | [RSS 2.0 for Google Merchant Center](https://support.google.com/merchants/answer/14987622)<br>[Product data](https://support.google.com/merchants/answer/7052112) |

## Feed formats

|       | RSS 0.9x | RSS 1.0 | RSS 2.0 | Atom 0.3 | Atom 1.0 |
| ----- | -------- | ------- | ------- | -------- | -------- |
| Read  | No       | Yes     | Yes     | Yes      | Yes      |
| Write | No       | Yes     | Yes     | Yes      | No       |

## Installation

{% set artifact = "rome-modules" %}
{% include "installation.md" %}

## Example

=== "Read"

    ``` java
    import com.rometools.modules.base.GoogleBase;
    import com.rometools.rome.feed.synd.SyndEntry;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.io.SyndFeedInput;
    import com.rometools.rome.io.XmlReader;

    import java.io.File;

    public class ReadGoogleBase {

        public static void main(String[] args) throws Exception {
            try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
                SyndFeed feed = new SyndFeedInput().build(reader);

                for (SyndEntry entry : feed.getEntries()) {
                    // null if the entry does not use the module
                    GoogleBase product = (GoogleBase) entry.getModule(GoogleBase.URI);
                    if (product != null) {
                        System.out.println(product.getBrand());
                        System.out.println(product.getCondition());
                        System.out.println(product.getPrice());
                    }
                }
            }
        }

    }
    ```

=== "Write"

    ``` java
    import com.rometools.modules.base.GoogleBase;
    import com.rometools.modules.base.GoogleBaseImpl;
    import com.rometools.modules.base.types.FloatUnit;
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

    public class WriteGoogleBase {

        public static void main(String[] args) throws Exception {
            GoogleBase product = new GoogleBaseImpl();
            product.setBrand("Example Brand");
            product.setCondition("new");
            product.setPrice(new FloatUnit(19.99f, "EUR"));

            SyndEntry entry = new SyndEntryImpl();
            entry.setUri("https://example.org/first-post");
            entry.setTitle("First post");
            entry.setLink("https://example.org/first-post");
            entry.setPublishedDate(new Date());
            entry.getModules().add(product);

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
    <rss xmlns:g-core="http://base.google.com/ns/1.0" version="2.0">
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
          <g-core:price>19.99 EUR</g-core:price>
          <g-core:brand>Example Brand</g-core:brand>
          <g-core:condition>new</g-core:condition>
        </item>
      </channel>
    </rss>
    ```

## Custom tags

Custom tags contain values for which Google Base has no predefined element. They have
their own namespace `http://base.google.com/cns/1.0`.

=== "Read"

    ``` java
    import com.rometools.modules.base.CustomTag;
    import com.rometools.modules.base.CustomTags;
    import com.rometools.rome.feed.synd.SyndEntry;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.io.SyndFeedInput;
    import com.rometools.rome.io.XmlReader;

    import java.io.File;

    public class ReadCustomTags {

        public static void main(String[] args) throws Exception {
            try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
                SyndFeed feed = new SyndFeedInput().build(reader);

                for (SyndEntry entry : feed.getEntries()) {
                    // null if the entry does not use the module
                    CustomTags customTags = (CustomTags) entry.getModule(CustomTags.URI);
                    if (customTags != null) {
                        for (CustomTag tag : customTags.getValues()) {
                            System.out.println(tag.getName() + ": " + tag.getValue());
                        }
                    }
                }
            }
        }

    }
    ```

=== "Write"

    ``` java
    import com.rometools.modules.base.CustomTag;
    import com.rometools.modules.base.CustomTagImpl;
    import com.rometools.modules.base.CustomTags;
    import com.rometools.modules.base.CustomTagsImpl;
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

    public class WriteCustomTags {

        public static void main(String[] args) throws Exception {
            CustomTag color = new CustomTagImpl("color", "red");

            CustomTags customTags = new CustomTagsImpl();
            customTags.setValues(Collections.singletonList(color));

            SyndEntry entry = new SyndEntryImpl();
            entry.setUri("https://example.org/first-post");
            entry.setTitle("First post");
            entry.setLink("https://example.org/first-post");
            entry.setAuthor("Jane Doe");
            entry.setPublishedDate(new Date());
            entry.getModules().add(customTags);

            SyndFeed feed = new SyndFeedImpl();
            // ROME does not read custom tags in RSS 2.0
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

---
icon: lucide/rss
---

# Read feeds

!!! danger "Don't output feed content unchecked"

    Feeds can contain malicious HTML or JavaScript, which ROME doesn't remove. Never output
    their content on a website as is, but sanitize it first, for example with
    [jsoup](https://jsoup.org/cookbook/cleaning-html/safelist-sanitizer) or a similar tool.

## From file

Save any feed as `feed.xml` and read the file with the following code:

``` java
import com.rometools.rome.feed.synd.SyndFeed;
import com.rometools.rome.io.SyndFeedInput;
import com.rometools.rome.io.XmlReader;

import java.io.File;

public class ReadFeed {

    public static void main(String[] args) throws Exception {
        // XmlReader detects the encoding of the feed
        try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
            SyndFeed feed = new SyndFeedInput().build(reader);
            System.out.println(feed);
        }
    }

}
```

## From web

Download the feed with an HTTP client and pass the `InputStream` together with the
`Content-Type` to `XmlReader`:

``` java
import com.rometools.rome.feed.synd.SyndFeed;
import com.rometools.rome.io.SyndFeedInput;
import com.rometools.rome.io.XmlReader;

import java.io.InputStream;
import java.net.URI;
import java.net.URL;
import java.net.URLConnection;

public class ReadFeedFromWeb {

    public static void main(String[] args) throws Exception {
        URL url = new URI("https://example.org/feed.xml").toURL();
        URLConnection connection = url.openConnection();
        InputStream inputStream = connection.getInputStream();
        String contentType = connection.getContentType();

        // use UTF-8 if neither the Content-Type nor the feed declares an encoding
        try (XmlReader reader = new XmlReader(inputStream, contentType, true, "UTF-8")) {
            SyndFeed feed = new SyndFeedInput().build(reader);
            System.out.println(feed);
        }
    }

}
```

!!! info "Why pass the Content-Type?"

    A server can declare the character encoding of a feed in the `Content-Type` header, for
    example `application/rss+xml; charset=ISO-8859-1`. If the feed itself does not declare an
    encoding, `XmlReader` needs this header to choose the right one. Otherwise, special
    characters such as umlauts may be read incorrectly.

    If neither the header nor the feed declares an encoding, `XmlReader` uses the last argument,
    `"UTF-8"`. Without it, ROME reads feeds with the content type `text/xml` as US-ASCII.

!!! tip "Real-world applications"

    The example is kept simple. In a real application, use a dedicated HTTP client and consider
    the following:

    - **Timeouts:** Limit how long the client waits for a connection and for the response.
    - **Redirects:** Make sure that the client follows redirects, including those from HTTP to
      HTTPS.
    - **Errors:** Check the status code and handle the exceptions described under
      [Error handling](#error-handling). Servers can also return an HTML page instead of a feed.
    - **Conditional requests:** Avoid downloading unchanged feeds again, see
      [Conditional requests](#conditional-requests).
    - **Security:** Limit the size of the response and check URLs entered by users, see
      [XML security](advanced/xml-security.md#further-recommendations).

## Conditional requests

If you read a feed regularly, only download it if it has changed. Store the headers `ETag` and
`Last-Modified` of each response and send them with the next request. If the feed hasn't changed, the
server responds with the status code 304 and without content:

``` java
import com.rometools.rome.feed.synd.SyndFeed;
import com.rometools.rome.io.SyndFeedInput;
import com.rometools.rome.io.XmlReader;

import java.net.HttpURLConnection;
import java.net.URI;

public class ReadChangedFeed {

    public static void main(String[] args) throws Exception {
        // headers of the previous response, for example from a database, null for the first request
        String etag = null;
        String lastModified = null;

        HttpURLConnection connection =
                (HttpURLConnection) new URI("https://example.org/feed.xml").toURL().openConnection();
        if (etag != null) {
            connection.setRequestProperty("If-None-Match", etag);
        }
        if (lastModified != null) {
            connection.setRequestProperty("If-Modified-Since", lastModified);
        }

        if (connection.getResponseCode() == HttpURLConnection.HTTP_NOT_MODIFIED) {
            System.out.println("The feed has not changed");
            return;
        }

        try (XmlReader reader = new XmlReader(
                connection.getInputStream(), connection.getContentType(), true, "UTF-8")) {
            SyndFeed feed = new SyndFeedInput().build(reader);
            System.out.println(feed);
        }

        // store these values for the next request, but only if the feed was read successfully
        System.out.println(connection.getHeaderField("ETag"));
        System.out.println(connection.getHeaderField("Last-Modified"));
    }

}
```

## From other sources

`SyndFeedInput` and `WireFeedInput` also accept the following sources:

| Type                      | Typical use case |
| ------------------------- | ---------------- |
| `java.io.Reader`          | The feed is already available as text, for example in a `String` or a database. |
| `java.io.File`            | The feed is a local file that uses the default encoding of the Java runtime. Prefer `XmlReader`, which detects the encoding. |
| `org.xml.sax.InputSource` | The feed comes from a library or framework that works with SAX. The XML healer, which corrects common XML errors, is not applied. |
| `org.w3c.dom.Document`    | The feed has already been parsed with the XML parser of the JDK. |
| `org.jdom2.Document`      | The feed has already been parsed or modified with JDOM. |

!!! tip "InputStream"

    If you have an `InputStream`, wrap it in an `XmlReader`:
    `build(new XmlReader(inputStream))`.

## Format-specific data

`SyndFeed` doesn't contain all elements of the original format. To access them, either enable
`preserveWireFeed` or use `WireFeedInput`.

With `preserveWireFeed`, you get the original feed in addition to the common model. The
original entries are available with `SyndEntry.getWireEntry`. Both models are kept in memory
and are independent of each other, so changes to the `SyndFeed` don't affect the original
feed.

If you don't need the common model, use `WireFeedInput` instead. It returns a `Channel` for
RSS feeds and a `Feed` for Atom feeds.

=== "preserveWireFeed"

    ``` java
    import com.rometools.rome.feed.WireFeed;
    import com.rometools.rome.feed.atom.Entry;
    import com.rometools.rome.feed.atom.Feed;
    import com.rometools.rome.feed.rss.Channel;
    import com.rometools.rome.feed.rss.Item;
    import com.rometools.rome.feed.synd.SyndEntry;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.io.SyndFeedInput;
    import com.rometools.rome.io.XmlReader;

    import java.io.File;

    public class ReadFeedWithOriginal {

        public static void main(String[] args) throws Exception {
            SyndFeedInput input = new SyndFeedInput();
            // required for originalWireFeed and getWireEntry, which otherwise return null
            input.setPreserveWireFeed(true);

            try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
                SyndFeed syndFeed = input.build(reader);
                System.out.println(syndFeed.getTitle());

                // the original feed is a Channel for RSS and a Feed for Atom
                WireFeed wireFeed = syndFeed.originalWireFeed();
                if (wireFeed instanceof Channel) {
                    Channel channel = (Channel) wireFeed;
                    System.out.println(channel.getTtl());

                    // Alternative A: access the original items via the original feed
                    for (Item item : channel.getItems()) {
                        System.out.println(item.getGuid());
                    }
                } else if (wireFeed instanceof Feed) {
                    Feed feed = (Feed) wireFeed;
                    System.out.println(feed.getUpdated());

                    // Alternative A: access the original entries via the original feed
                    for (Entry entry : feed.getEntries()) {
                        System.out.println(entry.getRights());
                    }
                }

                // Alternative B: access the original items or entries via the common model
                for (SyndEntry syndEntry : syndFeed.getEntries()) {
                    Object wireEntry = syndEntry.getWireEntry();
                    if (wireEntry instanceof Item) {
                        Item item = (Item) wireEntry;
                        System.out.println(item.getGuid());
                    } else if (wireEntry instanceof Entry) {
                        Entry entry = (Entry) wireEntry;
                        System.out.println(entry.getRights());
                    }
                }
            }
        }

    }
    ```

=== "WireFeedInput"

    ``` java
    import com.rometools.rome.feed.WireFeed;
    import com.rometools.rome.feed.atom.Entry;
    import com.rometools.rome.feed.atom.Feed;
    import com.rometools.rome.feed.rss.Channel;
    import com.rometools.rome.feed.rss.Item;
    import com.rometools.rome.io.WireFeedInput;
    import com.rometools.rome.io.XmlReader;

    import java.io.File;

    public class ReadWireFeed {

        public static void main(String[] args) throws Exception {
            try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
                // the feed is a Channel for RSS and a Feed for Atom
                WireFeed wireFeed = new WireFeedInput().build(reader);
                if (wireFeed instanceof Channel) {
                    Channel channel = (Channel) wireFeed;
                    System.out.println(channel.getTtl());

                    for (Item item : channel.getItems()) {
                        System.out.println(item.getGuid());
                    }
                } else if (wireFeed instanceof Feed) {
                    Feed feed = (Feed) wireFeed;
                    System.out.println(feed.getUpdated());

                    for (Entry entry : feed.getEntries()) {
                        System.out.println(entry.getRights());
                    }
                }
            }
        }

    }
    ```

## Foreign markup

Feeds can contain elements of extensions for which ROME has no [module](../modules/index.md). They
are available as JDOM elements with `getForeignMarkup` of the feed or entry:

``` java
import com.rometools.rome.feed.synd.SyndEntry;
import com.rometools.rome.feed.synd.SyndFeed;
import com.rometools.rome.io.SyndFeedInput;
import com.rometools.rome.io.XmlReader;
import org.jdom2.Element;

import java.io.File;

public class ReadForeignMarkup {

    public static void main(String[] args) throws Exception {
        try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
            SyndFeed feed = new SyndFeedInput().build(reader);

            for (SyndEntry entry : feed.getEntries()) {
                for (Element element : entry.getForeignMarkup()) {
                    System.out.println(element.getQualifiedName() + ": " + element.getText());
                }
            }
        }
    }

}
```

When the feed is converted or written, most of these elements are preserved.

## Input options

`SyndFeedInput` and `WireFeedInput` can be configured with constructor parameters and methods.

The constructor without parameters uses the default values. To change them, use the constructor
with both parameters, for example `new SyndFeedInput(false, Locale.FRANCE)`:

| Parameter  | Default     | Description |
| ---------- | ----------- | ----------- |
| `validate` | `false`     | Has no effect, because ROME doesn't implement validation. Pass `false`. |
| `locale`   | `Locale.US` | Language of day and month names in dates, see [Date handling](advanced/date-handling.md#locale). |

Call the following methods before `build`:

| Method                | Default | Description |
| --------------------- | ------- | ----------- |
| `setXmlHealerOn`      | `true`  | Corrects common XML errors before parsing: removes whitespace and comments before the XML declaration, escapes unescaped `&` characters and replaces HTML entities such as `&nbsp;`. Only applies to feeds read from a `Reader` or `File`. |
| `setAllowDoctypes`    | `false` | Allows DOCTYPE declarations, which RSS 0.91 Netscape feeds require. Only enable it for trusted sources, see [XML security](advanced/xml-security.md#allowing-doctype-declarations). |
| `setPreserveWireFeed` | `false` | Keeps the original feed in addition to the common model, see [Format-specific data](#format-specific-data). Only available in `SyndFeedInput`. |

## Error handling

The following exceptions can occur when reading a feed:

| Exception                  | Cause |
| -------------------------- | ----- |
| `IOException`              | The file or stream can't be read, or its encoding isn't supported. |
| `ParsingFeedException`     | The feed is empty, isn't valid XML, contains a DOCTYPE declaration or declares [too many namespaces](advanced/xml-security.md#configuring-the-namespace-limit). `getLineNumber` and `getColumnNumber` return the position of the error, or `-1` if it is unknown. |
| `IllegalArgumentException` | The document is valid XML, but not a supported feed, for example an HTML page. |

`ParsingFeedException` is a subclass of `FeedException`. `IllegalArgumentException` is
unchecked, so the compiler doesn't remind you to handle it.

If the connection breaks while ROME is reading the feed, a `ParsingFeedException` with the
message `Invalid XML` is thrown, although the feed itself may be valid. In this case, `getCause`
returns the original `IOException`.

Missing elements and invalid dates don't cause an exception. The corresponding methods
of `SyndFeed` and `SyndEntry` return `null` or an empty list. Only `SyndEntry.getAuthor` returns
an empty string if the author is missing, so check it with `isEmpty`.

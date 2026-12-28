---
icon: lucide/circle-question-mark
---

# FAQ

## General

??? question "How do I upgrade from an older version?"

    Follow the [upgrade guides](../releases/upgrade-guides/index.md). They also cover versions with
    the old package `com.sun.syndication`.

??? question "Is ROME thread-safe?"

    Feeds aren't thread-safe. Don't change a feed while other threads are using it, but change a
    copy created with `clone`. Create a new `SyndFeedInput` or `SyndFeedOutput` for each feed. This
    is cheap, because ROME caches the parsers and generators.

??? question "Which Java version does ROME require?"

    ROME {{ rome_version }} requires Java 8 or higher, see
    [Installation](../core/installation.md#prerequisites).

??? question "Why does SLF4J print a warning?"

    No SLF4J provider is installed, or the provider only supports SLF4J 1.7, for example Logback
    1.2. ROME still works, but its log output is discarded. Install a provider for SLF4J 2, such
    as Logback 1.3 or later, see [Installation](../core/installation.md#prerequisites).

## Reading feeds

??? question "Can ROME read very large feeds?"

    ROME loads the whole feed into memory and doesn't support streaming. Feeds with hundreds of
    thousands of entries can therefore require several gigabytes of memory. Split such feeds
    before reading them or process them with a streaming parser such as StAX.

??? question "How do I access elements that SyndFeed doesn't support?"

    For extensions such as the iTunes tags, use the [modules](../modules/index.md). For elements
    of the feed format itself, use the
    [original feed](../core/read-feeds.md#format-specific-data). Elements of extensions without a
    module are available as [foreign markup](../core/advanced/common-classes.md#foreign-markup).

??? question "How do I read a feed from the web?"

    Open a connection to the feed and pass the response to `XmlReader`, see
    [Read feeds](../core/read-feeds.md#from-web).

??? question "Why are special characters displayed incorrectly?"

    The feed was probably read with the wrong character encoding. Read it with `XmlReader` and
    pass the header `Content-Type` for feeds from the web, see
    [Read feeds](../core/read-feeds.md#from-web).

    If special characters are still replaced by `�`, the feed may not specify an encoding, see
    [Feeds without encoding are read as US-ASCII](known-issues.md#feeds-without-encoding-are-read-as-us-ascii).

??? question "Why can't a feed with a DOCTYPE be read?"

    ROME rejects DOCTYPE declarations for security reasons. This also affects all feeds in
    RSS 0.91 Netscape. For trusted feeds, they can be allowed, see
    [XML security](../core/advanced/xml-security.md#allowing-doctype-declarations).

??? question "Why does reading a feed fail with 'Document declares more than 100 distinct namespaces'?"

    ROME limits the number of namespaces for security reasons. If your feeds need more, you can
    raise the limit, see
    [XML security](../core/advanced/xml-security.md#configuring-the-namespace-limit).

??? question "Why does reading a feed fail with 'Invalid document'?"

    The document is valid XML, but not a format that ROME supports. Typical causes:

    - The server returned an HTML page instead of the feed, for example an error or login page.
    - The document isn't a feed, but for example a sitemap.
    - The document is an OPML file and the dependency `rome-opml` is missing, see
      [OPML](../opml/index.md).

??? question "Why does reading a feed fail with 'Premature end of file'?"

    The document is empty, usually because the download failed. Check the status code of the
    response and whether the HTTP client follows redirects. Some servers also reject requests
    without the header `User-Agent`.

??? question "Why is a date null?"

    Either the date is missing in the feed or ROME doesn't know its format. You can add further
    formats and change the language of day and month names, see
    [Date handling](../core/advanced/date-handling.md#extra-date-formats).

## Writing feeds

??? question "Why are CDATA sections escaped?"

    ROME treats all values as text and escapes them when writing the feed. If a value contains
    `<![CDATA[` and `]]>`, these markers are escaped as well and become part of the text. Set
    the HTML without them, for example `setValue("<p>My first post.</p>")`.

??? question "Why does writing a feed fail with 'is not a legal XML character'?"

    [](){ #invalid-characters style="scroll-margin-top: 6.5rem" }

    XML doesn't allow most control characters, for example `\u0001`. They can get into a text
    when it is copied from another program or read from a database. Remove them before you set
    the text:

    ``` java
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.feed.synd.SyndFeedImpl;
    import com.rometools.rome.io.SyndFeedOutput;

    public class RemoveInvalidCharacters {

        // all characters that are not allowed in XML 1.0
        private static final String INVALID_CHARACTERS =
                "[^\\t\\n\\r\\x{20}-\\x{D7FF}\\x{E000}-\\x{FFFD}\\x{10000}-\\x{10FFFF}]";

        public static void main(String[] args) throws Exception {
            String title = "Example\u0001 feed";

            SyndFeed feed = new SyndFeedImpl();
            feed.setFeedType("rss_2.0");
            feed.setTitle(title.replaceAll(INVALID_CHARACTERS, ""));
            feed.setLink("https://example.org/");
            feed.setDescription("News from example.org");

            System.out.println(new SyndFeedOutput().outputString(feed));
        }

    }
    ```

??? question "Why does writing a feed throw a FeedException?"

    A required element is missing or a value is too short or too long. The requirements of each
    format are listed under [Feed formats](../core/feed-formats/index.md).

??? question "Why is the date missing after converting Atom to RSS?"

    [](){ #date-missing-after-converting-atom-to-rss style="scroll-margin-top: 6.5rem" }

    In Atom 1.0, `published` is optional, and many entries only contain `updated`. ROME only writes
    the publication date to RSS. Copy the date before writing the feed:
    `entry.setPublishedDate(entry.getUpdatedDate())`.

## Modules and packaging

??? question "Can I use ROME in a GraalVM native image?"

    Yes, `rome` works without further configuration. With `rome-modules` or `rome-opml`, reading
    feeds fails with a `ClassNotFoundException`, because these JARs don't contain any
    configuration for GraalVM.

    To use them, register all classes listed in their `rome.properties` files for reflection,
    including their constructors without parameters. The same applies to your own plugins.

??? question "Why do modules or OPML no longer work in a fat JAR?"

    `rome-modules` and `rome-opml` both contain a file named `rome.properties`. If a tool such as
    Maven Shade or Gradle Shadow merges all dependencies into a single JAR, only one of these
    files may be kept. The same applies if your project has its own `rome.properties`.

    Create a `rome.properties` in your project that contains the entries of all files, and make
    sure that it is the one included in the JAR. If a key such as `WireFeedParser.classes` exists
    in several files, combine its values, separated by spaces. Otherwise, only the last value is
    used.

    Executable JARs of Spring Boot aren't affected, because they contain the original JARs.

??? question "Why does getModule return null?"

    Either the feed doesn't use the module or ROME doesn't know it. Most modules require the
    dependency `rome-modules`, and some have to be registered first, see
    [Modules](../modules/index.md).

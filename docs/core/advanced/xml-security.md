# XML security

Feeds are XML documents, and very often they come from sources you do not control. A malicious feed can try to exploit features of XML parsers, for example to read local files, to make your server send requests to internal systems, or to exhaust its memory. ROME's parsing is hardened against these attacks by default. This page explains what ROME does, which options exist and what you should do in addition.

## Secure defaults

`SyndFeedInput` and `WireFeedInput` (and therefore everything built on them) parse feeds with a SAX parser that ROME configures as follows:

| Protection | Setting | Protects against |
| --- | --- | --- |
| `DOCTYPE` declarations are rejected | SAX feature `http://apache.org/xml/features/disallow-doctype-decl` = `true` | XML External Entity (XXE) attacks, entity expansion ("billion laughs") attacks and any other DTD-based attack. A document with a `DOCTYPE` fails with a `ParsingFeedException`. |
| External general and parameter entities are disabled | `http://xml.org/sax/features/external-general-entities` and `.../external-parameter-entities` = `false` | Reading local files or remote URLs through entities, even if `DOCTYPE`s are allowed. |
| External DTDs are not loaded | `http://apache.org/xml/features/nonvalidating/load-external-dtd` = `false`, plus an entity resolver that returns an empty document for `.dtd` system IDs | Server-side request forgery (SSRF) and slow or blocked parsing caused by fetching DTDs. |
| Entity references are not expanded by JDOM | `SAXBuilder.setExpandEntities(false)` | Further reduces the impact of entities. |
| The number of namespace declarations is limited | at most 100 distinct namespace declarations per document (configurable, see below) | Memory exhaustion: JDOM keeps every namespace it sees in a static cache that is never cleared, so a feed with millions of unique namespaces would fill the heap permanently. |

Each parse uses its own, freshly configured SAX parser, so settings never leak from one `SyndFeedInput` to another.

The same hardened configuration is used by `Atom10Parser.parseEntry(...)`, which parses single Atom entries.

Always use the latest ROME release when you process untrusted feeds.

## Allowing DOCTYPE declarations

Some legitimate feeds contain a `DOCTYPE`. Most importantly, **RSS 0.91 Netscape** feeds are *identified* by their `DOCTYPE` (`-//Netscape Communications//DTD RSS 0.91//EN`), so they cannot be parsed at all while `DOCTYPE`s are rejected:

``` text
com.rometools.rome.io.ParsingFeedException: Invalid XML: Error on line 2: DOCTYPE is disallowed when the
feature "http://apache.org/xml/features/disallow-doctype-decl" set to true.
```

You can allow `DOCTYPE` declarations per `SyndFeedInput` (or `WireFeedInput`). This example reads the file `feed.xml` in the working directory:

``` java
import java.io.File;

import com.rometools.rome.feed.synd.SyndFeed;
import com.rometools.rome.io.SyndFeedInput;
import com.rometools.rome.io.XmlReader;

public class AllowDoctypes {

    public static void main(String[] args) throws Exception {
        SyndFeedInput input = new SyndFeedInput();
        input.setAllowDoctypes(true);

        try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
            SyndFeed feed = input.build(reader);
            System.out.println(feed.getFeedType() + ": " + feed.getTitle());
        }
    }
}
```

!!! warning

    Only allow `DOCTYPE`s for feeds from sources you trust. External entities and external DTDs remain disabled, but internal entity declarations are processed by the XML parser. The JDK's XML parser limits entity expansion (system properties such as `jdk.xml.entityExpansionLimit` and `jdk.xml.totalEntitySizeLimit`; the defaults depend on the Java version), but a parser from another library on the classpath may behave differently.

A safer approach than allowing `DOCTYPE`s globally is to retry with `setAllowDoctypes(true)` only for feeds that you know need it, for example a fixed list of trusted RSS 0.91 sources.

## Configuring the namespace limit

The limit of distinct namespace declarations (prefix and URI pairs) per document is configured with the `xml.namespaces.max` property. ROME's built-in `rome.properties` sets it to `100`. Override it in a `rome.properties` file in the root of your classpath (for example `src/main/resources/rome.properties`):

``` properties
# Allow up to 250 namespace declarations per feed
xml.namespaces.max=250
```

A negative value disables the limit. If several `rome.properties` files define the property, the last one loaded wins. Documents that exceed the limit are rejected with a `ParsingFeedException`:

``` text
Document declares more than 100 distinct namespaces. If your feeds legitimately need more namespaces,
you can raise the limit with the property 'xml.namespaces.max' in a rome.properties file on the
classpath (a negative value disables it). The limit is configured globally and applied to each feed
separately.
```

Real feeds rarely use more than a dozen namespaces, so the default should rarely need to be changed. See [Plugin mechanism](plugin-mechanism.md) for how `rome.properties` files are found.

## When ROME's parser configuration does not apply

The protections above apply when ROME parses the XML itself, that is when you call `build(Reader)`, `build(File)` or `build(InputSource)`. If you parse the document yourself and pass the result to ROME with `build(org.w3c.dom.Document)` or `build(org.jdom2.Document)`, your own parser configuration is used. In that case configure your parser securely, for example following the [OWASP XML External Entity Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html).

## Further recommendations

ROME only parses the document you give it. When your application fetches feeds from URLs, especially URLs supplied by users, also take care of the following:

- **Fetch feeds with a proper HTTP client** instead of the deprecated `XmlReader(URL)` constructors, so you control timeouts, redirects and response sizes.
- **Limit the size of the response.** ROME builds the complete document tree in memory. Reject or truncate responses above a sensible limit (a few megabytes are plenty for feeds) before you hand the stream to ROME.
- **Prevent SSRF.** If users can submit feed URLs, make sure they cannot point your server to internal addresses (`localhost`, private networks, cloud metadata endpoints), also after redirects.
- **Sanitize content.** Titles, descriptions and contents can contain arbitrary HTML and JavaScript. Sanitize them before rendering them in a web page.
- **Mind the XML healer.** The healer (`setXmlHealerOn`, enabled by default) only rewrites the character stream (leading whitespace and comments, unescaped `&` characters, HTML entities); it does not weaken the parser configuration.

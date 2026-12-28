# XML security

Feeds often come from sources that you don't control. Malicious feeds can use features of XML to
read local files, send requests to internal systems or exhaust the memory. ROME protects against
these attacks by default.

Always use the latest version of ROME to read feeds from untrusted sources.

## Protection

| Protection | Prevents |
| ---------- | -------- |
| DOCTYPE declarations are rejected. | All attacks with entities and DTDs, for example XML External Entity (XXE) and "billion laughs" |
| External entities are disabled. | Access to local files and URLs, even if DOCTYPE declarations are allowed |
| External DTDs aren't loaded. | Requests to internal systems (SSRF) and delays while loading DTDs, even if DOCTYPE declarations are allowed |
| A feed can declare at most 100 different namespaces. | Exhausted memory, because JDOM keeps all namespaces in memory permanently |

If a feed contains a DOCTYPE declaration or too many namespaces, ROME throws a
`ParsingFeedException`.

The protection only applies if ROME reads the XML itself. If you pass a W3C DOM or JDOM document to
`build`, the XML has already been read by your own parser. In this case, configure the parser
securely, see
[OWASP](https://cheatsheetseries.owasp.org/cheatsheets/XML_External_Entity_Prevention_Cheat_Sheet.html).

## Allowing DOCTYPE declarations

Some feeds contain a DOCTYPE declaration. It is required in [RSS 0.91
Netscape](../feed-formats/rss-0-91.md), so these feeds can't be read by default. To allow DOCTYPE
declarations, call `setAllowDoctypes`:

``` java
import com.rometools.rome.feed.synd.SyndFeed;
import com.rometools.rome.io.SyndFeedInput;
import com.rometools.rome.io.XmlReader;

import java.io.File;

public class AllowDoctypes {

    public static void main(String[] args) throws Exception {
        SyndFeedInput input = new SyndFeedInput();
        input.setAllowDoctypes(true);

        try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
            SyndFeed feed = input.build(reader);
            System.out.println(feed.getTitle());
        }
    }

}
```

!!! warning "Only allow DOCTYPE declarations for trusted sources"

    External entities and DTDs remain disabled, but entities that are declared in the feed itself
    are processed. Java limits their expansion, but other XML parsers on the classpath may not.

## Configuring the namespace limit

Feeds rarely use more than a dozen namespaces. If you need more than 100, create the following file
in your project:

``` properties title="src/main/resources/rome.properties"
xml.namespaces.max=250
```

The limit applies to each feed separately. A negative value disables it.

## Further recommendations

If your application downloads feeds, also consider the following:

- **Timeouts and redirects:** Use an HTTP client with which you can control both. Don't use the
  deprecated constructors of `XmlReader` with a `URL`.
- **Size:** ROME loads the whole feed into memory. Limit the size of the response, for example to a
  few megabytes.
- **Internal addresses:** If users can enter the URLs of feeds, make sure that they don't point to
  internal systems, for example `localhost`, private networks or metadata services of cloud
  providers. Also check the target of redirects.
- **Content:** Texts can contain malicious HTML or JavaScript. Sanitize them before displaying them
  on a website, see [Read feeds](../read-feeds.md).

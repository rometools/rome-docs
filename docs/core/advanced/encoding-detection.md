# Encoding detection

A feed is a sequence of bytes. To parse it, ROME must know the character encoding (charset)
that turns these bytes into characters. Finding the right encoding is harder than it seems:

- The XML 1.0 specification ([section 4.3.3](https://www.w3.org/TR/xml/#charencoding) and
  [appendix F](https://www.w3.org/TR/xml/#sec-guessing)) defines how to detect the encoding
  from the byte order mark (BOM) and the XML declaration (`<?xml ... encoding="..."?>`).
- When a feed is served over HTTP, the `Content-Type` header can also declare a charset.
  [RFC 3023](https://www.rfc-editor.org/rfc/rfc3023) defines which information wins. ROME follows this RFC,
  although [RFC 7303](https://www.rfc-editor.org/rfc/rfc7303) replaced it in 2014.
- Many servers and feeds declare the wrong encoding, or contradictory encodings.

An XML parser that reads a byte stream handles the first point, but it knows nothing about
HTTP. ROME therefore provides `com.rometools.rome.io.XmlReader`, a `java.io.Reader` that detects
the encoding from all available information.

Mark Pilgrim's articles explain the problem in detail:
[Determining the character encoding of a feed](https://web.archive.org/web/20060706153721/http://diveintomark.org/archives/2004/02/13/xml-media-types)
and [XML on the Web Has Failed](https://www.xml.com/pub/a/2004/07/21/dive.html).

## Using `XmlReader`

=== "File or stream"

    ``` java
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.io.SyndFeedInput;
    import com.rometools.rome.io.XmlReader;

    import java.io.File;

    public class DetectEncoding {

        public static void main(String[] args) throws Exception {
            try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
                SyndFeed feed = new SyndFeedInput().build(reader);

                System.out.println("Detected encoding: " + reader.getEncoding());
                System.out.println(feed.getTitle());
            }
        }

    }
    ```

    `XmlReader(InputStream)` works the same way.

=== "HTTP"

    ``` java
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.io.SyndFeedInput;
    import com.rometools.rome.io.XmlReader;

    import java.io.InputStream;
    import java.net.URI;
    import java.net.URL;
    import java.net.URLConnection;

    public class DetectEncodingFromWeb {

        public static void main(String[] args) throws Exception {
            URL url = new URI("https://example.org/feed.xml").toURL();
            URLConnection connection = url.openConnection();
            connection.setRequestProperty("Accept",
                    "application/rss+xml, application/atom+xml, application/xml;q=0.9, */*;q=0.8");
            InputStream inputStream = connection.getInputStream();
            String contentType = connection.getContentType();

            try (XmlReader reader = new XmlReader(inputStream, contentType, true, "UTF-8")) {
                SyndFeed feed = new SyndFeedInput().build(reader);

                System.out.println("Detected encoding: " + reader.getEncoding());
                System.out.println(feed.getTitle());
            }
        }

    }
    ```

    Pass the `Content-Type` header to the constructor, so `XmlReader` can apply the HTTP
    rules.

`getEncoding()` returns the encoding that was detected.

### Constructors

| Constructor | Rules | Lenient |
| --- | --- | --- |
| `XmlReader(File)` | raw | yes |
| `XmlReader(InputStream)` | raw | yes |
| `XmlReader(InputStream, boolean lenient)` | raw | as given |
| `XmlReader(InputStream, boolean lenient, String defaultEncoding)` | raw | as given |
| `XmlReader(InputStream, String httpContentType)` | HTTP | yes |
| `XmlReader(InputStream, String httpContentType, boolean lenient)` | HTTP | as given |
| `XmlReader(InputStream, String httpContentType, boolean lenient, String defaultEncoding)` | HTTP | as given |

"Raw" and "HTTP" refer to the two algorithms described below. If `httpContentType` is `null`,
the HTTP constructors treat the document as having an unknown MIME type, which is an error in
strict mode. Use a raw constructor when you have no `Content-Type`.

### Default encoding

Where the rules below say "default", ROME uses:

1. the `defaultEncoding` constructor argument, if it is not `null`
2. otherwise the value set with the static method `XmlReader.setDefaultEncoding(String)`, if any
3. otherwise UTF-8 (raw rules) or US-ASCII (`text/xml` without charset, HTTP rules)

`XmlReader.setDefaultEncoding` changes the default for **all** `XmlReader` instances created
afterwards in the JVM. Prefer the constructor argument.

## Raw detection (no HTTP information)

`XmlReader` first collects three pieces of information from the start of the stream:

| Name | Meaning | Possible values |
| --- | --- | --- |
| BOMEnc | Byte order mark | `UTF-8`, `UTF-16BE`, `UTF-16LE` or none |
| XMLGuessEnc | Encoding guessed from the bytes of `<?xm` | `UTF-8`, `UTF-16BE`, `UTF-16LE`, `CP1047` (EBCDIC) or none |
| XMLEnc | `encoding` attribute of the XML declaration | any value or none |

XMLEnc can only be read if XMLGuessEnc is known, that is, if the document starts with an XML
declaration (after an optional BOM). The XML declaration must end within the first 4096 bytes.

It then decides as follows:

``` text
if BOMEnc is none
  if XMLGuessEnc is none or XMLEnc is none
    encoding is the default (UTF-8)                                         [1.0]
  else if XMLEnc is 'UTF-16' and XMLGuessEnc is 'UTF-16BE' or 'UTF-16LE'
    encoding is XMLGuessEnc                                                 [1.1]
  else
    encoding is XMLEnc                                                      [1.2]
else if BOMEnc is 'UTF-8'
  if XMLGuessEnc is not none and not 'UTF-8'
    ERROR, encoding mismatch                                                [1.3]
  if XMLEnc is not none and not 'UTF-8'
    ERROR, encoding mismatch                                                [1.4]
  encoding is 'UTF-8'
else if BOMEnc is 'UTF-16BE' or 'UTF-16LE'
  if XMLGuessEnc is not none and not BOMEnc
    ERROR, encoding mismatch                                                [1.5]
  if XMLEnc is not none and not 'UTF-16' and not BOMEnc
    ERROR, encoding mismatch                                                [1.6]
  encoding is BOMEnc
```

- **1.0** No BOM and no encoding declaration: the XML specification says the document is UTF-8.
- **1.1** Strictly, an encoding declaration of `UTF-16` requires a BOM. Because the byte order
  could be guessed from the XML declaration, ROME accepts the document.
- **1.2** The declared encoding is used. A mismatch between the declaration and the actual
  bytes is not detected here; it shows up as a decoding or parsing error later.
- **1.3 to 1.6** The BOM and the declaration contradict each other.

## HTTP detection

With a `Content-Type` header, two more pieces of information are available:

| Name | Meaning |
| --- | --- |
| CTMime | MIME type of the `Content-Type` header, for example `application/rss+xml` |
| CTEnc | `charset` parameter of the `Content-Type` header, or none |

ROME treats these MIME types as XML (compared case-sensitively):

- APP-XML: `application/xml`, `application/xml-dtd`, `application/xml-external-parsed-entity`
  and every `application/*+xml` type, such as `application/rss+xml` and `application/atom+xml`
- TEXT-XML: `text/xml`, `text/xml-external-parsed-entity` and every `text/*+xml` type

In strict mode, the encoding is determined as follows:

``` text
if CTMime is APP-XML or TEXT-XML
  if CTEnc is none
    if CTMime is APP-XML
      encoding is determined by the raw detection                           [2.0]
    else
      encoding is the default (US-ASCII)                                    [2.1]
  else if CTEnc is 'UTF-16BE' or 'UTF-16LE' and BOMEnc is not none
    ERROR, RFC 3023 forbids a BOM here                                      [2.2]
  else if CTEnc is 'UTF-16'
    if BOMEnc is 'UTF-16BE' or 'UTF-16LE'
      encoding is BOMEnc                                                    [2.3]
    else
      ERROR, missing BOM or encoding mismatch                               [2.4]
  else
    encoding is CTEnc                                                       [2.5]
else
  ERROR, the MIME type is not an XML type                                   [2.6]
```

- **2.0** RFC 3023, section 3.2: without a charset, `application/*xml` documents are detected
  like files.
- **2.1** RFC 3023, section 3.1: without a charset, `text/xml` is US-ASCII, even if the XML
  declaration says otherwise.
- **2.2 to 2.4** RFC 3023, section 4: rules for UTF-16 and the BOM.
- **2.5** The charset from the HTTP header wins over the XML declaration.
- **2.6** RFC 3023 does not define how to handle other MIME types, such as `text/html` or
  `text/plain`.

## Lenient mode

Many feeds break these rules. For example, servers often send `text/xml` or `text/html`
without a charset, or a charset that does not match the document. Therefore `XmlReader` is
lenient by default. Pass `lenient = false` to a constructor to get the strict behaviour.

In lenient mode, `XmlReader` works as follows:

1. **HTTP only:** if the XML declaration has an `encoding`, that encoding is used. The
   `Content-Type` charset is ignored.
2. Otherwise, the strict algorithm (raw or HTTP) is applied.
3. If the strict algorithm fails and the MIME type is `text/html`, it is retried with
   `text/xml` and the same charset parameter.
4. If it still fails, the first available of the following is used:
    1. the encoding from the XML declaration
    2. the charset from the `Content-Type` header
    3. the default encoding (UTF-8 if none is set)

Step 1 deviates from RFC 3023 on purpose: in practice, the encoding in the document is more
often right than the one in the server configuration.

### Examples

| Content-Type | Document starts with | Strict | Lenient |
| --- | --- | --- | --- |
| (none, raw) | `<?xml version="1.0" encoding="ISO-8859-1"?>` | ISO-8859-1 | ISO-8859-1 |
| (none, raw) | `<rss>` or `<?xml version="1.0"?>` | UTF-8 | UTF-8 |
| (none, raw) | UTF-8 BOM and `encoding="ISO-8859-1"` | error [1.4] | ISO-8859-1 |
| `application/rss+xml` | `<?xml version="1.0"?>` | UTF-8 | UTF-8 |
| `application/rss+xml` | `encoding="ISO-8859-1"` | ISO-8859-1 | ISO-8859-1 |
| `text/xml; charset=utf-8` | `encoding="ISO-8859-1"` | UTF-8 | ISO-8859-1 |
| `text/xml` | `<?xml version="1.0"?>` | **US-ASCII** | **US-ASCII** |
| `text/html` | `<?xml version="1.0"?>` | error [2.6] | **US-ASCII** |
| `text/html; charset=ISO-8859-1` | `<?xml version="1.0"?>` | error [2.6] | ISO-8859-1 |
| `text/plain` | `<?xml version="1.0"?>` | error [2.6] | UTF-8 |
| `text/plain; charset=windows-1252` | `<?xml version="1.0"?>` | error [2.6] | WINDOWS-1252 |

In the cases marked in bold, special characters are lost if the feed is actually encoded in UTF-8.
To avoid this, pass UTF-8 as default encoding, see
[Known issues](../../help/known-issues.md#feeds-without-encoding-are-read-as-us-ascii).

## Errors

When detection fails in strict mode, `XmlReader` throws a
`com.rometools.rome.io.XmlReaderException`, a subclass of `IOException`. The message contains
all collected information, for example:

``` text
Invalid encoding, CT-MIME [text/plain] CT-Enc [null] BOM [null] XML guess [UTF-8] XML prolog [null], Invalid MIME
```

The exception also provides the values through `getContentTypeMime()`,
`getContentTypeEncoding()`, `getBomEncoding()`, `getXmlGuessEncoding()` and `getXmlEncoding()`.
`getInputStream()` returns the stream with all bytes that were read, so you can retry with
your own encoding.

Other errors are thrown as plain `IOException`, also in lenient mode:

- The XML declaration does not end within the first 4096 bytes
  (`XML prolog or ROOT element not found on first 4096 bytes`).
- The stream ends inside the XML declaration (`Unexpected end of XML stream`).
- A UTF-16 BOM does not match the byte order of the XML declaration (case 1.5).

## Alternatives

- `SyndFeedInput.build(InputSource)` with a byte stream lets the XML parser detect the encoding
  from the BOM and the XML declaration. It ignores HTTP headers.
- `SyndFeedInput.build(File)` does not use `XmlReader`. Use
  `build(new XmlReader(file))` instead.
- `SyndFeedInput.build(Reader)` uses your reader as it is. ROME does no detection.

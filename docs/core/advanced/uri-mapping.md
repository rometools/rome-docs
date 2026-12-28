# URI mapping

`SyndFeed` and `SyndEntry` have a `uri` property. It is meant to identify a feed or an entry
uniquely, for example as a primary key when you store entries in a database or remove
duplicates when you aggregate feeds.

The feed formats identify feeds and entries in different ways, and some not at all. This page
describes how ROME maps them to `uri` and back.

## The problem

- **RSS 0.90 to 0.93** have no identifier. The item `link` is the only candidate. The channel
  `link` points to the website, not to the feed, and several feeds of one website often share it.
- **RSS 0.94 and 2.0** have an optional item `guid`. If its attribute `isPermaLink` is `true`
  (the default), the guid is also the URL of the item. If it is `false`, the guid is only an
  identifier, and it does not have to be a URI.
- **RSS 1.0** identifies the channel and each item with the `rdf:about` attribute.
- **Atom 0.3 and 1.0** have an `id` element (a URI) for the feed and each entry. It is
  required in Atom 1.0 and optional in Atom 0.3.

Because ROME cannot always get an identifier from the feed, it falls back to the link where this
makes sense.

## Reading a feed

### Feed `uri`

| Format | `SyndFeed.getUri()` |
| --- | --- |
| RSS 0.90 | `null` |
| RSS 0.91 Netscape | `null` |
| RSS 0.91 UserLand | `null` |
| RSS 0.92 | `null` |
| RSS 0.93 | `null` |
| RSS 0.94 | `null` |
| RSS 1.0 | the channel's `rdf:about`, else the channel `link`, else `null` |
| RSS 2.0 | `null` |
| Atom 0.3 | the feed `id`, else `null` |
| Atom 1.0 | the feed `id`, else `null` |

ROME does not know the URL from which you fetched the feed. If you need a feed identifier for RSS
feeds, set it yourself, for example to the feed URL:

``` java
import com.rometools.rome.feed.synd.SyndFeed;
import com.rometools.rome.io.SyndFeedInput;
import com.rometools.rome.io.XmlReader;

import java.io.File;

public class SetFeedUri {

    public static void main(String[] args) throws Exception {
        try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
            SyndFeed feed = new SyndFeedInput().build(reader);

            if (feed.getUri() == null) {
                feed.setUri("https://example.org/feed.xml");
            }

            System.out.println(feed.getUri());
        }
    }

}
```

### Entry `uri`

| Format | `SyndEntry.getUri()` | Effect on `SyndEntry.getLink()` |
| --- | --- | --- |
| RSS 0.90 | the item `link`, else `null` | – |
| RSS 0.91 Netscape | the item `link`, else `null` | – |
| RSS 0.91 UserLand | the item `link`, else `null` | – |
| RSS 0.92 | the item `link`, else `null` | – |
| RSS 0.93 | the item `link`, else `null` | – |
| RSS 0.94 | the `guid`, else the item `link`, else `null` | if there is no `link` and the guid is a permalink, the guid also becomes the link |
| RSS 1.0 | the item's `rdf:about`, else the item `link`, else `null` | – |
| RSS 2.0 | the `guid`, else the item `link`, else `null` | if there is no `link` and the guid is a permalink, the guid also becomes the link |
| Atom 0.3 | the entry `id`, else the entry's alternate link, else `null` | – |
| Atom 1.0 | the entry `id`, else the entry's alternate link, else `null` | – |

The rule for RSS 2.0 links exists because many RSS 2.0 feeds have a permalink guid but no
`link` element.

!!! tip "Use `uri` for de-duplication, but expect `null`"

    `getUri()` returns `null` if the item has neither an identifier nor a link. Fall back to
    other data, such as the title and the date, if you need a key for every entry.

    ROME returns URIs exactly as they are in the feed. Different spellings of the same link are
    therefore not recognized as duplicates, see
    [Known issues](../../help/known-issues.md#uris-are-not-normalized).

## Writing a feed

### Feed `uri`

| Format | Written as |
| --- | --- |
| RSS 0.90 | not written (no element for it) |
| RSS 0.91 Netscape | not written (no element for it) |
| RSS 0.91 UserLand | not written (no element for it) |
| RSS 0.92 | not written (no element for it) |
| RSS 0.93 | not written (no element for it) |
| RSS 0.94 | not written (no element for it) |
| RSS 1.0 | the channel's `rdf:about`; if `uri` is `null`, the feed `link` is used |
| RSS 2.0 | not written (no element for it) |
| Atom 0.3 | the feed `id`; nothing if `uri` is `null` |
| Atom 1.0 | the feed `id`; nothing if `uri` is `null` |

### Entry `uri`

| Format | Written as |
| --- | --- |
| RSS 0.90 | not written (no element for it) |
| RSS 0.91 Netscape | not written (no element for it) |
| RSS 0.91 UserLand | not written (no element for it) |
| RSS 0.92 | not written (no element for it) |
| RSS 0.93 | not written (no element for it) |
| RSS 0.94 | not written |
| RSS 1.0 | the item's `rdf:about`; if `uri` is `null`, the item `link` is used, but the [list of entries has no identifier](../../help/known-issues.md#rss-1-0) |
| RSS 2.0 | `<guid isPermaLink="false">` with the `uri`; if `uri` is `null`, `<guid>` with the `link` (a permalink) |
| Atom 0.3 | the entry `id`; nothing if `uri` is `null` |
| Atom 1.0 | the entry `id`; nothing if `uri` is `null` |

ROME does not write the `uri` into an RSS `link` element if the entry has no link, because the
`uri` is not necessarily a URL that a browser can open.

Example for RSS 2.0, an entry with `uri` set to `urn:uuid:1225c695-cfb8-4ebb-aaaa-80da344efa6a`
and `link` set to `https://example.org/posts/1`:

``` xml
<item>
  <title>First post</title>
  <link>https://example.org/posts/1</link>
  <guid isPermaLink="false">urn:uuid:1225c695-cfb8-4ebb-aaaa-80da344efa6a</guid>
</item>
```

Without `uri`:

``` xml
<item>
  <title>First post</title>
  <link>https://example.org/posts/1</link>
  <guid>https://example.org/posts/1</guid>
</item>
```

!!! warning "Atom 1.0 requires `id`"

    Atom 1.0 requires an `id` in the feed and in every entry. ROME writes `id` only from `uri`.
    When you create Atom feeds, set `uri` on the
    `SyndFeed` and on every `SyndEntry`. Use a stable value that does not change when the
    entry is edited, such as a `tag:` URI ([RFC 4151](https://www.rfc-editor.org/rfc/rfc4151))
    or a `urn:uuid:` URI that you store with the entry.

## Round trips

Because of the fallbacks, a feed read by ROME and written again in the same format can differ
from the original. For example:

- An RSS 2.0 `guid` that is a permalink is written with `isPermaLink="false"`, see
  [Known issues](../../help/known-issues.md#permalinks-are-written-as-ispermalink-false).
- An RSS 2.0 item without `guid` gets `<guid isPermaLink="false">` with the item link when it is written.
- An Atom entry without `id` gets its alternate link as `id`.
- Writing to RSS 0.90 to 0.94 loses all identifiers that are not links.

If you need the original data, use the [WireFeed](../read-feeds.md#format-specific-data).

# Date handling

Feeds use two date formats:

- **RFC 822** (with four-digit years, as RFC 1123 allows) in RSS 0.91 to RSS 2.0, for example
  `Mon, 21 Dec 2026 10:00:00 GMT`
- **W3C Date and Time** (a profile of ISO 8601, also known as RFC 3339) in Atom and Dublin Core,
  for example `2026-12-21T10:00:00Z`

In practice, many feeds use the wrong format, a localized format or a broken one. This page
describes how ROME parses and writes dates, and how dates map between the feed formats and
`SyndFeed`.

## Parsing

ROME parses every date element in the same way, no matter which format the feed has. The
parser (`com.rometools.rome.io.impl.DateParser.parseDate`) tries these formats in order and
uses the first that matches the **whole** text:

1. the extra masks from `datetime.extra.masks`, if any are configured (see below)
2. W3C Date and Time
3. RFC 822, first with the locale of the parser and then, if that fails, with `Locale.US`

So an RSS feed that uses W3C dates, or an Atom feed that uses RFC 822 dates, is still parsed.

If no format matches, the date is `null`. ROME does not log a warning and does not throw an
exception; the date is simply missing from the result.

### Examples

The time shown is UTC.

| Input | Result |
| --- | --- |
| `Mon, 21 Dec 2026 10:00:00 GMT` | `2026-12-21T10:00:00Z` |
| `Mon, 21 Dec 2026 10:00:00 +0100` | `2026-12-21T09:00:00Z` |
| `Mon, 21 Dec 2026 10:00:00 Z` | `2026-12-21T10:00:00Z` (`Z` and `UT` are accepted as UTC) |
| `21 Dec 26 10:00 EST` | `2026-12-21T15:00:00Z` (day name and seconds are optional) |
| `2026-12-21T10:00:00+01:00` | `2026-12-21T09:00:00Z` |
| `2026-12-21T10:00:00+0100` | `2026-12-21T09:00:00Z` |
| `2026-12-21T10:00:00.123Z` | `2026-12-21T10:00:00.123Z` |
| `2026-12-21T10:00Z` | `2026-12-21T10:00:00Z` |
| `2026-12-21` | `2026-12-21T00:00:00Z` (a date without a time is taken as midnight UTC) |
| `2026-12` | `2026-12-01T00:00:00Z` |
| `2026` | `2026-01-01T00:00:00Z` |
| `2026-12-21 10:00:00` | `null` |
| `Monday, December 21, 2026` | `null` |
| `21.12.2026` | `null` |

The parsing is lenient (`SimpleDateFormat.setLenient(true)`), so out-of-range values such as
`32 Dec` roll over into the next month instead of failing.

### Locale

Day and month names in RFC 822 dates are English. Some feeds use names in other languages.
To parse those, pass a locale to `SyndFeedInput` (or `WireFeedInput`):

``` java
import com.rometools.rome.feed.synd.SyndFeed;
import com.rometools.rome.io.SyndFeedInput;
import com.rometools.rome.io.XmlReader;

import java.io.File;
import java.util.Locale;

public class ReadLocalizedDates {

    public static void main(String[] args) throws Exception {
        try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
            SyndFeedInput input = new SyndFeedInput(false, Locale.FRANCE);
            SyndFeed feed = input.build(reader);

            System.out.println(feed.getPublishedDate());
        }
    }

}
```

The first argument switches validation on or off; ROME does not implement validation, so pass
`false`. The default locale is `Locale.US`, not the JVM default locale.

The locale is used for the extra masks, for W3C dates and for the first RFC 822 attempt. The
second RFC 822 attempt always uses `Locale.US`, so a feed with English names is parsed with
any locale.

!!! note "Localized names follow the JDK"

    The names ROME accepts for a locale are the names Java's `SimpleDateFormat` uses for it.
    Since Java 9 these come from the Unicode CLDR and can differ from what a feed uses (for
    example, abbreviations with or without a trailing dot). Test with real feeds. If needed,
    add an extra mask with literal text (see below).

### Extra date formats

To parse other formats, list `SimpleDateFormat` patterns under the key `datetime.extra.masks`
in a `rome.properties` file at the root of your classpath. Separate the patterns with `|`:

``` properties
datetime.extra.masks=yyyy-MM-dd HH:mm:ss|EEEE, MMMM d, yyyy|dd.MM.yyyy
```

With this file, the three `null` results in the table above are parsed as well.

Keep the following in mind:

- Extra masks are tried **first**, before the W3C and RFC 822 formats. A mask must match the
  whole text, so a mask normally does not change the result for standard dates. Still, test
  standard dates after you add masks.
- A mask without a time zone (`z`, `Z` or `X`) interprets the date in the JVM's default time
  zone. With the masks above and the default time zone `Europe/Berlin`,
  `2026-12-21 10:00:00` becomes `2026-12-21T09:00:00Z`.
- Masks from all `rome.properties` files on the classpath are combined. See
  [Plugin mechanism](plugin-mechanism.md).
- The masks are read once, when the class `DateParser` is first used. Changes need a restart.

## Writing

When ROME writes a feed, it uses one fixed format per element and always writes in UTC:

| Element | Format | Example |
| --- | --- | --- |
| RSS `pubDate`, `lastBuildDate`, `expirationDate` | RFC 822, English names, `GMT` | `Mon, 21 Dec 2026 09:00:00 GMT` |
| Atom `updated`, `published`, `modified`, `issued`, `created` | W3C Date and Time, seconds, `Z` | `2026-12-21T09:00:00Z` |
| `dc:date`, `sy:updateBase` | W3C Date and Time, seconds, `Z` | `2026-12-21T09:00:00Z` |

Milliseconds are not written. The time zone of the original feed is not kept: Java's `Date`
has no time zone.

## Mapping between formats and `SyndFeed`

`SyndFeed` has one date, `publishedDate`. `SyndEntry` has `publishedDate` and `updatedDate`.
The feed formats have more dates, and they mean different things. The converters map them as
follows.

### Parsing: format to `SyndFeed`

| Format | `SyndFeed.publishedDate` | `SyndEntry.publishedDate` | `SyndEntry.updatedDate` |
| --- | --- | --- | --- |
| RSS 0.90 | – | – | – |
| RSS 0.91 (Netscape and UserLand) to 0.94 | `pubDate`, else `lastBuildDate` | `pubDate` | – |
| RSS 2.0 | `pubDate`, else `lastBuildDate`, else `dc:date` | `dc:date`, else `pubDate` | – |
| RSS 1.0 | `dc:date` | `dc:date` | – |
| Atom 0.3 | `modified` | `modified`, else `issued`, else `created` | – |
| Atom 1.0 | `updated` | `published` | `updated` |

Notes:

- `dc:date` is read only for the feed types for which the Dublin Core module is registered:
  RSS 1.0, RSS 2.0 and Atom (see [Plugin mechanism](plugin-mechanism.md)). In an RSS 0.9x
  feed, `dc:date` is ignored by default.
- In RSS 2.0, the channel `pubDate` wins over a channel `dc:date`, but an item `dc:date` wins
  over the item `pubDate`.
- `lastBuildDate` is only used for `publishedDate` if the channel has no `pubDate`. Otherwise, it is
  available only in the [WireFeed](../read-feeds.md#format-specific-data), like the item
  `expirationDate` (RSS 0.93 and 0.94) and the other Atom 0.3 dates.
- An Atom 1.0 feed's `updated` becomes `publishedDate`, although it is the time of the last
  change, not of publication.

### Generating: `SyndFeed` to format

| Format | Feed level | Entry level |
| --- | --- | --- |
| RSS 0.90 | not written | not written |
| RSS 0.91 (Netscape and UserLand), 0.92 | `pubDate` from `publishedDate` | not written |
| RSS 0.93, 0.94 | `pubDate` from `publishedDate` | `pubDate` from `publishedDate` |
| RSS 2.0 | `pubDate` and `dc:date` from `publishedDate` | `pubDate` and `dc:date` from `publishedDate` |
| RSS 1.0 | `dc:date` from `publishedDate` | `dc:date` from `publishedDate` |
| Atom 0.3 | `modified` from `publishedDate` | `modified` and `issued` from `publishedDate` |
| Atom 1.0 | `updated` from `publishedDate` | `published` from `publishedDate`; `updated` from `updatedDate`, or from `publishedDate` if `updatedDate` is `null` |

`publishedDate` is a convenience property backed by the Dublin Core module (see
[Common classes](common-classes.md)). For the types where the DC module is registered (RSS 1.0,
RSS 2.0 and Atom), ROME therefore also writes a `dc:date` element, next to `pubDate` in RSS 2.0
and next to `updated` or `published` in Atom. This is valid and expected.

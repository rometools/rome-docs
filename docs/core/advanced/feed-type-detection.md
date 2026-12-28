# Feed type detection

Each format has a feed type, for example `rss_2.0` or `atom_1.0`. When reading a feed, ROME detects
the feed type and returns it with `getFeedType`. When writing a feed, `setFeedType` selects the
format.

The feed types of all formats are listed under [Feed formats](../feed-formats/index.md) and [OPML
formats](../../opml/formats/index.md).

## Detection rules

Each feed type has a parser. ROME uses the first parser that accepts the feed, see [Plugin
mechanism](plugin-mechanism.md#parsers-first-match-wins). The parsers accept the following feeds:

| Feed type    | Root element | Further conditions |
| ------------ | ------------ | ------------------ |
| `rss_0.9`    | `rdf:RDF`    | Declares the namespace `http://my.netscape.com/rdf/simple/0.9/` |
| `rss_0.91N`  | `rss`        | `version` is `0.91`, with the DOCTYPE of Netscape |
| `rss_0.91U`  | `rss`        | `version` is `0.91`, without the DOCTYPE of Netscape |
| `rss_0.92`   | `rss`        | `version` is `0.92` |
| `rss_0.93`   | `rss`        | `version` is `0.93` |
| `rss_0.94`   | `rss`        | `version` is `0.94` |
| `rss_1.0`    | `rdf:RDF`    | Contains `channel` in the namespace `http://purl.org/rss/1.0/` |
| `rss_2.0`    | `rss`        | `version` starts with `2.0` or is missing |
| `rss_2.0wNS` | `rss`        | Like `rss_2.0`, but in the namespace `http://backend.userland.com/rss2` |
| `atom_0.3`   | Any          | In the namespace `http://purl.org/atom/ns#` |
| `atom_1.0`   | Any          | In the namespace `http://www.w3.org/2005/Atom` |

If no parser accepts the feed, for example because it is an HTML page or has an unknown version,
ROME throws an `IllegalArgumentException` with the message `Invalid document`.

## RSS 2.0 with namespace

The feed type `rss_2.0wNS` is only used internally to read RSS 2.0 feeds whose elements are in a
namespace. For these feeds, `getFeedType` returns `rss_2.0`. Feeds with an unknown default namespace
can't be read, see [Known issues](../../help/known-issues.md#rss).

By default, only the modules [Dublin Core](../../modules/dublin-core.md) and [Media
RSS](../../modules/media-rss.md) are read in these feeds. The elements of other modules are
available as [foreign markup](../read-feeds.md#foreign-markup). To read them with the modules,
[register their parsers](plugin-mechanism.md#property-keys) for `rss_2.0wNS`.

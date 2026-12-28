# Feed type detection

Every feed format ROME supports is identified by a **feed type** string such as `rss_2.0` or `atom_1.0`. The feed type of a parsed feed is available as `SyndFeed.getFeedType()` / `WireFeed.getFeedType()`, and setting it on a `SyndFeed` selects the format that `SyndFeedOutput` generates.

The feed types of the core library are listed under [Feed formats](../feed-formats/index.md).

## Feed types added by other artifacts

Other ROME artifacts register additional feed types through their own `rome.properties` files:

| Feed type | Artifact | Format | Parse | Generate / convert |
| --- | --- | --- | --- | --- |
| `rss_2.0yahoo` | `rome-modules` | RSS 2.0 with the default namespace `urn:yahoo:yn` (used by Yahoo video search results) | yes, reported as `rss_2.0` | – |
| `opml_1.0` | `rome-opml` | OPML 1.0 | yes | yes |
| `opml_1.1` | `rome-opml` | OPML 1.1 | yes | convert only (no generator) |
| `opml_2.0` | `rome-opml` | OPML 2.0 | yes | yes |

See [OPML](../../opml/index.md) for working with OPML documents.

## How the format of a document is detected

`WireFeedInput` asks each registered parser, in the order in which they are declared in the `rome.properties` files, whether it can handle the document. The first parser that answers yes wins. The core parsers recognize their formats as follows:

| Feed type | Detection rule |
| --- | --- |
| `rss_0.9` | Root element in the RDF namespace (`rdf:RDF`) that declares the RSS 0.90 namespace `http://my.netscape.com/rdf/simple/0.9/`. |
| `rss_1.0` | Root element in the RDF namespace with a `channel` child in the RSS 1.0 namespace `http://purl.org/rss/1.0/`. |
| `rss_0.91N` | Root element `rss` with `version="0.91"` **and** the Netscape `DOCTYPE` (`-//Netscape Communications//DTD RSS 0.91//EN`). |
| `rss_0.91U` | Root element `rss` with `version="0.91"`, but without the Netscape `DOCTYPE`. |
| `rss_0.92` | Root element `rss` with `version="0.92"`. |
| `rss_0.93` | Root element `rss` with `version="0.93"`. |
| `rss_0.94` | Root element `rss` with `version="0.94"`. |
| `rss_2.0wNS` | Root element `rss` in the namespace `http://backend.userland.com/rss2`, otherwise like `rss_2.0`. |
| `rss_2.0` | Root element `rss` whose `version` attribute starts with `2.0`, or which has no `version` attribute at all. |
| `atom_1.0` | Root element in the Atom 1.0 namespace `http://www.w3.org/2005/Atom`. |
| `atom_0.3` | Root element in the Atom 0.3 namespace `http://purl.org/atom/ns#`. |

`rss_2.0wNS` is a "phantom" type: the parser only exists to read RSS 2.0 documents that put their elements into a namespace. After parsing, it sets the feed type to `rss_2.0`, so such feeds are converted and generated like any other RSS 2.0 feed. It matters only for modules: by default, only the parsers for Dublin Core and, with `rome-modules`, [Media RSS](../../modules/media-rss.md) are registered for `rss_2.0wNS`. The data of all other modules is only available as [foreign markup](common-classes.md#foreign-markup). To use them for such documents, [register their parsers](plugin-mechanism.md#property-keys) for `rss_2.0wNS` as well.

Documents that match none of the parsers are rejected with `IllegalArgumentException: Invalid document`. This happens, for example, for HTML pages or for RSS documents with an unknown version such as `version="3.0"`.

## Adding feed types

Parsers, generators and converters are plugins. You can add support for a new format, or replace the implementation of an existing one, by implementing `WireFeedParser`, `WireFeedGenerator` and `Converter` and registering them in a `rome.properties` file. `rome-opml` is a complete example of this. See [Plugin mechanism](plugin-mechanism.md).

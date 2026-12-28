# Architecture

You do not need to know ROME's internals to read and write feeds. But if you want to write plugins, track down unexpected results or simply understand what happens between `SyndFeedInput.build()` and the `SyndFeed` you get back, this page is for you.

## Two object models

ROME is built around an idealized, format-independent model of a syndication feed: the **`SyndFeed`** (package `com.rometools.rome.feed.synd`). ROME can parse any supported RSS or Atom flavour into this model and generate any of these formats from it. This was the original motivation for the project: *"given a URL, get back a feed object independent of the underlying format, and serialize the feed object to the format I want."*

Internally, ROME also has an object model for each family of concrete formats, the so-called **wire feeds**: `Channel` for RSS and `Feed` for Atom. They stay close to the XML of the respective formats. [Common classes](common-classes.md) describes both models in detail.

For each format there is a **parser** that turns XML into a wire feed and a **generator** that turns a wire feed into XML. **Converters** translate between the wire feed models and the `SyndFeed` model.

``` text
                 parse                         convert
 RSS / Atom XML -------> WireFeed (Channel/Feed) -------> SyndFeed
                <-------                         <-------
                generate                         convert
```

## What happens when a feed is parsed

The following diagram shows the classes involved in parsing a feed. It was drawn by Dave Johnson for ROME 0.4 and still shows the historical package names (`com.sun.syndication`) and the `ObjectBean` base class, which no longer exists, but the flow is still exactly the same in ROME 2.x.

![Classes involved in parsing a feed with ROME](../../assets/images/how-rome-works.png)

1. Your code calls `SyndFeedInput.build(...)` to parse a feed.
2. `SyndFeedInput` delegates to `WireFeedInput` to do the actual parsing.
3. `WireFeedInput` parses the XML into a JDOM document (with a [securely configured](xml-security.md) SAX parser) and asks the `FeedParsers` plugin manager for the parser that can handle it. Every registered `WireFeedParser` is asked in turn whether the document is of its type (`isMyType(Document)`); the first parser that says yes is used. If no parser accepts the document, an `IllegalArgumentException` is thrown.
4. The parser turns the document into a `WireFeed`: a `Channel` for RSS formats or a `Feed` for Atom formats. While doing so, it calls the registered module parsers for the feed and for each item/entry and keeps unknown elements as foreign markup. `WireFeedInput` returns the `WireFeed`.
5. `SyndFeedInput` creates a `SyndFeedImpl` from the `WireFeed`.
6. `SyndFeedImpl` looks up the `Converter` for the feed type of the wire feed and lets it copy the data from the format-specific model into the `SyndFeed` (`Converter.copyInto(...)`).
7. `SyndFeedInput` returns the `SyndFeed`. If [`preserveWireFeed`](../read-feeds.md#format-specific-data) is enabled, the `WireFeed` is kept and available via `originalWireFeed()`.

## What happens when a feed is generated

Generating a feed runs the same steps in the opposite direction:

1. Your code calls `SyndFeedOutput.output(...)` (or `outputString`, `outputJDom`, …) with a `SyndFeed`.
2. `SyndFeedOutput` calls `SyndFeed.createWireFeed()`, which uses the `Converter` for the feed's `feedType` to create a new `Channel` or `Feed` (`Converter.createRealFeed(...)`).
3. `SyndFeedOutput` hands the wire feed to `WireFeedOutput`, which gets the `WireFeedGenerator` for the feed type from the `FeedGenerators` plugin manager.
4. The generator checks the format's constraints, builds a JDOM document and calls the registered module generators for the feed and each item/entry.
5. `WireFeedOutput` serializes the JDOM document to a `String`, a `Writer`, a `File`, a W3C DOM or returns the JDOM document itself.

## Plugins everywhere

Parsers, generators, converters, module parsers and module generators are all **plugins**. They are declared in `rome.properties` files and loaded by plugin managers (`FeedParsers`, `FeedGenerators`, `Converters`, `ModuleParsers`, `ModuleGenerators`). You can add or replace plugins without changing ROME, see [Plugin mechanism](plugin-mechanism.md).

## Which API should you use?

For day-to-day work, use the format-independent **`Synd*` classes**. Use the **wire feed model** only when you need format-specific details that the `Synd*` model cannot represent. See [Packages](common-classes.md#packages) for an overview of all packages.

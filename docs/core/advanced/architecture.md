# Architecture

You don't need to know how ROME works internally to read and write feeds. This page helps you to
write plugins or to find the cause of unexpected results.

## Two object models

ROME has two kinds of models, which are described under [Common classes](common-classes.md):

- **`SyndFeed`** is independent of the format.
- **Wire feeds** are specific to a format: `Channel` for RSS and `Feed` for Atom.

Three kinds of classes connect the models with the XML of the feed:

- **Parsers** read XML and create a wire feed.
- **Generators** write a wire feed as XML.
- **Converters** convert a wire feed to a `SyndFeed` and vice versa.

``` text
                 parser                        converter
 RSS / Atom XML -------> WireFeed (Channel/Feed) -------> SyndFeed
                <-------                         <-------
                generator                      converter
```

## Reading a feed

The diagram shows the classes that are involved in reading a feed. It was drawn by Dave Johnson for
ROME 0.4. The package names (`com.sun.syndication`) have changed since then, and the base class
`ObjectBean` no longer exists, but the process is still the same.

![Classes involved in reading a feed with ROME](../../assets/images/how-rome-works.png)

1. Your code calls `SyndFeedInput.build`.
2. `SyndFeedInput` passes the feed to `WireFeedInput`.
3. `WireFeedInput` reads the XML into a JDOM document with a
   [securely configured](xml-security.md) SAX parser. It then gets the
   [first parser that accepts the document](plugin-mechanism.md#parsers-first-match-wins) from
   `FeedParsers`.
4. The parser creates a `Channel` or a `Feed` from the document. It calls the registered module
   parsers for the feed and each entry and keeps unknown elements as
   [foreign markup](common-classes.md#foreign-markup).
5. `SyndFeedInput` creates a `SyndFeedImpl` from the wire feed.
6. `SyndFeedImpl` gets the converter for the feed type, which copies the data to the `SyndFeed` with
   `Converter.copyInto`.
7. `SyndFeedInput` returns the `SyndFeed`. If
   [`setPreserveWireFeed`](../read-feeds.md#format-specific-data) is enabled, the wire feed is still
   available with `originalWireFeed`.

## Writing a feed

A feed is written with the same steps in reverse order:

1. Your code calls a method of `SyndFeedOutput`, for example `output` or `outputString`.
2. `SyndFeedOutput` calls `SyndFeed.createWireFeed`. The converter for the feed type creates a
   `Channel` or a `Feed` with `Converter.createRealFeed`.
3. `SyndFeedOutput` passes the wire feed to `WireFeedOutput`, which gets the generator for the feed
   type from `FeedGenerators`.
4. The generator creates a JDOM document and calls the registered module generators for the feed and
   each entry. For RSS feeds, it also checks the constraints of the format.
5. `WireFeedOutput` writes the document, for example to a `Writer` or a `File`, or returns it as a
   `String`, W3C DOM or JDOM document.

## Plugins everywhere

Parsers, generators, converters, module parsers and module generators are plugins. They are declared
in `rome.properties` files and loaded by the classes `FeedParsers`, `FeedGenerators`, `Converters`,
`ModuleParsers` and `ModuleGenerators`. You can add or replace plugins without changing ROME, see
[Plugin mechanism](plugin-mechanism.md).

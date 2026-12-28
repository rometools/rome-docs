# Common classes

This page describes the central classes and interfaces of ROME. How they work together when a feed
is read or written is described under [Architecture](architecture.md).

## Packages

| Package                           | Contents |
| --------------------------------- | -------- |
| `com.rometools.rome.feed.synd`    | [`SyndFeed`](#syndfeed) and the interface for [converters](#converters) |
| `com.rometools.rome.feed`         | `WireFeed`, the base class of the [wire feeds](#wire-feeds), and `CopyFrom` |
| `com.rometools.rome.feed.rss`     | Classes for RSS such as `Channel` and `Item` |
| `com.rometools.rome.feed.atom`    | Classes for Atom such as `Feed` and `Entry` |
| `com.rometools.rome.feed.module`  | Interfaces for [modules](#modules) and the modules that are part of `rome` |
| `com.rometools.rome.feed.impl`    | [Bean utilities](bean-utilities.md) and `ConfigurableClassLoader` |
| `com.rometools.rome.io`           | Classes for reading and writing feeds, exceptions and interfaces for plugins |

The parsers, generators and converters are part of the packages `com.rometools.rome.io.impl`,
`com.rometools.rome.feed.synd.impl` and `com.rometools.rome.feed.module.impl`. You can extend them
to write plugins, but they aren't a stable API and aren't exported in OSGi.

## SyndFeed

Most applications only need the package `com.rometools.rome.feed.synd`. Its classes are independent
of the format. Each interface has a default implementation with the suffix `Impl`, for example
`SyndFeedImpl`:

| Interface       | Description |
| --------------- | ----------- |
| `SyndFeed`      | Feed with its metadata, entries, modules and foreign markup |
| `SyndEntry`     | Entry of a feed |
| `SyndContent`   | Text with a type such as `text/plain` or `text/html`, for example a title or description |
| `SyndLink`      | Link with URL, relation, type, language, title and length |
| `SyndPerson`    | Author or contributor with name, email and URI |
| `SyndCategory`  | Category with name, label and taxonomy URI |
| `SyndEnclosure` | Attached file with URL, type and length |
| `SyndImage`     | Image or icon of the feed |

Because they are interfaces, you can implement them with your own classes, for example database
entities. The data can be copied between different implementations with
[`CopyFrom`](bean-utilities.md#the-copyfrom-interface). There are no interfaces for wire feeds.

`setFeedType` selects the format in which the feed is written. When a feed is read, ROME sets the
feed type automatically, see [Feed type detection](feed-type-detection.md). `getSupportedFeedTypes`
returns all feed types for which a converter is registered.

### Properties

The following applies to the properties of all classes, including wire feeds:

- **References:** Getters and setters don't copy objects. If two feeds use the same list, changes to
  the list affect both feeds. Use `clone` to create an independent copy.
- **Collections:** Getters never return `null`, but an empty list that can be modified. You can
  therefore always call `feed.getEntries().add(entry)`.
- **Missing values:** Getters usually return `null` for objects and `false` for `boolean`. For
  numbers, wire feeds use special values, for example `-1` for `ttl` of RSS or `0` for the length of
  an enclosure.
- **Escaping:** Texts are neither escaped nor encoded with Base64. ROME escapes them when writing
  the feed.

All classes implement `equals`, `hashCode`, `toString` and `clone` with the
[bean utilities](bean-utilities.md). The default implementations are also `Serializable`.

### Properties stored as Dublin Core

Some properties are stored in the module [Dublin Core](../../modules/dublin-core.md), which is
always part of `SyndFeedImpl` and `SyndEntryImpl`:

| Class       | Property        | Element                               |
| ----------- | --------------- | ------------------------------------- |
| `SyndFeed`  | `publishedDate` | `dc:date`                             |
| `SyndFeed`  | `author`        | `dc:creator`                          |
| `SyndFeed`  | `copyright`     | `dc:rights`                           |
| `SyndFeed`  | `language`      | `dc:language`                         |
| `SyndFeed`  | `categories`    | `dc:subject`                          |
| `SyndEntry` | `publishedDate` | `dc:date`                             |
| `SyndEntry` | `author`        | `dc:creator`, if `authors` isn't set  |

This has the following effects:

- **Reading:** If a feed contains both the element of the format and the one of Dublin Core, the
  latter can take precedence. For example, `dc:date` is used instead of `pubDate` for entries in RSS
  2.0, see [Date handling](date-handling.md).
- **Writing:** In RSS 1.0, RSS 2.0 and Atom, the values are also written as Dublin Core elements,
  for example as `pubDate` and `dc:date`.

## Wire feeds

Wire feeds represent the elements of a specific format. Use them only for data that `SyndFeed`
doesn't support. There are two classes:

- **`com.rometools.rome.feed.rss.Channel`** represents all versions of RSS and contains `Item`
  objects. The classes have the elements of all versions, but only those of the selected version are
  written.
- **`com.rometools.rome.feed.atom.Feed`** represents Atom 0.3 and 1.0 and contains `Entry` objects.

Both extend `com.rometools.rome.feed.WireFeed`, which has the following properties:

| Property        | Description |
| --------------- | ----------- |
| `feedType`      | Feed type, for example `rss_2.0`. It must match the class: `Channel` can only be written as RSS and `Feed` only as Atom. |
| `encoding`      | Character encoding in the XML declaration |
| `modules`       | Modules of the feed |
| `foreignMarkup` | [Foreign markup](#foreign-markup) of the feed |
| `styleSheet`    | URL of an XSL stylesheet. Not recommended for new feeds, because [browsers are removing XSLT support](https://developer.chrome.com/docs/web-platform/deprecating-xslt). |

How to use wire feeds is described under [Read feeds](../read-feeds.md#format-specific-data) and
[Write feeds](../write-feeds.md#format-specific-data).

## Converters

A converter converts between a wire feed and a `SyndFeed`. ROME has a converter for each feed type,
for example `ConverterForRSS20` and `ConverterForAtom10`. They implement the interface
`com.rometools.rome.feed.synd.Converter` and can be replaced, see [Plugin
mechanism](plugin-mechanism.md#writing-plugins).

How dates and identifiers are converted is described under [Date handling](date-handling.md) and
[URI mapping](uri-mapping.md).

## Modules

Modules contain the data of extensions, which are elements from other XML namespaces. The package
`com.rometools.rome.feed.module` contains the following interfaces and classes:

| Class        | Description |
| ------------ | ----------- |
| `Module`     | Interface of all modules. `getUri` returns the URI that identifies the module. |
| `ModuleImpl` | Base class for modules that implements `equals`, `hashCode`, `toString` and `clone` |
| `Extendable` | Interface of all classes that can contain modules: `SyndFeed`, `SyndEntry`, `SyndPerson`, `WireFeed`, `Item`, `Entry` and `Person` of Atom |

ROME copies all modules when converting between a wire feed and a `SyndFeed`. A module is only
written if a generator is registered for it and the feed type.

How to use modules and which ones are available is described under
[Modules](../../modules/index.md).

## Foreign markup

Foreign markup consists of the elements that belong neither to the format nor to a registered
module. ROME keeps them as JDOM elements in the property `foreignMarkup` of the feed or entry. They
are copied when converting between a wire feed and a `SyndFeed`, and most generators write them
again.

The following example prints the foreign markup of all entries:

``` java
import com.rometools.rome.feed.synd.SyndEntry;
import com.rometools.rome.feed.synd.SyndFeed;
import com.rometools.rome.io.SyndFeedInput;
import com.rometools.rome.io.XmlReader;
import org.jdom2.Element;

import java.io.File;

public class ReadForeignMarkup {

    public static void main(String[] args) throws Exception {
        try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
            SyndFeed feed = new SyndFeedInput().build(reader);

            for (SyndEntry entry : feed.getEntries()) {
                for (Element element : entry.getForeignMarkup()) {
                    System.out.println(element.getNamespaceURI() + " " + element.getName() + ": " + element.getText());
                }
            }
        }
    }

}
```

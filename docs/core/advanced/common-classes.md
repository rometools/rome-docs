# Common classes

This page describes the central classes and interfaces of ROME: the format-independent `Synd*` model, the format-specific wire feed model, the converters that connect them and the module classes that carry extension data. How they work together when a feed is read or written is described in [Architecture](architecture.md).

## Packages

| Package | Contents |
| --- | --- |
| `com.rometools.rome.feed.synd` | [The `SyndFeed` model](#the-syndfeed-model) and the [`Converter`](#converters) interface |
| `com.rometools.rome.feed` | `WireFeed`, the base class of the [wire feed model](#the-wire-feed-model), and the `CopyFrom` interface |
| `com.rometools.rome.feed.rss` | The RSS model: `Channel`, `Item` and others |
| `com.rometools.rome.feed.atom` | The Atom model: `Feed`, `Entry` and others |
| `com.rometools.rome.feed.module` | The `Module` interface and the built-in [modules](#modules) |
| `com.rometools.rome.feed.impl` | [Bean utilities](bean-utilities.md) used by the beans, and `ConfigurableClassLoader` |
| `com.rometools.rome.io` | `SyndFeedInput`, `SyndFeedOutput`, `WireFeedInput`, `WireFeedOutput`, `XmlReader`, the exceptions and the plugin interfaces |

The packages `com.rometools.rome.io.impl`, `com.rometools.rome.feed.synd.impl` and `com.rometools.rome.feed.module.impl` contain the parser, generator and converter implementations and helpers like `DateParser`. They are public Java classes, so you can extend them when you write plugins, but they are not considered stable API and are not exported in OSGi.

## The SyndFeed model

The `com.rometools.rome.feed.synd` package contains the abstraction that most applications work with. Every class exists as an interface plus a default implementation with the suffix `Impl`:

| Interface | Default implementation | Represents |
| --- | --- | --- |
| `SyndFeed` | `SyndFeedImpl` | A feed: metadata, entries, modules and foreign markup. |
| `SyndEntry` | `SyndEntryImpl` | An entry (Atom) or item (RSS). |
| `SyndContent` | `SyndContentImpl` | A piece of text with a type (`text/plain`, `text/html`, Atom `text`/`html`/`xhtml`, …): titles, descriptions, contents. |
| `SyndLink` | `SyndLinkImpl` | A link with `href`, `rel`, `type`, `hreflang`, `title` and `length` (modelled after Atom links). |
| `SyndPerson` | `SyndPersonImpl` | An author or contributor with name, e-mail and URI. |
| `SyndCategory` | `SyndCategoryImpl` | A category with name, label and taxonomy URI. |
| `SyndEnclosure` | `SyndEnclosureImpl` | An attached file with URL, MIME type and length. |
| `SyndImage` | `SyndImageImpl` | A feed image or icon. |

`SyndFeed` and `SyndEntry` implement `Extendable` (they have modules) and [`CopyFrom`](bean-utilities.md#the-copyfrom-interface).

### Why interfaces?

The interfaces exist so that other classes can be *facaded* as ROME beans. For example, an application could implement `SyndFeed` and `SyndEntry` with its own persistent entity classes and process them with the same components that work with ROME's default beans. `CopyFrom` makes it possible to copy the data between different implementations of the same interface without them knowing each other.

The wire feed classes (`Channel`, `Feed`, …) are plain classes without interfaces. The idea is that applications do their processing in a format-agnostic way with the `Synd*` beans, so the convenience of interfaces is only needed there.

### Property semantics

All ROME beans follow the same conventions:

- **Properties are references.** Getters return, and setters store, the actual objects, not copies (apart from primitive values). If you modify a mutable object you got from a bean, you modify the bean. If two feeds share a list, they share its contents. Use `clone()` for independent copies.
- **Collections are never `null`.** Getters of collection properties of the default implementations return an empty, modifiable list if nothing has been set, even after you set the property to `null`. You can therefore always write `feed.getEntries().add(entry)`.
- **Unset values are `null`** for objects and strings, and `boolean` properties are `false`. Other primitive properties of the wire feed model use sentinel values, for example `-1` for the RSS `ttl` or `0` for the length of an enclosure.
- **Values are unescaped.** The value of a `SyndContent` (or of an RSS `Description` or Atom `Content`) is the actual text or markup, without XML escaping or Base64 encoding. The `type` (and, for Atom 0.3, the `mode`) tells you how the element was encoded in the feed. When generating a feed, ROME escapes values as required.

The beans implement `equals()`, `hashCode()`, `toString()` and a deep `clone()` based on their bean properties, using the [bean utilities](bean-utilities.md). The default implementations are `Serializable`; the interfaces are not, so that implementations that cannot be serialized remain possible.

### Convenience properties

Some properties of `SyndFeedImpl` and `SyndEntryImpl` do not have fields of their own but are stored in the built-in Dublin Core module (`DCModule`), which is always present in the module list of a `SyndFeedImpl`/`SyndEntryImpl`:

| Bean | Property | Dublin Core element |
| --- | --- | --- |
| `SyndFeed` | `publishedDate` | `dc:date` |
| `SyndFeed` | `author` | `dc:creator` |
| `SyndFeed` | `copyright` | `dc:rights` |
| `SyndFeed` | `language` | `dc:language` |
| `SyndFeed` | `categories` | `dc:subject` (as a facade over the DC subjects) |
| `SyndEntry` | `publishedDate` | `dc:date` |
| `SyndEntry` | `author` | `dc:creator` (if no `authors` are set) |

This has two practical consequences:

- When a feed contains both a native element and its Dublin Core counterpart, the Dublin Core value can win. For example, the `publishedDate` of an RSS 2.0 item with both `pubDate` and `dc:date` is taken from `dc:date`.
- When you generate a format that supports modules (RSS 1.0, RSS 2.0, Atom), the values are written both as native elements and as `dc:` elements, for example `<pubDate>` *and* `<dc:date>`.

When a bean is cloned, the convenience properties are skipped because they are copied as part of the Dublin Core module (`SyndFeedImpl.CONVENIENCE_PROPERTIES`, `SyndEntryImpl.CONVENIENCE_PROPERTIES`).

### Supported feed types

`SyndFeed.getSupportedFeedTypes()` returns the feed types that can be converted from and to (one per registered converter). The `feedType` property selects the output format; it is set automatically when a `SyndFeed` is created from a parsed feed. See [Feed type detection](feed-type-detection.md).

## The wire feed model

The wire feed model stays close to the XML of the formats. Use it only when you need format-specific details that the `Synd*` model cannot represent.

`com.rometools.rome.feed.WireFeed` is the abstract base class of the format-specific models. It holds what all formats have in common:

| Property | Description |
| --- | --- |
| `feedType` | The feed type, for example `rss_2.0` or `atom_1.0`. It is set by the parser and selects the generator on output. |
| `encoding` | The character encoding written into the XML declaration. |
| `modules` | The modules of the feed. |
| `foreignMarkup` | Unknown elements on the feed level. |
| `styleSheet` | The URL of an XSL stylesheet, written as `xml-stylesheet` processing instruction. Not recommended for new feeds, because [browsers are removing XSLT support](https://developer.chrome.com/docs/web-platform/deprecating-xslt). |

There are two subclasses:

- **`com.rometools.rome.feed.rss.Channel`** represents all RSS versions. Its items are `Item` objects; further classes in the package are `Guid`, `Description`, `Content`, `Enclosure`, `Category`, `Source`, `Image`, `TextInput` and `Cloud`. The channel and its items contain the union of the elements of all RSS versions; what is actually used depends on the version.
- **`com.rometools.rome.feed.atom.Feed`** represents Atom 0.3 and 1.0. Its entries are `Entry` objects; further classes are `Link`, `Person`, `Content`, `Category` and `Generator`.

You get wire feeds from `WireFeedInput.build(...)`, from `SyndFeed.originalWireFeed()` (if the [wire feed was preserved](../read-feeds.md#format-specific-data)) or from `SyndFeed.createWireFeed()`. `WireFeedOutput` writes them as XML. Because a `Channel` can only be written as RSS and a `Feed` only as Atom, the feed type must match the class.

``` java
import com.rometools.rome.feed.rss.Channel;
import com.rometools.rome.feed.rss.Item;
import com.rometools.rome.io.WireFeedOutput;

public class WriteWireFeed {

    public static void main(String[] args) throws Exception {
        Item item = new Item();
        item.setTitle("Hello");
        item.setLink("https://example.org/hello");

        Channel channel = new Channel("rss_2.0");
        channel.setTitle("Example");
        channel.setLink("https://example.org/");
        channel.setDescription("A feed built with the RSS model");
        channel.getItems().add(item);

        System.out.println(new WireFeedOutput().outputString(channel));
    }

}
```

## Converters

A converter (`com.rometools.rome.feed.synd.Converter`) translates between one wire feed type and the `SyndFeed` model. ROME has a converter for each feed type (`ConverterForRSS090` … `ConverterForRSS20`, `ConverterForAtom03`, `ConverterForAtom10` in `com.rometools.rome.feed.synd.impl`).

Converters are plugins and can be replaced. The interface is shown in [Writing plugins](plugin-mechanism.md#writing-plugins). How specific data is mapped is described in [Date handling](date-handling.md) and [URI mapping](uri-mapping.md).

## Modules

Modules represent the data of feed extensions, that is elements from additional XML namespaces.

| Class | Description |
| --- | --- |
| `com.rometools.rome.feed.module.Module` | The interface of all modules. `getUri()` returns the namespace URI that identifies the module. Modules are `Cloneable`, `Serializable` and `CopyFrom`. |
| `com.rometools.rome.feed.module.ModuleImpl` | An abstract base class for module implementations that provides `equals`, `hashCode`, `toString` and `clone`. |
| `com.rometools.rome.feed.module.Extendable` | Implemented by everything that can carry modules: `SyndFeed`, `SyndEntry`, `SyndPerson` (and therefore the Atom `Person`), `WireFeed`, RSS `Item` and Atom `Entry`. It defines `getModules()`, `setModules(...)` and `getModule(String uri)`. |
| `DCModule` / `DCModuleImpl` | The [Dublin Core](https://www.dublincore.org/specifications/dublin-core/dces/) module (`http://purl.org/dc/elements/1.1/`) with `title`, `creator`, `subject`, `description`, `publisher`, `contributor`, `date`, `type`, `format`, `identifier`, `source`, `language`, `relation`, `coverage` and `rights` (each also as a list). |
| `SyModule` / `SyModuleImpl` | The [Syndication](https://web.resource.org/rss/1.0/modules/syndication/) module (`http://purl.org/rss/1.0/modules/syndication/`) with `updatePeriod`, `updateFrequency` and `updateBase`. |

To read module data, look the module up by its URI and cast it to its interface:

``` java
import com.rometools.rome.feed.module.SyModule;
import com.rometools.rome.feed.synd.SyndFeed;
import com.rometools.rome.io.SyndFeedInput;
import com.rometools.rome.io.XmlReader;

import java.io.File;

public class ReadModule {

    public static void main(String[] args) throws Exception {
        try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
            SyndFeed feed = new SyndFeedInput().build(reader);

            SyModule sy = (SyModule) feed.getModule(SyModule.URI);
            if (sy != null) {
                System.out.println("Updated " + sy.getUpdateFrequency() + " times per " + sy.getUpdatePeriod());
            }
        }
    }

}
```

By default, the Syndication module is registered for RSS 1.0, Atom 0.3 and Atom 1.0, but not for RSS 2.0. For RSS 2.0 feeds, `feed.getModule(SyModule.URI)` returns `null`, and the elements are only available as [foreign markup](#foreign-markup), unless you [register the module](../../modules/syndication.md#registration).

Modules are copied (cloned) when ROME converts between the wire feed model and the `SyndFeed` model, so data of all modules is preserved in both directions. Whether a module is written depends on the generator configuration of the target feed type. Many more modules are available in [`rome-modules`](../../modules/index.md), and you can [write your own](../../modules/custom-modules.md).

## Foreign markup

Elements that belong neither to the feed format nor to a module that was parsed are not thrown away. The parsers collect them as JDOM `Element`s in the `foreignMarkup` property of the feed (`SyndFeed`, `WireFeed`) or the entry (`SyndEntry`, `Item`, `Entry`). Converters copy foreign markup between the models, and most generators write it back, so unknown extensions survive a read-modify-write cycle.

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

# Plugin mechanism

ROME uses plugins for almost everything it does. Feed parsers, feed generators, converters and
module parsers and generators are all plugins. They are declared in `rome.properties` files
and loaded when ROME starts.

You can use the same mechanism to:

- add support for a new feed format, such as OPML from `rome-opml`
- add support for a namespace (module), as `rome-modules` does
- replace a built-in parser, generator or converter with your own version

## Where plugins are declared

ROME reads its configuration from two places:

1. The **master file** `com/rometools/rome/rome.properties`, which ships inside the `rome` JAR.
   It declares all built-in plugins and default settings.
2. **Every** file named `rome.properties` at the root of the classpath. ROME finds them with
   `ClassLoader.getResources("rome.properties")`, so each JAR can carry its own file.

To add plugins, put a `rome.properties` file at the root of your JAR or classpath (in a Maven
project: `src/main/resources/rome.properties`). Do not edit or replace the master file.

!!! note "Load order"

    The master file is always loaded first. The order of the other `rome.properties` files
    follows the order in which the class loader returns them, which is usually the classpath
    order. Do not rely on a particular order between two extension JARs.

## Property keys

| Key | Plugin interface | Plugins are identified by |
| --- | --- | --- |
| `WireFeedParser.classes` | `com.rometools.rome.io.WireFeedParser` | feed type (`getType()`) |
| `WireFeedGenerator.classes` | `com.rometools.rome.io.WireFeedGenerator` | feed type (`getType()`) |
| `Converter.classes` | `com.rometools.rome.feed.synd.Converter` | feed type (`getType()`) |
| `<type>.feed.ModuleParser.classes` | `com.rometools.rome.io.ModuleParser` | namespace URI (`getNamespaceUri()`) |
| `<type>.item.ModuleParser.classes` | `com.rometools.rome.io.ModuleParser` | namespace URI |
| `<type>.person.ModuleParser.classes` | `com.rometools.rome.io.ModuleParser` | namespace URI |
| `<type>.feed.ModuleGenerator.classes` | `com.rometools.rome.io.ModuleGenerator` | namespace URI |
| `<type>.item.ModuleGenerator.classes` | `com.rometools.rome.io.ModuleGenerator` | namespace URI |
| `<type>.person.ModuleGenerator.classes` | `com.rometools.rome.io.ModuleGenerator` | namespace URI |

`<type>` is a feed type such as `rss_2.0` or `atom_1.0` (see [Feed type detection](feed-type-detection.md)).
`feed` means the channel or feed level, `item` the item or entry level, and `person` the Atom 1.0
person constructs (author and contributor).

Two more keys configure behaviour instead of plugins:

| Key | Meaning |
| --- | --- |
| `datetime.extra.masks` | Extra date formats for parsing, see [Date handling](date-handling.md) |
| `xml.namespaces.max` | Maximum number of namespace declarations per document (default `100`), see [XML security](xml-security.md) |

### Value syntax

- Class names in a value are separated by spaces or commas. A backslash at the end of a line
  continues the value on the next line (standard `java.util.Properties` syntax).
- `datetime.extra.masks` is different: masks are separated by `|`, because date masks
  contain spaces and commas.
- For plugin keys, the values of **all** files are combined. Your file adds to the master file;
  it does not replace it.
- For `xml.namespaces.max`, the value from the **last** file that defines it wins.

Example from `rome-modules` (shortened):

``` properties
rss_2.0.item.ModuleParser.classes=com.rometools.modules.content.io.ContentModuleParser \
                                  com.rometools.modules.itunes.io.ITunesParser \
                                  com.rometools.modules.mediarss.io.MediaModuleParser

rss_2.0.item.ModuleGenerator.classes=com.rometools.modules.content.io.ContentModuleGenerator \
                                     com.rometools.modules.itunes.io.ITunesGenerator \
                                     com.rometools.modules.mediarss.io.MediaModuleGenerator
```

## The default configuration

The master file declares these plugins (comments removed, lists shortened):

``` properties
WireFeedParser.classes=com.rometools.rome.io.impl.RSS090Parser \
                       com.rometools.rome.io.impl.RSS091NetscapeParser \
                       com.rometools.rome.io.impl.RSS091UserlandParser \
                       com.rometools.rome.io.impl.RSS092Parser \
                       com.rometools.rome.io.impl.RSS093Parser \
                       com.rometools.rome.io.impl.RSS094Parser \
                       com.rometools.rome.io.impl.RSS10Parser \
                       com.rometools.rome.io.impl.RSS20wNSParser \
                       com.rometools.rome.io.impl.RSS20Parser \
                       com.rometools.rome.io.impl.Atom10Parser \
                       com.rometools.rome.io.impl.Atom03Parser

atom_1.0.feed.ModuleParser.classes=com.rometools.rome.io.impl.SyModuleParser \
                                   com.rometools.rome.io.impl.DCModuleParser
atom_1.0.item.ModuleParser.classes=com.rometools.rome.io.impl.DCModuleParser
rss_2.0.feed.ModuleParser.classes=com.rometools.rome.io.impl.DCModuleParser
rss_2.0.item.ModuleParser.classes=com.rometools.rome.io.impl.DCModuleParser
# ... the same for atom_0.3, rss_1.0 and rss_2.0wNS

WireFeedGenerator.classes=com.rometools.rome.io.impl.RSS090Generator \
                          ...
                          com.rometools.rome.io.impl.Atom03Generator

Converter.classes=com.rometools.rome.feed.synd.impl.ConverterForAtom10 \
                  ...
                  com.rometools.rome.feed.synd.impl.ConverterForRSS20

xml.namespaces.max=100
```

The Dublin Core module (`DCModuleParser`/`DCModuleGenerator`) is registered for `rss_1.0`,
`rss_2.0`, `atom_0.3` and `atom_1.0` (and `rss_2.0wNS` for parsing). The Syndication module
(`SyModuleParser`/`SyModuleGenerator`) is registered at feed level for `rss_1.0`, `atom_0.3`
and `atom_1.0`. The RSS 0.9x types have no modules registered by default, but you can register
modules for them in the same way.

## How plugins are selected

### Parsers: first match wins

When you parse a document, ROME asks each parser in turn whether the document is its type
(`isMyType(Document)`). The first parser that answers `true` parses the document. The order is
the order in which the classes appear in the `rome.properties` files. That is why
`RSS20wNSParser` comes before `RSS20Parser` in the master file: both would accept an RSS 2.0
document that uses the UserLand namespace.

If no parser accepts the document, ROME throws an `IllegalArgumentException` with the message
`Invalid document`.

### Generators and converters: by feed type

Generators and converters are looked up by feed type. When you call
`new SyndFeedOutput().output(feed, writer)`, ROME uses the generator whose `getType()` equals
`feed.getFeedType()`.

### Module parsers: by namespace

For each feed, item or person element, ROME calls a module parser only if the element has at
least one direct child element in the parser's namespace. The resulting `Module` is added to the
feed, entry or person.

### Same key: the later plugin wins

Each plugin has a key: the feed type for parsers, generators and converters, and the namespace
URI for module plugins. If two plugins have the same key, ROME keeps only the one declared
**later**. The earlier one is dropped.

This is how you replace a built-in plugin: declare a class with the same key in your own
`rome.properties`. Because your file is loaded after the master file, your class wins.

!!! warning "A replacement parser moves in the detection order"

    A replacement parser takes the position where **it** is declared, not the position of the
    parser it replaces. A parser declared in your `rome.properties` therefore comes after all
    built-in parsers. A built-in parser that accepts the same documents still sees them first.

## Example: replace a built-in parser

Some feeds declare `version="2"` instead of `version="2.0"`. The built-in RSS 2.0 parser rejects
them with `Invalid document`. This parser accepts them as well:

``` java
package org.example.rome;

import org.jdom2.Document;
import org.jdom2.Element;

import com.rometools.rome.io.impl.RSS20Parser;

/**
 * Also accepts RSS 2.0 feeds that declare version="2" instead of version="2.0".
 */
public class TolerantRSS20Parser extends RSS20Parser {

    @Override
    public boolean isMyType(Document document) {
        Element root = document.getRootElement();
        if ("rss".equals(root.getName()) && "2".equals(root.getAttributeValue("version"))) {
            return true;
        }
        return super.isMyType(document);
    }
}
```

Register it in `src/main/resources/rome.properties`:

``` properties
WireFeedParser.classes=org.example.rome.TolerantRSS20Parser
```

`TolerantRSS20Parser` inherits `getType()` from `RSS20Parser` and returns `rss_2.0`. It
therefore replaces the built-in `RSS20Parser`. Feeds it parses are reported as `rss_2.0`, and
the built-in RSS 2.0 converter and module parsers are used for them.

!!! note "Classes in `io.impl` are not a stable API"

    `RSS20Parser` and the other classes in `com.rometools.rome.io.impl` are implementation
    classes. Their protected methods can change between minor releases. If you extend them,
    test your plugin again whenever you upgrade ROME.

## Writing plugins

| To add | Implement | Useful base class |
| --- | --- | --- |
| A feed format (parsing) | `WireFeedParser` | `com.rometools.rome.io.impl.BaseWireFeedParser` |
| A feed format (output) | `WireFeedGenerator` | `com.rometools.rome.io.impl.BaseWireFeedGenerator` |
| Conversion to and from `SyndFeed` | `Converter` | one of the `ConverterFor*` classes in `com.rometools.rome.feed.synd.impl` |
| A namespace (module) | `ModuleParser` and `ModuleGenerator` | none needed, see [Create a module](../../modules/custom-modules.md) |

The interfaces are small:

``` java
public interface WireFeedParser {
    String getType();
    boolean isMyType(Document document);
    WireFeed parse(Document document, boolean validate, Locale locale)
            throws IllegalArgumentException, FeedException;
}

public interface WireFeedGenerator {
    String getType();
    Document generate(WireFeed feed) throws IllegalArgumentException, FeedException;
}

public interface Converter {
    String getType();
    void copyInto(WireFeed feed, SyndFeed syndFeed); // wire feed -> SyndFeed
    WireFeed createRealFeed(SyndFeed syndFeed);      // SyndFeed -> new wire feed
}

public interface ModuleParser {
    String getNamespaceUri();
    Module parse(Element element, Locale locale);
}

public interface ModuleGenerator {
    String getNamespaceUri();
    Set<Namespace> getNamespaces();
    void generate(Module module, Element element);
}
```

`BaseWireFeedParser` and `BaseWireFeedGenerator` read the
`<type>.feed|item|person.ModuleParser.classes` and `...ModuleGenerator.classes` keys for you.
They also handle foreign markup and provide helper methods for module parsing and generation.

A new feed format needs all three plugins (parser, generator and converter) with the same
feed type. A parser for a variant of an existing format can be enough on its own: the parsers
for `rss_2.0wNS` and `rss_2.0yahoo` have their own plugin key, but the `Channel` they return
has the feed type `rss_2.0`, so the existing RSS 2.0 converter and generator are used.

### Module plugins that need the feed parser

A module parser or generator can implement `DelegatingModuleParser` or
`DelegatingModuleGenerator`. ROME then calls `setFeedParser(WireFeedParser)` or
`setFeedGenerator(WireFeedGenerator)` after creating it, so the module can let the feed parser or
generator handle nested elements. The SSE module in `rome-modules` uses this.

### Rules for plugin classes

- A plugin class must be public and have a public no-argument constructor.
- If your application is a Java module, it must open or export the package of the plugin class, see
  [Java modules](java-modules.md#custom-plugins).
- ROME creates each plugin once per property key and class loader (see
  [When plugins are loaded](#when-plugins-are-loaded)) and shares the instance across threads. Do
  not keep per-feed state in fields.
- If the constructor of a plugin class fails, ROME throws a `RuntimeException` with the message
  `could not instantiate plugin <class name>`.
- If a class is not found, for example because of a typo in `rome.properties`, the message is
  `could not instantiate plugin null`, see
  [Known issues](../../help/known-issues.md#name-of-a-missing-plugin-class-is-not-reported).
- When you parse with `SyndFeedInput.build(Reader)`, these exceptions may reach you wrapped in a
  `ParsingFeedException` with the message `Invalid XML`. Check the cause.

## When plugins are loaded

Plugins are loaded on first use and then cached:

- `WireFeedInput` and `WireFeedOutput` keep one set of parsers or generators **per class
  loader**.
- Each parser and generator loads its own module plugins when it is created.
- The converters are loaded once, when the class `SyndFeedImpl` is initialised.
- The `rome.properties` files are read once per class loader.

Changes to `rome.properties` files therefore have no effect on a running application. Restart
it after you change them.

### Which class loader is used

ROME loads `rome.properties` files and plugin classes through
`com.rometools.rome.feed.impl.ConfigurableClassLoader.INSTANCE`. By default this is the class
loader that loaded ROME itself. Your plugin classes and your `rome.properties` file must be
visible to that class loader.

In environments with several class loaders (application servers, OSGi, plugin systems), you
can set the class loader **before** ROME is used for the first time:

``` java
import com.rometools.rome.feed.impl.ConfigurableClassLoader;

public class SetClassLoader {

    public static void main(String[] args) {
        ClassLoader classLoader = SetClassLoader.class.getClassLoader();
        ConfigurableClassLoader.INSTANCE.setClassLoader(classLoader);
    }

}
```

The setting is global for the JVM (or for the class loader that loaded ROME). Plugins that were
already loaded are not reloaded.

For OSGi containers, see [OSGi](osgi.md#plugins-and-class-loaders).

## Plugins in other ROME artifacts

| Artifact | What its `rome.properties` adds |
| --- | --- |
| `rome-modules` | Module parsers and generators for many namespaces (iTunes, Media RSS, GeoRSS, Content, Slash and others), and the parse-only feed type `rss_2.0yahoo` |
| `rome-opml` | Parsers, generators and converters for OPML (`opml_1.0`, `opml_1.1`, `opml_2.0`) |

See [Modules](../../modules/index.md) and [OPML](../../opml/index.md).

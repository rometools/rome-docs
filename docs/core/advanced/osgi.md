# OSGi

The `rome` and `rome-modules` JARs are OSGi bundles.

!!! warning "Feeds can't be read without further configuration"

    Since version 2.1.2, the manifests of both bundles lack two packages, so reading a feed fails
    with a `ClassNotFoundException`. For workarounds, see
    [Known issues](../../help/known-issues.md#osgi-feeds-cant-be-read).

## Bundles

### `rome`

| Header | Value |
| --- | --- |
| `Bundle-SymbolicName` | `com.rometools.rome` |
| `Export-Package` | `com.rometools.rome.feed`, `com.rometools.rome.feed.atom`, `com.rometools.rome.feed.impl`, `com.rometools.rome.feed.module`, `com.rometools.rome.feed.rss`, `com.rometools.rome.feed.synd`, `com.rometools.rome.io`, `com.rometools.utils` |
| `Import-Package` | `org.jdom2` (and its subpackages `filter`, `input`, `input.sax`, `output`), `org.slf4j` (version range `[2.0,3)`), `org.w3c.dom`, `org.xml.sax` |
| `Require-Capability` | Java SE 1.8 or later |

The bundle embeds `rome-utils` and exports its package `com.rometools.utils`. You do not need to
install `rome-utils` as a separate bundle.

The implementation packages `com.rometools.rome.io.impl` and `com.rometools.rome.feed.synd.impl`
are **not** exported. Classes such as `DateParser`, `RSS20Parser` or `BaseWireFeedParser` are
therefore not available to other bundles. Plugins that extend them (see
[Plugin mechanism](plugin-mechanism.md)) cannot be deployed as separate bundles.

Your runtime also needs bundles for the following libraries:

- **JDOM 2:** The JAR on Maven Central is not an OSGi bundle. Use a repackaged version such as
  `org.apache.servicemix.bundles:org.apache.servicemix.bundles.jdom`.
- **SLF4J 2:** Install `slf4j-api` and a provider, such as `slf4j-simple` or Logback. SLF4J finds
  the provider with Java's `ServiceLoader`, which requires an additional bundle in OSGi, for
  example [Apache Aries SPI Fly](https://aries.apache.org/documentation/modules/spi-fly.html).

### `rome-modules`

The `rome-modules` bundle **embeds** `rome` and `rome-utils`. It exports:

- all packages `com.rometools.modules.*` except the `*.io` packages, which contain the module
  parsers and generators
- the public `rome` packages (`com.rometools.rome.feed`, `.feed.atom`, `.feed.module`,
  `.feed.rss`, `.feed.synd`, `.io`) and `com.rometools.utils`

If you need the modules, install `rome-modules` **instead of** `rome`. Because ROME and the
modules then share one class loader, ROME finds the modules' `rome.properties` file and plugin
classes without further configuration. If you install both bundles, the ROME packages are
exported twice, and a bundle that wires to the `rome` bundle uses a ROME copy that does not
know the modules.

The `rome-modules` bundle does not export `com.rometools.rome.feed.impl`. If you use the
[bean utilities](bean-utilities.md) or `ConfigurableClassLoader`, import them from the
`rome` bundle or embed them.

### `rome-opml`

`rome-opml` (and `rome-utils` on its own) contain no OSGi metadata. To use OPML in an OSGi
container, embed `rome-opml` in your own bundle or wrap it, for example with the `bnd` tool.
Because the OPML plugins are registered through `rome.properties`, ROME must be able to see
that file; see below.

## Plugins and class loaders

ROME looks for `rome.properties` files and plugin classes through a single class loader, see
[Which class loader is used](plugin-mechanism.md#which-class-loader-is-used). By default this is the class
loader of the bundle that contains ROME.

In OSGi, every bundle has its own class loader. A `rome.properties` file in your bundle, and
the plugin classes it names, are therefore invisible to ROME by default. If you
only need the modules that ship with ROME, use `rome-modules`, which works without configuration
(see above). For your own plugins, you have two options:

1. **Embed ROME in your bundle (recommended)**, together with your plugins and your
   `rome.properties`. With the Maven Bundle Plugin, set `Embed-Dependency` to `rome,rome-utils` and
   `Embed-Transitive` to `true`. ROME and your plugins then share
   your bundle's class loader, and other bundles that use ROME are not affected.
2. **Set a class loader** that can see both ROME and your plugins, before ROME is used for the
   first time. A small delegating class loader works:

``` java
import java.io.IOException;
import java.net.URL;
import java.util.Enumeration;

import com.rometools.rome.feed.impl.ConfigurableClassLoader;
import com.rometools.rome.io.SyndFeedInput;

public final class RomeSetup {

    private RomeSetup() {
    }

    /**
     * Lets ROME find plugin classes and rome.properties files in the bundle of pluginClass.
     * Call this once, for example in your bundle activator, before ROME is used.
     */
    public static void registerPlugins(Class<?> pluginClass) {
        final ClassLoader romeLoader = SyndFeedInput.class.getClassLoader();
        final ClassLoader pluginLoader = pluginClass.getClassLoader();
        ConfigurableClassLoader.INSTANCE.setClassLoader(new ClassLoader(romeLoader) {
            @Override
            protected Class<?> findClass(String name) throws ClassNotFoundException {
                return pluginLoader.loadClass(name);
            }

            @Override
            protected URL findResource(String name) {
                return pluginLoader.getResource(name);
            }

            @Override
            protected Enumeration<URL> findResources(String name) throws IOException {
                return pluginLoader.getResources(name);
            }
        });
    }
}
```

The ROME class loader is the parent, so ROME still finds its own master file
`com/rometools/rome/rome.properties` and its built-in plugins. Your bundle must import the
packages your plugins need, and `com.rometools.rome.feed.impl` for `ConfigurableClassLoader`.

!!! warning "Set the class loader early"

    ROME loads plugins once and does not reload them (see
    [When plugins are loaded](plugin-mechanism.md#when-plugins-are-loaded)). Call `setClassLoader` before any
    other bundle uses ROME. The setting is global for the ROME bundle, so two bundles that set different
    class loaders interfere with each other.

### `rome.pluginmanager.useloadclass`

By default, ROME loads plugin classes with `Class.forName(name, true, classLoader)`. Some OSGi
containers have had problems with `Class.forName`. If you set the system property
`rome.pluginmanager.useloadclass` to `true`, ROME uses `classLoader.loadClass(name)` instead:

``` bash
java -Drome.pluginmanager.useloadclass=true ...
```

In Apache Karaf, for example, add the property to `etc/system.properties`.

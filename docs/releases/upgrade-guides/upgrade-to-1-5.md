# Upgrading to 1.5+

ROME 1.5.0 has new Maven artifacts and new packages. For most applications, it is enough to adapt
these, because the names of the classes stayed the same. The latest 1.x version is **1.19.0**.

The following has changed:

- **[Java](#java-version):** Java 6 or higher is required, Java 8 or higher for 1.19.0.
- **[Maven artifacts](#dependencies):** The group ID is now `com.rometools`.
- **[Packages](#packages):** `com.sun.syndication` was replaced by packages in `com.rometools`.
- **[API](#api-changes):** The bean utilities and the iTunes module have changed.
- **[Libraries](#other-changes):** ROME uses JDOM 2 and SLF4J.
- **[Security](#other-changes):** Feeds with a DOCTYPE are rejected.

## Java version

ROME 1.5.0 to 1.18.0 require Java 6 or higher, ROME 1.19.0 requires Java 8 or higher.

## Dependencies

Replace the old dependencies with the new ones:

| Old dependency | New dependency |
| -------------- | -------------- |
| `net.java.dev.rome:rome`<br>`rome:rome` | `com.rometools:rome` |
| `net.java.dev.rome:rome-fetcher`<br>`org.rometools:rome-fetcher`<br>`rome:rome-fetcher` | `com.rometools:rome-fetcher` |
| `net.java.dev.rome:rome-propono` | `com.rometools:rome-propono` |
| `org.rometools:rome-certiorem` | `com.rometools:rome-certiorem` |
| `org.rometools:rome-modules`<br>`rome:georss`<br>`rome:modules`<br>`rome:opensearch` | `com.rometools:rome-modules` |
| `org.rometools:rome-opml` | `com.rometools:rome-opml` |

## Packages

Apply the following replacements in this order to your code and your `rome.properties` files:

| Search | Replace with |
| ------ | ------------ |
| `com.sun.syndication.feed.module.<name>` | `com.rometools.modules.<name>` |
| `com.sun.syndication.feed.opml` | `com.rometools.opml.feed.opml` |
| `com.sun.syndication.fetcher` | `com.rometools.fetcher` |
| `com.sun.syndication.propono` | `com.rometools.propono` |
| `com.sun.syndication` | `com.rometools.rome` |
| `org.rometools` | `com.rometools` |

Repeat the first replacement for each module you use, for example with `itunes` or `mediarss` as
`<name>`. Skip it for Dublin Core and Syndication, which are part of ROME.

## API changes

| Version | Change |
| ------- | ------ |
| 1.12.0  | `ObjectBean` was removed. `ToStringBean`, `EqualsBean` and `CloneableBean` only have static methods, see [Bean utilities](../../core/advanced/bean-utilities.md). |
| 1.15.0  | **iTunes:** `imageUri` is a `String` instead of a `URI`. |

## Other changes

- **JDOM 2:** If you use JDOM, for example in custom modules or for foreign markup, replace the
  package `org.jdom` with `org.jdom2`. See the
  [JDOM 2 migration guide](https://github.com/hunterhacker/jdom/wiki/JDOM2-Migration-Issues).
- **Logging:** ROME uses SLF4J. To see its log output, install an SLF4J provider such as Logback.
  ROME 1.19.0 requires a provider for SLF4J 2, for example Logback 1.3 or later.
- **DOCTYPE:** Since 1.5.1, feeds with a DOCTYPE are rejected, see
  [XML security](../../core/advanced/xml-security.md#allowing-doctype-declarations).
- **Generics:** Collections are typed, for example `List<SyndEntry>`. Existing casts still compile.

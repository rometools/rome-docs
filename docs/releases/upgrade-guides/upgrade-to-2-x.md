# Upgrading to 2.x

ROME 2.x removes deprecated modules and changes some details. For most applications, it is enough to
change the version to {{ rome_version }}, because the Maven artifacts, the packages and the core API
stayed the same.

The following has changed:

- **[Java](#java-version):** Java 8 or higher is required.
- **[Logging](#dependencies):** An SLF4J 2 provider is required for log output.
- **[Removed modules](#removed-modules):** Fetcher, Propono and Certiorem no longer exist.
- **[API](#api-changes):** `Price` of Media RSS has changed, and constructors of `XmlReader` are
  deprecated.
- **[Behavior](#behavioral-changes):** Some feeds are read or written differently, for example the
  link of Atom feeds.

## Java version

ROME 2.x requires Java 8 or higher. The only exception is ROME 2.0.0, which requires Java 11 or higher.

## Dependencies

ROME uses SLF4J 2, which ignores providers for SLF4J 1.7. If SLF4J prints
`No SLF4J providers were found`, install a provider for SLF4J 2, for example Logback 1.3 or later.

## Removed modules

ROME 2.0.0 removed Fetcher, Propono and Certiorem. There is no replacement for Propono and Certiorem.
If you depend on them, you have to stay on your current version, which doesn't receive security fixes.

### Replacing ROME Fetcher

Download the feed with an HTTP client and pass the response to `XmlReader`, see
[Read feeds](../../core/read-feeds.md#from-web). If you used the cache of Fetcher, send
[conditional requests](../../core/read-feeds.md#conditional-requests) instead.

## API changes

| Version | Change |
| ------- | ------ |
| 2.0.0   | **Media RSS:** `Price` uses `BigDecimal` and `Currency` instead of `Double` and `String`. |
| 2.0.0   | The constructors of `XmlReader` with `URL` or `URLConnection` are deprecated and will be removed in 3.0.0. Download the feed with an HTTP client instead, see [Read feeds](../../core/read-feeds.md#from-web). |

## Behavioral changes

| Version | Change |
| ------- | ------ |
| 2.0.0   | **Atom 1.0:** `SyndFeed.getLink` returns the address of the feed instead of the website if the feed contains a link with `rel="self"`, see [Known issues](../../help/known-issues.md#atom-1-0). |
| 2.0.0   | **RSS:** The `length` of enclosures is also written if it is `0`. |
| 2.0.0   | **Media RSS:** Spaces in the URLs of contents are replaced by `%20` instead of `+`. |
| 2.1.2   | Feeds with more than 100 namespaces are rejected, see [XML security](../../core/advanced/xml-security.md#configuring-the-namespace-limit). |
| 2.2.0   | More dates are recognized, for example with the time zone `+0100` in Atom, see [Date handling](../../core/advanced/date-handling.md). |
| 2.2.0   | **iTunes:** `explicit` is written as `true` or `false` instead of `yes` or `no`. `complete` and `isClosedCaptioned` are written as `Yes` instead of `yes`. |

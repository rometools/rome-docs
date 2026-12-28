---
icon: lucide/scroll-text
---

# Release notes

ROME has been published on Maven Central under the group ID `com.rometools` since version 1.5.0. To
switch to a newer version, follow the [upgrade guides](../upgrade-guides/index.md).

Each version contains download links. The JARs don't include their dependencies, so it's easier to use
Maven or Gradle, see [Installation](../../core/installation.md).

## 2.x

| Version | Released | Java | Highlights |
| ------- | -------- | ---- | ---------- |
| [2.2.0](2-2-0.md) | December 21, 2026 | 8+ | OPML 1.1, more lenient date parsing |
| [2.1.2](2-1-2.md) | December 14, 2026 | 8+ | **Security release** |
| [2.1.1](2-1-1.md) | December 14, 2026 | 8+ | Dependency updates |
| [2.1.0](2-1-0.md) | March 12, 2023 | 8+ | Java 8, GraalVM native images |
| [2.0.0](2-0-0.md) | February 22, 2023 | 11+ | Fetcher, Propono and Certiorem removed |

## 1.x

| Version | Released | Java | Highlights |
| ------- | -------- | ---- | ---------- |
| [1.19.0](1-19-0.md) | February 15, 2023 | 8+ | Last 1.x version, SLF4J 2 |
| [1.18.0](1-18-0.md) | December 28, 2021 | 6+ | Stylesheets |
| [1.17.0](1-17-0.md) | December 24, 2021 | 6+ | Dependency updates |
| [1.16.0](1-16-0.md) | July 6, 2021 | 6+ | fyyd and FeedPress modules |
| [1.15.0](1-15-0.md) | July 15, 2020 | 6+ | iTunes image URI as `String` |
| [1.14.1](1-14-1.md) | June 28, 2020 | 6+ | Corrected POMs |
| [1.14.0](1-14-0.md) | June 26, 2020 | 6+ | Build changes |
| [1.13.1](1-13-1.md) | June 8, 2020 | 6+ | iTunes bug fix |
| [1.13.0](1-13-0.md) | June 3, 2020 | 6+ | iTunes image URI |
| [1.12.2](1-12-2.md) | September 17, 2019 | 6+ | iTunes bug fix |
| [1.12.1](1-12-1.md) | June 24, 2019 | 6+ | RSS 0.91 dates, custom date formats |
| [1.12.0](1-12-0.md) | December 2, 2018 | 6+ | Podlove Simple Chapters module |
| [1.11.1](1-11-1.md) | October 14, 2018 | 6+ | Slash and iTunes bug fixes |
| [1.11.0](1-11-0.md) | July 7, 2018 | 6+ | iTunes title |
| [1.10.0](1-10-0.md) | May 25, 2018 | 6+ | Automatic module names |
| [1.9.0](1-9-0.md) | November 25, 2017 | 6+ | Media RSS 1.5.0 |
| [1.8.1](1-8-1.md) | November 23, 2017 | 6+ | iTunes subcategories |
| [1.8.0](1-8-0.md) | September 11, 2017 | 6+ | iTunes elements of iOS 11 |
| [1.7.4](1-7-4.md) | July 8, 2017 | 6+ | RSS `guid` bug fix |
| [1.7.3](1-7-3.md) | May 7, 2017 | 6+ | Media RSS bug fix |
| [1.7.2](1-7-2.md) | April 13, 2017 | 6+ | Atom module bug fix |
| [1.7.1](1-7-1.md) | January 7, 2017 | 6+ | Several Atom links |
| [1.7.0](1-7-0.md) | July 24, 2016 | 6+ | Android support |
| [1.6.1](1-6-1.md) | June 20, 2016 | 6+ | Android bug fix |
| [1.6.0](1-6-0.md) | March 23, 2016 | 6+ | Atom and Threading modules |
| [1.5.1](1-5-1.md) | June 30, 2015 | 6+ | **Security release** |
| [1.5.0](1-5-0.md) | June 3, 2014 | 6+ | New packages and Maven coordinates |
| [1.0](1-0.md) | March 12, 2009 | 1.4+ | Access to the original feed |
| [1.0 RC2](1-0-rc2.md) | January 9, 2009 | 1.4+ | OSGi support |
| [1.0 RC1](1-0-rc1.md) | July 16, 2008 | 1.4+ | `XmlReader` and Atom 1.0 bug fixes |

## 0.x

| Version | Released | Java | Highlights |
| ------- | -------- | ---- | ---------- |
| [0.9](0-9.md) | December 11, 2006 | 1.4+ | `content:encoded` |
| [0.8](0-8.md) | February 1, 2006 | 1.4+ | Atom 1.0, enclosures |
| [0.7](0-7.md) | September 9, 2005 | 1.4+ | Custom date formats |
| [0.6](0-6.md) | April 1, 2005 | 1.4+ | XML healer |
| [0.5](0-5.md) | January 10, 2005 | 1.4+ | Lenient encoding detection |
| [0.4](0-4.md) | September 27, 2004 | 1.4+ | `XmlReader`, new class names |
| [0.3](0-3.md) | July 28, 2004 | 1.4+ | Plugins, Fetcher |
| [0.2](0-2.md) | June 16, 2004 | 1.4+ | New class names |
| [0.1](0-1.md) | June 8, 2004 | 1.4+ | First public version |

## Former subprojects

Before version 1.6.0, the modules, Fetcher and Propono were published separately. Fetcher and Propono
are [no longer maintained](../upgrade-guides/upgrade-to-2-x.md#removed-modules).

| Subproject | Version | Downloads |
| ---------- | ------- | --------- |
| Modules | 1.0 | Library: [jar](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Modules/rome-modules-1.0.jar) |
| Modules | 0.3.2 | Library: [jar](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Modules/modules-0.3.2.jar)<br>Source code: [jar](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Modules/modules-0.3.2-sources.jar)<br>Javadoc: [jar](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Modules/modules-0.3.2-javadoc.jar) |
| Modules | 0.3.1 | Library: [jar](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Modules/modules-0.3.1.jar)<br>Source code: [jar](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Modules/modules-0.3.1-sources.jar)<br>Javadoc: [jar](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Modules/modules-0.3.1-javadoc.jar) |
| Modules | 0.3 (faulty JAR, use 0.3.1 or later) | Library: [jar](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Modules/modules-0.3.jar)<br>Source code: [jar](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Modules/modules-0.3-sources.jar)<br>Javadoc: [jar](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Modules/modules-0.3-javadoc.jar) |
| Fetcher | 1.0 | Library: [jar](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Fetcher/Releases/rome-fetcher-1.0.jar)<br>Source code: [jar](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Fetcher/Releases/rome-fetcher-1.0-sources.jar)<br>Javadoc: [jar](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Fetcher/Releases/rome-fetcher-1.0-javadoc.jar) |
| Fetcher | 1.0 RC2 | Library: [jar](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Fetcher/Releases/rome-fetcher-1.0RC2.jar)<br>Source code: [zip](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Fetcher/Releases/rome-fetcher-1.0RC2-src.zip), [jar](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Fetcher/Releases/rome-fetcher-1.0RC2-sources.jar)<br>Javadoc: [jar](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Fetcher/Releases/rome-fetcher-1.0RC2-javadoc.jar) |
| Fetcher | 0.9 | Library: [zip](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Fetcher/Releases/rome-fetcher-0.9.zip), [tar.gz](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Fetcher/Releases/rome-fetcher-0.9.tar.gz)<br>Source code: [zip](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Fetcher/Releases/rome-fetcher-0.9-src.zip), [tar.gz](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Fetcher/Releases/rome-fetcher-0.9-src.tar.gz) |
| Fetcher | 0.7 | Library: [zip](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Fetcher/Releases/rome-fetcher-0.7.zip), [tar.gz](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Fetcher/Releases/rome-fetcher-0.7.tar.gz)<br>Source code: [zip](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Fetcher/Releases/rome-fetcher-0.7-src.zip), [tar.gz](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Fetcher/Releases/rome-fetcher-0.7-src.tar.gz) |
| Fetcher | 0.6 | Library: [zip](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Fetcher/Releases/rome-fetcher-0.6.zip), [tar.gz](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Fetcher/Releases/rome-fetcher-0.6.tar.gz)<br>Source code: [zip](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Fetcher/Releases/rome-fetcher-0.6-src.zip), [tar.gz](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Fetcher/Releases/rome-fetcher-0.6-src.tar.gz) |
| Fetcher | 0.5 | Library: [zip](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Fetcher/Releases/rome-fetcher-0.5.zip), [tar.gz](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Fetcher/Releases/rome-fetcher-0.5.tar.gz)<br>Source code: [zip](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Fetcher/Releases/rome-fetcher-0.5-src.zip), [tar.gz](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Fetcher/Releases/rome-fetcher-0.5-src.tar.gz) |
| Fetcher | 0.4 | Library: [zip](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Fetcher/Releases/rome-fetcher-0.4.zip), [tar.gz](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Fetcher/Releases/rome-fetcher-0.4.tar.gz)<br>Source code: [zip](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Fetcher/Releases/rome-fetcher-0.4-src.zip), [tar.gz](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Fetcher/Releases/rome-fetcher-0.4-src.tar.gz) |
| Fetcher | 0.3 | Library: [zip](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Fetcher/Releases/rome-fetcher-0.3.zip), [tar.gz](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Fetcher/Releases/rome-fetcher-0.3.tar.gz)<br>Source code: [zip](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Fetcher/Releases/rome-fetcher-0.3-src.zip), [tar.gz](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Fetcher/Releases/rome-fetcher-0.3-src.tar.gz) |
| Propono | 1.0 RC1 | Library: [zip](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Propono/rome-propono-1.0RC1.zip), [tar.gz](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Propono/rome-propono-1.0RC1.tar.gz)<br>Source code: [zip](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Propono/rome-propono-1.0RC1-src.zip), [tar.gz](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Propono/rome-propono-1.0RC1-src.tar.gz) |
| Propono | 0.6 | Library: [zip](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Propono/rome-propono-0.6.zip), [tar.gz](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Propono/rome-propono-0.6.tar.gz)<br>Source code: [zip](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Propono/rome-propono-0.6-src.zip), [tar.gz](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Propono/rome-propono-0.6-src.tar.gz) |
| Propono | 0.5 | Library: [zip](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Propono/rome-propono-0.5.zip), [tar.gz](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Propono/rome-propono-0.5.tar.gz)<br>Source code: [zip](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Propono/rome-propono-0.5-src.zip), [tar.gz](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Propono/rome-propono-0.5-src.tar.gz) |
| Propono | 0.4 | Library: [zip](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Propono/rome-propono-0.4.zip), [tar.gz](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Propono/rome-propono-0.4.tar.gz)<br>Source code: [zip](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Propono/rome-propono-0.4-src.zip), [tar.gz](https://github.com/rometools/rome/raw/2.2.0/rome/src/site/resources/Propono/rome-propono-0.4-src.tar.gz) |

!!! warning "Old versions"

    Versions before 2.1.2 contain known security vulnerabilities. Only use the downloads if you can't
    upgrade.

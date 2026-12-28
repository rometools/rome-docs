---
icon: lucide/history
---

# History

The name ROME was originally explained as *"RSS and atOM utilitiEs"*, and the project's motto is
*"All roads lead to ROME"* — every feed format ends up in the same object model.

ROME was started at Sun Microsystems in 2004, when the various flavours of RSS and Atom were
"reaching a tipping point". Several projects at Sun consumed and produced syndication feeds, but
the Java libraries available at the time did not satisfy the team. Before starting ROME, the team
evaluated them:

| Library | Assessment at the time |
|---|---|
| Informa | Existing since 2002, but "too complicated to grasp and use" (19 interfaces and 12 marker interfaces). Reads all RSS flavours, but writes only RSS 1.0 and 0.91; no RSS 2.0 output and no Atom support. Its focus had moved to Hibernate/Castor persistence and JSP tag libraries. |
| RSS4J | Last release 0.92 in April 2002; supports only RSS 0.90, 0.91 and 1.0. Considered dead. |
| RSS Utilities | A one-off JSP tag library by Rodrigo Oliveira (August 2003) with a small parser for RSS 0.91, 0.92 and 2.0; no RSS 1.0 or Atom. |
| RSSLibJ | Generation-focused RSS library, maintained but being refactored (entry added by one of its authors). |
| Sandler | Atom-only parser; not evaluated in detail. |

The conclusion was to build a library that "does one thing really well: syndication parsing,
abstract representation and conversion from/to all formats", usable on both client and server
side. Server-side add-ons were to follow later – which eventually happened with the
Fetcher, Propono and Certiorem.

The stated goal was to **ESCAPE** from "Syndication Feeds Hell". The library had to be:

| Goal | Meaning |
|---|---|
| **E**asy to use | Given a URL, get back a feed object independent of the underlying format, and serialise it to any format. |
| **S**imple | Give developers back the simplicity that made RSS successful: a very simple model for feeds and entries that hides the details of the formats. |
| **C**omplete | Handle all versions of RSS and Atom. |
| **A**bstract | Provide a Java-friendly abstraction layer that maps the commonalities of all formats into one simple JavaBeans model. |
| **P**owerful | Give access to all metadata of a feed regardless of its format, including extensions (RSS 1.0 modules, namespaced elements in Atom). |
| **E**xtensible | Define a simple pluggable architecture to support future extensions of the formats. |

The library was designed "in the same spirit as the JDOM library", taking into account
Elliotte Rusty Harold's advice on API design (his interview series *Air Bags and Other Design
Principles* with Bill Venners on artima.com). ROME itself is built on JDOM.

The resulting two-level design – the format-specific *WireFeed* beans and the abstract
*SyndFeed* beans – is still the basis of ROME 2.x.

## Timeline

| Year | Event |
|---|---|
| 2004 | Alejandro Abdelnur, Elaine Chien and Patrick Chanezon start ROME at Sun Microsystems because they find no Java library that handles the many incompatible RSS and Atom versions well. The project is hosted on java.net (`rome.dev.java.net`, with a wiki at `wiki.java.net/bin/view/Javawsxml/Rome`) and uses the package prefix `com.sun.syndication`. It requires **Java 1.4**. ROME 0.1 is published in June 2004, the first Fetcher (0.3) in July 2004. The Fetcher is developed by Nick Lothian, who joins in June as the first external developer. |
| 2004 – 2006 | Public betas 0.2 to 0.9 add Atom 1.0, modules, `XmlReader` and many parser fixes. Dave Johnson contributes the support for Atom 1.0. |
| 2006 | Proposals for a backwards-incompatible ROME 2 are discussed but never implemented. ROME 2.0.0 from 2023 is unrelated to them. |
| 2007 | Propono (Atom Publishing Protocol), developed by Dave Johnson, is published, versions 0.4 to 0.6. |
| 2008 – 2009 | ROME 1.0 RC1, RC2 and finally **ROME 1.0** (March 2009), published by Nick Lothian. |
| 2011 | After java.net has migrated its projects to a new infrastructure in late 2010, ROME moves to rometools on JIRA Studio (`rometools.jira.com`), with its own issue tracker, wiki and Subversion repository. Martin Kurz migrates more than 100 wiki pages in August. New subproject releases use the group ID `org.rometools`. Robert Cooper moves the code to the new repository, unifies the extension modules and develops Certiorem. The unreleased core code now requires Java 5 and partly uses generics. |
| 2013 | Patrick Gotthard moves the source code and the issues to GitHub in September ([rometools](https://github.com/rometools) organisation) and revives the project. Martin Kurz converts the wiki content to a Maven site based on APT. In October, Patrick Gotthard extends the incomplete use of generics to most of the code ([#172](https://github.com/rometools/rome/pull/172)) and moves ROME to JDOM 2. From then on, Patrick Gotthard and Martin Kurz are the most active developers. |
| 2014 | **ROME 1.5.0** (June 2014), the first release under the group ID `com.rometools`, renames all packages from `com.sun.syndication.*` / `org.rometools.*` to `com.rometools.*`. It uses generics and requires **Java 6**. See [Upgrading to 1.5+](releases/upgrade-guides/upgrade-to-1-5.md). |
| 2015 – 2020 | Patrick Gotthard and Misha Onoprienko maintain ROME together. Since then, Patrick Gotthard has been the main developer. |
| 2016 | **ROME 1.6.0** merges the separate repositories (core, modules, OPML, Fetcher, Propono and Certiorem) into one multi-module repository; Fetcher is deprecated. |
| 2016 | **ROME 1.7.0** deprecates Propono and Certiorem. |
| 2023 | **ROME 1.19.0** (February 15) is the last 1.x release. **ROME 2.0.0** (February 22) removes Fetcher, Propono and Certiorem and requires **Java 11**. **ROME 2.1.0** (March 12) lowers the requirement to **Java 8**. See [Upgrading to 2.x](releases/upgrade-guides/upgrade-to-2-x.md). |
| 2026 | **ROME 2.1.2** fixes three security vulnerabilities. **ROME 2.2.0** adds OPML 1.1 and more lenient date parsing. |

The changes of each version are listed in the [release notes](releases/release-notes/index.md). For
the minimum Java versions, see [Upgrading to 1.5+](releases/upgrade-guides/upgrade-to-1-5.md#java-version) and
[Upgrading to 2.x](releases/upgrade-guides/upgrade-to-2-x.md#java-version).

## Main developers

| Developer | GitHub alias | Active | Contribution |
|---|---|---|---|
| Alejandro Abdelnur | [tucu00](https://github.com/tucu00) | from 2004 | Started ROME at Sun Microsystems |
| Elaine Chien | – | from 2004 | Started ROME at Sun Microsystems |
| Patrick Chanezon | [chanezon](https://github.com/chanezon) | from 2004 | Started ROME at Sun Microsystems |
| Nick Lothian | [nlothian](https://github.com/nlothian) | 2004 – 2009 | Fetcher, release of ROME 1.0 |
| Dave Johnson | [snoopdave](https://github.com/snoopdave) | 2005 – 2021 | Atom 1.0, Propono |
| Robert Cooper | [kebernet](https://github.com/kebernet) | 2005 – 2011 | Extension modules, Certiorem |
| Martin Kurz | [imk](https://github.com/imk) | 2011 – 2017 | Wiki migration, Maven site, generics |
| Patrick Gotthard | [PatrickGotthard](https://github.com/PatrickGotthard) | since 2013 | Move to GitHub, generics, maintainer |
| Misha Onoprienko | [mishako](https://github.com/mishako) | 2015 – 2020 | Maintainer |

## Contributors

Besides the main developers, many people have contributed to ROME since the move to GitHub. The
following contributors were members of the project or had at least two pull requests merged:

| Contributor | GitHub alias | Active | Contribution |
|---|---|---|---|
| Antonio Santos | [antoniosanct](https://github.com/antoniosanct) | 2020 – 2025 | Bug fixes, tests, first implementation of OPML 1.1 support |
| Filipe La Ruina | [filaruina](https://github.com/filaruina) | 2017 – 2020 | iTunes subcategories and image URI |
| Simon Egersand | [simeg](https://github.com/simeg) | 2019 | iTunes `explicit` tag |
| Maximilian Irro | [mpgirro](https://github.com/mpgirro) | 2018 – 2019 | Podlove Simple Chapters, fyyd and FeedPress modules, Atom person constructs |
| Mark Hobson | [markhobson](https://github.com/markhobson) | 2016 – 2017 | Atom feed icon, cloning of beans |
| Farrukh Najmi | [farrukhnajmi](https://github.com/farrukhnajmi) | 2013 | Certiorem: delta feeds, synchronous requests |
| Jani Halinen | [janih](https://github.com/janih) | 2014 – 2016 | Fetcher timeouts and retry handler |
| Dmitrii Rygalov | [mityi](https://github.com/mityi) | 2014 – 2015 | Atom links in RSS, RSS images |
| Glen Mazza | [gmazza](https://github.com/gmazza) | 2014 | Dependency updates in Propono |

All contributors are listed on [GitHub](https://github.com/rometools/rome/graphs/contributors).

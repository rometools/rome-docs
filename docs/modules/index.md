---
icon: lucide/blocks
---

# Modules

Modules add support for feed extensions, for example the iTunes tags in podcasts.
The modules for [Dublin Core](dublin-core.md) and [Syndication](syndication.md) are
part of `rome`. All other modules are part of `rome-modules`. If your project declares both
dependencies, use the same version for them.

## Usage

Each module is identified by a URI. `getModule` returns the module with the given
URI, or `null` if the feed or entry doesn't use it. To write a module, add it to the
list returned by `getModules`. The pages of the modules contain examples for both.

ROME finds most modules automatically. [FeedBurner](feedburner.md),
[Simple Sharing Extensions](simple-sharing-extensions.md), the generator for
[GeoRSS GML](georss.md#gml) and [Syndication](syndication.md#registration) for RSS 2.0
have to be registered first, as described on their pages. If you register more than one
module, separate the classes in `rome.properties` with spaces.

!!! warning "Not every module supports every feed format"

    If a module doesn't support the format of the feed, its data is omitted without an error
    when the feed is written. For example, iTunes data is written to RSS 2.0 feeds, but not to
    Atom feeds. The pages of the modules list the supported formats.

## Unsupported extensions

If ROME has no module for an extension, its elements are only available as XML, see
[Foreign markup](../core/advanced/common-classes.md#foreign-markup). To read and write them
with your own classes, create a [custom module](custom-modules.md).

## Available modules

| Module                                                    | Description                                                     |
| --------------------------------------------------------- | --------------------------------------------------------------- |
| [Activity Streams](activity-streams.md)                   | Activities in social networks (unfinished)                      |
| [Atom Links](atom-links.md)                               | Atom links, authors and contributors in RSS feeds               |
| [Content](content.md)                                     | Full content of entries in RSS feeds                            |
| [Creative Commons](creative-commons.md)                   | Licenses of feeds and entries                                   |
| [Dublin Core](dublin-core.md)                             | General metadata such as publisher, language or rights          |
| [FeedBurner](feedburner.md)                               | Original links of entries in FeedBurner feeds                   |
| [FeedPress](feedpress.md)                                 | Settings for feeds hosted by FeedPress                          |
| [fyyd](fyyd.md)                                           | Ownership verification for the podcast directory fyyd           |
| [GeoRSS](georss.md)                                       | Locations of feeds and entries                                  |
| [Google Base](google-base.md)                             | Products and other items, for example with price and brand      |
| [iPhoto Photocasting](iphoto-photocasting.md)             | Photos of albums published with Apple iPhoto                    |
| [iTunes Podcasting](itunes-podcasting.md)                 | Podcast information such as author, episode number and duration |
| [Media RSS](media-rss.md)                                 | Details of images, audio and video files                        |
| [OpenSearch](opensearch.md)                               | Search results published as a feed                              |
| [Podlove Simple Chapters](podlove-simple-chapters.md)     | Chapter marks of podcast episodes                               |
| [Portable Contacts](portable-contacts.md)                 | Contact details of persons (unfinished)                         |
| [Simple List Extensions](simple-list-extensions.md)       | Grouping and sorting of entries                                 |
| [Simple Sharing Extensions](simple-sharing-extensions.md) | Synchronization of entries between multiple feeds               |
| [Slash](slash.md)                                         | Section and number of comments from the blog software Slash     |
| [Syndication](syndication.md)                             | Update frequency of a feed                                      |
| [Threading](threading.md)                                 | Replies to other entries, for example in comment feeds          |
| [Yahoo! Weather](yahoo-weather.md)                        | Weather and forecast for a location                             |

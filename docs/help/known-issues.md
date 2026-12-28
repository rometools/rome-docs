---
icon: lucide/bug
---

# Known issues

This page lists the known bugs and peculiarities of ROME {{ rome_version }}. The locations
refer to the
[source code of this version](https://github.com/rometools/rome/tree/{{ rome_version }}).
Existing GitHub issues are only linked where they are known.

Issues that only affect certain versions of a format are listed under the respective version.

## General

??? bug "Feeds without encoding are read as US-ASCII"

    [](){ #feeds-without-encoding-are-read-as-us-ascii style="scroll-margin-top: 6.5rem" }

    If a feed is served as `text/xml` or `text/html` without a charset and the XML declaration has
    no `encoding`, `XmlReader` reads it as US-ASCII. Special characters are then replaced by `�`.

    - **Location:** `XmlReader.java:590`
    - **Cause:** ROME follows RFC 3023. Its successor
      [RFC 7303](https://www.rfc-editor.org/rfc/rfc7303) removed the US-ASCII default in 2014.
    - **Workaround:** Pass UTF-8 as default encoding:
      `new XmlReader(inputStream, contentType, true, "UTF-8")`.

??? bug "Name of a missing plugin class is not reported"

    [](){ #name-of-a-missing-plugin-class-is-not-reported style="scroll-margin-top: 6.5rem" }

    If a class registered in `rome.properties` is not found, the message is
    `could not instantiate plugin null`.

    - **Location:** `PluginManager.java:127`
    - **Cause:** The class name is not yet set when loading the class fails.
    - **Workaround:** The class name is in the cause of the exception, a `ClassNotFoundException`.

??? bug "OSGi: feeds can't be read"

    [](){ #osgi-feeds-cant-be-read style="scroll-margin-top: 6.5rem" }

    Since version 2.1.2, reading a feed with the bundles `rome` or `rome-modules` fails with a
    `ClassNotFoundException` for `javax.xml.parsers.ParserConfigurationException`.

    - **Location:** `rome/pom.xml:60` and `rome-modules/pom.xml:43`
    - **Cause:** The packages `javax.xml.parsers` and `org.xml.sax.helpers` are missing in
      `Import-Package`.
    - **Workaround:** Set the framework property
      `org.osgi.framework.bootdelegation=javax.xml.parsers,org.xml.sax.helpers`, or
      [embed ROME](../core/advanced/osgi.md#plugins-and-class-loaders) in your own bundle.

??? bug "Special characters are corrupted when reading from a file"

    The methods that read from a `File` use the default encoding of the Java runtime and ignore
    the encoding declared in the feed. This affects for example UTF-8 feeds on Windows with
    Java 17 or older.

    - **Location:** `WireFeedInput.java:182`, also used by `SyndFeedInput`
    - **Cause:** The file is read with `new FileReader(file)`.
    - **Workaround:** Read the file with `XmlReader`, as shown in [Read feeds](../core/read-feeds.md).

??? bug "Special characters are corrupted when writing to a file"

    The methods that write to a `File` use the default encoding of the Java runtime, although
    the feed is declared as UTF-8. This affects for example Windows with Java 17 or older.

    - **Location:** `WireFeedOutput.java:187`, also used by `SyndFeedOutput`
    - **Cause:** The file is written with `new FileWriter(file)`.
    - **Workaround:** Write to a UTF-8 `Writer`, as shown in
      [Write feeds](../core/write-feeds.md#output-options).

??? bug "SyndEntry.copyFrom and SyndFeed.copyFrom do not copy all properties"

    [](){ #copyfrom-does-not-copy-all-properties style="scroll-margin-top: 6.5rem" }

    Entries lose properties such as `authors` and `updatedDate`, also when their feed is copied.
    Feeds lose properties such as `authors`, `links`, `generator` and `webMaster`.

    - **Location:** `SyndEntryImpl.java:95-103` and `SyndFeedImpl.java:105-115`
    - **Cause:** The properties are missing in the lists of properties to copy.
    - **Workaround:** Use `clone()`.

??? bug "URIs are not normalized"

    [](){ #uris-are-not-normalized style="scroll-margin-top: 6.5rem" }

    `getUri()` returns the URI exactly as it is in the feed, although a normalization is intended.

    - **Location:** `URINormalizer.java:37`
    - **Cause:** The method `normalize` is not implemented and returns the value unchanged.
    - **Workaround:** Normalize the URI yourself, for example with `java.net.URI.normalize()`.

??? bug "Whitespace in contents is removed without formatting"

    [](){ #whitespace-in-contents-is-removed-without-formatting style="scroll-margin-top: 6.5rem" }

    If a feed is written with `prettyPrint = false`, line breaks and multiple spaces in texts and
    contents are replaced by a single space. This breaks for example `<pre>` blocks in HTML.

    - **Location:** `WireFeedOutput.java:131` and `WireFeedOutput.java:246`, also used by `SyndFeedOutput`
    - **Cause:** `Format.getCompactFormat()` of JDOM normalizes the whitespace of all texts.
    - **Workaround:** Keep the default formatting or write the result of `outputJDom` with
      `new XMLOutputter(Format.getRawFormat())`.

## Atom

??? bug "Author of the feed is missing"

    An author set with `SyndFeed.setAuthor` is only written as `dc:creator`, but not as the
    Atom element `author`.

    - **Location:** `ConverterForAtom03.java:363` and `ConverterForAtom10.java:410`
    - **Workaround:** Use `SyndFeed.setAuthors` instead or set the author on the entries with
      `SyndEntry.setAuthor`.

??? bug "Entries without author get an empty name"

    If no author is set for an entry, it is written with `<author><name /></author>`, even if the feed
    has an author.

    - **Location:** `ConverterForAtom03.java:504` and `ConverterForAtom10.java:575`
    - **Workaround:** Always set the author of the entry.

??? bug "Required elements are not checked"

    When writing Atom 0.3 and 1.0 feeds, ROME doesn't report missing elements, although the
    specifications require them.

    Methods such as `checkFeedHeaderConstraints` are called, but they have been empty since the
    oldest version in the repository (April 2011). The checks were probably never finished.

    - **Location:** `Atom03Generator.java:268` and `Atom10Generator.java:330`
    - **GitHub issue:** [#112](https://github.com/rometools/rome/issues/112) (closed)
    - **Workaround:** Make sure that all required elements are set. They are listed on the pages
      [Atom 0.3](../core/feed-formats/atom-0-3.md) and [Atom 1.0](../core/feed-formats/atom-1-0.md).

### Atom 0.3 { #atom-0-3 }

??? bug "Links are written without type"

    The specification requires the attribute `type` for links. Links set with `SyndFeed.setLink` or
    `SyndEntry.setLink` are written without it.

    - **Location:** `ConverterForAtom03.java:341-344` and `ConverterForAtom03.java:457-460`
    - **Workaround:** Use `setLinks` and set the type with `SyndLink.setType`.

### Atom 1.0 { #atom-1-0 }

??? bug "Categories of the feed are lost"

    The `category` elements of the feed are missing in the `SyndFeed`, and therefore also when the
    feed is written again. The categories of the entries are kept.

    - **Location:** `ConverterForAtom10.java:70`
    - **Cause:** The method `copyInto` doesn't copy the categories.
    - **Workaround:** Enable `preserveWireFeed`, read the categories from the original `Feed` and set
      them with `SyndFeed.setCategories`.

??? bug "Feed as source of its own entries causes a StackOverflowError"

    If `SyndEntry.setSource` is called with the feed that contains the entry, writing the entry
    fails with a `StackOverflowError`. Methods such as `clone`, `hashCode` and `toString`
    also fail.

    - **Location:** `ConverterForAtom10.java:610`
    - **Cause:** The feed and the entry refer to each other, and the source is converted with all its
      entries.
    - **Workaround:** Copy the entry with `clone` before setting the source, as shown in
      [Aggregate feeds](../core/aggregate-feeds.md).

??? bug "Label of feed categories is not written"

    The label set with `SyndCategory.setLabel` is missing in the categories of the feed. The categories
    of the entries are not affected.

    - **Location:** `SyndFeedImpl.java:693`
    - **Cause:** The categories of the feed are stored in the Dublin Core module, which has no labels.
    - **Workaround:** Convert the feed with `createWireFeed` and set the label with `Category.setLabel`,
      see [Format-specific data](../core/write-feeds.md#format-specific-data).

??? bug "Link of the feed points to the feed instead of the website"

    If an Atom feed contains a link with `rel="self"`, `SyndFeed.getLink` returns this link instead
    of the one with `rel="alternate"`. When converting to RSS, `channel/link` therefore contains the
    address of the Atom feed. The links of the entries are not affected.

    - **Location:** `ConverterForAtom10.java:117`
    - **Cause:** The first `self` link takes precedence over the `alternate` links.
    - **Workaround:** Search `SyndFeed.getLinks` for the link with `rel="alternate"` and set its
      address with `SyndFeed.setLink`.

## RSS

??? bug "Element textinput is written with the wrong name"

    In RSS 0.90 and RSS 1.0, the element is called `textinput`, but ROME writes `textInput`. The feed is
    therefore invalid, and ROME doesn't read the element either.

    - **Location:** `RSS090Generator.java:175`, also used for RSS 1.0
    - **Workaround:** Don't set a `TextInput` for these formats.

??? bug "Feeds with an unknown default namespace can't be read"

    If a feed in RSS 0.91 to 0.94 or RSS 2.0 declares an unknown default namespace, for example
    `<rss version="2.0" xmlns="http://example.org/">`, reading fails with a
    `ParsingFeedException` and the misleading message `Invalid XML`.

    - **Location:** `RSS090Parser.java:149`
    - **Cause:** The namespace is not checked when the format is detected. The element `channel`
      is then not found, which leads to a `NullPointerException`.
    - **Workaround:** Remove the default namespace from the document before reading it.

??? bug "Missing image dimensions are written as -1"

    If the image of an RSS 0.91 to RSS 2.0 feed is read without `width` and `height`, both
    values are `-1` instead of `null`. When writing the feed, they are included as
    `<width>-1</width>` and `<height>-1</height>`.

    - **Location:** `Image.java:34-35`
    - **Cause:** The fields are initialized with `-1`, but the generator only omits `null`.
    - **Workaround:** If a value is `-1`, set it to `null` with `setWidth` or `setHeight` before
      writing the feed.

??? bug "Missing link of the image is not reported"

    The specifications of RSS 0.91 and RSS 2.0 require `image/link`. ROME writes the feed without an
    error if it is missing.

    - **Location:** `RSS091UserlandGenerator.java` and `RSS092Generator.java:178-179`, also used for RSS 2.0
    - **Workaround:** Always set the link of the image.

### RSS 0.91 { #rss-0-91 }

??? bug "Height of images is not checked"

    An image height with more than 3 digits is written without an error, while the same width
    causes a `FeedException`.

    - **Location:** `RSS091UserlandGenerator.java:126-127`
    - **Cause:** `width` is checked twice instead of `width` and `height`.

### RSS 0.94 { #rss-0-94 }

??? bug "guid is not written"

    The `guid` of an item is read, but missing in the written feed.

    - **Location:** `RSS094Generator.java`
    - **Cause:** Only `RSS20Generator` writes the `guid`.
    - **Workaround:** Write the feed as RSS 2.0.

### RSS 1.0 { #rss-1-0 }

??? bug "Identifiers of entries are missing in the list of entries"

    If no identifier is set for an entry, `rdf:li` is written without the attribute `rdf:resource`. The
    entry itself contains its link as identifier.

    - **Location:** `RSS10Generator.java:67-71`
    - **Cause:** Only the entry falls back to the link.
    - **Workaround:** Always set the identifier with `SyndEntry.setUri`.

??? bug "Missing entries are not reported"

    The specification requires at least one entry. ROME writes the feed without an error if it has
    none.

    - **Location:** `RSS10Generator.java:128`
    - **Workaround:** Make sure that the feed has at least one entry.

??? bug "Missing identifier of the channel is not reported"

    The specification requires the attribute `rdf:about` for the channel. ROME writes the feed
    without an error if it is missing.

    - **Location:** `RSS10Generator.java:107-109`
    - **Workaround:** Set the identifier with `SyndFeed.setUri` or `Channel.setUri`.

??? bug "Required attributes of image and textinput are not written"

    The specification requires the attribute `rdf:about` for `image` and `textinput`, and a reference to
    both with `rdf:resource` in the channel. ROME writes neither.

    - **Location:** `RSS090Generator.java:148-186`, also used for RSS 1.0
    - **Workaround:** Don't set an image or a `TextInput` for this format.

### RSS 2.0 { #rss-2-0 }

??? bug "Authors without email address are missing"

    Authors set with `SyndEntry.setAuthors` are only written with the email address of the first
    author. If it has none, the author is missing without an error.

    - **Location:** `ConverterForRSS094.java:128-132`, also used for RSS 2.0
    - **Cause:** Only the email address of the first author is copied to the item.
    - **Workaround:** Also set the name with `SyndEntry.setAuthor`. It is
      written as `dc:creator`.

??? bug "Entries without title and description are not reported"

    The specification requires a title or a description for each entry. ROME writes the feed
    without an error if both are missing.

    - **Location:** `RSS092Generator.java:195`, also used for RSS 2.0
    - **Workaround:** Set a title or a description for each entry.

??? bug "Permalinks are written as isPermaLink=&quot;false&quot;"

    [](){ #permalinks-are-written-as-ispermalink-false style="scroll-margin-top: 6.5rem" }

    If a feed is read and written again, a `guid` that was a permalink is written with
    `isPermaLink="false"`. The value stays the same.

    - **Location:** `ConverterForRSS094.java:138-140`, also used for RSS 2.0
    - **Cause:** `SyndEntry` does not store whether the `guid` is a permalink.
    - **Workaround:** Call `entry.setUri(null)` if `uri` and `link` are equal. The link is then
      written as a permalink.

## Modules

### Atom Links

??? bug "Other Atom elements are lost"

    If an RSS 2.0 feed contains other Atom elements than `link`, `author` and `contributor`, for
    example `atom:updated`, they are lost when reading. They aren't available as foreign markup
    either.

    - **Location:** `BaseWireFeedParser.java:99`
    - **Cause:** Elements aren't treated as foreign markup if a module exists for their namespace,
      even if the module doesn't support them.

### Content

??? bug "Items without DOM can't be written"

    Writing a feed fails with a `NullPointerException` if only `contentValue` is set for a
    `ContentItem`.

    - **Location:** `ContentModuleGenerator.java:130`
    - **Cause:** Only `contentValueDOM` is written, but it isn't checked whether it is set.
    - **Workaround:** Set `contentValueDOM` as well.

### Creative Commons

??? bug "License of the feed is not always read in RSS 2.0"

    In RSS 2.0, the license of the feed is only read if at least one entry has a license as
    well.

    - **Location:** `ModuleParserRSS2.java` (package `cc.io`)
    - **Cause:** The module is only returned if a license was found both in the element itself
      and in any of the entries.

??? bug "Licenses are not read in Atom"

    In Atom feeds, licenses are never read.

    - **Location:** `ModuleParserRSS2.java:53` (package `cc.io`)
    - **Cause:** The Atom namespace is ignored when searching for entries.

??? bug "Licenses are not written in RSS 1.0"

    When writing RSS 1.0 feeds, the [module](../modules/creative-commons.md) is omitted without an
    error.

    - **Cause:** The generator is not registered for RSS 1.0 in `rome.properties`.

??? bug "Permissions are missing or wrong"

    `getPermits` and `getRequires` return `null` for licenses whose URL starts with `https`, for
    example `https://creativecommons.org/licenses/by/4.0/`.

    With `http`, the values can be wrong for versions that ROME doesn't know. For example,
    `http://creativecommons.org/licenses/by-nc-sa/4.0/` is treated like `by`, so the restriction to
    non-commercial use is missing.

    - **Location:** `License.java:79` and `License.java:89`
    - **Cause:** Only URLs that start with `http://` are recognized, and only the beginning of the
      license name is compared.
    - **Workaround:** Evaluate the URL of the license yourself, which is returned by `getValue`.

### FeedBurner

??? bug "Module is not registered"

    The module has no effect by default, because its classes are not registered in
    `rome.properties`.

    - **Workaround:** [Register the module manually](../modules/feedburner.md#registration).

### FeedPress

??? bug "Empty elements are written"

    The elements `feedpress:newsletterId`, `feedpress:locale`, `feedpress:podcastId` and
    `feedpress:cssFile` are written even if no value is set.

    - **Location:** `FeedpressGenerator.java:64-86`

### GeoRSS

??? bug "Additional properties are not written"

    The properties `elev`, `floor`, `radius`, `featureTypeTag` and `relationshipTag` are read from
    feeds with the GeoRSS Simple encoding, but not written.

    - **Location:** `SimpleGenerator.java:138`
    - **Cause:** Besides the location, only `featureNameTag` is written.

??? bug "Generator for GML is not registered"

    The GML encoding can be read by default, but it is not written, because `GMLGenerator` is
    not registered in `rome.properties`.

    - **Workaround:** [Register the generator manually](../modules/georss.md#gml).

??? bug "Location is written twice with the GML encoding"

    If `GMLGenerator` is registered and a feed with the GML encoding is read and written again, the
    element `georss:where` is contained twice in each entry.

    - **Location:** `BaseWireFeedParser.java:99`
    - **Cause:** The module is assigned to the GML namespace, but `where` belongs to the GeoRSS
      namespace. The element is therefore also kept as foreign markup.
    - **Workaround:** Remove the element from the foreign markup of each entry before writing:
      `entry.getForeignMarkup().removeIf(element -> element.getName().equals("where"))`.

??? bug "Not all geometries are written"

    Geometries that an encoding doesn't support are omitted without an exception. A message is
    only written to the log or the error output. W3C Geo only supports points, and GeoRSS Simple
    doesn't support interior rings of polygons.

    - **Location:** `W3CGeoGenerator.java:103` and `SimpleGenerator.java:125`
    - **Workaround:** Use the [GML encoding](../modules/georss.md#gml).

### Google Base

??? bug "Custom tags are not read in RSS 2.0"

    In RSS 2.0, [custom tags](../modules/google-base.md#custom-tags) can be written, but they are
    ignored when reading.

    - **Cause:** `CustomTagParser` is not registered for RSS 2.0 in `rome.properties`.

??? bug "Module is not written in Atom 1.0"

    When writing Atom 1.0 feeds, the [module](../modules/google-base.md) is omitted without an error.

    - **Cause:** The generator is not registered for Atom 1.0 in `rome.properties`.

??? bug "Unusual prefix is written"

    The elements are written with the prefix `g-core` instead of `g`. This is valid XML, but some
    applications may only recognize the prefix `g`.

    - **Location:** `GoogleBaseGenerator.java:48`

### iPhoto Photocasting

??? bug "Dates can't be compared"

    `PhotoDate.equals` returns `true` for every `Date` and throws a `ClassCastException` for
    objects of other types.

    - **Location:** `PhotoDate.java:76`
    - **Cause:** The condition uses `||` instead of `&&`.

??? bug "Image URL is lost"

    When using `SyndFeed`, the image URL is replaced by the thumbnail URL. This affects both
    reading and writing feeds.

    - **Location:** `PhotocastModuleImpl.java:104`
    - **Cause:** `clone` sets the image URL to the value of `getThumbnailUrl`.
    - **Workaround:** When reading, get the module from the original format, as shown in
      [Read feeds](../core/read-feeds.md#format-specific-data).

??? bug "Missing values cause an exception"

    Writing a feed fails with a `NullPointerException` if a value of the module isn't set.

    - **Location:** `Generator.java` (package `photocast.io`)
    - **Workaround:** Set all values that are shown in the
      [example](../modules/iphoto-photocasting.md#example).

### iTunes

??? bug "Empty keywords are written"

    The element `itunes:keywords` is written even if no value is set.

    - **Location:** `ITunesGenerator.java:163`

??? bug "Empty owner is written"

    The element `itunes:owner` is written even if no value is set.

    - **Location:** `ITunesGenerator.java:65`

### Simple List Extensions

??? bug "Feeds without listinfo can't be read"

    If a feed contains the element `cf:treatAs`, but not `cf:listinfo`, reading fails with a
    `ParsingFeedException` and the misleading message `Invalid XML`.

    - **Location:** `ModuleParser.java:75` (package `sle.io`)
    - **Cause:** The parser doesn't check whether the element exists, which leads to a
      `NullPointerException`.
    - **Workaround:** Add an empty element `cf:listinfo` before reading the feed.

??? bug "Numeric sort values are lost"

    `SleEntry.getSortValues` doesn't contain valid values of the data type `number`.

    - **Location:** `ItemParser.java:138` (package `sle.io`)
    - **Cause:** The value is only added inside the `catch` block for invalid numbers.

### Simple Sharing Extensions

??? bug "Module is not registered"

    The module has no effect by default, because its classes are not registered in
    `rome.properties`.

    - **Workaround:** [Register the module manually](../modules/simple-sharing-extensions.md#registration).

??? bug "Related feeds are not written"

    The property `related` of `Sharing` is lost when writing.

    - **Location:** `SSE091Generator.java:116`
    - **Cause:** The element `sx:related` is created, but not added to the document.

??? bug "Sharing information is expected outside the channel"

    According to the specification, `sx:sharing` belongs in `channel` and `sx:related` in
    `sx:sharing`. ROME only reads both elements directly below `rss` and also writes `sx:sharing`
    there. For feeds that follow the specification, `Sharing` is therefore missing, and the data is
    only available as foreign markup. `Sync` is not affected.

    - **Location:** `SSE091Parser.java:81` and `SSE091Generator.java:107`

### Slash

??? bug "Invalid numbers prevent reading"

    Feeds can't be read if `slash:comments` or `slash:hit_parade` contains a value that isn't a
    number. A `NumberFormatException` is thrown.

    - **Location:** `SlashModuleParser.java:54` and `SlashModuleParser.java:61`
    - **Workaround:** Correct or remove the element before reading the feed.

### Threading

??? bug "Further elements are lost"

    If an entry is a reply to multiple entries, only the first element `thr:in-reply-to` is read.
    The others and the element `thr:total` are lost. They aren't available as foreign markup
    either.

    - **Location:** `ThreadingModuleParser.java:43` and `BaseWireFeedParser.java:99`
    - **Cause:** The module only supports a single `thr:in-reply-to`. Other elements aren't treated
      as foreign markup if a module exists for their namespace.

### Yahoo! Weather

??? bug "Typo in condition code"

    The text of a condition code contains the typo "partly couldy (day)".

    - **Location:** `ConditionCode.java:298`

## OPML

??? bug "Comments and breakpoints are not read"

    The attributes `isComment` and `isBreakpoint` are written correctly, but are always read as
    `false`.

    - **Location:** `OPML10Parser.java:228`, also used for OPML 1.1 and 2.0
    - **Cause:** `Boolean.getBoolean`, which reads a system property, is used instead of
      `Boolean.parseBoolean`.

??? bug "Dates are lost when using SyndFeed"

    If an OPML document is read with `SyndFeedInput`, `getPublishedDate` returns `null` for the
    document and its entries, even if the document contains dates.

    - **Location:** `ConverterForOPML10.java:80` and `ConverterForOPML10.java:175`, also used
      for OPML 1.1 and 2.0
    - **Cause:** `setModules` is called after `setPublishedDate` and replaces the Dublin Core
      module that contains the date.
    - **Workaround:** Use `WireFeedInput`, as shown in [Read OPML](../opml/read-opml.md).

??? bug "Invalid scroll state prevents reading"

    Documents with an empty or invalid `vertScrollState` can't be read. A
    `NumberFormatException` is thrown.

    - **Location:** `OPML10Parser.java:102`, also used for OPML 1.1 and 2.0
    - **Cause:** The exception is only handled for the other numeric elements such as
      `windowTop`.

??? bug "Required element head is omitted"

    If no information for the head is set, the element `head` is omitted, although the
    specifications require it.

    - **Location:** `OPML10Generator.java:70`, also used for OPML 2.0
    - **Workaround:** Set at least the title.

??? bug "Required elements are not checked"

    ROME writes documents without an error even if required elements are missing.

    - **Location:** `OPML10Generator.java`, also used for OPML 2.0
    - **Workaround:** Make sure that all required elements are set. They are listed under
      [OPML formats](../opml/formats/index.md).

??? bug "Text of feeds is lost when using SyndFeed"

    If an OPML document is read with `SyndFeedInput` and written with `SyndFeedOutput`, the
    attribute `text` of feeds is lost, although OPML 2.0 requires it.

    - **Location:** `ConverterForOPML10.java:137-142`, also used for OPML 1.1 and 2.0
    - **Cause:** For feeds, only the title is copied. The text is only copied if it is `null`.
    - **Workaround:** Use `WireFeedInput` and `WireFeedOutput`, as shown in
      [Convert OPML](../opml/convert-opml.md).

??? bug "Type of links is lost when using SyndFeed"

    If an OPML document is read with `SyndFeedInput` and written with `SyndFeedOutput`, the
    attribute `type` of links is lost, although OPML 2.0 requires it.

    - **Location:** `createEntry` in `ConverterForOPML10.java`, also used for OPML 1.1 and 2.0
    - **Cause:** Only the URL of the link is copied, but not its type.
    - **Workaround:** Use `WireFeedInput` and `WireFeedOutput`, as shown in
      [Convert OPML](../opml/convert-opml.md).

### OPML 1.1 { #opml-1-1 }

??? bug "Documents can't be written"

    Writing fails with `IllegalArgumentException: Invalid feed type [opml_1.1]`.

    - **Cause:** There is a parser for OPML 1.1, but no generator.
    - **Workaround:** Change the type to `opml_1.0` or `opml_2.0` with `setFeedType`.

### OPML 2.0 { #opml-2-0 }

??? bug "Owner ID is not written"

    The property `ownerId` is read, but not written.

    - **Location:** `generateHead` in `OPML10Generator.java` and `OPML20Generator.java`

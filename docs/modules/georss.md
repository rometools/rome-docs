# GeoRSS

The GeoRSS module adds locations to feeds and entries. It supports the encodings
GeoRSS Simple (`SimpleModuleImpl`), W3C Geo (`W3CGeoModuleImpl`) and GML
(`GMLModuleImpl`).

The first version of GeoRSS was released by a community in 2006. In 2017, it was
published as a standard of the Open Geospatial Consortium (OGC). W3C Geo is older and
was originally designed for RDF documents.

## Overview

| Property      | Value |
| ------------- | ----- |
| Namespace     | `http://www.georss.org/georss`<br>`http://www.w3.org/2003/01/geo/wgs84_pos#` |
| Package       | `com.rometools.modules.georss` |
| Specification | [OGC GeoRSS](https://docs.ogc.org/cs/17-002r1/17-002r1.html)<br>[W3C Basic Geo](https://www.w3.org/2003/01/geo/) |

## Feed formats

|       | RSS 0.9x | RSS 1.0 | RSS 2.0 | Atom 0.3 | Atom 1.0 |
| ----- | -------- | ------- | ------- | -------- | -------- |
| Read  | No       | No      | Yes     | Yes      | Yes      |
| Write | No       | No      | Yes     | Yes      | Yes      |

## Installation

{% set artifact = "rome-modules" %}
{% include "installation.md" %}

## Example

=== "Read"

    ``` java
    import com.rometools.modules.georss.GeoRSSModule;
    import com.rometools.modules.georss.GeoRSSUtils;
    import com.rometools.rome.feed.synd.SyndEntry;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.io.SyndFeedInput;
    import com.rometools.rome.io.XmlReader;

    import java.io.File;

    public class ReadGeoRss {

        public static void main(String[] args) throws Exception {
            try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
                SyndFeed feed = new SyndFeedInput().build(reader);

                for (SyndEntry entry : feed.getEntries()) {
                    // finds the location regardless of the encoding, null if there is none
                    GeoRSSModule geoRss = GeoRSSUtils.getGeoRSS(entry);
                    if (geoRss != null && geoRss.getPosition() != null) {
                        System.out.println(geoRss.getPosition().getLatitude());
                        System.out.println(geoRss.getPosition().getLongitude());
                    }
                }
            }
        }

    }
    ```

=== "Write"

    ``` java
    import com.rometools.modules.georss.GeoRSSModule;
    import com.rometools.modules.georss.SimpleModuleImpl;
    import com.rometools.modules.georss.geometries.Position;
    import com.rometools.rome.feed.synd.SyndEntry;
    import com.rometools.rome.feed.synd.SyndEntryImpl;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.feed.synd.SyndFeedImpl;
    import com.rometools.rome.io.SyndFeedOutput;

    import java.io.Writer;
    import java.nio.file.Files;
    import java.nio.file.Paths;
    import java.util.Collections;
    import java.util.Date;

    public class WriteGeoRss {

        public static void main(String[] args) throws Exception {
            // GeoRSS Simple, use W3CGeoModuleImpl for W3C Geo
            GeoRSSModule geoRss = new SimpleModuleImpl();
            // latitude and longitude
            geoRss.setPosition(new Position(52.52, 13.405));

            SyndEntry entry = new SyndEntryImpl();
            entry.setUri("https://example.org/first-post");
            entry.setTitle("First post");
            entry.setLink("https://example.org/first-post");
            entry.setPublishedDate(new Date());
            entry.getModules().add(geoRss);

            SyndFeed feed = new SyndFeedImpl();
            feed.setFeedType("rss_2.0");
            feed.setTitle("Example feed");
            feed.setLink("https://example.org/");
            feed.setDescription("News from example.org");
            feed.setPublishedDate(new Date());
            feed.setEntries(Collections.singletonList(entry));

            try (Writer writer = Files.newBufferedWriter(Paths.get("feed.xml"))) {
                new SyndFeedOutput().output(feed, writer);
            }
        }

    }
    ```

=== "XML"

    ``` xml
    <?xml version="1.0" encoding="UTF-8"?>
    <rss xmlns:georss="http://www.georss.org/georss" version="2.0">
      <channel>
        <title>Example feed</title>
        <link>https://example.org/</link>
        <description>News from example.org</description>
        <pubDate>Mon, 05 Jan 2026 09:00:00 GMT</pubDate>
        <item>
          <title>First post</title>
          <link>https://example.org/first-post</link>
          <pubDate>Mon, 05 Jan 2026 09:00:00 GMT</pubDate>
          <guid isPermaLink="false">https://example.org/first-post</guid>
          <georss:point>52.52 13.405</georss:point>
        </item>
      </channel>
    </rss>
    ```

`GeoRSSUtils.getGeoRSS` returns the location regardless of the encoding used in the
feed.

!!! note "Lines and areas"

    `getPosition` only returns a value for points. For lines and areas, it returns `null`. Use
    `getGeometry` instead, which returns for example a `LineString`, a `Polygon` or an `Envelope`.

## GML

ROME reads the GML encoding by default, but the generator for writing it is not
registered. To write GML, create the following file in your project:

``` properties title="src/main/resources/rome.properties"
rss_2.0.item.ModuleGenerator.classes=com.rometools.modules.georss.GMLGenerator
atom_1.0.item.ModuleGenerator.classes=com.rometools.modules.georss.GMLGenerator
```

Reading works as shown above. To write a feed, use `GMLModuleImpl`:

``` java
import com.rometools.modules.georss.GMLModuleImpl;
import com.rometools.modules.georss.GeoRSSModule;
import com.rometools.modules.georss.geometries.Position;
import com.rometools.rome.feed.synd.SyndEntry;
import com.rometools.rome.feed.synd.SyndEntryImpl;
import com.rometools.rome.feed.synd.SyndFeed;
import com.rometools.rome.feed.synd.SyndFeedImpl;
import com.rometools.rome.io.SyndFeedOutput;

import java.io.Writer;
import java.nio.file.Files;
import java.nio.file.Paths;
import java.util.Collections;
import java.util.Date;

public class WriteGeoRssGml {

    public static void main(String[] args) throws Exception {
        // requires the registration of the generator in rome.properties
        GeoRSSModule geoRss = new GMLModuleImpl();
        // latitude and longitude
        geoRss.setPosition(new Position(52.52, 13.405));

        SyndEntry entry = new SyndEntryImpl();
        entry.setUri("https://example.org/first-post");
        entry.setTitle("First post");
        entry.setLink("https://example.org/first-post");
        entry.setPublishedDate(new Date());
        entry.getModules().add(geoRss);

        SyndFeed feed = new SyndFeedImpl();
        feed.setFeedType("rss_2.0");
        feed.setTitle("Example feed");
        feed.setLink("https://example.org/");
        feed.setDescription("News from example.org");
        feed.setPublishedDate(new Date());
        feed.setEntries(Collections.singletonList(entry));

        try (Writer writer = Files.newBufferedWriter(Paths.get("feed.xml"))) {
            new SyndFeedOutput().output(feed, writer);
        }
    }

}
```

# Yahoo! Weather

The Yahoo! Weather module describes the weather at a location, for example the
current temperature and the forecast.

Yahoo offered the weather data as RSS feeds, so that users could subscribe to them
and developers could include them in their websites and applications.

!!! warning "Discontinued service"

    Yahoo shut down the weather feeds this module was made for in 2019.

## Overview

| Property      | Value |
| ------------- | ----- |
| Namespace     | `http://xml.weather.yahoo.com/ns/rss/1.0` |
| Package       | `com.rometools.modules.yahooweather` |
| Specification | [Yahoo! Weather](https://web.archive.org/web/20130114131444/http://developer.yahoo.com/weather/) |

## Feed formats

|       | RSS 0.9x | RSS 1.0 | RSS 2.0 | Atom 0.3 | Atom 1.0 |
| ----- | -------- | ------- | ------- | -------- | -------- |
| Read  | No       | No      | Yes     | No       | No       |
| Write | No       | No      | Yes     | No       | No       |

## Installation

{% set artifact = "rome-modules" %}
{% include "installation.md" %}

## Example

=== "Read"

    ``` java
    import com.rometools.modules.yahooweather.YWeatherEntryModule;
    import com.rometools.modules.yahooweather.YWeatherFeedModule;
    import com.rometools.modules.yahooweather.YWeatherModule;
    import com.rometools.rome.feed.synd.SyndEntry;
    import com.rometools.rome.feed.synd.SyndFeed;
    import com.rometools.rome.io.SyndFeedInput;
    import com.rometools.rome.io.XmlReader;

    import java.io.File;

    public class ReadWeather {

        public static void main(String[] args) throws Exception {
            try (XmlReader reader = new XmlReader(new File("feed.xml"))) {
                SyndFeed feed = new SyndFeedInput().build(reader);

                // null if the feed does not use the module
                YWeatherFeedModule weather = (YWeatherFeedModule) feed.getModule(YWeatherModule.URI);
                if (weather != null) {
                    System.out.println(weather.getLocation().getCity());
                }

                for (SyndEntry entry : feed.getEntries()) {
                    // null if the entry does not use the module
                    YWeatherEntryModule current = (YWeatherEntryModule) entry.getModule(YWeatherModule.URI);
                    if (current != null) {
                        System.out.println(current.getCondition().getText());
                        System.out.println(current.getCondition().getTemperature());
                    }
                }
            }
        }

    }
    ```

=== "Write"

    ``` java
    import com.rometools.modules.yahooweather.YWeatherEntryModule;
    import com.rometools.modules.yahooweather.YWeatherFeedModule;
    import com.rometools.modules.yahooweather.YWeatherModuleImpl;
    import com.rometools.modules.yahooweather.types.Condition;
    import com.rometools.modules.yahooweather.types.ConditionCode;
    import com.rometools.modules.yahooweather.types.Location;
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

    public class WriteWeather {

        public static void main(String[] args) throws Exception {
            // the location is added to the feed
            YWeatherFeedModule weather = new YWeatherModuleImpl();
            weather.setLocation(new Location("Berlin", "BE", "Germany"));

            // the current weather is added to the entry
            YWeatherEntryModule current = new YWeatherModuleImpl();
            current.setCondition(new Condition("Sunny", ConditionCode.SUNNY, 21, new Date()));

            SyndEntry entry = new SyndEntryImpl();
            entry.setUri("https://example.org/first-post");
            entry.setTitle("First post");
            entry.setLink("https://example.org/first-post");
            entry.setPublishedDate(new Date());
            entry.getModules().add(current);

            SyndFeed feed = new SyndFeedImpl();
            feed.setFeedType("rss_2.0");
            feed.setTitle("Example feed");
            feed.setLink("https://example.org/");
            feed.setDescription("News from example.org");
            feed.setPublishedDate(new Date());
            feed.setEntries(Collections.singletonList(entry));
            feed.getModules().add(weather);

            try (Writer writer = Files.newBufferedWriter(Paths.get("feed.xml"))) {
                new SyndFeedOutput().output(feed, writer);
            }
        }

    }
    ```

=== "XML"

    ``` xml
    <?xml version="1.0" encoding="UTF-8"?>
    <rss xmlns:yweather="http://xml.weather.yahoo.com/ns/rss/1.0" version="2.0">
      <channel>
        <title>Example feed</title>
        <link>https://example.org/</link>
        <description>News from example.org</description>
        <pubDate>Mon, 05 Jan 2026 09:00:00 GMT</pubDate>
        <yweather:location city="Berlin" region="BE" country="Germany" />
        <item>
          <title>First post</title>
          <link>https://example.org/first-post</link>
          <pubDate>Mon, 05 Jan 2026 09:00:00 GMT</pubDate>
          <guid isPermaLink="false">https://example.org/first-post</guid>
          <yweather:condition text="Sunny" code="32" date="Mon, 05 Jan 2026 9:00 am UTC" temp="21" />
        </item>
      </channel>
    </rss>
    ```

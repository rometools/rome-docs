---
icon: lucide/square-pen
---

# Write OPML

`WireFeedOutput` writes an `Opml` document. The version is selected with `setFeedType`. All
versions and their required elements are listed under [OPML formats](formats/index.md):

``` java
import com.rometools.opml.feed.opml.Opml;
import com.rometools.opml.feed.opml.Outline;
import com.rometools.rome.io.WireFeedOutput;

import java.io.Writer;
import java.net.URI;
import java.net.URL;
import java.nio.file.Files;
import java.nio.file.Paths;
import java.util.Collections;
import java.util.Date;

public class WriteOpml {

    public static void main(String[] args) throws Exception {
        URL xmlUrl = new URI("https://example.org/feed.xml").toURL();
        URL htmlUrl = new URI("https://example.org/").toURL();

        // creates an outline of the type rss
        Outline feed = new Outline("Example feed", xmlUrl, htmlUrl);
        // OPML 2.0 requires a text, but the constructor only sets the title
        feed.setText("Example feed");

        // outlines can be nested to group feeds
        Outline group = new Outline();
        group.setText("News");
        group.setChildren(Collections.singletonList(feed));

        Opml opml = new Opml();
        opml.setFeedType("opml_2.0");
        opml.setTitle("My feeds");
        opml.setCreated(new Date());
        opml.setOutlines(Collections.singletonList(group));

        try (Writer writer = Files.newBufferedWriter(Paths.get("feeds.opml"))) {
            new WireFeedOutput().output(opml, writer);
        }
    }

}
```

## Error handling

The exceptions described under [Write feeds](../core/write-feeds.md#error-handling) can also
occur with OPML. An `IllegalArgumentException` is typical if the feed type is missing or can't
be written. It is unchecked, so the compiler doesn't remind you to handle it.

ROME doesn't check whether all required elements are set.

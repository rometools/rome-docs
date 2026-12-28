---
icon: lucide/rss
---

# Read OPML

`WireFeedInput` reads OPML documents of any version into the model `Opml`. A document consists
of outlines. An outline either describes a feed or groups other outlines:

``` java
import com.rometools.opml.feed.opml.Opml;
import com.rometools.opml.feed.opml.Outline;
import com.rometools.rome.io.WireFeedInput;
import com.rometools.rome.io.XmlReader;

import java.io.File;
import java.util.List;

public class ReadOpml {

    public static void main(String[] args) throws Exception {
        try (XmlReader reader = new XmlReader(new File("feeds.opml"))) {
            // WireFeedInput returns an Opml for OPML documents of any version
            Opml opml = (Opml) new WireFeedInput().build(reader);

            System.out.println(opml.getTitle());

            printOutlines(opml.getOutlines());
        }
    }

    private static void printOutlines(List<Outline> outlines) {
        for (Outline outline : outlines) {
            // only outlines that describe a feed have an XML URL
            if (outline.getXmlUrl() != null) {
                System.out.println(outline.getText() + ": " + outline.getXmlUrl());
            } else {
                System.out.println(outline.getText());
            }

            // outlines can be nested
            printOutlines(outline.getChildren());
        }
    }

}
```

## Error handling

The exceptions described under [Read feeds](../core/read-feeds.md#error-handling) can also
occur with OPML. The following are typical:

| Exception                  | Cause |
| -------------------------- | ----- |
| `ParsingFeedException`     | The document isn't valid XML or has no `body`. |
| `IllegalArgumentException` | The document is neither OPML nor a feed, or its version isn't supported. |
| `ClassCastException`       | The document is an RSS or Atom feed, so it can't be cast to `Opml`. |

Both `IllegalArgumentException` and `ClassCastException` are unchecked, so the compiler doesn't
remind you to handle them.

Other missing elements and invalid dates don't cause an exception.
